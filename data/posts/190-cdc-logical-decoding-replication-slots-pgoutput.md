---
title: "Change Data Capture in Depth: PostgreSQL Logical Decoding, Replication Slots, Replica Identity, pgoutput and Streaming Large Transactions"
tag: architecture
description: "How a database turns its write-ahead log into a stream of row-level changes that other systems can consume: the dual-write problem and why CDC reads the log instead of trusting application code; physical WAL records versus logical changes; logical decoding in PostgreSQL with wal_level = logical, replication slots, restart_lsn and confirmed_flush_lsn, output plugins and the pgoutput protocol used by built-in logical replication and Debezium; replica identity and what updates and deletes reveal about the old row; TOAST and unchanged large values; transaction boundaries, commit order and rollback; streaming of large in-progress transactions; DDL, TRUNCATE, logical messages and publication filters; initial snapshots and exported snapshots; measured sessions on PostgreSQL 17.12 covering decoded output, commit-order delivery of overlapping transactions, peek versus consume, WAL retained by an abandoned slot and slot invalidation under max_slot_wal_keep_size, and a 300,000-row transaction delivered with and without streaming; operational failures such as full disks, lost slots after failover, duplicates after crashes and schema changes; a comparison of log-based CDC, trigger-based CDC, polling and the transactional outbox; and a checklist"
date: "2026-12-15T12:42:39.000Z"
---

## Goal

Many systems need to react to changes in a database: a search index must follow the product table, a cache must be invalidated when a row changes, a data warehouse must receive yesterday's orders, and another service must learn that a payment was captured. The obvious implementation writes to the database and then publishes an event. That implementation has a well-known flaw: the two writes are not atomic, so a crash, a timeout or a bug between them leaves the database and the event stream disagreeing.

**Change data capture (CDC)** takes a different route. Every durable change to a database already passes through its write-ahead log (WAL), described in the earlier post on [write-ahead logs, fsync and group commit](/blog/178-write-ahead-log-fsync-group-commit/en). If a separate reader can turn that log into a stream of inserted, updated and deleted rows, consumers see exactly the changes that committed, in the order they committed, without any change to the application that wrote them.

This post explains how that works in PostgreSQL, where the mechanism is called **logical decoding**:

- what the WAL contains and why physical records are not enough for CDC;
- replication slots, which remember how far each consumer has read and keep the WAL it still needs;
- output plugins, the pgoutput protocol, and publications;
- replica identity, TOAST and the other details that decide what a consumer actually sees;
- transaction ordering, rollbacks and streaming of large transactions;
- initial snapshots, delivery guarantees and operational failure modes.

The mechanisms are demonstrated on PostgreSQL 17.12 on this machine, with a small decoder for the pgoutput protocol and a minimal replication client written for this post. The post on [distributed transactions, sagas and the transactional outbox](/blog/137-distributed-transactions-saga-outbox/en) introduced CDC as one way to publish outbox rows; this post opens that black box.

## 1. The problem CDC solves

### 1.1 Dual writes

Consider a service that saves an order and then sends an `OrderCreated` message to a broker:

```python
def create_order(order):
    db.insert("orders", order)        # commit 1
    broker.publish("orders", event(order))  # step 2, separate system
```

If the process crashes between the two steps, the order exists but no consumer hears about it. If the code publishes first and the insert then fails, consumers hear about an order that does not exist. Retrying does not fix the general problem, because the retry decision itself depends on knowing which step succeeded. Two common answers are:

- the **transactional outbox**: write the event into an outbox table in the same database transaction as the business change, and relay outbox rows to the broker afterwards;
- **CDC**: read the database log and derive events from the committed changes themselves.

The outbox still needs a relay, and a log-based CDC reader is often that relay. So CDC appears both as an alternative to the outbox and as the mechanism that makes the outbox reliable.

### 1.2 Other ways to capture changes

| Approach | How it works | Main drawbacks |
| --- | --- | --- |
| Polling a timestamp column | Periodically select rows with `updated_at > last_seen` | Misses deletes, misses intermediate states between polls, adds query load, depends on clocks and on every writer maintaining the column |
| Triggers writing to a shadow table | `AFTER INSERT/UPDATE/DELETE` triggers copy changes into a change table | Write overhead on every change, schema objects to maintain, still needs a reader |
| Application-level events | Code publishes after writing | Dual-write problem unless combined with an outbox |
| Log-based CDC | Read the database's replication log and decode committed changes | Needs log access and privileges, log retention must cover consumer downtime, log format details leak into operations |

Log-based CDC has become the default for pipelines because it adds little overhead to writers, sees deletes, and preserves commit order.

## 2. Physical WAL versus logical changes

