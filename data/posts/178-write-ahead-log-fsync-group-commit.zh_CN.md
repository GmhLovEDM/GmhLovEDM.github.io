---
title: "深入预写日志：fsync、撕裂尾部、校验和与组提交，以及为什么一次持久化提交的代价就是一次磁盘刷写"
tag: architecture
description: 为什么数据库、Raft 存储和消息队列都要在确认写入之前先追加日志——预写规则与 ARIES 的思路；Linux 上 write()、fsync()、fdatasync() 和 O_DSYNC 到底保证什么（页缓存、磁盘写缓存、FUA 与 flush、目录项）；崩溃如何留下撕裂的尾部，长度加 CRC 的帧格式如何找到最后一条有效记录；为什么日志中间的校验失败和末尾的校验失败性质不同；组提交如何把每次提交一次刷写变成每批一次刷写（leader/follower 设计、commit_delay、MySQL binlog 的三个阶段）；synchronous_commit、innodb_flush_log_at_trx_commit 与 SQLite synchronous=NORMAL 分别放弃了什么；fsync 失败的语义（fsyncgate）；以及在 ext4 上可复现的 Python 实验：串行各种同步方式、1 到 64 个写入者的组提交扩展性，以及对截断、翻转、清零记录的恢复
date: "2026-12-03T12:40:00.000Z"
---

## 目标

几乎所有承诺“我说 OK 之后你的写入就是安全的”的系统，底层做的都是同一件事：把变更描述追加到**日志**里，强制日志落到稳定存储，然后才确认。PostgreSQL 叫它 WAL，MySQL InnoDB 有 redo log，SQLite 有 `-wal` 文件，etcd 和所有 Raft 实现都有 WAL，Kafka 的分区日志本身就是日志。数据文件、B 树和 memtable 可以延后重写，因为日志能把它们重建出来。

想法很简单，代价和故障模式却不简单：

- “持久化”的提交受限于一次**存储设备刷写**，而不是 CPU 或 `write()`。在云盘上这是一次网络往返；在没有掉电保护的消费级 SSD 上可能是几毫秒。
- `write()` 返回不代表数据能熬过断电。如果忽略错误，`fsync()` 返回有时也不代表。
- 在追加中途崩溃会留下**撕裂的尾部**。恢复程序只能依靠磁盘上的内容，逐字节判断日志到哪里结束。
- 因此单个客户端的吞吐上限是 `1 / 刷写延迟`，标准解法**组提交**用一点延迟换取大幅吞吐。
- 一些被广泛部署的配置（`synchronous_commit = off`、`innodb_flush_log_at_trx_commit = 2`、SQLite `synchronous = NORMAL`）刻意跳过刷写，弄清楚它们到底放弃了什么很重要。

本文依次讨论：

1. 预写规则，以及日志为什么只追加。
2. `write`、`fsync`、`fdatasync`、`O_DSYNC` 的保证，以及它们下面的各层。
3. 记录帧格式、撕裂尾部与校验和，附恢复实验。
4. 为什么每次提交一次刷写会限制吞吐，附实测。
5. 组提交：leader/follower 算法、真实数据库中的参数，以及扩展性实验。
6. 放宽持久性的模式，到底丢什么。
7. fsync 错误、目录项等陷阱。
8. 生产场景与检查清单。

实验是两个小型 Python 3.13.5 脚本，运行在 Linux 6.12 虚拟机上（8 vCPU，virtio 块设备上的 ext4，默认挂载选项）。记录体 100 字节，加 8 字节头（长度和 CRC-32，共 108 字节）。**这些数字只描述这块虚拟磁盘，它一次刷写大约 100 微秒；不是你的硬件的基准。**Python 的 GIL 也限制了绝对速率，重点是曲线的形状。下面的输出均复制自实际运行。

## 1. 预写规则

数据库的状态保存在很难原子更新的结构里：散落在文件各处的 B 树页、SSTable、内存哈希表。一次提交改了十个页，不能写十个随机页然后保证崩溃后要么全在要么全无。

