---
title: "深入快照隔离与 SSI：MVCC 快照、写偏斜、只读异常、SIREAD 谓词锁与 PostgreSQL SERIALIZABLE"
tag: database
description: "为什么数据库能让每个事务看到一致的快照，却仍然提交任何串行顺序都无法产生的结果：PostgreSQL REPEATABLE READ（以及 Oracle SERIALIZABLE）所实现的快照隔离，快照隔离能发现的丢失更新，以及它发现不了的写偏斜与只读异常；可串行化快照隔离（SSI）背后的理论，rw 反依赖，由两条连续 rw 边构成并带有 pivot 的危险结构，以及为什么检测这种结构是保守的但绝不会漏掉环；PostgreSQL 如何用不会阻塞的 SIREAD 谓词锁实现 SSI，包括元组、页、关系三种粒度、锁提升、提交之后仍保留的冲突记录，以及串行化失败中的原因代码；只读事务、安全快照与 READ ONLY DEFERRABLE；在 PostgreSQL 17.12 上实测的会话，涵盖写偏斜、丢失更新、收据批次只读异常、pg_locks 中的谓词锁粒度、顺序扫描导致的误判、可延迟快照与预订幻读；一个并发的值班排班负载，对比 READ COMMITTED、REPEATABLE READ、SERIALIZABLE、SELECT FOR UPDATE 与咨询锁，并展示顺序扫描对 SSI 中止率的影响；显式加锁、物化冲突与排他约束等替代方案；以及一份实践清单"
date: "2026-12-13T13:34:18.000Z"
---

## 目标

大多数应用运行在数据库的默认隔离级别上，从不去想它，直到某份报表前后不一致、某个余额变成负数，或者两位医生同时离开了值班班次。常见的解释——“事务看到的是一致的快照”——并没有错，但并不完整。快照保护的是一个事务*看到*的内容，却不保护其他事务基于所见内容做出的*决定*，快照隔离的异常正是出现在这个缺口里。

PostgreSQL 把快照隔离暴露为 `REPEATABLE READ`，并从 9.1 版开始用可串行化快照隔离（Serializable Snapshot Isolation，SSI）实现 `SERIALIZABLE`：同样的快照，再加上一套簿记，用来发现会导致不可串行化结果的模式，并以 SQLSTATE `40001` 取消其中一个事务。本文解释这套簿记是什么、为什么有效、代价多大，以及它在实践中的表现。

本文内容：

1. 快照与快照隔离：MVCC 给每个事务提供了什么。
2. 快照隔离仍然允许的异常：丢失更新、写偏斜与只读异常。
3. SSI 的理论：依赖、rw 反依赖与危险结构。
4. PostgreSQL 的实现：SIREAD 谓词锁、粒度、冲突与失败。
5. 只读事务、安全快照与 `READ ONLY DEFERRABLE`。
6. 在 PostgreSQL 17.12 上实测的会话。
7. 并发负载与正确性的代价。
8. 替代方案与不同数据库之间的取舍。
9. 工程实践与清单。

本文与之前关于 [MySQL 事务隔离](/blog/22-mysql-transaction-isolation/zh_CN)、[预写日志与组提交](/blog/178-write-ahead-log-fsync-group-commit/zh_CN)、[分布式事务](/blog/137-distributed-transactions-saga-outbox/zh_CN)以及[分布式锁与 fencing token](/blog/168-distributed-locks-leases-fencing-tokens/zh_CN)的文章相邻。

## 1. 快照与快照隔离

### 1.1 行版本

PostgreSQL 为每个行版本（元组）记录创建它的事务 ID（`xmin`），以及在它被删除或替换之后，删除或替换它的事务 ID（`xmax`）。`UPDATE` 不会覆盖旧行，而是写入一个新版本，并把旧版本标记为已被取代。旧版本稍后由 `VACUUM` 清理。

### 1.2 快照包含什么

快照记录了在它被取得的那一刻哪些事务已经提交。通过快照读取的事务能看到某个行版本，条件是该版本的创建者在快照之前已提交，并且它的删除者（如果有）尚未提交。结果是数据库在某一瞬间的视图，其中包含读取者自己尚未提交的修改。

隔离级别决定何时取得快照：

