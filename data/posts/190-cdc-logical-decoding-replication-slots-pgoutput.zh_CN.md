---
title: "深入变更数据捕获：PostgreSQL 逻辑解码、复制槽、副本标识、pgoutput 与大事务流式传输"
tag: architecture
description: "数据库如何把预写日志转换成其他系统可以消费的行级变更流：双写问题，以及为什么 CDC 读取日志而不是依赖应用代码；物理 WAL 记录与逻辑变更的区别；PostgreSQL 中的逻辑解码，包括 wal_level = logical、复制槽、restart_lsn 与 confirmed_flush_lsn、输出插件，以及内置逻辑复制和 Debezium 使用的 pgoutput 协议；副本标识，以及更新和删除会暴露旧行的哪些信息；TOAST 与未更改的大字段值；事务边界、提交顺序与回滚；进行中大事务的流式传输；DDL、TRUNCATE、逻辑消息与发布过滤；初始快照与导出快照；在 PostgreSQL 17.12 上实测的会话，包括解码输出、重叠事务按提交顺序投递、peek 与消费的区别、被遗弃的复制槽保留的 WAL 以及 max_slot_wal_keep_size 导致的槽失效，还有一个 30 万行事务在开启与不开启流式传输时的投递情况；磁盘写满、故障切换后槽丢失、崩溃后重复、模式变更等运维故障；基于日志的 CDC、基于触发器的 CDC、轮询与事务性发件箱的对比；最后给出一份清单"
date: "2026-12-15T12:42:39.000Z"
---

## 目标

很多系统需要对数据库中的变化做出反应：搜索索引要跟随商品表，缓存要在某行变化时失效，数据仓库要接收昨天的订单，另一个服务要知道某笔支付已经完成。最直接的实现是先写数据库，再发布事件。这种实现有一个众所周知的缺陷：两次写入不是原子的，两者之间的崩溃、超时或 bug 都会让数据库与事件流不一致。

**变更数据捕获（change data capture，CDC）** 走的是另一条路。数据库的每一次持久化变更都已经经过它的预写日志（WAL），之前关于[预写日志、fsync 与组提交](/blog/178-write-ahead-log-fsync-group-commit/zh_CN)的文章介绍过 WAL。如果有一个独立的读取者能把这份日志转换成插入、更新和删除的行的流，消费者就能看到确切提交过的变更，顺序与提交顺序一致，而且写入数据的应用不需要做任何改动。

本文介绍这套机制在 PostgreSQL 中的实现，即**逻辑解码（logical decoding）**：

- WAL 里存了什么，以及为什么物理记录不足以支撑 CDC；
- 复制槽，它记住每个消费者读到了哪里，并保留消费者仍然需要的 WAL；
- 输出插件、pgoutput 协议与发布（publication）；
- 副本标识、TOAST，以及其他决定消费者实际能看到什么的细节；
- 事务顺序、回滚与大事务的流式传输；
- 初始快照、投递保证与运维中的故障模式。

这些机制在本机的 PostgreSQL 17.12 上做了演示，使用了为本文编写的一个小型 pgoutput 协议解码器和一个最小化的复制客户端。之前关于[分布式事务、Saga 与事务性发件箱](/blog/137-distributed-transactions-saga-outbox/zh_CN)的文章把 CDC 作为发布发件箱记录的一种方式介绍过；本文打开这个黑盒。

## 1. CDC 要解决的问题

### 1.1 双写

考虑一个服务，它先保存订单，再向消息代理发送 `OrderCreated` 消息：

```python
def create_order(order):
    db.insert("orders", order)        # commit 1
    broker.publish("orders", event(order))  # step 2, separate system
```

如果进程在两步之间崩溃，订单已经存在，但没有任何消费者知道。如果代码先发布消息，随后插入失败，消费者就会听说一个并不存在的订单。重试并不能从根本上解决问题，因为是否重试本身就取决于知道哪一步成功了。两种常见的解法是：

- **事务性发件箱（transactional outbox）**：在与业务变更相同的数据库事务中，把事件写入发件箱表，之后再把发件箱记录转发到消息代理；
- **CDC**：读取数据库日志，从已提交的变更本身推导出事件。

发件箱仍然需要一个转发者，而基于日志的 CDC 读取者常常就是这个转发者。因此，CDC 既可以作为发件箱的替代方案，也可以作为让发件箱变得可靠的机制。