**预写日志**规则由 ARIES 恢复论文（Mohan 等，ACM TODS 1992）形式化，内容是：

1. 描述某个变更的日志记录，必须在被修改的数据页写回原位置**之前**落到稳定存储。
2. 一个事务的所有日志记录，必须在该事务被报告为已提交**之前**落到稳定存储。

规则 2 让提交持久化；规则 1 让崩溃恢复成为可能，因为磁盘上任何一页要么是旧的，要么有日志记录能解释它。崩溃后，恢复从检查点开始重放日志（redo），ARIES 风格的系统还会回滚未提交的工作（undo）。

日志**只追加且顺序写**有现实原因：往一个文件末尾追加几百字节，只需要一次小写入和一次刷写；原地提交则需要许多随机写，还要想办法让它们原子。顺序追加对各种设备都友好，检查点让旧记录不再需要后，日志就可以截断。

同样的模式也出现在传统数据库之外：

- **Raft 和 Paxos** 要求节点在回复之前先持久化投票和日志条目，否则重启的节点可能推翻自己之前的回答，破坏安全性。etcd 文档建议监控 `etcd_disk_wal_fsync_duration_seconds`，并指出健康集群的 WAL fsync 第 99 百分位应低于 10 ms。
- **Kafka** 本身就是日志，但默认并不逐条刷盘；它依靠多个 broker 的副本获得持久性，把刷写交给操作系统（`flush.messages` 和 `flush.ms` 存在，但文档不推荐使用）。这是有意的选择：持久性来自多台机器内存里的多份拷贝，而不是一块磁盘。
- **LSM 引擎** 在 memtable 前放 WAL（见前面关于 LSM 树的文章）。丢掉 WAL 的尾部就意味着丢掉已确认的写入。

## 2. 系统调用到底承诺什么

一次提交的路径如下：

```text
应用缓冲区
   │ write()
   ▼
内核页缓存        ← 进程崩溃后仍在，断电 / 内核 panic 后丢失
   │ fsync() / fdatasync() / O_DSYNC
   ▼
文件系统日志 + 块层
   │ flush / FUA
   ▼
设备易失性写缓存  ← 断电丢失，除非设备有掉电保护
   │
   ▼
稳定介质
```

- `write()` 把字节拷贝进页缓存就返回。之后如果**进程**被杀，数据最终仍会落盘，因为页归内核所有。如果**机器**断电，则可能丢失。
- 按 POSIX，`fsync(fd)` 会阻塞到文件数据以及找到这些数据所需的元数据都传到存储设备。`fdatasync(fd)` 相同，但可以跳过读回数据不需要的元数据（例如时间戳）；文件**大小**的变化是需要的，所以在大多数文件系统上追加写仍会触发一次日志提交。Linux 手册页记录了这个区别。
- 用 `O_DSYNC` 打开，使每次 `write()` 的行为如同后面跟了 `fdatasync()`；`O_SYNC` 如同跟了 `fsync()`。它省一次系统调用，并让内核把写和刷合在一起，PostgreSQL 把它暴露为 `open_datasync`。
- 文件系统之下，块层会要求设备刷新易失缓存（`REQ_PREFLUSH`），和/或把写标记为**强制单元访问**（`REQ_FUA`）。如果设备谎报刷写完成，任何软件都无法补救。带电容的企业级 SSD 可以立刻确认刷写，因为它的缓存是安全的，这就是它们在这类负载上快得多的原因。
- 新建文件时，`fsync(fd)` **不保证**目录项持久。POSIX 和 Linux 手册都说，必须再对包含它的目录做 `fsync`。崩溃后新日志段消失，是经典 bug。

PostgreSQL 通过 `wal_sync_method` 让这个选择可配置（Linux 默认 `fdatasync`；另有 `open_datasync`、`fsync`、`fsync_writethrough`、`open_sync`），并自带一个命令行小工具用来在你的硬件上对比它们的耗时。

### 实验 1：串行提交，每次一次刷写