| PostgreSQL 中的级别 | 取得快照的时机 | 后果 |
| --- | --- | --- |
| `READ COMMITTED`（默认） | 每条语句开始时 | 同一事务中的两条语句可能看到不同的已提交状态 |
| `REPEATABLE READ` | 事务中第一条非事务控制语句开始时 | 每条语句看到相同的已提交状态 |
| `SERIALIZABLE` | 与 `REPEATABLE READ` 相同 | 相同的视图，外加 SSI 检查 |

PostgreSQL 文档把 `REPEATABLE READ` 描述为快照隔离，并指出在 9.1 版之前，请求 `SERIALIZABLE` 得到的正是这种行为。

### 1.3 快照隔离的规则

Berenson 等人用两条规则定义了快照隔离：

- **读规则。** 事务从它开始时（在 PostgreSQL 中是第一条语句时）取得的快照读取，再加上自己的写入。
- **写规则，先提交者获胜。** 如果两个并发事务写同一行，先提交的一方获胜。另一方等待它；如果先提交的一方提交了，另一方就被中止。PostgreSQL 将其报告为 `ERROR: could not serialize access due to concurrent update`。

在这些规则下，读者从不阻塞写者，写者也不阻塞读者。这正是快照隔离吸引人的原因，也是许多 MVCC 数据库提供它的原因。代价是这两条规则完全没有涉及这样一种情况：一个事务*读取*了某一行，而另一个事务在依赖自己所读内容的情况下*写入*了它。

## 2. 快照隔离仍然允许的异常

### 2.1 丢失更新：能发现

两个事务都读到余额 100。一个加 10，另一个加 20。如果两者都写入自己算出的值，其中一次加法就会消失。在 `READ COMMITTED` 下，第二条 `UPDATE` 等待第一条提交，然后用应用先前算出的值覆盖它（6.2 节展示了这一点）。在快照隔离下，第二个写者碰到的是在它的快照之后被修改过的行，因此先提交者获胜规则会中止它。在任何级别下，把语句写成 `balance = balance + 10` 而不是一个算好的常量，都能避免这个问题，因为 `UPDATE` 会重新读取最新提交的行。

### 2.2 写偏斜：发现不了

两位医生 Alice 和 Bob 正在值班。规则是至少要有一位医生留在岗位上。两位医生各自申请离开：

```sql
-- each transaction, for its own doctor
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*) FROM doctors WHERE on_call;        -- sees 2
-- if count >= 2:
UPDATE doctors SET on_call = false WHERE name = 'alice';   -- the other transaction updates 'bob'
COMMIT;
```

两个事务写的是不同的行，所以先提交者获胜规则永远不会触发。每个决定对于它看到的快照来说都是正确的，但最终状态是没有任何人在值班。没有任何串行顺序能产生这个状态：无论哪个事务排在第二，它都会看到只剩一位医生在值班，从而拒绝执行。

写偏斜是一类通用模式，即“检查一个分散在多行上的条件，然后修改其中一行”：重复预订、让总额必须保持非负的两个账户之一被透支、两个会话分配同一个唯一名称，或者 Cahill 等人例子中两颗黑弹珠同时变白。

### 2.3 只读异常：发现不了

快照隔离还可能让一个只读事务看到任何串行顺序都无法产生的状态。以 PostgreSQL wiki 上的收据示例为例：收据被加入当前的存款批次，批次号存放在一张控制表中。一个事务为当前批次插入一张收据，并保持打开状态。与此同时，另一个事务通过递增控制表中的批次号来关闭该批次。随后一份报表开始运行，看到新的批次号，并汇总上一个批次——却没有包含那张仍未提交但属于该批次的收据。6.3 节复现了这一现象。

插入事务提交之后，这个异常会从数据库中消失，但报表已经打印出来了；文档也警告，即使是 `REPEATABLE READ` 下的只读事务也可能看到这样的状态。

## 3. SSI 的理论

### 3.1 三类依赖

在串行化图中，事务是节点，边描述顺序约束：