The WAL records what is needed to redo changes after a crash. Its records are physical: they name files, blocks and offsets, not tables and columns. The following records come from `pg_waldump` on this machine, for one `INSERT`, one `DELETE`, one `UPDATE` and their commits:

```text
rmgr: Heap        len (rec/tot):     80/    80, tx:        842, lsn: 0/319D13C0, prev 0/319D1390, desc: INSERT off: 43, flags: 0x09, blkref #0: rel 1663/16384/16429 blk 0, blkref #1: rel 1663/16384/16429 fork vm blk 0
rmgr: Btree       len (rec/tot):     64/    64, tx:        842, lsn: 0/319D1410, prev 0/319D13C0, desc: INSERT_LEAF off: 12, blkref #0: rel 1663/16384/16434 blk 1
rmgr: Heap        len (rec/tot):     64/    64, tx:        842, lsn: 0/319D1450, prev 0/319D1410, desc: DELETE xmax: 842, off: 43, infobits: [KEYS_UPDATED], flags: 0x04, blkref #0: rel 1663/16384/16429 blk 0
rmgr: Transaction len (rec/tot):     46/    46, tx:        842, lsn: 0/319D1490, prev 0/319D1450, desc: COMMIT 2026-12-15 20:39:52.782781 CST
rmgr: Heap        len (rec/tot):    100/   100, tx:        841, lsn: 0/319D1328, prev 0/319D12F8, desc: HOT_UPDATE old_xmax: 841, old_off: 4, old_infobits: [], flags: 0x10, new_xmax: 0, new_off: 5, blkref #0: rel 1663/16384/16429 blk 5887
rmgr: Transaction len (rec/tot):     46/    46, tx:        841, lsn: 0/319D1390, prev 0/319D1328, desc: COMMIT 2026-12-15 20:39:48.940322 CST
```

A physical standby can replay these records, because it has the same files. An external consumer cannot: `rel 1663/16384/16429` is a file node, not a table name, the delete names an offset on a page rather than a key, and the records of a transaction are interleaved with those of other transactions. Physical replication also copies everything, including index changes, vacuum activity and changes to the system catalogs.

**Logical decoding** reads the same WAL and reconstructs a logical view:

1. It reads WAL records in order and collects the changes of each transaction.
2. It uses a historic view of the system catalogs to map file nodes to table names and to decode column values, including values that depend on user-defined types.
3. It waits until a transaction commits, discards the changes of transactions that abort, and only then hands the transaction to an output plugin.
4. The output plugin formats the changes for the consumer.

To make this possible, the WAL must contain extra information. With `wal_level = logical`, PostgreSQL logs replica identity columns for updates and deletes, and writes information about running transactions that decoding needs to build its catalog view. The documentation notes that this produces more WAL than the lower levels.

MySQL does something similar with the binary log in row format: row events describe changed rows rather than pages, and replicas or CDC tools such as Debezium read them. The rest of this post uses PostgreSQL terminology.

## 3. Replication slots

### 3.1 What a slot remembers

A **logical replication slot** represents one stream of changes from one database. It stores two positions:

- `restart_lsn`: the oldest WAL position the slot may still need, which bounds WAL removal;
- `confirmed_flush_lsn`: the position up to which the consumer has confirmed receiving data.

A slot also holds `catalog_xmin`, the oldest transaction ID whose catalog rows must be kept so that decoding can still interpret old WAL. The documentation warns that slots keep both WAL and catalog rows even when no consumer is connected, and that in extreme cases this can lead to shutdown to prevent transaction ID wraparound.

Slots survive restarts and crashes. Their progress is persisted at checkpoints, so after a crash a slot may resume from an earlier position and send recent changes again. Consumers must therefore tolerate duplicates.

### 3.2 Peek and consume

SQL access to a slot shows the difference between reading and confirming. `pg_logical_slot_peek_*` functions return changes without advancing the slot; `pg_logical_slot_get_*` functions return them and advance `confirmed_flush_lsn`. Measured on this machine:

```text
select slot_name, lsn from pg_create_logical_replication_slot('progress','pgoutput');
 slot_name |    lsn
-----------+------------
 progress  | 0/319D1530

insert into orders (id, customer, amount, status) values (401,'p1',1,'new'), (402,'p2',1,'new');

select count(*) peeked from pg_logical_slot_peek_binary_changes('progress', null, null,
       'proto_version','1','publication_names','shop_pub');
 peeked
--------
      5

select slot_name, restart_lsn, confirmed_flush_lsn from pg_replication_slots;
 slot_name | restart_lsn | confirmed_flush_lsn
-----------+-------------+---------------------
 progress  | 0/319D14F8  | 0/319D1530

select count(*) consumed from pg_logical_slot_get_binary_changes('progress', null, null,
       'proto_version','1','publication_names','shop_pub');
 consumed
----------
        5

select slot_name, restart_lsn, confirmed_flush_lsn from pg_replication_slots;
 slot_name | restart_lsn | confirmed_flush_lsn
-----------+-------------+---------------------
 progress  | 0/319D14F8  | 0/319D1678

select count(*) again from pg_logical_slot_get_binary_changes('progress', null, null,
       'proto_version','1','publication_names','shop_pub');
 again
-------
     0
```