```python
def bench_serial(mode, n):
    flags = os.O_WRONLY | os.O_CREAT | os.O_TRUNC | (os.O_DSYNC if mode == "odsync" else 0)
    fd = os.open(path, flags)
    for i in range(n):
        os.write(fd, frame(i))              # 108 字节记录
        if mode == "fsync":     os.fsync(fd)
        elif mode == "fdatasync": os.fdatasync(fd)
    # mode "none"：只在最后做一次 fsync
```

在 ext4 卷上的结果：

```text
serial mode            commits/s   p50(us)   p99(us)
none                     365965       1.7      12.7
fdatasync                  8482     104.2     550.2
fsync                      8077     106.1     609.1
odsync                    10616      85.5     325.9
```

仔细解读：

- 不做每次提交的刷写，循环每秒约 36.6 万次追加，主要是 Python 自身开销。这是“只 write()”设计的上限，而且不持久。
- 任何每次提交的刷写都把它降到**每秒 8 到 10 千次提交**，每次约 100 微秒。单次刷写比写入贵约 60 倍。在这块盘上 `fdatasync` 与 `fsync` 只差约 5%；这一轮里 `O_DSYNC` 更快（再跑一轮是 7 648 次/秒，接近其他几种），所以我不会从一次运行里读出排名。请在真实设备上用 PostgreSQL 的 fsync 计时工具或你自己的负载去测。
- p99 是中位数的五到六倍：刷写延迟有明显的长尾，客户端感受到的就是长尾。

一个必须逐次等待刷写的单客户端永远超不过 `1 / 延迟`。刷写 100 µs 时是每秒 1 万次；网络卷 2 ms 时是每秒 500 次。

## 3. 帧格式、撕裂尾部与校验和

假设机器在追加一条 108 字节的记录时死掉。存储的保证以扇区（512 B 或 4 KiB）为单位，文件系统则以块为单位；一条记录可能跨两个扇区，文件系统也可能在数据块落盘前就已经扩展了文件大小。重启后，日志末尾可能是：

- **短记录**：字节数比头部承诺的少；
- **看起来完整但内容是垃圾的记录**：大小已扩展而数据块仍是零（某些文件系统和模式下会如此），或新旧扇区混合；
- 文件更早位置出现的**比特翻转**或潜在扇区错误。

所以每种 WAL 格式都使用**自描述记录**：长度（或固定大小）加上对载荷的校验和，有时还有序号或 salt，避免回收文件里的陈旧记录被当成新记录。PostgreSQL 的 WAL 记录带 CRC-32C 和前一条记录的指针；SQLite 的 WAL 帧带 salt 和累积校验和；etcd 的 WAL 记录带从前一条链起来的 CRC；RocksDB 和 LevelDB 的日志块对每个分片做 CRC。

恢复从头（或最近检查点）扫描，在第一条无法验证的记录处停止：

```python
def recover(path):
    good = off = 0; data = open(path, "rb").read()
    while off < len(data):
        if off + 8 > len(data): break                      # 头部不完整
        ln, crc = struct.unpack_from("<II", data, off)
        if ln != REC or off + 8 + ln > len(data): break    # 长度错误 / 记录体被撕裂
        if zlib.crc32(data[off+8:off+8+ln]) != crc: break  # 损坏或被清零
        off += 8 + ln; good += 1
    return good, off          # 然后把文件截断到 off 再继续追加
```

### 实验 2：从受损日志中恢复

我写了 1000 条记录（108 000 字节），并以不同方式破坏副本：

```text
intact          (1000, 108000, 108000, 'clean EOF')
cut mid-body    (999, 107892, 107950, 'short body (torn tail)')
cut mid-header  (999, 107892, 107895, 'short header')
cut at boundary (999, 107892, 107892, 'clean EOF')
bitflip rec500  (500, 54000, 108000, 'crc mismatch')
zeroed body700  (700, 75600, 108000, 'crc mismatch')
after SIGKILL, no fsync: (500, 54000, 54000, 'clean EOF')
```

（元组含义：保留的记录数、有效前缀字节数、文件大小、原因。）

这说明：