| 边 | 名称 | 含义 |
| --- | --- | --- |
| T1 →wr T2 | 读依赖 | T1 写入了 T2 读取的版本 |
| T1 →ww T2 | 写依赖 | T1 写入的版本后来被 T2 替换 |
| T1 →rw T2 | rw 反依赖 | T1 读取的版本后来被 T2 替换，或者 T2 插入了一行，而这一行本会匹配 T1 的谓词 |

图中出现环，意味着执行不是可串行化的。在快照隔离下，wr 和 ww 依赖总是从较早的快照指向较晚的事务。Fekete 等人证明，快照隔离下的每个环都包含两条连续的 rw 反依赖边。

### 3.2 危险结构

Cahill 等人把这一观察变成了可实践的检查。当 Tout 在 Tin 之前提交时，把三个事务 **Tin →rw Tpivot →rw Tout** 称为*危险结构*。每一个不可串行化的快照隔离执行都包含这种结构，因此中止其中的一个事务就能阻止所有异常。在写偏斜中，环只包含两个事务，先提交的那个同时扮演 Tin 和 Tout 的角色。

这个检查是保守的。危险结构可能在没有环的情况下出现，所以 SSI 有时会中止一个即使提交也仍然可串行化的事务。但它绝不会让真正的环提交。误判还来自实现上的限制，见第 4 节。

### 3.3 为什么链尾事务必须先提交

如果 Tin 在 Tout 之前提交，rw 边往往仍能被排成一致的顺序，例如 Tin、Tpivot、Tout。有问题的情况是：链末端的事务已经提交，而链起点的事务仍在运行，并且可能继续读取或写入。正因如此，PostgreSQL 会精确追踪提交顺序，并保留已提交事务的信息，直到不再有并发事务可能受到影响。

## 4. PostgreSQL 的实现

### 4.1 SIREAD 谓词锁

要找出 rw 反依赖，可串行化事务必须记住自己读过什么。PostgreSQL 用 **SIREAD 锁**记录这一点，它们在 `pg_locks` 中以 `mode = 'SIReadLock'` 出现。它们并不是通常意义上的锁：从不阻塞任何人，也不会导致死锁。它们是标记，表示“这个事务读过这些数据”。当另一个可串行化事务写入被这种标记覆盖的数据时，PostgreSQL 就记录一条从读者指向写者的 rw 反依赖。

真正的谓词锁会锁住查询的逻辑条件，包括尚不存在的行。PostgreSQL 用加在实际访问数据上的锁来近似这一点，分为三种粒度：

| 粒度 | 何时取得 | `pg_locks` 列 |
| --- | --- | --- |
| 元组 | 索引扫描读取单个堆元组 | `locktype = 'tuple'`、`page`、`tuple` |
| 页 | 同一页上的多个元组锁被合并，或读取了索引页 | `locktype = 'page'`、`page` |
| 关系 | 顺序扫描读取整张表，或多个页锁被合并 | `locktype = 'relation'` |

较粗的锁覆盖的数据比查询实际使用的更多，因此会产生并不对应真实冲突的 rw 边。这是误判的来源之一，而且它取决于查询计划，而不只是 SQL 本身。

### 4.2 锁提升与内存限制

谓词锁存放在共享内存中，其大小由 `max_pred_locks_per_transaction`（默认 64）乘以 `max_connections` 决定。当元组锁不断累积时，PostgreSQL 会合并它们：

- 同一个堆页上超过 `max_pred_locks_per_page`（默认 2）个元组锁时，合并为一个页锁；
- 当一个关系上的页锁数量超过 `max_pred_locks_per_relation` 允许的值（默认 −2，表示 `max_pred_locks_per_transaction / 2`）时，合并为一个关系锁；
- 当锁表空间耗尽时，同样会合并锁。

每次提升都是安全的，但粒度更粗，可能提高中止率。文档建议在频繁发生提升时调大这些设置。

### 4.3 冲突在提交之后依然存在

SIREAD 锁常常在其事务提交之后继续保留，直到所有与之重叠的读写可串行化事务都结束。出于同样的原因，PostgreSQL 也会保留已提交可串行化事务的记录；内存紧张时，它可以把较早的已提交事务汇总后存入 `pg_serial`。因此，一个长时间运行的可串行化事务会让其他事务保留更多簿记，并可能增加冲突。

### 4.4 事务何时失败