The five messages are `BEGIN`, `INSERT`, `INSERT`, `COMMIT` and one relation description. Peeking returned them and left `confirmed_flush_lsn` unchanged; consuming returned them and moved it forward; the next call returned nothing. Streaming consumers over the replication protocol do the same with feedback messages that report the LSN they have flushed.

### 3.3 One slot per consumer

Each slot has its own position, so independent consumers normally use separate slots. Only one connection can consume a slot at a time. A slot can be read by different receivers at different times, and the next receiver continues where the previous one stopped.

## 4. Output plugins, pgoutput and publications

### 4.1 Output plugins

An **output plugin** is a shared library with callbacks for begin, change, commit, truncate, message and, optionally, streaming and two-phase events. It decides the output format. PostgreSQL ships a plugin that prints changes as readable text, useful for inspecting a slot by hand, and `pgoutput`, the binary plugin used by built-in logical replication. Debezium supports `pgoutput` as well as plugins such as `decoderbufs`.

The textual plugin shows the structure clearly:

```text
lsn        | xid | data
-----------+-----+--------------------------------------------------------------
 0/1946F18 | 741 | BEGIN 741
 0/1946F18 | 741 | table public.orders: INSERT: id[integer]:1 customer[text]:'alice' amount[numeric]:19.90 status[text]:'new'
 0/1947008 | 741 | table public.orders: INSERT: id[integer]:2 customer[text]:'bob' amount[numeric]:5.00 status[text]:'new'
 0/19470C0 | 741 | COMMIT 741
 0/19470C0 | 742 | BEGIN 742
 0/19470C0 | 742 | table public.orders: INSERT: id[integer]:3 customer[text]:'carol' amount[numeric]:120.00 status[text]:'new'
 0/19470C0 | 742 | table public.orders: UPDATE: id[integer]:1 customer[text]:'alice' amount[numeric]:19.90 status[text]:'paid'
 0/19471A8 | 742 | table public.orders: DELETE: id[integer]:2
 0/1947218 | 742 | COMMIT 742
```

A transaction that inserted a fourth order and rolled back does not appear, and its transaction ID 743 is skipped between 742 and 744.

### 4.2 The pgoutput protocol

`pgoutput` sends typed binary messages. For protocol version 1, the main ones are:

| Message | Meaning |
| --- | --- |
| `B` Begin | Start of a transaction; carries the final LSN, commit timestamp and transaction ID |
| `R` Relation | Describes a table: schema, name, replica identity setting and columns; sent before the first change to that table and after schema changes |
| `I` Insert | New row |
| `U` Update | New row, optionally preceded by the old key (`K`) or the old row (`O`) |
| `D` Delete | Old key (`K`) or old row (`O`) |
| `T` Truncate | One or more tables truncated |
| `M` Logical message | Message written with `pg_logical_emit_message`, if requested |
| `C` Commit | End of a transaction; carries commit LSN, end LSN and commit timestamp |

Protocol version 2 adds streaming messages (`S` Stream Start, `E` Stream Stop, `c` Stream Commit, `A` Stream Abort), and later versions add two-phase messages. Inside a streamed transaction, each message carries the transaction ID, because streamed transactions can be interleaved with other streamed transactions.

For this post, a small Python decoder reads the binary messages returned by `pg_logical_slot_peek_binary_changes` and prints them in a readable form. The same changes as above, decoded from `pgoutput`:

```text
0/1947778  BEGIN     xid=747 commit_lsn=0/1947808 commit_ts=2026-12-15T12:34:45.765318+00:00
0/1947778  RELATION  public.orders replica_identity=d columns=['id', 'customer', 'amount', 'status']
0/1947778  INSERT    public.orders new: id=6 customer=frank amount=9.00 status=new
0/1947838  COMMIT    commit_lsn=0/1947808 end_lsn=0/1947838 commit_ts=2026-12-15T12:34:45.765318+00:00
0/1947838  BEGIN     xid=748 commit_lsn=0/1947A00 commit_ts=2026-12-15T12:34:48.316676+00:00
0/1947838  INSERT    public.orders new: id=7 customer=grace amount=15.00 status=new
0/19478C8  UPDATE    public.orders new: id=7 customer=grace amount=16.00 status=new
0/1947920  UPDATE    public.orders old(key): id=7 customer=NULL amount=NULL status=NULL  new: id=70 customer=grace amount=16.00 status=new
0/19479C0  DELETE    public.orders old(key): id=70 customer=NULL amount=NULL status=NULL
0/1947A30  COMMIT    commit_lsn=0/1947A00 end_lsn=0/1947A30 commit_ts=2026-12-15T12:34:48.316676+00:00
```