### 1.2 捕获变更的其他方式

| 方式 | 工作原理 | 主要缺点 |
| --- | --- | --- |
| 轮询时间戳列 | 定期查询 `updated_at > last_seen` 的行 | 看不到删除，看不到两次轮询之间的中间状态，增加查询负载，依赖时钟，并且要求每个写入方都维护这一列 |
| 触发器写入影子表 | `AFTER INSERT/UPDATE/DELETE` 触发器把变更复制到变更表 | 每次变更都有写入开销，需要维护额外的模式对象，仍然需要读取者 |
| 应用层事件 | 代码在写入之后发布事件 | 除非结合发件箱，否则存在双写问题 |
| 基于日志的 CDC | 读取数据库的复制日志并解码已提交的变更 | 需要日志访问权限，日志保留时间必须覆盖消费者停机时间，日志格式的细节会渗入运维工作 |

基于日志的 CDC 已经成为数据管道的默认选择，因为它给写入方带来的开销很小，能看到删除，并且保留提交顺序。

## 2. 物理 WAL 与逻辑变更

WAL 记录的是崩溃后重做变更所需的信息。它的记录是物理的：记录的是文件、块和偏移，而不是表和列。下面这些记录来自本机上的 `pg_waldump`，对应一次 `INSERT`、一次 `DELETE`、一次 `UPDATE` 以及它们的提交：

```text
rmgr: Heap        len (rec/tot):     80/    80, tx:        842, lsn: 0/319D13C0, prev 0/319D1390, desc: INSERT off: 43, flags: 0x09, blkref #0: rel 1663/16384/16429 blk 0, blkref #1: rel 1663/16384/16429 fork vm blk 0
rmgr: Btree       len (rec/tot):     64/    64, tx:        842, lsn: 0/319D1410, prev 0/319D13C0, desc: INSERT_LEAF off: 12, blkref #0: rel 1663/16384/16434 blk 1
rmgr: Heap        len (rec/tot):     64/    64, tx:        842, lsn: 0/319D1450, prev 0/319D1410, desc: DELETE xmax: 842, off: 43, infobits: [KEYS_UPDATED], flags: 0x04, blkref #0: rel 1663/16384/16429 blk 0
rmgr: Transaction len (rec/tot):     46/    46, tx:        842, lsn: 0/319D1490, prev 0/319D1450, desc: COMMIT 2026-12-15 20:39:52.782781 CST
rmgr: Heap        len (rec/tot):    100/   100, tx:        841, lsn: 0/319D1328, prev 0/319D12F8, desc: HOT_UPDATE old_xmax: 841, old_off: 4, old_infobits: [], flags: 0x10, new_xmax: 0, new_off: 5, blkref #0: rel 1663/16384/16429 blk 5887
rmgr: Transaction len (rec/tot):     46/    46, tx:        841, lsn: 0/319D1390, prev 0/319D1328, desc: COMMIT 2026-12-15 20:39:48.940322 CST
```

物理备库可以重放这些记录，因为它拥有相同的文件。外部消费者做不到：`rel 1663/16384/16429` 是文件节点号，不是表名；删除记录指出的是页面上的偏移，而不是键；一个事务的记录还与其他事务的记录交错在一起。物理复制还会复制所有内容，包括索引变更、vacuum 活动以及系统目录的变更。

**逻辑解码**读取同一份 WAL，并重建出逻辑视图：

1. 按顺序读取 WAL 记录，收集每个事务的变更。
2. 利用系统目录的历史视图，把文件节点映射到表名，并解码列值，包括依赖用户自定义类型的值。
3. 等到事务提交，丢弃已中止事务的变更，然后才把事务交给输出插件。
4. 输出插件把变更格式化为消费者需要的形式。

要做到这一点，WAL 必须包含额外的信息。当 `wal_level = logical` 时，PostgreSQL 会为更新和删除记录副本标识列，并写入解码构建目录视图所需的运行中事务信息。文档指出，这会比更低的级别产生更多 WAL。

MySQL 通过行格式的二进制日志做类似的事情：行事件描述的是发生变化的行，而不是页面，复制从库或 Debezium 等 CDC 工具会读取它们。本文其余部分使用 PostgreSQL 的术语。