PostgreSQL 在读写产生 rw 边时检查危险结构，并在提交时再次检查。其中一个事务（通常是 pivot）会失败，报错如下：

```text
ERROR:  could not serialize access due to read/write dependencies among transactions
DETAIL:  Reason code: Canceled on identification as a pivot, during commit attempt.
HINT:  The transaction might succeed if retried.
```

`DETAIL` 一行指出发现问题的检查位置，例如 “during commit attempt”、“during conflict out checking”、“during conflict in checking”、“during write” 或 “during read”。`40001`（串行化失败）和 `40P01`（检测到死锁）都意味着“重试整个事务”。

## 5. 只读事务与安全快照

只读的可串行化事务无法修改数据库，但它可能是危险结构中的 Tin，也可能观察到一个暴露异常的状态。因此 PostgreSQL 同样追踪只读的可串行化事务，并带有一项优化：如果只读事务能够证明自己的快照不可能参与危险结构，它就在**安全快照**上运行，并释放自己的 SIREAD 锁。

以 `BEGIN ISOLATION LEVEL SERIALIZABLE READ ONLY DEFERRABLE` 启动的事务会一直等待，直到获得安全快照。这是唯一一种可串行化事务会阻塞而可重复读事务不会阻塞的情况，`pg_stat_activity` 中显示的等待事件为 `SafeSnapshot`。一旦开始运行，它就没有 SSI 开销，也不会因 `40001` 失败，因此很适合长时间运行的报表和一致性导出。代价是需要等待；而且如 6.6 节所示，它最终使用的快照可能早于它开始读取的时刻。

## 6. 在 PostgreSQL 17.12 上实测的会话

下面所有会话都在本机的 PostgreSQL 17.12 上运行，由一个小的 Python 脚本驱动：它向多个独立的 `psql` 会话发送语句并打印交互记录。`A>`、`B>` 和 `C>` 标记执行每条语句的会话。

### 6.1 写偏斜

准备：`doctors(name text primary key, on_call boolean)`，Alice 和 Bob 都在值班。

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

两个事务都提交了，没有人在值班。在 `SERIALIZABLE` 下执行同样的步骤：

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

这次运行期间的 SIREAD 锁：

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

这张表只有两行，所以计数使用顺序扫描，每个事务都在 `doctors` 上取得关系级 SIREAD 锁。每次更新另一个事务读过的行（通过主键定位，因此在 `doctors_pkey` 上多了一个页锁）都会产生一条 rw 边。结果是 T1 →rw T2 和 T2 →rw T1。A 提交时，它成为先提交的 Tout，B 被标记为 pivot，于是 B 的 `COMMIT` 失败。A 提交之后它的锁仍然可见，因为 B 还在运行。

如果已被判定失败的事务先执行了另一条语句，失败也可能在 `COMMIT` 之前到来；而且后提交的事务不一定是失败的那一个：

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

### 6.2 丢失更新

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

在 `READ COMMITTED` 下，最终余额是 120：A 的 +10 丢失了。在 `REPEATABLE READ` 下，B 先等待然后失败，余额保持为 110。

### 6.3 只读异常

准备：`control` 中 `deposit_no = 1`；`receipt` 中有三张属于批次 1 的收据。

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

报表看到当前批次是 2，于是汇总批次 1，却漏掉了 Young 那张被加入批次 1 的收据。在 `SERIALIZABLE` 下，报表读到相同的行，但插入事务随后尝试提交时失败了：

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

重试时，插入语句读到新的批次号，收据进入批次 2，因此已关闭的批次 1 保持报表所显示的样子。

在值班场景中，只读事务同样可能迫使写事务失败。这里 C 在 B 修改 Bob 那一行之前读取，而 A 读取了这些行之后让 Alice 离开值班，成为 pivot：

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

### 6.4 谓词锁粒度

表 `items(id primary key, grp, v)` 有 10,000 行，每个 `grp` 1,000 行。以下是在 `grp` 上建立索引之前的结果：

```text
A> begin isolation level serializable
A> select count(*) from items where id = 42            -- Index Only Scan using items_pkey
     tuple    | items      |    0 |    42 | SIReadLock
     page     | items_pkey |    1 |       | SIReadLock
A> select count(*) from items where grp = 3            -- Seq Scan
     page     | items_pkey |    1 |       | SIReadLock
     relation | items      |      |       | SIReadLock
```