Two details stand out. The `Begin` message already contains the commit LSN and commit timestamp, because the transaction is only sent after it commits. And the update of `amount` carries no old values, while the update that changed the primary key `id` from 7 to 70 carries the old key. Section 5 explains why.

### 4.3 Publications

`pgoutput` does not decode every table. The consumer passes the names of **publications**, and only tables in those publications are decoded. A publication can cover all tables, selected tables, or selected columns and rows, and can restrict operations with `publish = 'insert, update'`. Measured with the same slot and the same WAL range:

```text
== publication shop_pub        (FOR ALL TABLES)
   BEGIN
  RELATION orders
   INSERT
  RELATION events
   INSERT
   UPDATE
   DELETE
   UPDATE
   COMMIT
== publication orders_only     (FOR TABLE orders)
   BEGIN
  RELATION orders
   INSERT
   UPDATE
   COMMIT
== publication ins_only        (FOR TABLE events WITH (publish = 'insert'))
   BEGIN
  RELATION events
   INSERT
   COMMIT
```

The committed workload was one insert into `orders`, an insert, update and delete on `events`, and an update of `orders`.

One observation matters for setup order: decoding uses a historic catalog view. When a slot had been created before `shop_pub` existed, peeking changes from that slot with `publication_names = 'shop_pub'` failed with `publication "shop_pub" does not exist`, even though `\dRp` listed the publication. After the slot was recreated, the same call worked. Tools that create their own slots and publications normally handle this, but manual setups should create publications before slots or before the changes they want to read.

## 5. What consumers see of the old row

### 5.1 Replica identity

For an update or delete, a consumer often needs to know which row changed. PostgreSQL controls what is logged for this purpose with **replica identity**:

| Replica identity | Old values logged for updates and deletes |
| --- | --- |
| `DEFAULT` | Old values of the primary key columns, if the table has a primary key |
| `USING INDEX` | Old values of the columns of a unique, non-partial, non-deferrable index whose columns are `NOT NULL` |
| `FULL` | Old values of all columns |
| `NOTHING` | No old values |

With the default, an update that does not change the key logs no old tuple at all, as in the `amount` update above. An update that changes the key logs the old key. A delete logs the key. With `FULL`, updates and deletes log the whole old row:

```text
0/194B4D0  UPDATE    public.notes old(row): body=second author=bob  new: body=second edit author=bob
0/194B568  DELETE    public.notes old(row): body=second edit author=bob
```

`pgoutput` marks the identity with a letter in the relation message: `d` for default, `f` for full, `i` for index and `n` for nothing.

### 5.2 Tables without a key

A table with no primary key and default replica identity cannot identify deleted rows. When such a table is part of a publication that publishes updates or deletes, PostgreSQL refuses those statements. On this machine, a table `notes(body, author)` without a key and included in `FOR ALL TABLES` behaved as follows:

```text
update notes set body = 'hello world' where author = 'alice';
ERROR:  cannot update table "notes" because it does not have a replica identity and publishes updates
HINT:  To enable updating the table, set REPLICA IDENTITY using ALTER TABLE.

delete from notes where author = 'alice';
ERROR:  cannot delete from table "notes" because it does not have a replica identity and publishes deletes
HINT:  To enable deleting from the table, set REPLICA IDENTITY using ALTER TABLE.
```

Inserts still worked. This surprises teams that add a table to a publication or enable a CDC connector and then find that updates fail. The fixes are a primary key, `REPLICA IDENTITY USING INDEX`, or `REPLICA IDENTITY FULL`.

### 5.3 Choosing an identity

- Keep the default when consumers only need the key, which is the usual case for replication and upserts.
- Use `FULL` when consumers need the previous values, for example audit trails, caches keyed by a secondary column that can change, or delete events that must include more than the key.
- `FULL` makes updates and deletes write more WAL, because the old row is logged in full, and it makes deletes on a subscriber or consumer side find rows by comparing all columns unless a suitable index exists.

### 5.4 TOAST and unchanged large values

Large values are stored out of line by TOAST. If an update does not change such a value, the new row version can refer to the existing out-of-line value instead of storing it again, and the WAL record then does not contain the value. Logical decoding reports this as an unchanged TOAST datum, which consumers must treat as "same as before".