## 3. 复制槽

### 3.1 复制槽记住什么

一个**逻辑复制槽（logical replication slot）**代表来自一个数据库的一条变更流。它保存两个位置：

- `restart_lsn`：该槽可能仍然需要的最早 WAL 位置，它限制了 WAL 的删除；
- `confirmed_flush_lsn`：消费者已确认接收到的数据位置。

复制槽还保存 `catalog_xmin`，即必须保留其系统目录行的最早事务 ID，这样解码才能继续解释旧的 WAL。文档警告说，即使没有消费者连接，复制槽也会保留 WAL 和目录行，在极端情况下可能导致数据库为防止事务 ID 回卷而关闭。

复制槽在重启和崩溃后依然存在。它们的进度在检查点时持久化，因此崩溃后复制槽可能从更早的位置恢复，并再次发送最近的变更。所以消费者必须能够容忍重复。

### 3.2 查看与消费

通过 SQL 访问复制槽可以看出读取与确认的区别。`pg_logical_slot_peek_*` 函数返回变更但不推进复制槽；`pg_logical_slot_get_*` 函数返回变更并推进 `confirmed_flush_lsn`。在本机实测：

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

这五条消息是 `BEGIN`、`INSERT`、`INSERT`、`COMMIT` 以及一条关系描述。peek 返回了它们，但 `confirmed_flush_lsn` 没有变化；消费返回了它们并把该位置向前推进；下一次调用什么也没返回。通过复制协议连接的流式消费者用反馈消息做同样的事，反馈消息报告它们已经刷写的 LSN。

### 3.3 每个消费者一个槽

每个复制槽都有自己的位置，因此相互独立的消费者通常使用不同的复制槽。同一时刻只能有一个连接消费某个复制槽。一个复制槽可以在不同时间被不同的接收者读取，下一个接收者从上一个接收者停止的地方继续。

## 4. 输出插件、pgoutput 与发布

### 4.1 输出插件

**输出插件（output plugin）**是一个共享库，提供 begin、change、commit、truncate、message 等回调，也可以选择性地提供流式传输和两阶段提交相关的回调。它决定输出格式。PostgreSQL 自带一个把变更打印成可读文本的插件，便于手工查看复制槽；还有 `pgoutput`，即内置逻辑复制使用的二进制插件。Debezium 支持 `pgoutput`，也支持 `decoderbufs` 等插件。

文本插件能清楚地展示结构：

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

一个插入了第四个订单并回滚的事务没有出现，它的事务 ID 743 在 742 和 744 之间被跳过。

### 4.2 pgoutput 协议

`pgoutput` 发送带类型的二进制消息。对于协议版本 1，主要消息有：

| 消息 | 含义 |
| --- | --- |
| `B` Begin | 事务开始；携带最终 LSN、提交时间戳和事务 ID |
| `R` Relation | 描述一张表：模式、名称、副本标识设置和列；在该表的第一次变更之前以及模式变更之后发送 |
| `I` Insert | 新行 |
| `U` Update | 新行，前面可能带有旧键（`K`）或旧行（`O`） |
| `D` Delete | 旧键（`K`）或旧行（`O`） |
| `T` Truncate | 一张或多张表被清空 |
| `M` Logical message | 用 `pg_logical_emit_message` 写入的消息，需要消费者请求 |
| `C` Commit | 事务结束；携带提交 LSN、结束 LSN 和提交时间戳 |

协议版本 2 增加了流式消息（`S` Stream Start、`E` Stream Stop、`c` Stream Commit、`A` Stream Abort），之后的版本又增加了两阶段提交消息。在流式传输的事务内部，每条消息都带有事务 ID，因为多个流式传输的事务可能相互交错。

为本文编写的一个小型 Python 解码器读取 `pg_logical_slot_peek_binary_changes` 返回的二进制消息，并以可读形式打印出来。与上面相同的变更，从 `pgoutput` 解码得到：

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

有两个细节值得注意。`Begin` 消息已经包含提交 LSN 和提交时间戳，因为事务只有在提交之后才会被发送。另外，修改 `amount` 的更新没有携带旧值，而把主键 `id` 从 7 改成 70 的更新携带了旧键。第 5 节会解释原因。

### 4.3 发布