创建 `items_grp_idx` 之后：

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

按主键查找只锁住一个元组。同一事务又读取了 `id` 为 7 和 8 的行之后，堆页 0 上有三个元组锁（7、8 和 42），超过了 `max_pred_locks_per_page = 2`，于是它们被页 0 上的一个页锁取代。顺序扫描和位图堆扫描则锁住了整个关系。因此，同样的 SQL 会因执行计划不同而产生非常不同的冲突范围。

### 6.5 顺序扫描导致的误判

表 `seats(seat_id primary key, hall, booked)` 有 20,000 个座位，分布在 20 个厅。A 统计 2 号厅的空座，然后预订 8 号厅的一个座位；B 统计 7 号厅的空座，然后预订 3 号厅的一个座位。这两个事务在逻辑上并不冲突。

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

没有索引时，两个顺序扫描都锁住了整张表，于是每次预订看起来都像是写入了另一个事务的读集合。有了索引之后，锁只覆盖每次扫描触及的页，两个事务都能提交。

### 6.6 可延迟的只读事务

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

C 在两个写事务打开期间一直等待，并在两者都结束之后继续执行。但它看到的仍然是两位医生都在值班，尽管在此期间 A 已经提交了 Alice 离开值班。`predicate.c` 中 `GetSafeSnapshot` 的源码解释了原因：它先取得一个快照，等待可能使该快照不安全的并发事务结束，如果这个快照最终被证明是安全的，就继续使用它。结果是从 C 开始等待那一刻起的一致、可串行化视图，而不一定是最新的已提交状态。

### 6.7 预订中的幻读

两个会话在 1 号房间预订相互重叠的时间段，各自都先检查不存在重叠的预订。1 号房间此时为空。

```text
A> select count(*) from bookings where room = 1 and during && tsrange('2026-12-14 10:30', '2026-12-14 11:30')   -- 0
B> select count(*) from bookings where room = 1 and during && tsrange('2026-12-14 10:45', '2026-12-14 11:45')   -- 0
A> insert into bookings values (2, 1, tsrange('2026-12-14 10:30', '2026-12-14 11:30'))
B> insert into bookings values (3, 1, tsrange('2026-12-14 10:45', '2026-12-14 11:45'))
```

| 隔离级别 | 结果 |
| --- | --- |
| `REPEATABLE READ` | 两者都提交；1 号房间出现两条重叠的预订 |
| `SERIALIZABLE` | A 提交；B 失败，报错 `could not serialize access due to read/write dependencies among transactions` |

插入是一种写入，它可能与先前对“新行将出现的范围”的读取发生冲突，即使没有任何已存在的行被修改。SSI 正是这样在不锁住间隙的情况下处理幻读的。

## 7. 并发负载与正确性的代价

### 7.1 设置

这个负载在并发下维护值班规则。表 `doctors_bench(id, shift, on_call)` 每个班次有两位医生。一个事务随机选择一个班次，读取该班次在岗的医生，等待 2 ms 以模拟应用逻辑，然后：如果至少有两人在岗，就随机让其中一位离开；否则把该班次的两位医生都重新设为在岗（“新的一周”）。8 个客户端线程用 Python 3.13 和 psycopg 3.3 运行，每个运行 10 秒，每种策略运行三次，与数据库在同一台机器上（8 个 vCPU）。结束时统计没有任何医生在岗的班次数量。

策略：

- `rc`：`READ COMMITTED`，没有保护。
- `rr`：`REPEATABLE READ`（快照隔离）。
- `ser`：`SERIALIZABLE`（SSI）。
- `rc_for_update`：`READ COMMITTED`，用 `SELECT ... ORDER BY id FOR UPDATE` 锁住该班次的每一位医生。
- `rc_advisory`：`READ COMMITTED`，先获取 `pg_advisory_xact_lock(shift)`。

每次遇到 `40001` 或死锁错误，都会回滚，并在短暂的随机延迟之后重试整个事务。

### 7.2 使用规划器默认扫描时的结果

三次运行的中位数：

