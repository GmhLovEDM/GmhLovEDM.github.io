---
title: "Snapshot Isolation and SSI in Depth: MVCC Snapshots, Write Skew, Read-Only Anomalies, SIREAD Predicate Locks and PostgreSQL SERIALIZABLE"
tag: database
description: "Why a database can give every transaction a consistent snapshot and still commit results that no serial order could produce: snapshot isolation as implemented by PostgreSQL REPEATABLE READ (and by Oracle SERIALIZABLE), the lost update that snapshot isolation does catch and the write skew and read-only anomalies it does not; the theory behind Serializable Snapshot Isolation, rw-antidependencies, the dangerous structure of two consecutive rw-edges with a pivot, and why detecting that structure is conservative but never misses a cycle; how PostgreSQL implements SSI with non-blocking SIREAD predicate locks at tuple, page and relation granularity, lock promotion, conflicts tracked past commit, and the reason codes in serialization failures; read-only transactions, safe snapshots and READ ONLY DEFERRABLE; measured sessions on PostgreSQL 17.12 for write skew, lost updates, the receipt-batch read-only anomaly, predicate lock granularity in pg_locks, a false positive caused by a sequential scan, deferrable snapshots and booking phantoms; a concurrent on-call workload comparing READ COMMITTED, REPEATABLE READ, SERIALIZABLE, SELECT FOR UPDATE and advisory locks, including the effect of sequential scans on the SSI abort rate; alternatives such as explicit locking, materialized conflicts and exclusion constraints; and a practical checklist"
date: "2026-12-13T13:34:18.000Z"
---

## Goal

Most applications run on the default isolation level of their database and never think about it until a report disagrees with itself, a balance goes negative, or two doctors both leave the on-call shift. The usual explanation — "transactions see a consistent snapshot" — is true and still incomplete. A snapshot protects what one transaction *sees*. It does not protect what other transactions *decide* based on what they saw, and that gap is where snapshot isolation anomalies live.

PostgreSQL exposes snapshot isolation as `REPEATABLE READ`, and since version 9.1 it implements `SERIALIZABLE` with Serializable Snapshot Isolation (SSI): the same snapshots, plus bookkeeping that detects the patterns that lead to non-serializable results and cancels one transaction with SQLSTATE `40001`. This article explains what that bookkeeping is, why it works, what it costs, and how it behaves in practice.

This article covers:

1. Snapshots and snapshot isolation: what MVCC gives each transaction.
2. Anomalies that snapshot isolation still allows: lost updates, write skew and the read-only anomaly.
3. The theory of SSI: dependencies, rw-antidependencies and the dangerous structure.
4. The PostgreSQL implementation: SIREAD predicate locks, granularity, conflicts and failures.
5. Read-only transactions, safe snapshots and `READ ONLY DEFERRABLE`.
6. Measured sessions on PostgreSQL 17.12.
7. A concurrent workload and the cost of correctness.
8. Alternatives and trade-offs across databases.
9. Engineering practice and a checklist.

It sits next to the earlier posts on [MySQL transaction isolation](/blog/22-mysql-transaction-isolation/en), [the write-ahead log and group commit](/blog/178-write-ahead-log-fsync-group-commit/en), [distributed transactions](/blog/137-distributed-transactions-saga-outbox/en) and [distributed locks and fencing tokens](/blog/168-distributed-locks-leases-fencing-tokens/en).

## 1. Snapshots and snapshot isolation

### 1.1 Row versions

PostgreSQL stores every version of a row (a tuple) with the ID of the transaction that created it (`xmin`) and, once it is deleted or replaced, the ID of the transaction that did so (`xmax`). An `UPDATE` does not overwrite the old row; it writes a new version and marks the old one as superseded. Old versions are removed later by `VACUUM`.

### 1.2 What a snapshot contains

A snapshot records which transactions had committed at the moment it was taken. A transaction reading through a snapshot sees a row version if the version's creator committed before the snapshot and its deleter, if any, had not. The result is a view of the database as of one instant, including the reader's own uncommitted changes.

The isolation level decides when snapshots are taken:

| Level in PostgreSQL | Snapshot taken | Consequence |
| --- | --- | --- |
| `READ COMMITTED` (default) | At the start of each statement | Two statements in one transaction can see different committed states |
| `REPEATABLE READ` | At the first non-transaction-control statement of the transaction | Every statement sees the same committed state |
| `SERIALIZABLE` | Same as `REPEATABLE READ` | Same view, plus SSI checks |

The PostgreSQL documentation describes `REPEATABLE READ` as snapshot isolation, and notes that before version 9.1 a request for `SERIALIZABLE` gave exactly this behaviour.

### 1.3 The rules of snapshot isolation