`pgoutput` 不会解码所有表。消费者会传入**发布（publication）**的名称，只有这些发布中的表才会被解码。一个发布可以覆盖所有表、选定的表，或者选定的列和行，还可以通过 `publish = 'insert, update'` 限制操作类型。在同一个复制槽、同一段 WAL 上实测：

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

已提交的负载是：向 `orders` 插入一行，对 `events` 执行一次插入、一次更新和一次删除，再更新一次 `orders`。

有一个现象对设置顺序很重要：解码使用历史目录视图。当某个复制槽在 `shop_pub` 存在之前就已创建时，用 `publication_names = 'shop_pub'` 从这个槽 peek 变更会失败，报错 `publication "shop_pub" does not exist`，尽管 `\dRp` 列出了这个发布。重新创建复制槽之后，同样的调用就成功了。自己创建复制槽和发布的工具通常会处理这个问题，但手工搭建时应该先创建发布，再创建复制槽，或者至少在要读取的变更产生之前创建发布。

## 5. 消费者能看到旧行的哪些内容

### 5.1 副本标识

对于更新或删除，消费者通常需要知道是哪一行发生了变化。PostgreSQL 通过**副本标识（replica identity）**控制为此记录哪些内容：

| 副本标识 | 更新和删除时记录的旧值 |
| --- | --- |
| `DEFAULT` | 主键列的旧值（如果表有主键） |
| `USING INDEX` | 指定索引所覆盖列的旧值，该索引必须唯一、非部分、不可延迟，且其列均为 `NOT NULL` |
| `FULL` | 所有列的旧值 |
| `NOTHING` | 不记录旧值 |

在默认设置下，不改变键的更新完全不记录旧元组，如上面修改 `amount` 的更新。改变键的更新会记录旧键。删除会记录键。设置为 `FULL` 时，更新和删除会记录整个旧行：

```text
0/194B4D0  UPDATE    public.notes old(row): body=second author=bob  new: body=second edit author=bob
0/194B568  DELETE    public.notes old(row): body=second edit author=bob
```

`pgoutput` 在关系消息中用一个字母标记副本标识：`d` 表示默认，`f` 表示 full，`i` 表示 index，`n` 表示 nothing。

### 5.2 没有键的表

没有主键且使用默认副本标识的表无法标识被删除的行。当这样的表属于一个发布更新或删除的发布时，PostgreSQL 会拒绝这些语句。在本机上，一张没有键、被包含在 `FOR ALL TABLES` 发布中的表 `notes(body, author)` 表现如下：

```text
update notes set body = 'hello world' where author = 'alice';
ERROR:  cannot update table "notes" because it does not have a replica identity and publishes updates
HINT:  To enable updating the table, set REPLICA IDENTITY using ALTER TABLE.

delete from notes where author = 'alice';
ERROR:  cannot delete from table "notes" because it does not have a replica identity and publishes deletes
HINT:  To enable deleting from the table, set REPLICA IDENTITY using ALTER TABLE.
```

插入仍然可以执行。有些团队把一张表加入发布或启用 CDC 连接器之后，才发现更新失败，这种情况会让他们感到意外。解决办法是添加主键、设置 `REPLICA IDENTITY USING INDEX`，或者设置 `REPLICA IDENTITY FULL`。

### 5.3 选择副本标识

- 当消费者只需要键时保留默认设置，这对复制和 upsert 来说是常见情况。
- 当消费者需要旧值时使用 `FULL`，例如审计记录、以可能变化的二级列为键的缓存，或者必须包含键以外信息的删除事件。
- `FULL` 会让更新和删除写入更多 WAL，因为旧行会被完整记录；如果没有合适的索引，订阅端或消费端在处理删除时还要通过比较所有列来找到对应的行。

### 5.4 TOAST 与未更改的大字段值

大字段值由 TOAST 存储在行外。如果一次更新没有改变这样的值，新的行版本可以引用已有的行外值而不必再次存储，此时 WAL 记录中就不包含这个值。逻辑解码把它报告为未更改的 TOAST 数据，消费者必须把它理解为“与之前相同”。

本机上观察到存储模式之间的差异。表 `toasted` 中，`ext` 以 `EXTERNAL` 方式存储（行外存储，不压缩），`extnd` 以默认的 `EXTENDED` 方式存储（先压缩，再行外存储）。两个值都是 54,000 字节；`pg_column_size` 对 `ext` 为 54,000，对 `extnd` 为 637。在只更新 `label` 之后：