1. 在任意字节位置截断（记录体中间、头部中间）都能被检测到，并且恰好丢弃最后那条不完整的记录。这是良性的、预期内的崩溃结果，恢复步骤是在追加前**把文件截断到有效前缀**，这样新记录不会接在垃圾后面。
2. 清零的记录体（大小已扩展的情形）被 CRC 抓住。没有校验和的定长头部抓不住它。
3. 第 500 条记录中的一个比特翻转，会让朴素的扫描器停在 500，并**丢弃它之后 500 条有效记录**。这是日志恢复里最重要的设计决策：*尾部损坏*是崩溃的预期后果，可以静默裁掉；而*损坏之后还有有效数据*无法用撕裂写来解释，说明介质故障或 bug。谨慎的系统会区分二者。例如 RocksDB 的 `WALRecoveryMode` 选项从只容忍尾部损坏、到跳过损坏记录，再到绝对一致性（拒绝启动）。在中间静默截断可能悄悄丢掉已提交的事务，所以生产实现应当在失败点之后继续查找有效记录，如果存在，就停止并报告，而不是裁掉。
4. 最后一行是进程崩溃的情形：子进程只用 `write()` 写了 500 条记录，随后被 `SIGKILL` 杀死。500 条全部完好，因为页缓存比进程活得更久。这就是为什么许多“我试的时候从没丢过数据”的说法什么也证明不了：它们演练的是进程崩溃，不是断电。我没法对虚拟机断电，所以这个实验并没有演示未同步的数据在断电时会丢失；那是有文档记载的内核与设备行为，不是我在这里测出来的。

撕裂写也可能影响*数据页*本身，而不只是日志：如果一个 8 KiB 的页只写了一半，在损坏的基页上重做一条小的增量记录毫无意义。PostgreSQL 用 `full_page_writes` 解决，在检查点之后第一次修改某页时记录整页镜像；InnoDB 用双写缓冲（doublewrite buffer）。SQLite 和 LMDB 则以其他方式避免原地更新页（分别是回滚日志和写时复制）。

## 4. 为什么每次提交一次刷写会限制吞吐

由实验 1，单个串行流的算术是 `提交/秒 ≈ 1 / 刷写延迟`。如果每次提交都单独调用 `fsync` 并按全局顺序执行，许多独立客户端也帮不上忙，因为设备一次完成一个刷写；客户端越多，每个排队越久。

关键观察是：一次刷写覆盖**到目前为止写入文件的全部内容**。如果事务 A、B、C 在刷写开始前都已追加了各自的记录，一次刷写就能让三者都持久。持久性是按日志位置计的，不是按事务。这就是组提交的全部思想，文献中通常把它归功于 DeWitt 等人（SIGMOD 1984，面向内存数据库），Helland 等人在 1987 年做了进一步分析。

## 5. 组提交

### leader/follower 算法

```python
class GroupWAL:
    def __init__(self, path):
        self.fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC)
        self.cv = threading.Condition()
        self.next_lsn = 0; self.flushed = 0; self.syncing = False

    def commit(self, data):
        with self.cv:
            os.write(self.fd, data)          # 1. 持锁追加：确定日志顺序
            self.next_lsn += 1; my = self.next_lsn
            while self.flushed < my:         # 2. 等到我的记录持久
                if not self.syncing:         # 3. 没人在刷：我当 leader
                    self.syncing = True; upto = self.next_lsn
                    self.cv.release()
                    try: os.fdatasync(self.fd)   # 在锁外刷写；其他人继续追加
                    finally: self.cv.acquire()
                    self.flushed = upto; self.syncing = False
                    self.cv.notify_all()
                else:
                    self.cv.wait()           # 4. leader 正在刷；搭它的下一趟车
```

值得注意的性质：

- **刷写进行时追加仍在继续**，所以 leader 等设备的时候，下一批自然就积累起来了。没有定时器。批大小随负载自适应：空闲时每次提交单独刷（低延迟）；繁忙时批变大（高吞吐）。有时称为“自然”或机会式批处理。
- `upto` 在释放锁**之前**捕获，所以只有已经写入的记录被标记为持久。如果在刷写之后再取 `next_lsn`，就会确认刷写根本没覆盖的记录；这种差一错误是经典的组提交 bug。
- 记录在 leader 捕获 `upto` 之后才到达的 follower，需要再等一次刷写，所以一次提交最多可能等**两次**刷写时间。