| 班次数 | 策略 | txn/s | 重试/s | p99 ms | 结束时存在 0 人在岗班次的运行 |
| --- | --- | --- | --- | --- | --- |
| 50 | rc | 3088 | 0 | 3.9 | 3 次中 2 次 |
| 50 | rr | 2676 | 250 | 7.9 | 3 次中 2 次 |
| 50 | ser | 421 | 599 | 709 | 3 次中 0 次 |
| 50 | rc_for_update | 2893 | 0 | 5.3 | 3 次中 0 次 |
| 50 | rc_advisory | 2704 | 0 | 5.7 | 3 次中 0 次 |
| 4 | rr | 1226 | 1224 | 40.0 | 3 次中 0 次 |
| 4 | ser | 423 | 583 | 691 | 3 次中 0 次 |
| 4 | rc_for_update | 1329 | 0 | 16.8 | 3 次中 0 次 |
| 1 | rr | 502 | 1133 | 191 | 3 次中 1 次 |
| 1 | ser | 424 | 593 | 692 | 3 次中 0 次 |
| 1 | rc_for_update | 413 | 0 | 28.6 | 3 次中 0 次 |

`READ COMMITTED` 在每种规模下都有运行违反了规则。`REPEATABLE READ` 在 50 个班次和 1 个班次时也违反了规则，并且当两个事务更新同一位医生的行时，在 `concurrent update` 失败上花费了大量重试。使用默认计划时，这张小表通过顺序扫描读取，因此无论有 50 个班次还是 1 个班次，`SERIALIZABLE` 都只跑到每秒约 420 个事务：每次扫描都锁住整张表，互不相关的班次也发生了冲突。

### 7.3 禁用顺序扫描后的结果

同样的负载，在工作线程会话中设置 `enable_seqscan = off`，使读取使用 `shift` 上的索引：

| 班次数 | 策略 | txn/s | 重试/s | p99 ms | 结束时存在 0 人在岗班次的运行 |
| --- | --- | --- | --- | --- | --- |
| 50 | rc | 3102 | 0 | 3.8 | 3 次中 2 次 |
| 50 | rr | 2625 | 247 | 8.2 | 3 次中 3 次 |
| 50 | ser | 2497 | 311 | 9.9 | 3 次中 0 次 |
| 50 | rc_for_update | 2835 | 0 | 5.6 | 3 次中 0 次 |
| 50 | rc_advisory | 2657 | 0 | 5.9 | 3 次中 0 次 |
| 4 | rc | 3130 | 0 | 3.7 | 3 次中 1 次 |
| 4 | rr | 1218 | 1217 | 38.8 | 3 次中 2 次 |
| 4 | ser | 1010 | 1263 | 54.5 | 3 次中 0 次 |
| 4 | rc_for_update | 1340 | 0 | 16.6 | 3 次中 0 次 |
| 4 | rc_advisory | 1285 | 0 | 17.1 | 3 次中 0 次 |
| 1 | rc | 3235 | 0 | 3.2 | 3 次中 0 次 |
| 1 | rr | 494 | 1133 | 193 | 3 次中 0 次 |
| 1 | ser | 416 | 574 | 722 | 3 次中 0 次 |
| 1 | rc_for_update | 409 | 0 | 28.6 | 3 次中 0 次 |
| 1 | rc_advisory | 400 | 0 | 23.9 | 3 次中 0 次 |

使用索引扫描时，SSI 在每一次运行中都守住了规则，而且吞吐量随相互独立的班次数量变化：50 个班次时约每秒 2,500 个事务，4 个班次时约 1,000，1 个班次时约 420。在 50 个班次时，它与 `FOR UPDATE` 相差约 12%（2,497 对 2,835 txn/s），比咨询锁低约 6%（2,657 txn/s）。只有一个班次时，所有正确的策略都收敛到每秒约 400 个事务，因为每个事务都触及同样的两行；区别在于延迟：加锁策略的 p99 约为 24–29 ms，而 SSI 约为 720 ms，因为重试会退避等待。

两点说明。第一，`enable_seqscan = off` 是演示用的开关，不是调优建议；在真实的模式中，同样的效果来自合适的索引和规划器统计信息。第二，运行结束时的检查可能漏掉后来被“新的一周”重置修复的违规，因此该列为零并不能证明运行期间没有发生过违规；而计数不为零的运行确实证明 `rc` 和 `rr` 发生了违规。