This machine showed a difference between storage modes. A table `toasted` had `ext` stored as `EXTERNAL` (out of line, not compressed) and `extnd` stored as the default `EXTENDED` (compressed, then out of line). Both values were 54,000 bytes; `pg_column_size` was 54,000 for `ext` and 637 for `extnd`. After an update of only `label`:

```text
table public.toasted: UPDATE: id[integer]:1 label[text]:'b' ext[text]:unchanged-toast-datum extnd[text]:'exten ... <54106 chars>
```

The unchanged `EXTERNAL` value was reported as `unchanged-toast-datum`, while the unchanged compressed `EXTENDED` value was included in full. The pgoutput decoder showed the same marker as `<unchanged toast>` for a `docs.body` column stored as `EXTERNAL`. So consumers cannot assume that unchanged large values are always omitted; whether they are depends on how the value is stored. A consumer that treats the marker as a real value, for example by writing the literal text or `NULL` downstream, corrupts its copy.

## 6. Transactions, order and streaming

### 6.1 Commit order

Logical decoding emits each transaction as a unit, and transactions are emitted in **commit order**, not in the order they started or wrote their first change. Measured with two overlapping transactions, where T1 started first but committed after T2:

```text
0/19640F0|768|BEGIN 768
0/19640F0|768|table public.orders: INSERT: id[integer]:102 customer[text]:'t2-later-start' amount[numeric]:2.00 status[text]:'new'
0/19641B8|768|COMMIT 768
0/1964058|767|BEGIN 767
0/1964058|767|table public.orders: INSERT: id[integer]:101 customer[text]:'t1-first-start' amount[numeric]:1.00 status[text]:'new'
0/19641E8|767|COMMIT 767
```

Transaction 767 wrote its insert at LSN `0/1964058`, before transaction 768 wrote at `0/19640F0`, but 768 committed first and was decoded first. The decoded LSN values of `BEGIN` messages are therefore not increasing across transactions. Consumers that need a total order should use commit order and the commit LSN, not the order of first writes.

This also explains why decoding needs memory: changes must be buffered until commit, and reordered by commit. The buffer is controlled by `logical_decoding_work_mem`. When it is exceeded, changes are written to disk, or, if the consumer supports it, streamed.

### 6.2 Streaming large transactions

Without streaming, a large transaction is invisible to the consumer until it commits, and a small transaction that commits right after it waits behind it. Protocol version 2 allows **streaming in-progress transactions**: once buffered changes exceed `logical_decoding_work_mem`, decoding sends them in streamed blocks marked by Stream Start and Stream Stop. When the transaction commits, the consumer receives Stream Commit; if it aborts, Stream Abort, and the consumer must discard what it received for that transaction.

To measure this, a minimal replication client written for this post connected over the replication protocol, started a `pgoutput` slot with protocol version 2, decoded the messages and recorded when each arrived. A writer inserted 300,000 rows in one transaction, kept it open for about two seconds, committed, and then committed a one-row transaction. `logical_decoding_work_mem` was set to 4 MB. Both runs used the same workload.

Without streaming:

```text
writer: big BEGIN at 1.004 s
writer: 300000 rows inserted at 1.801 s
writer: big COMMIT at 3.812 s
writer: small transaction committed at 3.818 s
consumer (pgoutput, streaming=no):
   4.247  BEGIN         xid=813
   4.247  RELATION      public.orders columns=['id', 'customer', 'amount', 'status']
   6.374  COMMIT        commit_lsn=0/26871E28
   6.388  BEGIN         xid=814
   6.388  INSERT        id=900002 customer=small-after-big amount=1.00 status=new
   6.388  COMMIT        commit_lsn=0/26872218
counts: {'BEGIN': 2, 'RELATION': 1, 'INSERT': 300001, 'COMMIT': 2}
first occurrences (s): {'first_big_row': 4.247, 'commit': 6.374, 'small_row': 6.388}
```

With streaming:

```text
writer: big BEGIN at 1.007 s
writer: 300000 rows inserted at 1.775 s
writer: big COMMIT at 3.776 s
writer: small transaction committed at 3.782 s
consumer (pgoutput, streaming=yes):
   1.179  STREAM START  xid=816 first_segment=1
   1.180  RELATION      public.orders columns=['id', 'customer', 'amount', 'status']
   1.377  STREAM STOP
   1.397  STREAM START  xid=816 first_segment=0
   1.594  STREAM STOP
   ... (further streamed blocks while the transaction is open)
   3.776  STREAM START  xid=816 first_segment=0
   3.818  STREAM STOP
   3.818  STREAM COMMIT xid=816 commit_lsn=0/2D72CE68
   3.818  BEGIN         xid=817
   3.818  INSERT        id=900002 customer=small-after-big amount=1.00 status=new
   3.818  COMMIT        commit_lsn=0/2D72D1F8
counts: {'STREAM': 25, 'RELATION': 1, 'INSERT': 300001, 'BEGIN': 1, 'COMMIT': 1}
first occurrences (s): {'STREAM START': 1.179, 'first_big_row': 1.18, 'STREAM STOP': 1.377, 'STREAM COMMIT': 3.818, 'small_row': 3.818}
```