PostgreSQL 的结构相同：后端把 WAL 记录插入共享缓冲区，需要刷提交记录时获取 `WALWriteLock`，写出并刷到已插入的最高位置，其记录已被覆盖的其他后端发现自己的 LSN 已经刷过。可选的 `commit_delay`（微秒）让 leader 在刷写前先睡一会儿以收集更多提交，但只有当至少有 `commit_siblings` 个其他活跃事务时才生效；文档提醒，只有在延迟窗口内有很多事务提交时它才有帮助，默认值 0 对多数系统是对的。

MySQL InnoDB 开启二进制日志时问题更难，因为要让 binlog 和引擎 redo log 保持一致（两阶段提交），它的 binlog 组提交把一次提交拆成 **flush**、**sync**、**commit** 三个阶段，每个阶段各有 leader 和队列，三步都能批处理。变量 `binlog_group_commit_sync_delay` 和 `binlog_group_commit_sync_no_delay_count` 用来调节等待。

### 实验 3：随并发写入者数量的扩展

使用上面的类，以 `fdatasync` 作为刷写，N 个线程尽快提交：

```text
group commit threads  commits/s   p50(us)   p99(us)  commits/fsync
                 1       8662     102.4     470.3     1.00
                 2      11231     115.9     709.3     1.33
                 4      15371     192.8    1012.3     2.13
                 8      22907     298.7     760.7     3.82
                16      23150     606.2    1415.0     6.45
                32      22633    1221.7    3359.3    11.03
                64      20895    2742.5    6611.6    20.21
```

（第二次运行在 16 到 64 线程时为 2.0 万到 2.1 万提交/秒，8 线程时是波动的 11 553，所以单个格子请按 ±30% 看待。）

解读：

- 从 1 个写入者到 8 个，吞吐从 8.7 k 升到 22.9 k 提交/秒，约 2.6 倍，同时共用一次 fsync 的提交数从 1.0 增长到 3.8。每秒刷写次数其实下降了：1 个写入者约 8.7 k，8 个约 6 k（22 907 / 3.82），64 个约 1 k（20 895 / 20.2），所以设备不再被刷写次数打满，只是每次刷写带的提交更多。
- 超过约 8 个写入者后，吞吐在这里**不再提升**，尽管批仍在增长（64 线程时每次 fsync 20 个提交）且刷写变少。瓶颈从刷写转移到这份 Python 实现：锁、GIL、108 字节的 `write()` 调用以及线程唤醒。原生实现还能走得更远，直到设备带宽或锁成为限制。
- **延迟为吞吐买单。**64 个写入者时 p50 为 2.7 ms，p99 为 6.6 ms，因为每次提交要等当前这次刷写，常常还要等下一次，再加调度延迟。在延迟 SLO 之下，应当限制并发（连接池大小、准入控制），而不是让队列无限增长，这与前面关于重试风暴的文章是同一个教训。
- 设备更慢时收益更大。如果一次刷写要 2 ms（网络挂载卷），单个客户端约为每秒 500 次提交，64 个写入者共享刷写可以达到几万，直到带宽或 CPU 成为限制。我没有在这里测量；这是同一模型的推论，请在你的存储上实测。

### 组提交与异步提交

组提交保持完整的持久性：没有客户端会在自己的记录刷写前收到 OK。它只改变刷写**何时**发生。下面的异步提交改变的是客户端**是否**等待。

## 6. 放宽持久性：到底丢什么

许多系统允许在刷写之前就确认。请清楚其确切约定：