## 8. 替代方案与取舍

| 方案 | 如何防止写偏斜 | 代价与限制 |
| --- | --- | --- |
| `SERIALIZABLE`（SSI） | 检测危险结构并中止其中一个事务 | 应用需要重试；粗粒度谓词锁导致误判；簿记在提交后仍保留 |
| `SELECT ... FOR UPDATE` / `FOR SHARE` | 锁住决策所依赖的行 | 会阻塞；可能死锁；只有在要锁的行存在时才有效 |
| 物化冲突 | 增加一行来代表该条件（例如每个班次一行），每个依赖该条件的事务都更新它 | 把写偏斜转化为快照隔离能发现的写写冲突；需要模式和代码上的纪律 |
| 显式表锁 | `LOCK TABLE ... IN SHARE MODE` 或更强的锁 | 简单，但会阻塞该表的所有写者 |
| 声明式约束 | 排他约束，例如用于预订的 `EXCLUDE USING gist (room WITH =, during WITH &&)` | 数据库对每个写者都强制执行；只适用于约束能表达的条件 |
| 单语句更新 | 在最新行上求值的条件式 `UPDATE ... WHERE` | 适用于单行上的条件，不适用于跨行条件 |

在本机上，排他约束直接拒绝了一条重叠的预订：

```text
ERROR:  conflicting key value violates exclusion constraint "bookings_x_room_during_excl"
DETAIL:  Key (room, during)=(1, ["2026-12-14 10:45:00","2026-12-14 11:45:00")) conflicts with existing key
         (room, during)=(1, ["2026-12-14 10:30:00","2026-12-14 11:30:00")).
```

其他数据库的选择各不相同：

- **Oracle** 提供 `READ COMMITTED` 和 `SERIALIZABLE`；其文档把 `SERIALIZABLE` 描述为事务只能看到事务开始时已提交的修改，这就是快照隔离，并在无法串行化时报告 `ORA-08177`。
- **MySQL InnoDB** 默认使用 `REPEATABLE READ` 和一致性快照读，并对加锁读和更新使用间隙锁与 next-key 锁。它的 `SERIALIZABLE` 在关闭自动提交时把普通 `SELECT` 转换为 `SELECT ... FOR SHARE`，这是一种基于加锁的做法。
- **SQL Server** 提供 `SNAPSHOT`，它读取事务开始时的事务一致版本；以及基于锁的 `SERIALIZABLE`，它会一直持有范围锁直到事务完成。
- **CockroachDB** 默认使用 `SERIALIZABLE`，并以 SQLSTATE `40001` 报告重试错误。

## 9. 工程实践

### 9.1 正确地重试

- 把 `40001` 和 `40P01` 当作重试信号，并重试**整个**事务，包括其中的读取以及基于这些读取做出的应用决策。
- 在可串行化事务提交之前，不要相信它读到的结果，只读事务也一样，除非它是 `READ ONLY DEFERRABLE`。
- 把发送邮件或调用支付等副作用放在事务之外，或者让它们具备幂等性，因为事务仍可能在 `COMMIT` 时失败。
- 设置重试上限，并使用带抖动的退避，避免严重争用演变成重试风暴。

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

### 9.2 减少误判

- 确保较大表上的选择性查询使用索引，让谓词锁保持在元组或页级别。
- 只读事务要声明为 `READ ONLY`；对于可以等待安全快照的长时间报表，使用 `READ ONLY DEFERRABLE`。
- 让可串行化事务保持简短，不要让会话在事务中空闲。
- 如果负载下 `pg_locks` 中出现大量关系级 `SIReadLock`，检查执行计划和谓词锁内存设置。

### 9.3 按场景选择

- 约束能表达的规则，用约束。
- 规则跨越多个行或表、且应用能够重试时，使用 `SERIALIZABLE`。
- 不能接受重试、且要锁的行是已知的时，使用显式锁。
- 写成原子语句的简单单行更新，保留 `READ COMMITTED`。

## 10. 清单