```text
table public.toasted: UPDATE: id[integer]:1 label[text]:'b' ext[text]:unchanged-toast-datum extnd[text]:'exten ... <54106 chars>
```

未更改的 `EXTERNAL` 值被报告为 `unchanged-toast-datum`，而未更改的已压缩 `EXTENDED` 值被完整包含在输出中。pgoutput 解码器对以 `EXTERNAL` 存储的 `docs.body` 列显示出同样的标记 `<unchanged toast>`。因此，消费者不能假定未更改的大字段值总是被省略；是否省略取决于该值的存储方式。如果消费者把这个标记当作真实值，例如把这段字面文本或 `NULL` 写到下游，就会损坏自己的副本。

## 6. 事务、顺序与流式传输

### 6.1 提交顺序

逻辑解码以事务为单位输出，并且事务按**提交顺序**输出，而不是按它们开始的顺序或第一次写入变更的顺序。用两个重叠的事务实测，其中 T1 先开始，但在 T2 之后提交：

```text
0/19640F0|768|BEGIN 768
0/19640F0|768|table public.orders: INSERT: id[integer]:102 customer[text]:'t2-later-start' amount[numeric]:2.00 status[text]:'new'
0/19641B8|768|COMMIT 768
0/1964058|767|BEGIN 767
0/1964058|767|table public.orders: INSERT: id[integer]:101 customer[text]:'t1-first-start' amount[numeric]:1.00 status[text]:'new'
0/19641E8|767|COMMIT 767
```

事务 767 在 LSN `0/1964058` 写入了它的插入，早于事务 768 在 `0/19640F0` 的写入，但 768 先提交，因此先被解码。所以跨事务来看，解码输出中 `BEGIN` 消息的 LSN 并不是递增的。需要全序的消费者应当使用提交顺序和提交 LSN，而不是第一次写入的顺序。

这也解释了为什么解码需要内存：变更必须先缓存到提交，再按提交顺序重排。这个缓冲区由 `logical_decoding_work_mem` 控制。超出限制时，变更会被写入磁盘；如果消费者支持，也可以流式发送。

### 6.2 大事务的流式传输

不使用流式传输时，大事务在提交之前对消费者是不可见的，紧随其后提交的小事务也要排在它后面等待。协议版本 2 允许**流式传输进行中的事务**：当缓存的变更超过 `logical_decoding_work_mem` 时，解码会把它们以流式块的形式发送，并用 Stream Start 和 Stream Stop 标记。事务提交时，消费者收到 Stream Commit；如果事务中止，则收到 Stream Abort，消费者必须丢弃为该事务收到的内容。

为了测量这一点，本文编写的一个最小化复制客户端通过复制协议连接，以协议版本 2 启动一个 `pgoutput` 复制槽，解码消息并记录每条消息到达的时间。写入方在一个事务中插入 300,000 行，让事务保持打开约两秒后提交，然后提交一个单行事务。`logical_decoding_work_mem` 设置为 4 MB。两次运行使用相同的负载。

不使用流式传输：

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

使用流式传输：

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

| 测量项 | 不使用流式传输 | 使用流式传输 |
| --- | --- | --- |
| 大事务的第一行到达消费者 | 4.247 s，在 3.812 s 提交之后 | 1.180 s，此时事务仍在插入 |
| 小事务到达消费者 | 6.388 s，在它于 3.818 s 提交之后约 2.57 s | 3.818 s，在它于 3.782 s 提交后立即到达 |
| 大事务的流式块 | 无 | 12 对 Stream Start / Stream Stop |

不使用流式传输时，消费者在大事务提交之前看不到它的任何内容，之后又花了大约两秒接收它的 300,000 行，小事务才到达。使用流式传输时，第一批行在写入方仍在插入时就已到达，小事务在大事务提交并结束之后立即到达。

流式传输把复杂性转移到了消费者：消费者必须按事务 ID 缓存或落盘流式变更，只在收到 Stream Commit 时应用它们，并在收到 Stream Abort 时丢弃它们。在 `logical_decoding_work_mem` 的默认值 64 MB 下，同样的 30 万行事务能放进内存，即使开启了流式传输也不会被流式发送，因此流式传输只对超过内存限制的事务有意义。