| 设置 | 客户端何时收到 OK | 崩溃可能丢什么 | 损坏风险 |
| --- | --- | --- | --- |
| PostgreSQL `synchronous_commit = on`（默认） | 本地 WAL 刷写后（若配置了同步备库，还要备库刷写后） | 不丢已确认的 | 无 |
| PostgreSQL `synchronous_commit = off` | WAL 刷写前 | 最近的提交，按手册最多约 `wal_writer_delay`（默认 200 ms）的三倍 | 无；数据库是一致的，只是稍微落后 |
| PostgreSQL `fsync = off` | — | 任何内容 | **有**，手册说崩溃后集群可能无法恢复地损坏 |
| InnoDB `innodb_flush_log_at_trx_commit = 1` | 每次提交时 redo 刷写后 | 不丢已确认的 | 无 |
| InnoDB `= 2` | 写入操作系统缓存后，约每秒刷一次 | 若操作系统或机器崩溃，丢上次刷写以来的提交；仅 `mysqld` 崩溃则不丢 | 无 |
| InnoDB `= 0` | 日志约每秒写入并刷写一次 | 即使只是 `mysqld` 崩溃，也最多丢约一秒的提交 | 无 |
| SQLite WAL 且 `synchronous = NORMAL` | WAL 在检查点时而非每次提交时刷写 | 断电后丢最近的事务（文档说数据库保持一致） | 无 |
| SQLite `synchronous = FULL` | 每次提交时刷 WAL | 不丢已确认的 | 无 |

重要的区别是**丢失与损坏**。`synchronous_commit = off` 与 InnoDB 的 `2` 保持日志顺序和校验和：恢复出来的状态是历史上某个更早的一致前缀，用户可能发现最后一秒的订单没了，但数据库没有损坏。这对点击流、指标或缓存通常可以接受，对支付则不行，因为客户端已经告诉别人成功了。彻底关掉 `fsync` 会去掉日志与数据页之间的顺序保证，只适用于可丢弃的数据，例如可以重做的初始批量导入。

在有复制的系统里，持久的那份拷贝可以在另一台机器上：PostgreSQL 的 `synchronous_commit = remote_write` 或 `remote_apply`、Raft 的多数派确认、Kafka 的 `acks=all` 配合 `min.insync.replicas`。这时能否扛住一台机器磁盘的丢失，取决于副本不会同时故障（同一机架、同一电源、同一个 bug）。如果**整个**集群可能同时重启，复制并不能免去刷写，这也是共识实现在投票前仍然要 fsync 的原因。

## 7. fsync 错误、目录与其他陷阱

- **fsync 可能失败，而且失败可能被吞掉。**2018 年 PostgreSQL 开发者发现（“fsyncgate”）：回写失败后，Linux 可能把脏页标记为干净，于是重试的 `fsync` 成功了，数据却没写下去。PostgreSQL 从 12 版本起（以及旧分支的修复中），默认把数据文件 fsync 失败当作致命错误（PANIC）；`data_sync_retry` 设置存在，但默认关闭。ATC 2020 论文《Can Applications Recover from fsync Failures?》（Rebello 等）研究了文件系统和应用在这类错误之后的行为。规则：`fsync` 出错后，文件内容未知；不要重试并继续。崩溃、重启，然后从日志恢复。
- **检查每个返回值**，包括 `close()` 和目录的 `fsync`。把写错误推迟到 close 才报告的缓冲 I/O 库，是错误消失的常见地点。
- **目录。**创建、重命名或删除日志段后，对目录做 `fsync`。原子替换文件需要：写临时文件 → `fsync(临时文件)` → `rename` → `fsync(目录)`。
- **没有刷写就没有写入顺序保证。**Pillai 等人（OSDI 2014）研究了文件系统如何重排应用的写入，发现许多应用依赖的顺序（例如对未同步文件做原子重命名，或追加在数据块之前就变得可见）没有任何常见文件系统承诺。Dan Luu 的《Files are hard》是易读的总结。
- **虚拟磁盘与云盘**：刷写是否真正到达稳定介质，取决于虚拟机监控器的缓存模式和存储服务。请到云厂商文档里确认保证，而不是相信快得可疑的基准，例如机械盘上每秒 10 万次 fsync。
- **预分配并复用日志文件**避免每次追加都改元数据，使 `fdatasync` 的工作更少；PostgreSQL 因此回收 WAL 段。被回收的文件需要记录标识（LSN、salt 或记录内部的段号），这样上一次使用遗留的字节不会被当作新数据重放。
- **直接 I/O（`O_DIRECT`）**绕过页缓存，但它本身不是持久性保证；设备缓存仍需要刷写。
- **日志截断**：只删除早于检查点、并且早于备库、副本或归档仍需要的日志段，否则落后的从库只能从头重建（PostgreSQL 的复制槽和 `wal_keep_size` 就是为此）。