- 已知每个事务的隔离级别，包括框架或连接池设置的默认值。
- 单行上的读-改-写要么是原子 `UPDATE`，要么使用 `SELECT ... FOR UPDATE`，要么在 `REPEATABLE READ` 或更高级别下运行并带有重试。
- 跨多行的规则由 `SERIALIZABLE`、显式锁、物化冲突或约束来保护。
- 所有 `40001` 和 `40P01` 错误都从事务开头重试，并设有上限和退避。
- 在可串行化事务提交之前，不发生任何外部副作用。
- 必须保持一致的只读报表使用 `READ ONLY`，在可以接受等待时加上 `DEFERRABLE`。
- 大表上可串行化查询的执行计划尽可能使用索引。
- 当串行化失败率异常偏高时，在 `pg_locks` 中检查谓词锁粒度。

## 总结

- 快照隔离为每个事务提供一致的快照，并用先提交者获胜规则解决写写冲突，但它不能防止写偏斜或只读异常。
- SSI 增加了对 rw 反依赖的追踪，当发现 Tout 先提交的危险结构 Tin →rw Tpivot →rw Tout 时中止一个事务；这个检查是保守的，因此可能中止本来可串行化的执行，但绝不会提交一个环。
- PostgreSQL 用不会阻塞的 SIREAD 锁实现这种追踪，粒度分为元组、页和关系；顺序扫描和锁提升会让锁变粗，从而导致误判。
- 在 PostgreSQL 17.12 上，`REPEATABLE READ` 让两位医生都离开了值班班次，并让一份报表漏掉了已关闭批次中的一张收据，而 `SERIALIZABLE` 在每种情况下都中止了其中一个事务；顺序扫描让两个互不相关的厅的预订发生冲突，加上索引后这个误判消失了。
- 在并发负载中，`SERIALIZABLE` 在每一次运行中都守住了值班规则；使用索引扫描时，它在 50 个班次下达到每秒约 2,500 个事务，而当顺序扫描锁住整张表时只有每秒约 420 个。
- 正确使用依赖于重试整个事务、把副作用放在事务之外，以及在更合适的地方选择约束或显式锁。

## 参考资料

- PostgreSQL 文档：[13.2 Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- PostgreSQL 文档：[13.5 Serialization Failure Handling](https://www.postgresql.org/docs/current/mvcc-serialization-failure-handling.html)
- PostgreSQL 文档：[SET TRANSACTION](https://www.postgresql.org/docs/current/sql-set-transaction.html)
- PostgreSQL 文档：[btree_gist](https://www.postgresql.org/docs/current/btree-gist.html)（排他约束）
- PostgreSQL wiki：[SSI](https://wiki.postgresql.org/wiki/SSI)
- PostgreSQL 源码：[`src/backend/storage/lmgr/predicate.c`](https://github.com/postgres/postgres/blob/REL_17_STABLE/src/backend/storage/lmgr/predicate.c)
- H. Berenson, P. Bernstein, J. Gray, J. Melton, E. O'Neil, P. O'Neil, [A Critique of ANSI SQL Isolation Levels](https://www.cs.umb.edu/~poneil/iso.pdf), SIGMOD 1995
- A. Fekete, D. Liarokapis, E. O'Neil, P. O'Neil, D. Shasha, [Making Snapshot Isolation Serializable](https://dl.acm.org/doi/10.1145/1071610.1071615), ACM TODS 30(2), 2005
- M. J. Cahill, U. Röhm, A. Fekete, [Serializable Isolation for Snapshot Databases](https://dl.acm.org/doi/10.1145/1620585.1620587), ACM TODS 34(4), 2009
- D. R. K. Ports, K. Grittner, [Serializable Snapshot Isolation in PostgreSQL](https://doi.org/10.14778/2367502.2367523), PVLDB 5(12), 2012; [arXiv:1208.4179](https://arxiv.org/abs/1208.4179)
- Oracle, [Data Concurrency and Consistency](https://docs.oracle.com/en/database/oracle/oracle-database/23/cncpt/data-concurrency-and-consistency.html)
- MySQL 8.4 参考手册：[Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- Microsoft, [SET TRANSACTION ISOLATION LEVEL (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-transaction-isolation-level-transact-sql)
- CockroachDB, [Transactions](https://www.cockroachlabs.com/docs/stable/transactions)