## 7. 模式变更、TRUNCATE 与逻辑消息

逻辑解码描述的是数据变更，而不是 DDL 语句。执行 `ALTER TABLE orders ADD COLUMN note text` 之后，没有任何消息描述这次变更；`orders` 的下一次变更之前出现了一条新的 `RELATION` 消息，列出了五个列：

```text
0/2D732798  RELATION  public.orders replica_identity=d columns=['id', 'customer', 'amount', 'status', 'note']
0/2D732798  INSERT    public.orders new: id=201 customer=ddl amount=3.00 status=new note=after alter
```

同一次会话中的其他观察：

- `TRUNCATE events` 产生了一条 `TRUNCATE` 消息。
- `pg_logical_emit_message(true, 'app', 'cache-invalidate:orders:201')` 产生了一条事务性逻辑消息，非事务形式则产生了一条不在任何 `BEGIN`/`COMMIT` 之间的消息。`pgoutput` 只在消费者通过 `messages` 选项请求时才发送逻辑消息；不带该选项时，peek 的输出中没有这些消息。文本插件显示为 `message: transactional: 1 prefix: app, sz: 9 content:hello-cdc`。
- 一张在捕获范围内创建、写入并删除的普通表仍然出现在流中，因为 `FOR ALL TABLES` 发布包含之后创建的表。
- 临时表及其插入没有出现。
- 对 `UNLOGGED` 表的插入没有出现，因为非日志表写入 WAL 的方式不能被解码利用。

由于 DDL 本身不在流中，CDC 管道只能通过关系消息和自己维护的模式历史来了解模式变更。新增列通常是兼容的；重命名或删除列、修改类型或修改副本标识，则需要在源库、连接器和消费者之间协调。

## 8. 复制槽、WAL 保留与磁盘空间

### 8.1 不活跃的复制槽会保留 WAL

复制槽会阻止从它的 `restart_lsn` 开始的 WAL 被删除，即使没有消费者连接也是如此。用一个不活跃的复制槽实测：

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

因此，被遗弃的连接器、被删除但没有删除其复制槽的 Kafka Connect 实例，或者暂停的消费者，都可能写满主库的磁盘。监控 `pg_replication_slots` 中的不活跃复制槽，以及 `restart_lsn` 与当前 WAL 位置之间的距离，是基本的运维要求。

### 8.2 限制保留量

`max_slot_wal_keep_size` 限制复制槽可以保留的 WAL 量。把限制设为 4 MB 并让复制槽保持不活跃，继续批量插入并执行检查点之后，复制槽失效了：

```text
 slot_name | restart_lsn | wal_status | safe_wal_size | invalidation_reason
-----------+-------------+------------+---------------+---------------------
 cdc_td    |             | lost       |               | wal_removed

select count(*) from pg_logical_slot_get_changes('cdc_td', null, null);
ERROR:  can no longer get changes from replication slot "cdc_td"
DETAIL:  This slot has been invalidated because it exceeded the maximum reserved size.
```

服务器日志记录了：

```text
LOG:  invalidating obsolete replication slot "cdc_td"
DETAIL:  The slot's restart_lsn 0/2AA9FC8 exceeds the limit by 5595192 bytes.
HINT:  You might need to increase "max_slot_wal_keep_size".
```

这个限制以牺牲消费者为代价保护主库磁盘：复制槽一旦失效，它尚未消费的变更就无法再从中读取，管道需要新建复制槽，通常还需要重新做一次快照。`wal_status`（`reserved`、`extended`、`unreserved`、`lost`）和 `safe_wal_size` 两列显示复制槽距离这一点还有多远。`max_slot_wal_keep_size` 的默认值是 -1，表示不限制。

## 9. 初始快照与一致的起点

变更流只描述复制槽创建之后的变更。新的消费者通常还需要已有的数据。把两者一致地结合起来的方法是：

1. 创建复制槽。通过复制协议创建时，PostgreSQL 会导出一个快照，它准确显示从哪个状态之后的所有变更都会出现在流中。
2. 用这个快照读取已有的表，例如在一个执行了 `SET TRANSACTION SNAPSHOT` 的事务中读取。
3. 从复制槽开始流式读取。在复制槽的一致点之后提交的变更都在流中。