## 8. 生产场景

**迁到云盘后提交延迟飙升。**刷写的 p50 从微秒变成毫秒。单连接吞吐成比例下降，组提交只在高并发下才能掩盖。先看真实的刷写直方图（`etcd_disk_wal_fsync_duration_seconds`、开启 `track_wal_io_timing` 后 `pg_stat_wal` 的写和同步耗时、InnoDB 的 `Innodb_os_log_fsyncs`），再在这几种方案里选：给日志用本地 NVMe、应用层批处理，或对特定事务接受异步提交。PostgreSQL 允许**按事务**设置 `synchronous_commit`，支付保持开启，分析事件关闭。

**写入密集的服务每个请求一个连接，数据库空闲而吞吐很低。**延迟被刷写主导，并发太低无法形成批。更多并发写入者，或更少但更大的事务（每次提交多行插入），都能提高吞吐。客户端批处理比指望服务端分组更可靠地降低每行的刷写次数。

**etcd 或 Raft 存储变慢，leader 不断更换。**心跳和日志追加共用磁盘；fdatasync 慢会让 leader 错过选举超时。解药是更快的存储（并让其他 I/O 远离该设备），而不是更大的超时。

**恢复因日志中间的校验错误而拒绝启动。**这就是实验 2 的情形（第 500 条翻转）。不要为了让它启动就删掉尾部。先与副本或备份对照；损坏之后的日志可能是已提交事务的唯一拷贝。

**为新服务选择持久性模式。**先写下损失预算，用时间（“最多可丢 200 ms 已确认的写入”）或副本数（“已确认的写入在 3 台机器上”）表示，再选机制：本地刷写、多数派复制，或二者兼用。演练恢复路径时，既要杀进程，**也**要真正断电重启或使用磁盘故障注入工具（dm-flakey、`dm-log-writes`、CrashMonkey 类工具），因为上面的杀进程实验说明它发现不了缺失的刷写。

## 检查清单

- 只有在记录的日志位置已刷写之后才确认，除非你明确选择了异步提交并记录了丢失窗口。
- 每条记录都带长度和校验和；对回收的文件加序号或 salt。
- 恢复：扫描，在第一条无效记录处停止，区分尾部损坏与中间损坏，再在追加前截断。
- 组提交：释放锁之前捕获刷写边界；刷写期间继续批处理；除非实测有益，否则不要加延迟定时器。
- 写入后 `fsync` 文件，创建、重命名、删除文件后 `fsync` 目录；任何 fsync 错误对该文件都视为致命。
- 在真实设备、真实文件系统和挂载选项下测量刷写延迟（p50 和 p99）；不要相信来自不同存储的基准。
- 按延迟目标限制并发；负载下组提交会增加延迟。
- 除 `kill -9` 外，还要用真实断电或故障注入工具演练崩溃。

## 总结