Berenson et al. defined snapshot isolation with two rules:

- **Read rule.** A transaction reads from the snapshot taken at its start (in PostgreSQL, at its first statement), plus its own writes.
- **Write rule, first-committer-wins.** If two concurrent transactions write the same row, the one that commits first wins. The other waits for it; if the first commits, the second is aborted. PostgreSQL reports this as `ERROR: could not serialize access due to concurrent update`.

Under these rules readers never block writers and writers never block readers. That is why snapshot isolation is attractive, and why so many MVCC databases offer it. The price is that the two rules say nothing about a transaction that *reads* a row and another that *writes* it while relying on what it read.

## 2. Anomalies snapshot isolation still allows

### 2.1 Lost update: caught

Two transactions read a balance of 100. One adds 10, the other adds 20. If both write their computed value, one addition disappears. Under `READ COMMITTED`, the second `UPDATE` waits for the first to commit and then overwrites it using the value the application computed earlier (section 6.2 shows this). Under snapshot isolation the second writer touches a row that changed after its snapshot, so first-committer-wins aborts it. Writing `balance = balance + 10` instead of a computed constant avoids the problem at any level, because the `UPDATE` re-reads the newest committed row.

### 2.2 Write skew: not caught

Two doctors, Alice and Bob, are on call. The rule is that at least one doctor stays on call. Each doctor asks to leave:

```sql
-- each transaction, for its own doctor
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*) FROM doctors WHERE on_call;        -- sees 2
-- if count >= 2:
UPDATE doctors SET on_call = false WHERE name = 'alice';   -- the other transaction updates 'bob'
COMMIT;
```

The transactions write different rows, so first-committer-wins never triggers. Each decision was correct for the snapshot it saw, yet the final state has nobody on call. No serial order produces that state: whichever transaction ran second would have seen only one doctor on call and refused.

Write skew is the general pattern behind "check a condition spread over several rows, then write one of them": double booking, overdrawing a pair of accounts whose total must stay non-negative, assigning the same unique name from two sessions, or letting two black marbles turn white in the example of Cahill et al.

### 2.3 Read-only anomalies: not caught

Snapshot isolation can also show a read-only transaction a state that no serial order could produce. The PostgreSQL wiki's receipt example: receipts are added to the current deposit batch, whose number is stored in a control table. One transaction inserts a receipt for the current batch and stays open. Meanwhile another transaction closes the batch by incrementing the control number. A report then starts, sees the new batch number, and totals the previous batch — without the receipt that is still uncommitted but belongs to it. Section 6.3 reproduces this.

The anomaly disappears from the database once the inserting transaction commits, but the report has already been printed, and the documentation warns that even read-only transactions at `REPEATABLE READ` can see such states.

## 3. The theory of SSI

### 3.1 Three kinds of dependency

In a serialization graph, transactions are nodes and edges describe ordering constraints:

| Edge | Name | Meaning |
| --- | --- | --- |
| T1 →wr T2 | read dependency | T1 wrote a version that T2 read |
| T1 →ww T2 | write dependency | T1 wrote a version that T2 later replaced |
| T1 →rw T2 | rw-antidependency | T1 read a version that T2 later replaced, or T2 inserted a row that T1's predicate would have matched |

A cycle in this graph means the execution is not serializable. Under snapshot isolation, wr and ww dependencies always point from an earlier snapshot to a later transaction. Fekete et al. proved that every cycle under snapshot isolation contains two consecutive rw-antidependency edges.

### 3.2 The dangerous structure

Cahill et al. turned that observation into a practical check. Call three transactions **Tin →rw Tpivot →rw Tout** a *dangerous structure* when Tout commits before Tin. Every non-serializable snapshot isolation execution contains this structure, so aborting one of its transactions prevents every anomaly. In write skew the cycle has two transactions, and the one that commits first plays the role of both Tin and Tout.

The check is conservative. A dangerous structure can exist without a cycle, so SSI sometimes aborts a transaction whose commit would have been serializable. It never lets a real cycle commit. False positives also come from implementation limits, described in section 4.

### 3.3 Why the outgoing transaction must commit first

If Tin commits before Tout, the rw-edges can often be ordered consistently, for example Tin, Tpivot, Tout. The problematic case is when the transaction at the end of the chain commits while the transaction at the start is still running and may still read or write. PostgreSQL tracks commit order precisely for this reason, and keeps information about committed transactions until no concurrent transaction can be affected any more.

## 4. The PostgreSQL implementation

### 4.1 SIREAD predicate locks

To find rw-antidependencies, a serializable transaction must remember what it read. PostgreSQL records this with **SIREAD locks**, visible in `pg_locks` with `mode = 'SIReadLock'`. They are not locks in the usual sense: they never block anyone and cannot cause deadlocks. They are markers that say "this transaction read this data". When another serializable transaction writes data covered by such a marker, PostgreSQL records an rw-antidependency from the reader to the writer.