Debezium 的 PostgreSQL 连接器默认遵循这种模式：它开启一个事务，读取当前日志位置，扫描表并为每一行写出一个读取事件，快照完成后从记录的位置继续流式读取。它的增量快照模式在流式读取继续进行的同时分块读取表，并使用水位线把分块读取与并发变更进行协调。

由于流式读取从记录的位置恢复，快照期间读取的行之后也可能以变更事件的形式出现。消费者必须处理这种重叠，通常的做法是把快照读取和变更事件都当作以主键为键的 upsert，这只有在写入幂等时才能得到实际只执行一次的效果。

## 10. 投递保证与重复

- **只要复制槽存在且它的 WAL 被保留，就不会漏掉已提交的变更。** 如果复制槽丢失，就可能漏掉变更。
- **变更可能被投递多次。** 复制槽进度在检查点时持久化，因此崩溃可能导致最近的变更被重新发送。连接器在写入下游之后、记录偏移之前崩溃，也会重新读取。
- **每个复制槽内的顺序是提交顺序**，事务被分组在一起；除非流式传输使大事务的流式块与其他事务交错，消费者会重新组装这些块。

因此，实际的保证是按提交顺序的至少一次投递，消费者需要做到幂等：按键 upsert、按键删除、版本检查，或者为每个键保存最后应用的 LSN。PostgreSQL 的复制源（replication origin）就是为跟踪这种重放进度而设计的。

## 11. 方案与取舍

| 方案 | 延迟 | 对源库的影响 | 删除与中间状态 | 运维成本 |
| --- | --- | --- | --- | --- |
| 基于日志的 CDC | 低；受解码和消费者延迟限制 | `wal_level = logical` 带来额外 WAL；复制槽保留 WAL | 能看到删除和每一个已提交的变更 | 复制槽、发布、权限、模式历史 |
| 事务性发件箱 + CDC 转发 | 低 | 每个事件多一次插入 | 只包含应用选择写出的事件 | 发件箱表、清理、连接器 |
| 事务性发件箱 + 轮询转发 | 轮询间隔 | 对发件箱表的查询 | 同上 | 转发器简单，负载更高 |
| 触发器写入变更表 | 低到中 | 每次写入都有触发器开销 | 能看到删除 | 触发器和变更表的维护 |
| 时间戳轮询 | 轮询间隔 | 反复查询 | 看不到删除和中间更新 | 搭建成本低，正确性较弱 |

基于日志的 CDC 和发件箱解决的是问题的不同部分。CDC 捕获表中发生了什么变化，而这些可能是其他服务不应依赖的内部细节。发件箱让应用定义明确的事件契约。把两者结合起来，即用 CDC 捕获发件箱记录，是常见做法。

## 12. 工程实践

### 12.1 搭建

- 在源库上设置 `wal_level = logical`，并根据所有复制槽和消费者的数量设置 `max_replication_slots` 和 `max_wal_senders`。
- 只给 CDC 用户复制权限以及对被捕获表的读取权限。
- 为需要捕获的表显式创建发布，而不是发布所有表。
- 检查每张被捕获表的副本标识，尤其是没有主键的表，以及需要旧值的消费者。

### 12.2 运维

- 对不活跃的复制槽、每个复制槽保留的 WAL，以及 `wal_status` 向 `lost` 变化的情况设置告警。
- 慎重设置 `max_slot_wal_keep_size`：不限制保留量有写满磁盘的风险，限制过小则有在消费者计划停机期间使复制槽失效的风险。
- 删除不再使用的复制槽，包括已移除的连接器留下的复制槽。
- 为故障切换做计划。PostgreSQL 17 之前，逻辑复制槽不会复制到物理备库；PostgreSQL 17 增加了故障切换复制槽，可以通过 `sync_replication_slots` 同步到备库。没有这一机制时，提升备库可能丢失复制槽位置，需要重新做快照。
- 让消费者延迟足够低，使解码旧 WAL 所需的目录行不会被删除，并关注每个复制槽的 `catalog_xmin`。

### 12.3 消费者

- 把投递视为至少一次，让写入幂等。
- 正确处理未更改的 TOAST 标记。
- 只在事务的提交到达时应用该事务，并丢弃中止的流式事务。
- 把关系消息当作模式更新处理，并对下游模式做版本管理。
- 避免让大型回填之类的重操作与长时间运行的事务一起拖慢解码进度；如果消费者支持，可以开启流式传输。