- 预写规则（先日志后数据，先日志后确认）让系统用一次顺序追加就能持久化多页更新；ARIES 将它形式化，几乎所有数据库、共识存储和消息系统都使用某种变体。
- `write()` 只到页缓存，它能熬过进程崩溃（这里 `SIGKILL` 后 500 条全在），熬不过断电。持久性需要 `fsync`、`fdatasync` 或 `O_DSYNC`，以及遵守刷写的设备；新文件还需要目录 `fsync`。
- 在这块 ext4 虚拟磁盘上，一次刷写约 100 µs，把追加循环从约 36.6 万次/秒降到 8 到 10 千次提交/秒。串行提交吞吐受 `1 / 刷写延迟` 限制。
- 崩溃会留下撕裂的尾部。长度加 CRC 的帧格式检测到了任意字节处的截断、清零的记录体和比特翻转；恢复保留有效前缀。失败之后还有有效记录，说明不是撕裂写，应当停止恢复而不是裁剪。
- 组提交让一次刷写覆盖多次提交。实验中，写入者从 1 个增加到 8 个，吞吐从 8.7 k 升到 22.9 k 提交/秒（每次 fsync 3.8 个提交），随后因 Python 实现成为瓶颈而持平，同时 64 个写入者时 p99 延迟从 0.5 ms 升到 6.6 ms。
- `synchronous_commit = off`、InnoDB 的 `innodb_flush_log_at_trx_commit = 2`、SQLite 的 `synchronous = NORMAL` 等放宽模式丢的是有界的最近后缀，而不是一致性；`fsync = off` 则有损坏风险。
- fsync 失败必须对该文件视为致命，因为重试可能报告成功却没有写入（fsyncgate）。

## 参考资料

- C. Mohan, D. Haderle, B. Lindsay, H. Pirahesh, P. Schwarz, [ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging](https://dl.acm.org/doi/10.1145/128765.128770), ACM TODS 17(1), 1992
- D. DeWitt, R. Katz, F. Olken, L. Shapiro, M. Stonebraker, D. Wood, *Implementation Techniques for Main Memory Database Systems*, SIGMOD 1984（组提交）
- T. S. Pillai et al., [All File Systems Are Not Created Equal: On the Complexity of Crafting Crash-Consistent Applications](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/pillai), OSDI 2014
- A. Rebello et al., [Can Applications Recover from fsync Failures?](https://www.usenix.org/conference/atc20/presentation/rebello), USENIX ATC 2020
- Dan Luu, [Files are hard](https://danluu.com/file-consistency/)
- PostgreSQL 文档：[Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/current/wal.html)、[WAL Configuration](https://www.postgresql.org/docs/current/wal-configuration.html)、[Asynchronous Commit](https://www.postgresql.org/docs/current/wal-async-commit.html)、[Write Ahead Log settings](https://www.postgresql.org/docs/current/runtime-config-wal.html)（`wal_sync_method`、`commit_delay`、`commit_siblings`、`synchronous_commit`、`full_page_writes`），以及 [Error Handling](https://www.postgresql.org/docs/current/runtime-config-error-handling.html) 中的 `data_sync_retry`
- PostgreSQL hackers 邮件列表，“PostgreSQL's handling of fsync() errors is unsafe and risks data loss at least on XFS”（2018，即 fsyncgate 讨论串）
- MySQL 参考手册：[InnoDB redo log](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log.html)、`innodb_flush_log_at_trx_commit`、[binary log group commit](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html)（`binlog_group_commit_sync_delay`）
- SQLite：[Write-Ahead Logging](https://www.sqlite.org/wal.html)、[PRAGMA synchronous](https://www.sqlite.org/pragma.html#pragma_synchronous)、[Atomic Commit In SQLite](https://www.sqlite.org/atomiccommit.html)
- Linux man-pages：[fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html)、[open(2)](https://man7.org/linux/man-pages/man2/open.2.html)（`O_SYNC`、`O_DSYNC`）；Linux 内核文档 [Block layer: explicit volatile write cache control](https://www.kernel.org/doc/html/v6.12/block/writeback_cache_control.html)
- etcd 文档：[Hardware recommendations](https://etcd.io/docs/v3.5/op-guide/hardware/) 与 [Monitoring](https://etcd.io/docs/v3.5/op-guide/monitoring/)
- RocksDB wiki：[Write Ahead Log](https://github.com/facebook/rocksdb/wiki/Write-Ahead-Log-%28WAL%29) 与 [WAL Recovery Modes](https://github.com/facebook/rocksdb/wiki/WAL-Recovery-Modes)
- Apache Kafka 文档：[Persistence and flushing](https://kafka.apache.org/documentation/#persistence)