True predicate locks would lock the logical condition of a query, including rows that do not exist yet. PostgreSQL approximates this with locks on data actually accessed, at three granularities:

| Granularity | Taken when | `pg_locks` columns |
| --- | --- | --- |
| Tuple | An index scan reads individual heap tuples | `locktype = 'tuple'`, `page`, `tuple` |
| Page | Several tuple locks on one page are combined, or an index page is read | `locktype = 'page'`, `page` |
| Relation | A sequential scan reads the table, or many page locks are combined | `locktype = 'relation'` |

Coarser locks cover more data than the query actually used, so they create rw-edges that do not correspond to a real conflict. That is one source of false positives, and it depends on the query plan, not only on the SQL.

### 4.2 Promotion and memory limits

Predicate locks live in shared memory sized from `max_pred_locks_per_transaction` (default 64) times `max_connections`. When tuple locks pile up, PostgreSQL combines them:

- more than `max_pred_locks_per_page` (default 2) tuple locks on one heap page become one page lock;
- when a relation holds more page locks than `max_pred_locks_per_relation` allows (default −2, meaning `max_pred_locks_per_transaction / 2`), they become one relation lock;
- when the table runs out of space, locks are combined as well.

Each promotion is safe but coarser, and can raise the abort rate. The documentation recommends increasing these settings if promotion happens often.

### 4.3 Conflicts outlive commits

SIREAD locks often stay after their transaction commits, until every overlapping read-write serializable transaction has finished. PostgreSQL also keeps a record of committed serializable transactions for the same reason, and can store summaries of old committed transactions in `pg_serial` when memory is tight. A long-running serializable transaction therefore makes others keep more bookkeeping and can increase conflicts.

### 4.4 When a transaction fails

PostgreSQL checks for the dangerous structure when reads and writes create rw-edges and again at commit. One transaction, usually the pivot, fails with:

```text
ERROR:  could not serialize access due to read/write dependencies among transactions
DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
HINT:  The transaction might succeed if retried.
```

The `DETAIL` line names the check that found the problem, for example "during commit attempt", "during conflict out checking", "during conflict in checking", "during write" or "during read". Both `40001` (serialization failure) and `40P01` (deadlock detected) mean "retry the whole transaction".

## 5. Read-only transactions and safe snapshots

A read-only serializable transaction cannot change the database, but it can be the Tin of a dangerous structure, and it can observe a state that reveals an anomaly. PostgreSQL therefore tracks read-only serializable transactions too, with one optimization: if a read-only transaction can prove that its snapshot cannot take part in a dangerous structure, it runs on a **safe snapshot** and releases its SIREAD locks.

A transaction started as `BEGIN ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE` waits until it gets a safe snapshot. It is the only case where a serializable transaction blocks while a repeatable read transaction would not, and `pg_stat_activity` shows the wait as `SafeSnapshot`. Once running, it has no SSI overhead and cannot fail with `40001`, which makes it a good fit for long reports and consistent exports. The price is waiting, and, as section 6.6 shows, the snapshot it finally uses may be older than the moment it starts reading.

## 6. Measured sessions on PostgreSQL 17.12

All sessions below ran on PostgreSQL 17.12 on this machine, driven by a small Python script that sends statements to separate `psql` sessions and prints the transcript. `A>`, `B>` and `C>` mark the session that ran each statement.

### 6.1 Write skew

Setup: `doctors(name text primary key, on_call boolean)`, with Alice and Bob both on call.

```text
A> begin isolation level repeatable read
A> select count(*) from doctors where on_call
     count
    -------
         2
B> begin isolation level repeatable read
B> select count(*) from doctors where on_call
     count
    -------
         2
A> update doctors set on_call = false where name = 'alice'
B> update doctors set on_call = false where name = 'bob'
A> commit
B> commit
A> select * from doctors order by name
     name  | on_call
    -------+---------
     alice | f
     bob   | f
```

Both committed, and nobody is on call. The same steps at `SERIALIZABLE`:

```text
A> begin isolation level serializable
A> select count(*) from doctors where on_call
         2
B> begin isolation level serializable
B> select count(*) from doctors where on_call
         2
A> update doctors set on_call = false where name = 'alice'
B> update doctors set on_call = false where name = 'bob'
A> commit
B> commit
    ERROR:  could not serialize access due to read/write dependencies among transactions
    DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
    HINT:  The transaction might succeed if retried.
B> select * from doctors order by name
     name  | on_call
    -------+---------
     alice | f
     bob   | t
```

The SIREAD locks during this run:

```text
-- after both transactions counted the doctors on call
 locktype |   rel   | page | tuple | vxid |    mode
----------+---------+------+-------+------+------------
 relation | doctors |      |       | 36/3 | SIReadLock
 relation | doctors |      |       | 37/2 | SIReadLock

-- after both updates, and still after A committed
 locktype |     rel      | page | tuple | vxid |    mode
----------+--------------+------+-------+------+------------
 relation | doctors      |      |       | 36/3 | SIReadLock
 page     | doctors_pkey |    1 |       | 36/3 | SIReadLock
 relation | doctors      |      |       | 37/2 | SIReadLock
 page     | doctors_pkey |    1 |       | 37/2 | SIReadLock
```

The table has two rows, so the count is a sequential scan and each transaction takes a relation-level SIREAD lock on `doctors`. Each update of the other transaction's row (located through the primary key, which adds a page lock on `doctors_pkey`) creates an rw-edge. The result is T1 →rw T2 and T2 →rw T1. When A commits, it becomes the Tout that committed first, B is marked as the pivot, and B's `COMMIT` fails. A's locks are still visible after A committed, because B is still running.

The failure can also arrive before `COMMIT`, if the doomed transaction runs another statement first, and the transaction that commits second is not always the one that fails:

```text
-- B tries another statement after A committed
B> update doctors set on_call = false where name = 'bob'
    ERROR:  could not serialize access due to read/write dependencies among transactions
    DETAIL:  Reason code: Canceled on identification as a pivot, during conflict out checking.

-- B commits first, then A commits
B> commit
A> commit
    ERROR:  could not serialize access due to read/write dependencies among transactions
    DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
A> select * from doctors order by name
     name  | on_call
    -------+---------
     alice | t
     bob   | f
```

### 6.2 Lost update

```text
-- READ COMMITTED
A> select balance from acct where id = 1        -- 100
B> select balance from acct where id = 1        -- 100
A> update acct set balance = 100 + 10 where id = 1
B> update acct set balance = 100 + 20 where id = 1
    (blocked: waiting for a lock)
A> commit
B: result of the blocked statement:
B> commit
A> select * from acct
     id | balance
    ----+---------
      1 |     120

-- REPEATABLE READ
A> update acct set balance = 100 + 10 where id = 1
B> update acct set balance = 100 + 20 where id = 1
    (blocked: waiting for a lock)
A> commit
B: result of the blocked statement:
    ERROR:  could not serialize access due to concurrent update
A> select * from acct
      1 |     110
```

Under `READ COMMITTED` the final balance is 120: A's +10 is lost. Under `REPEATABLE READ`, B waits and then fails, and the balance stays 110.

### 6.3 The read-only anomaly

Setup: `control` holds `deposit_no = 1`; `receipt` holds three receipts of batch 1.

```text
A> begin isolation level repeatable read
A> insert into receipt (deposit_no, payee, amount) values ((select deposit_no from control), 'Young', 100)
B> begin isolation level repeatable read
B> update control set deposit_no = deposit_no + 1
B> commit
C> begin isolation level repeatable read read only
C> select deposit_no as current_batch from control
                 2
C> select receipt_no, deposit_no, payee, amount from receipt
   where deposit_no = (select deposit_no - 1 from control) order by receipt_no
     receipt_no | deposit_no | payee  | amount
              1 |          1 | Crosby |    100
              2 |          1 | Stills |    200
              3 |          1 | Nash   |    300
C> commit
A> commit
-- afterwards, batch 1 has four receipts
              4 |          1 | Young  |    100
```

The report saw batch 2 as current and totalled batch 1 without Young's receipt, which was added to batch 1. At `SERIALIZABLE`, the report reads the same rows, but the inserting transaction fails when it tries to commit afterwards:

```text
C> commit
A> commit
    ERROR:  could not serialize access due to read/write dependencies among transactions
    DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
A> begin isolation level serializable
A> insert into receipt (deposit_no, payee, amount) values ((select deposit_no from control), 'Young', 100)
   returning receipt_no, deposit_no
     receipt_no | deposit_no
              5 |          2
A> commit
```

On retry, the insert reads the new batch number and the receipt goes into batch 2, so the closed batch 1 stays as the report showed it.

A read-only transaction can also force a writer to fail in the on-call case. Here C reads before B changes Bob's row, and A, which read the rows and then took Alice off call, is the pivot:

```text
A> begin isolation level serializable
A> select count(*) from doctors where on_call          -- 2
C> begin isolation level serializable read only
C> select name, on_call from doctors order by name     -- alice t, bob t
A> update doctors set on_call = false where name = 'alice'
B> begin isolation level serializable
B> update doctors set on_call = false where name = 'bob'
B> commit
C> select count(*) from doctors where on_call          -- 2
C> commit
A> commit
    ERROR:  could not serialize access due to read/write dependencies among transactions
    DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
```