| Measurement | Without streaming | With streaming |
| --- | --- | --- |
| First row of the large transaction reached the consumer | 4.247 s, after the commit at 3.812 s | 1.180 s, while the transaction was still inserting |
| Small transaction reached the consumer | 6.388 s, about 2.57 s after it committed at 3.818 s | 3.818 s, immediately after it committed at 3.782 s |
| Streamed blocks of the large transaction | none | 12 Stream Start / Stream Stop pairs |

Without streaming, the consumer saw nothing from the large transaction until it had committed, and then spent about two seconds receiving its 300,000 rows before the small transaction arrived. With streaming, the first rows arrived while the writer was still inserting, and the small transaction arrived as soon as the large one had been committed and closed.

Streaming moves complexity to the consumer: it must buffer or spill streamed changes per transaction ID, apply them only on Stream Commit, and discard them on Stream Abort. With the default `logical_decoding_work_mem` of 64 MB, the same 300,000-row transaction fit in memory and was not streamed even when streaming was enabled, so streaming only matters for transactions that exceed the memory limit.

## 7. Schema changes, TRUNCATE and logical messages

Logical decoding describes data changes, not DDL statements. After `ALTER TABLE orders ADD COLUMN note text`, no message described the change; the next change to `orders` was preceded by a new `RELATION` message listing five columns:

```text
0/2D732798  RELATION  public.orders replica_identity=d columns=['id', 'customer', 'amount', 'status', 'note']
0/2D732798  INSERT    public.orders new: id=201 customer=ddl amount=3.00 status=new note=after alter
```

Other observations from the same session:

- `TRUNCATE events` produced a `TRUNCATE` message.
- `pg_logical_emit_message(true, 'app', 'cache-invalidate:orders:201')` produced a transactional logical message, and the non-transactional form produced a message outside any `BEGIN`/`COMMIT` pair. `pgoutput` only sends logical messages when the consumer asks for them with the `messages` option; without it, they were absent from the peeked output. The textual plugin showed `message: transactional: 1 prefix: app, sz: 9 content:hello-cdc`.
- A regular table created, filled and dropped within the captured range still appeared in the stream, because `FOR ALL TABLES` publications include tables created later.
- A temporary table and its insert did not appear.
- An insert into an `UNLOGGED` table did not appear, because unlogged tables do not write their changes to WAL in a way that decoding can use.

Because DDL itself is not in the stream, a CDC pipeline learns about schema changes only through relation messages and through its own schema history. Adding a column is usually compatible; renaming or dropping columns, changing types, or changing replica identity needs coordination between the source, the connector and consumers.

## 8. Slots, WAL retention and disk space

### 8.1 An inactive slot holds WAL

A slot prevents removal of WAL from its `restart_lsn`, even if no consumer is connected. Measured with one inactive slot:

```text
-- before the bulk insert
 slot_name | active | restart_lsn | confirmed_flush_lsn | wal_status | retained
-----------+--------+-------------+---------------------+------------+----------
 cdc_td    | f      | 0/1963FD0   | 0/1964220           | reserved   | 592 bytes
 wal_dir: 16 MB

-- after inserting 59,001 rows and a checkpoint
 slot_name | active | restart_lsn | confirmed_flush_lsn | wal_status | retained
-----------+--------+-------------+---------------------+------------+----------
 cdc_td    | f      | 0/1963FD0   | 0/1964220           | reserved   | 17 MB
 wal_dir: 32 MB

-- after consuming the slot with pg_logical_slot_get_changes and a checkpoint
 slot_name | restart_lsn | confirmed_flush_lsn | retained
-----------+-------------+---------------------+----------
 cdc_td    | 0/2AA9FC8   | 0/2AAA090           | 200 bytes
 wal_dir: 32 MB
```

An abandoned connector, a deleted Kafka Connect instance whose slot was not dropped, or a paused consumer can therefore fill the disk of the primary. Monitoring `pg_replication_slots` for inactive slots and for the distance between `restart_lsn` and the current WAL position is a basic operational requirement.

### 8.2 Limiting retention

`max_slot_wal_keep_size` limits how much WAL slots may keep. With the limit set to 4 MB and the slot left inactive, further bulk inserts and checkpoints invalidated the slot:

```text
 slot_name | restart_lsn | wal_status | safe_wal_size | invalidation_reason
-----------+-------------+------------+---------------+---------------------
 cdc_td    |             | lost       |               | wal_removed

select count(*) from pg_logical_slot_get_changes('cdc_td', null, null);
ERROR:  can no longer get changes from replication slot "cdc_td"
DETAIL:  This slot has been invalidated because it exceeded the maximum reserved size.
```

The server log recorded:

```text
LOG:  invalidating obsolete replication slot "cdc_td"
DETAIL:  The slot's restart_lsn 0/2AA9FC8 exceeds the limit by 5595192 bytes.
HINT:  You might need to increase "max_slot_wal_keep_size".
```

The limit protects the primary's disk at the cost of the consumer: once the slot is invalidated, the changes it had not consumed can no longer be read from it, and the pipeline needs a new slot and usually a new snapshot. The columns `wal_status` (`reserved`, `extended`, `unreserved`, `lost`) and `safe_wal_size` show how close a slot is to that point. The default of `max_slot_wal_keep_size` is -1, meaning no limit.

## 9. Initial snapshots and consistent starts

A change stream only describes changes after the slot was created. A new consumer usually also needs the existing data. The consistent way to combine the two is:

1. Create a slot. When it is created through the replication protocol, PostgreSQL exports a snapshot that shows exactly the state after which all changes will be in the stream.
2. Read the existing tables with that snapshot, for example in a transaction that runs `SET TRANSACTION SNAPSHOT`.
3. Start streaming from the slot. Changes committed after the consistent point of the slot are in the stream.

Debezium's PostgreSQL connector follows this pattern by default: it starts a transaction, reads the current log position, scans the tables and writes a read event for each row, and after the snapshot continues streaming from the recorded position. Its incremental snapshot mode reads tables in chunks while streaming continues, and uses watermarks to reconcile chunk reads with concurrent changes.

Because streaming resumes from the recorded position, rows read during the snapshot may also appear as later change events. Consumers must handle this overlap, usually by treating snapshot reads and change events as upserts keyed by the primary key, which gives effectively-once results only if the writes are idempotent.

## 10. Delivery guarantees and duplicates

- **No committed change is skipped** as long as the slot exists and its WAL is retained. If the slot is lost, changes can be missed.
- **Changes can be delivered more than once.** Slot progress is persisted at checkpoints, so a crash can resend recent changes. A connector that crashes after writing to its sink but before recording its offset also re-reads.
- **Order is commit order** per slot, with transactions grouped together, unless streaming interleaves streamed blocks of large transactions, which consumers reassemble.

The practical guarantee is therefore at-least-once delivery in commit order, and consumers are made idempotent: upserts by key, deletes by key, version checks, or a stored last-applied LSN per key. Replication origins in PostgreSQL are designed to track replay progress for this purpose.

## 11. Approaches and trade-offs

| Approach | Latency | Impact on source | Deletes and intermediate states | Operational cost |
| --- | --- | --- | --- | --- |
| Log-based CDC | Low; bounded by decoding and consumer lag | Extra WAL for `wal_level = logical`; slot retention | Sees deletes and every committed change | Slots, publications, privileges, schema history |
| Transactional outbox with CDC relay | Low | One extra insert per event | Only events the application chose to write | Outbox table, cleanup, connector |
| Transactional outbox with polling relay | Polling interval | Queries on the outbox table | Same as above | Simple relay, more load |
| Triggers into a change table | Low to medium | Trigger cost on each write | Sees deletes | Triggers and change table maintenance |
| Timestamp polling | Polling interval | Repeated queries | Misses deletes and intermediate updates | Low setup cost, weak correctness |

Log-based CDC and the outbox solve different parts of the problem. CDC captures what changed in tables, which may be internal details that other services should not depend on. The outbox lets the application define explicit event contracts. Combining them, with outbox rows captured by CDC, is common.

## 12. Engineering practice

### 12.1 Setup

- Set `wal_level = logical` on the source, and size `max_replication_slots` and `max_wal_senders` for all slots and consumers.
- Give the CDC user replication privileges and read access to the captured tables only.
- Create publications explicitly for the tables that should be captured, instead of publishing everything.
- Check replica identity for every captured table, especially tables without primary keys and consumers that need old values.

### 12.2 Operations