## 13. 清单

- 使用 CDC 的原因明确：避免双写、为派生存储提供数据，或者转发发件箱。
- 已设置 `wal_level = logical`，并考虑了 WAL 量的增加。
- 每个消费者有自己的复制槽，每个复制槽都有负责人，在不再需要时将其删除。
- 发布只包含需要的表和操作。
- 每张表的副本标识都合适；没有键的表在被发布用于更新或删除之前已得到处理。
- 消费者能处理未更改的 TOAST 值和重复事件。
- 已监控复制槽活跃状态、保留的 WAL 和 `wal_status`；`max_slot_wal_keep_size` 经过有意识的选择。
- 已定义初始快照流程，并以幂等方式处理快照与流之间的重叠。
- 了解复制槽在故障切换时的行为，并在需要时配置故障切换复制槽。
- 模式变更流程在源库 DDL、连接器和消费者之间做好协调。

## 总结

- CDC 通过从数据库日志推导事件来避免双写问题，因为日志已经包含每一个已提交的变更。
- 物理 WAL 记录的是文件和块；逻辑解码重建表名、列值和事务边界，并且只输出已提交的事务。
- 逻辑复制槽为一个消费者跟踪 `restart_lsn` 和 `confirmed_flush_lsn`，并保留它所需的 WAL 和目录行。
- `pgoutput` 发送以事务为框架的带类型消息，并按发布过滤；副本标识决定更新和删除携带哪些旧值。
- 在 PostgreSQL 17.12 上，重叠事务按提交顺序被解码；peek 不会推进复制槽，而消费会推进；一次批量写入后，不活跃的复制槽保留了 17 MB WAL；把 `max_slot_wal_keep_size` 设为 4 MB 使复制槽失效。
- 开启流式传输且 `logical_decoding_work_mem = 4MB` 时，30 万行事务的行在事务仍打开时就到达了消费者，随后的单行事务也立即到达；不使用流式传输时，单行事务在提交后约 2.57 s 才到达。
- 可靠的 CDC 依赖于监控复制槽、处理重复、正确对待 TOAST 标记，以及为模式变更和故障切换做好计划。

## 参考资料

- PostgreSQL 17 文档，[47.2 Logical Decoding Concepts](https://www.postgresql.org/docs/17/logicaldecoding-explanation.html)
- PostgreSQL 17 文档，[47.5 Output Plugin Callbacks and Options](https://www.postgresql.org/docs/17/logicaldecoding-output-plugin.html)
- PostgreSQL 17 文档，[47.6 Streaming of Large Transactions for Logical Decoding](https://www.postgresql.org/docs/17/logicaldecoding-streaming.html)
- PostgreSQL 17 文档，[53.5 Logical Streaming Replication Protocol](https://www.postgresql.org/docs/17/protocol-logical-replication.html)
- PostgreSQL 17 文档，[pg_replication_slots](https://www.postgresql.org/docs/17/view-pg-replication-slots.html)
- PostgreSQL 17 文档，[ALTER TABLE, REPLICA IDENTITY](https://www.postgresql.org/docs/17/sql-altertable.html)
- PostgreSQL 17 文档，[CREATE PUBLICATION](https://www.postgresql.org/docs/17/sql-createpublication.html)
- PostgreSQL 17 文档，[66.2 TOAST](https://www.postgresql.org/docs/17/storage-toast.html)
- PostgreSQL 17 文档，[Replication Server Configuration](https://www.postgresql.org/docs/17/runtime-config-replication.html)
- PostgreSQL 17 文档，[Failover](https://www.postgresql.org/docs/17/logical-replication-failover.html)（备库上的逻辑复制槽）
- PostgreSQL 17 文档，[pg_recvlogical](https://www.postgresql.org/docs/17/app-pgrecvlogical.html)
- Debezium 文档，[Debezium connector for PostgreSQL](https://debezium.io/documentation/reference/stable/connectors/postgresql.html)
- Debezium 文档，[Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- M. Kleppmann，[Using logs to build a solid data infrastructure (or: why dual writes are a bad idea)](https://martin.kleppmann.com/2015/05/27/logs-for-data-infrastructure.html)
- Debezium 项目，[GitHub 上的 debezium/debezium](https://github.com/debezium/debezium)