### 6.4 Predicate lock granularity

Table `items(id primary key, grp, v)` with 10,000 rows, 1,000 per `grp`, before an index on `grp` existed:

```text
A> begin isolation level serializable
A> select count(*) from items where id = 42            -- Index Only Scan using items_pkey
     tuple    | items      |    0 |    42 | SIReadLock
     page     | items_pkey |    1 |       | SIReadLock
A> select count(*) from items where grp = 3            -- Seq Scan
     page     | items_pkey |    1 |       | SIReadLock
     relation | items      |      |       | SIReadLock
```

After creating `items_grp_idx`:

```text
B> select count(*) from items where grp = 3            -- Bitmap Heap Scan
     page     | items_grp_idx |    4 |       | SIReadLock
     page     | items_grp_idx |    5 |       | SIReadLock
     relation | items         |      |       | SIReadLock

C> select * from items where id in (42, 4200)          -- Index Scan
     page     | items_pkey |    1 |       | SIReadLock
     page     | items_pkey |   13 |       | SIReadLock
     tuple    | items      |    0 |    42 | SIReadLock
     tuple    | items      |   22 |   130 | SIReadLock
C> select * from items where id in (7, 8)              -- two more tuples on heap page 0
     page     | items      |    0 |       | SIReadLock
     page     | items_pkey |    1 |       | SIReadLock
     page     | items_pkey |   13 |       | SIReadLock
     tuple    | items      |   22 |   130 | SIReadLock
```

A primary-key lookup locks one tuple. After the same transaction also read `id` 7 and 8, heap page 0 held three tuple locks (7, 8 and 42), more than `max_pred_locks_per_page = 2`, and they were replaced by one page lock on page 0. Sequential and bitmap heap scans locked the whole relation. The same SQL can therefore produce very different conflict footprints depending on the plan.

### 6.5 A false positive from a sequential scan

Table `seats(seat_id primary key, hall, booked)` with 20,000 seats in 20 halls. A counts free seats in hall 2 and books a seat in hall 8; B counts free seats in hall 7 and books a seat in hall 3. The transactions do not conflict logically.

```text
-- no index on hall: Seq Scan
A> select locktype, relation::regclass as rel, page, tuple, virtualtransaction as vxid
   from pg_locks where mode = 'SIReadLock' order by vxid, rel
     locktype |    rel     | page | tuple | vxid
     relation | seats      |      |       | 66/2
     page     | seats_pkey |   21 |       | 66/2
     relation | seats      |      |       | 67/2
     page     | seats_pkey |    7 |       | 67/2
A> commit
B> commit
    ERROR:  could not serialize access due to read/write dependencies among transactions
```

```text
-- after create index seats_hall_idx on seats (hall): Index Scan
     page     | seats          |  113 ... 118 | 69/2      (six heap pages)
     page     | seats_hall_idx |  2, 20, 23   | 69/2
     page     | seats          |  140 ... 145 | 70/2
     tuple    | seats          |   37 |  186 | 70/2
     page     | seats_hall_idx |  8, 30       | 70/2
A> commit
B> commit                                              -- both succeed
```

Without the index, both sequential scans locked the whole table, so each booking looked like a write into the other transaction's read set. With the index, the locks cover only the pages each scan touched, and both transactions commit.

### 6.6 Deferrable read-only transactions

```text
A> begin isolation level serializable
B> begin isolation level serializable
A> select count(*) from doctors where on_call          -- 2
B> select count(*) from doctors where on_call          -- 2
A> update doctors set on_call = false where name = 'alice'
B> update doctors set on_call = false where name = 'bob'
C> begin isolation level serializable read only deferrable
C> select name, on_call from doctors order by name
    (blocked: waiting for a lock)
A> select pid, state, wait_event_type, wait_event from pg_stat_activity ...
     1301570 | active              | IPC             | SafeSnapshot
A> commit
B> commit
    ERROR:  could not serialize access due to read/write dependencies among transactions
C: result of the blocked statement:
     alice | t
     bob   | t
C> commit
E> select name, on_call from doctors order by name      -- after C finished
     alice | f
     bob   | t
```

C waited while the two writers were open and continued after both had finished. It still saw both doctors on call, although A had committed Alice off call in the meantime. The source of `GetSafeSnapshot` in `predicate.c` explains why: it takes a snapshot, waits for concurrent transactions that could make it unsafe, and keeps that snapshot if it turns out to be safe. The result is a consistent serializable view from the moment C began waiting, not necessarily the newest committed state.

### 6.7 Booking phantoms