- Alert on inactive slots, on retained WAL per slot, and on `wal_status` moving towards `lost`.
- Set `max_slot_wal_keep_size` deliberately: unlimited retention risks a full disk, a small limit risks invalidating a slot during planned consumer downtime.
- Drop slots that are no longer used, including slots left behind by removed connectors.
- Plan for failover. Before PostgreSQL 17, logical slots were not copied to physical standbys; PostgreSQL 17 added failover slots that can be synchronized to a standby with `sync_replication_slots`. Without that, a promotion can lose the slot position and require a new snapshot.
- Keep consumer lag low enough that catalog rows needed to decode old WAL are not removed, and watch `catalog_xmin` of each slot.

### 12.3 Consumers

- Treat delivery as at-least-once and make writes idempotent.
- Respect unchanged TOAST markers.
- Apply a transaction only when its commit arrives, and discard streamed transactions that abort.
- Handle relation messages as schema updates, and version downstream schemas.
- Keep heavy operations such as large backfills away from long-running transactions that delay decoding progress, or enable streaming if the consumer supports it.

## 13. Checklist

- The reason for CDC is clear: avoiding dual writes, feeding derived stores, or relaying an outbox.
- `wal_level = logical` is set, and the WAL volume increase is accounted for.
- Every consumer has its own slot, and every slot has an owner who will drop it when it is no longer needed.
- Publications include only the required tables and operations.
- Replica identity is suitable for each table; tables without keys are handled before they are published for updates or deletes.
- Consumers handle unchanged TOAST values and duplicate events.
- Slot activity, retained WAL and `wal_status` are monitored; `max_slot_wal_keep_size` is chosen consciously.
- The initial snapshot procedure is defined, and overlap between snapshot and stream is handled idempotently.
- Failover behavior of slots is known and, where needed, failover slots are configured.
- Schema change procedures coordinate source DDL with connectors and consumers.

## Summary

- CDC avoids the dual-write problem by deriving events from the database log, which already contains every committed change.
- Physical WAL records name files and blocks; logical decoding reconstructs table names, column values and transaction boundaries, and emits only committed transactions.
- A logical replication slot tracks `restart_lsn` and `confirmed_flush_lsn` for one consumer and retains the WAL and catalog rows it needs.
- `pgoutput` sends typed messages framed by transactions, filtered by publications; replica identity decides which old values updates and deletes carry.
- On PostgreSQL 17.12, overlapping transactions were decoded in commit order; peeking did not advance the slot while consuming did; an inactive slot retained 17 MB of WAL after a bulk load; and a 4 MB `max_slot_wal_keep_size` invalidated the slot.
- With streaming enabled and `logical_decoding_work_mem = 4MB`, rows of a 300,000-row transaction reached the consumer while the transaction was still open, and a following one-row transaction arrived immediately; without streaming, the one-row transaction arrived about 2.57 s after it committed.
- Reliable CDC depends on monitoring slots, handling duplicates, respecting TOAST markers and planning for schema changes and failover.

## References

- PostgreSQL 17 documentation, [47.2 Logical Decoding Concepts](https://www.postgresql.org/docs/17/logicaldecoding-explanation.html)
- PostgreSQL 17 documentation, [47.5 Output Plugin Callbacks and Options](https://www.postgresql.org/docs/17/logicaldecoding-output-plugin.html)
- PostgreSQL 17 documentation, [47.6 Streaming of Large Transactions for Logical Decoding](https://www.postgresql.org/docs/17/logicaldecoding-streaming.html)
- PostgreSQL 17 documentation, [53.5 Logical Streaming Replication Protocol](https://www.postgresql.org/docs/17/protocol-logical-replication.html)
- PostgreSQL 17 documentation, [pg_replication_slots](https://www.postgresql.org/docs/17/view-pg-replication-slots.html)
- PostgreSQL 17 documentation, [ALTER TABLE, REPLICA IDENTITY](https://www.postgresql.org/docs/17/sql-altertable.html)
- PostgreSQL 17 documentation, [CREATE PUBLICATION](https://www.postgresql.org/docs/17/sql-createpublication.html)
- PostgreSQL 17 documentation, [66.2 TOAST](https://www.postgresql.org/docs/17/storage-toast.html)
- PostgreSQL 17 documentation, [Replication Server Configuration](https://www.postgresql.org/docs/17/runtime-config-replication.html)
- PostgreSQL 17 documentation, [Failover](https://www.postgresql.org/docs/17/logical-replication-failover.html) (logical replication slots on standbys)
- PostgreSQL 17 documentation, [pg_recvlogical](https://www.postgresql.org/docs/17/app-pgrecvlogical.html)
- Debezium documentation, [Debezium connector for PostgreSQL](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)
- Debezium documentation, [Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- M. Kleppmann, [Using logs to build a solid data infrastructure (or: why dual writes are a bad idea)](https://martin.kleppmann.com/2015/05/27/logs-for-data-infrastructure.html)
- Debezium project, [debezium/debezium on GitHub](https://github.com/debezium/debezium)