Two sessions book overlapping time ranges in room 1, each after checking that no overlapping booking exists. Room 1 is empty.

```text
A> select count(*) from bookings where room = 1 and during && tsrange('2026-12-14 10:30', '2026-12-14 11:30')   -- 0
B> select count(*) from bookings where room = 1 and during && tsrange('2026-12-14 10:45', '2026-12-14 11:45')   -- 0
A> insert into bookings values (2, 1, tsrange('2026-12-14 10:30', '2026-12-14 11:30'))
B> insert into bookings values (3, 1, tsrange('2026-12-14 10:45', '2026-12-14 11:45'))
```

| Isolation level | Result |
| --- | --- |
| `REPEATABLE READ` | Both commit; room 1 has two overlapping bookings |
| `SERIALIZABLE` | A commits; B fails with `could not serialize access due to read/write dependencies among transactions` |

An insert is a write that can conflict with an earlier read of the range where the new row appears, even though no existing row was changed. That is how SSI handles phantoms without locking gaps.

## 7. A concurrent workload and the cost of correctness

### 7.1 Setup

The workload keeps the on-call rule under concurrency. Table `doctors_bench(id, shift, on_call)` has two doctors per shift. A transaction picks a random shift, reads the doctors on call, waits 2 ms to imitate application logic, and then either takes one random on-call doctor off call if at least two are on call, or puts both doctors of that shift back on call ("new week") otherwise. Eight client threads run in Python 3.13 with psycopg 3.3, each for 10 seconds, three times per strategy, on the same machine as the database (8 vCPUs). At the end, the number of shifts with nobody on call is counted.

Strategies:

- `rc`: `READ COMMITTED`, no protection.
- `rr`: `REPEATABLE READ` (snapshot isolation).
- `ser`: `SERIALIZABLE` (SSI).
- `rc_for_update`: `READ COMMITTED`, locking every doctor of the shift with `SELECT ... ORDER BY id FOR UPDATE`.
- `rc_advisory`: `READ COMMITTED`, taking `pg_advisory_xact_lock(shift)` first.

Every `40001` or deadlock error rolls back and retries the whole transaction after a short random delay.

### 7.2 Results with the planner's default scans

Median of three runs:

| Shifts | Strategy | txn/s | retries/s | p99 ms | Runs ending with a shift at 0 on call |
| --- | --- | --- | --- | --- | --- |
| 50 | rc | 3088 | 0 | 3.9 | 2 of 3 |
| 50 | rr | 2676 | 250 | 7.9 | 2 of 3 |
| 50 | ser | 421 | 599 | 709 | 0 of 3 |
| 50 | rc_for_update | 2893 | 0 | 5.3 | 0 of 3 |
| 50 | rc_advisory | 2704 | 0 | 5.7 | 0 of 3 |
| 4 | rr | 1226 | 1224 | 40.0 | 0 of 3 |
| 4 | ser | 423 | 583 | 691 | 0 of 3 |
| 4 | rc_for_update | 1329 | 0 | 16.8 | 0 of 3 |
| 1 | rr | 502 | 1133 | 191 | 1 of 3 |
| 1 | ser | 424 | 593 | 692 | 0 of 3 |
| 1 | rc_for_update | 413 | 0 | 28.6 | 0 of 3 |

`READ COMMITTED` broke the rule in some runs at every size. `REPEATABLE READ` also broke it with 50 shifts and with 1 shift, and spent many retries on `concurrent update` failures when two transactions updated the same doctor row. With the default plans, the small table is read with sequential scans, so `SERIALIZABLE` ran at about 420 transactions per second whether there were 50 shifts or 1: every scan locked the whole table, and unrelated shifts conflicted.

### 7.3 Results with sequential scans disabled

The same workload with `enable_seqscan = off` in the worker sessions, so reads use the index on `shift`:

| Shifts | Strategy | txn/s | retries/s | p99 ms | Runs ending with a shift at 0 on call |
| --- | --- | --- | --- | --- | --- |
| 50 | rc | 3102 | 0 | 3.8 | 2 of 3 |
| 50 | rr | 2625 | 247 | 8.2 | 3 of 3 |
| 50 | ser | 2497 | 311 | 9.9 | 0 of 3 |
| 50 | rc_for_update | 2835 | 0 | 5.6 | 0 of 3 |
| 50 | rc_advisory | 2657 | 0 | 5.9 | 0 of 3 |
| 4 | rc | 3130 | 0 | 3.7 | 1 of 3 |
| 4 | rr | 1218 | 1217 | 38.8 | 2 of 3 |
| 4 | ser | 1010 | 1263 | 54.5 | 0 of 3 |
| 4 | rc_for_update | 1340 | 0 | 16.6 | 0 of 3 |
| 4 | rc_advisory | 1285 | 0 | 17.1 | 0 of 3 |
| 1 | rc | 3235 | 0 | 3.2 | 0 of 3 |
| 1 | rr | 494 | 1133 | 193 | 0 of 3 |
| 1 | ser | 416 | 574 | 722 | 0 of 3 |
| 1 | rc_for_update | 409 | 0 | 28.6 | 0 of 3 |
| 1 | rc_advisory | 400 | 0 | 23.9 | 0 of 3 |

With index scans, SSI preserved the rule in every run, and its throughput followed the number of independent shifts: about 2,500 txn/s with 50 shifts, 1,000 with 4, and 420 with 1. With 50 shifts it was within about 12% of `FOR UPDATE` (2,497 versus 2,835 txn/s) and about 6% below advisory locks (2,657 txn/s). With one shift, all correct strategies converge to roughly 400 txn/s, because every transaction touches the same two rows; the difference is latency, where the locking strategies had p99 around 24–29 ms and SSI around 720 ms because retries back off.

Two caveats. First, `enable_seqscan = off` is a demonstration switch, not a tuning recommendation; in real schemas the same effect comes from suitable indexes and planner statistics. Second, the end-of-run check can miss a violation that a later "new week" reset repaired, so a zero in that column does not prove that no violation happened during the run; the runs with non-zero counts do prove that violations happened for `rc` and `rr`.

## 8. Alternatives and trade-offs

| Approach | How it prevents write skew | Cost and limits |
| --- | --- | --- |
| `SERIALIZABLE` (SSI) | Detects dangerous structures and aborts one transaction | Retries in the application; false positives from coarse predicate locks; bookkeeping kept past commit |
| `SELECT ... FOR UPDATE` / `FOR SHARE` | Locks the rows the decision depends on | Blocks; deadlocks possible; only works if the rows to lock exist |
| Materialized conflict | Adds a row that represents the condition (for example one row per shift) and updates it in every transaction that depends on it | Turns write skew into a write-write conflict that snapshot isolation detects; needs schema and code discipline |
| Explicit table lock | `LOCK TABLE ... IN SHARE MODE` or stronger | Simple, but blocks all writers of the table |
| Declarative constraint | Exclusion constraints, for example `EXCLUDE USING gist (room WITH =, during WITH &&)` for bookings | Enforced by the database for every writer; only for conditions constraints can express |
| Single-statement update | Conditional `UPDATE ... WHERE` evaluated on the newest row | Works for conditions on one row, not across rows |

On this machine, the exclusion constraint rejected an overlapping booking directly:

```text
ERROR:  conflicting key value violates exclusion constraint "bookings_x_room_during_excl"
DETAIL:  Key (room, during)=(1, ["2026-12-14 10:45:00","2026-12-14 11:45:00")) conflicts with existing key
         (room, during)=(1, ["2026-12-14 10:30:00","2026-12-14 11:30:00")).
```

Other databases choose differently:

- **Oracle** offers `READ COMMITTED` and `SERIALIZABLE`; its documentation describes `SERIALIZABLE` as a transaction seeing changes committed when the transaction began, which is snapshot isolation, and reports `ORA-08177` when it cannot serialize.
- **MySQL InnoDB** uses `REPEATABLE READ` by default with consistent snapshot reads, and uses gap and next-key locks for locking reads and updates. Its `SERIALIZABLE` converts plain `SELECT` statements to `SELECT ... FOR SHARE` when autocommit is disabled, a locking approach.
- **SQL Server** offers `SNAPSHOT`, which reads a transactionally consistent version as of the start of the transaction, and locking `SERIALIZABLE`, which holds range locks until the transaction completes.
- **CockroachDB** uses `SERIALIZABLE` by default and reports retry errors with SQLSTATE `40001`.

## 9. Engineering practice

### 9.1 Retry correctly

- Treat `40001` and `40P01` as retry signals, and retry the **whole** transaction, including the reads and the application decisions based on them.
- Do not trust results read inside a serializable transaction until it commits, including read-only transactions, unless it is `READ ONLY DEFERRABLE`.
- Keep side effects such as emails or payment calls outside the transaction, or make them idempotent, because the transaction may still fail at `COMMIT`.
- Add a retry limit and backoff with jitter, so that heavy contention does not turn into a retry storm.

```python
import random, time
import psycopg

def run_with_retry(conn, work, max_attempts=10):
    for attempt in range(1, max_attempts + 1):
        try:
            with conn.transaction():
                conn.execute("set transaction isolation level serializable")
                result = work(conn)
            return result
        except (psycopg.errors.SerializationFailure, psycopg.errors.DeadlockDetected):
            if attempt == max_attempts:
                raise
            time.sleep(random.uniform(0, 0.01 * 2 ** attempt))
```

### 9.2 Reduce false positives

- Make sure selective queries on larger tables use indexes, so predicate locks stay at tuple or page level.
- Declare transactions `READ ONLY` when they are, and use `READ ONLY DEFERRABLE` for long reports that can wait for a safe snapshot.
- Keep serializable transactions short, and do not leave sessions idle in a transaction.
- If `pg_locks` shows many relation-level `SIReadLock` entries under load, check plans and the predicate lock memory settings.

### 9.3 Choose per use case

- Use constraints for rules they can express.
- Use `SERIALIZABLE` when rules span rows or tables and the application can retry.
- Use explicit locks when retries are unacceptable and the rows to lock are known.
- Keep `READ COMMITTED` for simple single-row updates that are written as atomic statements.

## 10. Checklist

- The isolation level of each transaction is known, including defaults set by frameworks or pools.
- Read-modify-write on one row is an atomic `UPDATE`, `SELECT ... FOR UPDATE`, or runs at `REPEATABLE READ` or higher with retries.
- Rules that span several rows are protected by `SERIALIZABLE`, explicit locks, materialized conflicts or constraints.
- All `40001` and `40P01` errors are retried from the start of the transaction, with a limit and backoff.
- No external side effect happens before the serializable transaction commits.
- Read-only reports that must be consistent use `READ ONLY`, and `DEFERRABLE` where waiting is acceptable.
- Plans of serializable queries on large tables use indexes where possible.
- Predicate lock granularity is checked in `pg_locks` when the serialization failure rate is unexpectedly high.

## Summary

- Snapshot isolation gives each transaction a consistent snapshot and resolves write-write conflicts with first-committer-wins, but it does not prevent write skew or read-only anomalies.
- SSI adds tracking of rw-antidependencies and aborts a transaction when it finds the dangerous structure Tin →rw Tpivot →rw Tout with Tout committing first; the check is conservative, so it may abort serializable executions but never commits a cycle.
- PostgreSQL implements the tracking with non-blocking SIREAD locks at tuple, page and relation granularity; sequential scans and lock promotion make locks coarser and cause false positives.
- On PostgreSQL 17.12, `REPEATABLE READ` let both doctors leave the on-call shift and let a report miss a receipt of a closed batch, while `SERIALIZABLE` aborted one transaction in each case; a sequential scan made two independent hall bookings conflict, and an index removed that false positive.
- In the concurrent workload, `SERIALIZABLE` kept the on-call rule in every run; with index scans it reached about 2,500 txn/s with 50 shifts, compared with about 420 txn/s when sequential scans locked the whole table.
- Correct use depends on retrying whole transactions, keeping side effects outside them, and choosing constraints or explicit locks where they fit better.

## References

- PostgreSQL documentation, [13.2 Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- PostgreSQL documentation, [13.5 Serialization Failure Handling](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html)
- PostgreSQL documentation, [SET TRANSACTION](https://www.postgresql.org/docs/current/sql-set-transaction.html)
- PostgreSQL documentation, [btree_gist](https://www.postgresql.org/docs/current/btree-gist.html) (exclusion constraints)
- PostgreSQL wiki, [SSI](https://wiki.postgresql.org/wiki/SSI)
- PostgreSQL source, [`src/backend/storage/lmgr/predicate.c`](https://github.com/postgres/postgres/blob/REL_17_STABLE/src/backend/storage/lmgr/predicate.c)
- H. Berenson, P. Bernstein, J. Gray, J. Melton, E. O'Neil, P. O'Neil, [A Critique of ANSI SQL Isolation Levels](https://www.cs.umb.edu/~poneil/iso.pdf), SIGMOD 1995
- A. Fekete, D. Liarokapis, E. O'Neil, P. O'Neil, D. Shasha, [Making Snapshot Isolation Serializable](https://dl.acm.org/doi/10.1145/1071610.1071615), ACM TODS 30(2), 2005
- M. J. Cahill, U. Röhm, A. Fekete, [Serializable Isolation for Snapshot Databases](https://dl.acm.org/doi/10.1145/1620585.1620587), ACM TODS 34(4), 2009
- D. R. K. Ports, K. Grittner, [Serializable Snapshot Isolation in PostgreSQL](https://doi.org/10.14778/2367502.2367523), PVLDB 5(12), 2012; [arXiv:1208.4179](https://arxiv.org/abs/1208.4179)
- Oracle, [Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/data-concurrency-and-consistency.html)
- MySQL 8.4 Reference Manual, [Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- Microsoft, [SET TRANSACTION ISOLATION LEVEL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-transaction-isolation-level-transact-sql)
- CockroachDB, [Transactions](https://www.cockroachlabs.com/docs/stable/transactions)
