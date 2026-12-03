---
title: "Write-Ahead Logs in Depth: fsync, Torn Tails, Checksums and Group Commit, and Why a Durable Commit Costs One Disk Flush"
tag: architecture
description: Why databases, Raft stores and message brokers all append to a log before they acknowledge a write — the write-ahead rule and the ARIES idea behind it; what write(), fsync(), fdatasync() and O_DSYNC actually guarantee on Linux (page cache, disk write cache, FUA and flush, directory entries); how a crash leaves a torn tail and how length-plus-CRC framing finds the last good record; why a checksum failure in the middle of a log is different from one at the end; how group commit turns one flush per commit into one flush per batch (leader/follower design, commit_delay, MySQL binlog stages); what synchronous_commit, innodb_flush_log_at_trx_commit and SQLite synchronous=NORMAL trade away; fsync failure semantics (fsyncgate); and reproducible Python experiments on ext4 measuring serial sync modes, group commit scaling from 1 to 64 writers, and recovery from truncated, flipped and zeroed records
date: "2026-12-03T12:40:00.000Z"
---

## Goal

Almost every system that promises "your write is safe once I say OK" does the same thing underneath: it appends a description of the change to a **log**, forces that log to stable storage, and only then acknowledges. PostgreSQL calls it the WAL, MySQL InnoDB has the redo log, SQLite has its `-wal` file, etcd and every Raft implementation have a WAL, Kafka has the partition log itself. The data files, B-trees and memtables can be rewritten lazily because the log can rebuild them.

The idea is simple. The costs and the failure modes are not:

- A "durable" commit is bounded by one **flush of the storage device**, not by CPU or by `write()`. On a cloud volume that is a network round trip; on a consumer SSD without power-loss protection it can be milliseconds.
- `write()` returning does not mean the data survives a power cut. Neither, always, does `fsync()` returning, if you ignore its error.
- A crash in the middle of an append leaves a **torn tail**. Recovery has to decide, byte by byte, where the log ends, using only what is on disk.
- Throughput per client is therefore limited to `1 / flush latency`, and the standard fix, **group commit**, trades a little latency for large throughput.
- Several widely deployed settings (`synchronous_commit = off`, `innodb_flush_log_at_trx_commit = 2`, SQLite `synchronous = NORMAL`) deliberately skip the flush, and it matters exactly what they give up.

This article covers:

1. The write-ahead rule and why logs are append-only.
2. What `write`, `fsync`, `fdatasync` and `O_DSYNC` guarantee, and the layers below them.
3. Record framing, torn tails and checksums, with a recovery experiment.
4. Why one flush per commit caps throughput, measured.
5. Group commit: the leader/follower algorithm, the knobs in real databases, and a scaling experiment.
6. Relaxed durability modes and what exactly is lost.
7. fsync errors, directory entries and other traps.
8. Production scenarios and a checklist.

The experiments are two small Python 3.13.5 scripts run on a Linux 6.12 virtual machine (8 vCPUs, ext4 on a virtio block device, default mount options). Records are 100-byte bodies with an 8-byte header (length and CRC-32, 108 bytes in total). **The numbers describe this particular virtual disk, whose flush costs roughly 100 microseconds; they are not a benchmark of your hardware.** Python's GIL also caps the absolute rate; the shape of the curves is the point. Output shown is copied from those runs.

## 1. The write-ahead rule

A database keeps its state in structures that are expensive to update atomically: B-tree pages scattered across a file, SSTables, in-memory hash maps. A commit that touched ten pages cannot write ten random pages and promise that either all or none survive a crash.

The **write-ahead logging** rule, formalised in the ARIES recovery paper (Mohan et al., ACM TODS 1992), says:

1. A log record describing a change must reach stable storage **before** the changed data page is written to its home location.
2. All log records of a transaction must reach stable storage **before** the transaction is reported as committed.

Rule 2 is what makes commits durable; rule 1 is what makes crash recovery possible, because any page on disk is either old or has a log record that explains it. After a crash, recovery replays the log from a checkpoint (redo), and in ARIES-style systems also undoes uncommitted work.

The log is **append-only and sequential** for a practical reason: appending a few hundred bytes to the end of one file needs one small write and one flush, whereas committing in place needs many random writes and a way to make them atomic. Sequential appends are also friendly to every kind of device, and the log can be truncated as soon as checkpoints make old records unnecessary.

The same pattern shows up outside classic databases:

- **Raft and Paxos** require a node to persist its vote and the log entries before replying, otherwise a restarted node can contradict its earlier answers and break safety. etcd's documentation recommends watching `etcd_disk_wal_fsync_duration_seconds` and says the 99th percentile of WAL fsync should be below 10 ms for a healthy cluster.
- **Kafka** is a log, but by default it does not flush every message; it relies on replication across brokers for durability and leaves flushing to the OS (`flush.messages` and `flush.ms` exist but are discouraged by the documentation). That is a deliberate choice: durability comes from several copies in memory of several machines, not from one disk.
- **LSM engines** put a WAL in front of the memtable (see the earlier article on LSM trees). Losing the WAL's tail means losing acknowledged writes.

## 2. What the system calls actually promise

A commit path looks like this:

```text
application buffer
   │ write()
   ▼
kernel page cache        ← survives process crash, lost on power failure / kernel panic
   │ fsync() / fdatasync() / O_DSYNC
   ▼
filesystem journal + block layer
   │ flush / FUA
   ▼
device volatile write cache  ← lost on power failure unless it has power-loss protection
   │
   ▼
stable media
```

- `write()` copies bytes into the page cache and returns. If the **process** is killed afterwards, the data still reaches disk eventually, because the kernel owns the pages. If the **machine** loses power, it may not.
- `fsync(fd)` blocks until the file's data and the metadata needed to find it have been transferred to the storage device, according to POSIX. `fdatasync(fd)` is the same but may skip metadata that is not needed to read the data back, such as timestamps; a changed file **size** is needed, so appending still forces a journal commit in most filesystems. On Linux the manual page documents this difference.
- Opening with `O_DSYNC` makes each `write()` behave as if followed by `fdatasync()`; `O_SYNC` as if followed by `fsync()`. It saves one system call and lets the kernel combine write and flush, which PostgreSQL exposes as `open_datasync`.
- Below the filesystem, the block layer asks the device to flush its volatile cache (`REQ_PREFLUSH`) and/or marks the write **force unit access** (`REQ_FUA`). If a device lies about flushing, no software can recover. Enterprise SSDs with capacitors can acknowledge a flush immediately because their cache is safe, which is why they are so much faster for this workload.
- On the first creation of a file, `fsync(fd)` does **not** guarantee that the *directory entry* is durable. The POSIX and Linux manuals say you must also `fsync` the containing directory. A new log segment that disappears after a crash is a classic bug.

PostgreSQL makes the choice configurable through `wal_sync_method` (`fdatasync` is the Linux default; `open_datasync`, `fsync`, `fsync_writethrough` and `open_sync` exist) and ships a small command-line tool for timing each method on your hardware.

### Experiment 1: serial commits, one flush each

```python
def bench_serial(mode, n):
    flags = os.O_WRONLY | os.O_CREAT | os.O_TRUNC | (os.O_DSYNC if mode == "odsync" else 0)
    fd = os.open(path, flags)
    for i in range(n):
        os.write(fd, frame(i))              # 108-byte record
        if mode == "fsync":     os.fsync(fd)
        elif mode == "fdatasync": os.fdatasync(fd)
    # mode "none": a single fsync at the very end
```

Result on the ext4 volume:

```text
serial mode            commits/s   p50(us)   p99(us)
none                     365965       1.7      12.7
fdatasync                  8482     104.2     550.2
fsync                      8077     106.1     609.1
odsync                    10616      85.5     325.9
```

Reading this carefully:

- Without per-commit flushes the loop does about 366 000 appends per second, which is mostly Python overhead. That is the upper bound a "just write()" design gives you, and it is not durable.
- Any per-commit flush drops it to **8-10 thousand commits per second**, around 100 microseconds each. The flush is roughly 60 times more expensive than the write. On this disk, `fdatasync` and `fsync` differ by about 5%; `O_DSYNC` was faster in this run (a second run gave 7 648 commits/s for it, close to the others), so I would not read a ranking into one pass. Use PostgreSQL's fsync timing tool or your own workload on the real device.
- The p99 is five to six times the median: flush latency has a heavy tail, and the tail is what your clients feel.

A single client that must wait for each flush can never exceed `1 / latency`. With a flush at 100 µs that is 10 000 per second; with a 2 ms network volume it is 500 per second.

## 3. Framing, torn tails and checksums

Suppose the machine dies while a 108-byte record is being appended. Storage guarantees are in units of sectors (512 B or 4 KiB) or, for filesystems, blocks; a record can straddle two of them, and the file system may have extended the file size before the data blocks reached the disk. After the restart, the log can end in:

- a **short record**: fewer bytes than the header promised;
- a **complete-looking record with garbage**: size extended, data blocks still zero (some filesystems and modes behave this way), or a mix of old and new sectors;
- a **bit flip** or latent sector error somewhere earlier in the file.

So every WAL format uses **self-describing records**: a length (or a fixed size) plus a checksum over the payload, sometimes also a sequence number or a salt so that stale records from a recycled file are not mistaken for new ones. PostgreSQL's WAL records carry a CRC-32C and the previous-record pointer; SQLite's WAL frames carry salts and a cumulative checksum; etcd's WAL record carries a CRC chained from the previous record; RocksDB and LevelDB log blocks use a CRC per fragment.

Recovery scans from the start (or the last checkpoint) and stops at the first record that does not verify:

```python
def recover(path):
    good = off = 0; data = open(path, "rb").read()
    while off < len(data):
        if off + 8 > len(data): break                      # short header
        ln, crc = struct.unpack_from("<II", data, off)
        if ln != REC or off + 8 + ln > len(data): break    # bad length / torn body
        if zlib.crc32(data[off+8:off+8+ln]) != crc: break  # corrupted or zero-filled
        off += 8 + ln; good += 1
    return good, off          # then truncate the file to `off` and resume appending
```

### Experiment 2: recovery from damaged logs

I wrote 1000 records (108 000 bytes) and damaged copies in different ways:

```text
intact          (1000, 108000, 108000, 'clean EOF')
cut mid-body    (999, 107892, 107950, 'short body (torn tail)')
cut mid-header  (999, 107892, 107895, 'short header')
cut at boundary (999, 107892, 107892, 'clean EOF')
bitflip rec500  (500, 54000, 108000, 'crc mismatch')
zeroed body700  (700, 75600, 108000, 'crc mismatch')
after SIGKILL, no fsync: (500, 54000, 54000, 'clean EOF')
```

(The tuple is records kept, valid prefix length in bytes, file size, reason.)

What this shows:

1. Truncations at any byte position (mid-body, mid-header) are detected and exactly the last partial record is dropped. That is the benign, expected crash outcome, and the recovery step is to **truncate the file at the valid prefix** before appending, so new records never follow garbage.
2. A zero-filled body, the extended-size case, is caught by the CRC. A fixed-length header with no checksum would not catch it.
3. A single flipped bit in record 500 makes a naive scanner stop at 500 and **discard 500 valid records after it**. This is the most important design decision in log recovery: *corruption at the tail* is an expected consequence of a crash and can be silently trimmed, but *corruption followed by valid data* is not explainable by a torn write and indicates media failure or a bug. Careful systems distinguish them. For example, the RocksDB `WALRecoveryMode` options range from tolerating only tail corruption to skipping corrupted records; absolute consistency refuses to start. Silently truncating in the middle can quietly lose committed transactions, so a production implementation should look for valid records after the failure point and, if there are any, stop and report instead of trimming.
4. The last row is the process-crash case: a child wrote 500 records with `write()` only and was killed with `SIGKILL`. All 500 are intact, because the page cache outlived the process. This is why many "it never lost data when I tried it" claims prove nothing: they exercised process crashes, not power failures. I could not cut power to the VM, so this experiment does not demonstrate that unsynced data is lost on power failure; that is documented kernel and device behavior, not something I measured here.

A torn write can also affect the *data pages* themselves, not just the log: if an 8 KiB page is half written, redo of a small delta record on a corrupted base is meaningless. PostgreSQL addresses this with `full_page_writes`, logging an entire page image the first time a page is modified after a checkpoint; InnoDB uses a doublewrite buffer. SQLite and LMDB avoid in-place page updates in other ways (a rollback journal, and copy-on-write respectively).

## 4. Why one flush per commit caps throughput

From Experiment 1, the arithmetic is `commits/s ≈ 1 / (flush latency)` for a single serial stream. Many independent clients do not help if each commit calls `fsync` separately in a global order, because the device completes flushes one at a time; the more clients, the longer each waits in the queue.

The key observation is that a flush covers **everything written to the file so far**. If transactions A, B and C each append their record before a flush starts, one flush makes all three durable. Durability is per log position, not per transaction. That is the entire idea of group commit, usually credited in the literature to DeWitt et al. (SIGMOD 1984) for main-memory databases and analysed further by Helland et al. in 1987.

## 5. Group commit

### The leader/follower algorithm

```python
class GroupWAL:
    def __init__(self, path):
        self.fd = os.open(path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC)
        self.cv = threading.Condition()
        self.next_lsn = 0; self.flushed = 0; self.syncing = False

    def commit(self, data):
        with self.cv:
            os.write(self.fd, data)          # 1. append under the lock: defines log order
            self.next_lsn += 1; my = self.next_lsn
            while self.flushed < my:         # 2. wait until my record is durable
                if not self.syncing:         # 3. nobody is flushing: I become leader
                    self.syncing = True; upto = self.next_lsn
                    self.cv.release()
                    try: os.fdatasync(self.fd)   # flush OUTSIDE the lock; others keep appending
                    finally: self.cv.acquire()
                    self.flushed = upto; self.syncing = False
                    self.cv.notify_all()
                else:
                    self.cv.wait()           # 4. a leader is flushing; ride its next flush
```

Properties worth noticing:

- **Appends continue while a flush is in progress**, so while the leader waits for the device, the next batch accumulates naturally. There is no timer. Batch size adapts to load: when idle, every commit flushes alone (low latency); when busy, batches grow (high throughput). This is sometimes called "natural" or opportunistic batching.
- `upto` is captured **before** releasing the lock, so only records already written are marked durable. Marking `next_lsn` after the flush would acknowledge records the flush never covered; this exact off-by-one is a classic group commit bug.
- A follower whose record arrived after the leader captured `upto` has to wait for a second flush, so a commit can wait for up to **two** flush times.

PostgreSQL has the same structure: backends insert WAL records into shared buffers, and when a backend needs its commit flushed it takes `WALWriteLock`, writes and flushes everything up to the highest inserted position, so others whose records were covered find their LSN already flushed. The optional `commit_delay` (microseconds) makes the leader sleep before flushing to collect more commits, but only if at least `commit_siblings` other transactions are active; the documentation warns that it only helps when many transactions commit within the delay and that the default of zero is right for most systems.

MySQL InnoDB with the binary log has the harder problem of keeping the binlog and the engine's redo log consistent (two-phase commit), and its binlog group commit splits a commit into **flush**, **sync** and **commit** stages, each with its own leader and queue, so that all three steps are batched. The variables `binlog_group_commit_sync_delay` and `binlog_group_commit_sync_no_delay_count` tune the wait.

### Experiment 3: scaling with concurrent writers

The class above, `fdatasync` as the flush, with N threads committing as fast as possible:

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

(A second run gave 20 000–21 000 commits/s at 16–64 threads and a noisy 11 553 at 8 threads, so treat individual cells as ±30%.)

Interpretation:

- Going from 1 to 8 writers raised throughput from 8.7 k to 22.9 k commits/s, about 2.6 times, while the number of commits sharing each fsync grew from 1.0 to 3.8. Flushes per second actually fell, from 8.7 k at one writer to about 6 k at eight (22 907 / 3.82) and about 1 k at 64 (20 895 / 20.2), so the device is no longer saturated by flush count; each flush just carries more commits.
- Beyond about 8 writers throughput **stops improving** here, even though batches keep growing (20 commits per fsync at 64 threads) and flushes become rarer. The limit moved from the flush to this Python implementation: the lock, the GIL, 108-byte `write()` calls and thread wake-ups. A native implementation would continue further, until the device's bandwidth or the lock becomes the limit.
- **Latency pays for throughput.** At 64 writers p50 is 2.7 ms and p99 6.6 ms, because each commit waits for the current flush plus often the next one, plus scheduling delay. Throughput per client is `1/latency`; the system total is clients divided by latency. Group commit lets total throughput rise while per-commit latency does as well. Under a latency SLO you limit concurrency (connection pool size, admission control) rather than letting queues grow, which is the same lesson as in the earlier article on retry storms.
- With a slower device the gain is larger. If a flush took 2 ms (a network-attached volume), a single client would get ~500 commits/s and 64 writers sharing flushes could reach tens of thousands, until bandwidth or CPU limits. I did not measure that here; it follows from the same model, and you should measure on your storage.

### Group commit versus asynchronous commit

Group commit keeps full durability: no client is told OK before its record is flushed. It only changes **when** the flush happens. Asynchronous commit, below, changes **whether** the client waits.

## 6. Relaxed durability: what exactly is lost

Many systems let you acknowledge before the flush. Know the exact contract:

| Setting | When the client gets OK | What a crash can lose | Corruption risk |
| --- | --- | --- | --- |
| PostgreSQL `synchronous_commit = on` (default) | after local WAL flush (and standby flush if synchronous standbys are configured) | nothing acknowledged | none |
| PostgreSQL `synchronous_commit = off` | before WAL flush | the most recent commits, up to about three times `wal_writer_delay` (default 200 ms) according to the manual | none; the database is consistent, just slightly behind |
| PostgreSQL `fsync = off` | — | anything; | **yes**, the manual says the cluster may be unrecoverably corrupted after a crash |
| InnoDB `innodb_flush_log_at_trx_commit = 1` | after redo flush at each commit | nothing acknowledged | none |
| InnoDB `= 2` | after write to OS cache, flushed about once per second | commits since the last flush if the OS or machine crashes; a `mysqld` crash alone loses nothing | none |
| InnoDB `= 0` | log written and flushed about once per second | up to about a second of commits even on a `mysqld` crash | none |
| SQLite WAL with `synchronous = NORMAL` | WAL is flushed at checkpoints, not each commit | recent transactions after power loss (the documentation says the database stays consistent) | none |
| SQLite `synchronous = FULL` | WAL flushed at each commit | nothing acknowledged | none |

The important distinction is **loss versus corruption**. `synchronous_commit = off` and InnoDB `2` preserve the log ordering and checksums: the recovered state is some earlier consistent prefix of history, so a user may find that their last second of orders vanished but the database is not damaged. That is often acceptable for click streams, metrics or caches, and unacceptable for payments, because the client has already told someone it succeeded. Turning off `fsync` outright removes the ordering guarantee between the log and data pages, and is only for throw-away data such as an initial bulk load you can redo.

In replicated systems the durable copy can be on another machine: PostgreSQL's `synchronous_commit = remote_write` or `remote_apply`, Raft quorum acknowledgement, Kafka `acks=all` with `min.insync.replicas`. Surviving the loss of one machine's disk then depends on the replicas not all failing together (same rack, same power, same bug). Replication does not remove the need for the flush if the *whole* group can restart at once, which is why consensus implementations still fsync before voting.

## 7. fsync errors, directories and other traps

- **fsync can fail, and the failure can be lost.** In 2018 PostgreSQL developers discovered ("fsyncgate") that after a failed writeback Linux could mark the dirty pages clean, so a retried `fsync` succeeded without having written the data. PostgreSQL, since version 12 and in back-branches, treats a failed fsync of data files as fatal (PANIC) by default; the `data_sync_retry` setting exists but defaults to off. The ATC 2020 paper "Can Applications Recover from fsync Failures?" (Rebello et al.) studies how filesystems and applications behave after such errors. Rule: after an `fsync` error, the file's contents are unknown; do not retry and continue. Crash, restart and recover from the log.
- **Check every return value**, including `close()` and the `fsync` of the directory. Buffered I/O libraries that delay write errors until close are the usual place errors vanish.
- **Directories.** After creating, renaming or deleting log segments, `fsync` the directory. Atomic file replacement needs write temp file → `fsync(temp)` → `rename` → `fsync(directory)`.
- **Write ordering is not guaranteed without a flush.** Pillai et al. (OSDI 2014) examined how filesystems reorder application writes and found many applications that depend on orderings (such as an atomic rename of an unsynced file, or an append that becomes visible before the data blocks) that no common filesystem promises. Dan Luu's "Files are hard" is a readable summary.
- **Virtual disks and cloud volumes**: whether a flush reaches stable media depends on the hypervisor cache mode and the storage service. Verify the guarantee in your provider's documentation rather than trusting a benchmark that is suspiciously fast, such as 100 000 fsyncs/s on a spinning disk.
- **Pre-allocating and reusing log files** avoids metadata changes on each append so `fdatasync` has less to do; PostgreSQL recycles WAL segments for this reason. A recycled file needs record identifiers (LSN, salt, or a segment number inside records) so leftover bytes from a previous use are never replayed as new data.
- **Direct I/O (`O_DIRECT`)** skips the page cache but is not itself a durability guarantee; you still need a flush for the device cache.
- **Log truncation**: only delete log segments older than the checkpoint, and older than what standbys, replicas or archiving still need, or a lagging follower will have to be rebuilt from scratch (PostgreSQL's replication slots and `wal_keep_size` address this).

## 8. Production scenarios

**Commit latency spiked after moving to a cloud volume.** The p50 of the flush went from microseconds to milliseconds. Per-connection throughput fell proportionally, and group commit hid it only at high concurrency. Look at the actual flush histogram (`etcd_disk_wal_fsync_duration_seconds`, `pg_stat_wal` write and sync times when `track_wal_io_timing` is on, InnoDB `Innodb_os_log_fsyncs`), then decide among a local NVMe for the log, batching at the application, or accepting async commit for specific transactions. PostgreSQL lets you set `synchronous_commit` **per transaction**, so you can keep it on for payments and off for analytics events.

**A write-heavy service uses one connection per request and sees low throughput while the database is idle.** Latency is dominated by the flush, and concurrency is too low to batch. More concurrent writers, or fewer, larger transactions (many inserts per commit), raise throughput. Batching client-side lowers flush count per row more reliably than hoping for server-side grouping.

**etcd or a Raft store becomes slow and leaders keep changing.** Heartbeats and log appends share the disk; a slow fdatasync makes the leader miss election timeouts. The cure is faster storage (and keeping other I/O off that device), not a bigger timeout.

**Recovery refuses to start with a checksum error in the middle of the log.** This is the case from Experiment 2 (flip in record 500). Do not delete the tail to make it start. First compare with a replica or backup; the log may be the only copy of committed transactions after the damage.

**Choosing a durability mode for a new service.** Write down the loss budget in time ("we may lose up to 200 ms of acknowledged writes") or in copies ("an acknowledged write is on 3 machines"), then pick the mechanism: local flush, quorum replication or both. Exercise the recovery path by killing processes **and** by power-cycling or using a disk-fault tool (dm-flakey, `dm-log-writes`, CrashMonkey-style tools), because the process-kill experiment above shows that it cannot detect missing flushes.

## Checklist

- Acknowledge only after the record's log position is flushed, unless you have explicitly chosen async commit and documented the loss window.
- Frame every record with length and checksum; add a sequence or salt for recycled files.
- Recovery: scan, stop at the first invalid record, distinguish tail damage from mid-log damage, then truncate before appending.
- Group commit: capture the flush horizon before releasing the lock; batch while flushing; do not add a delay timer unless measurements show it helps.
- `fsync` the file after writes and the directory after creating, renaming or deleting files; treat any fsync error as fatal for that file.
- Measure flush latency (p50 and p99) on the real device with the real filesystem and mount options; do not trust a benchmark from different storage.
- Cap concurrency to your latency target; group commit raises latency under load.
- Exercise crashes with real power-loss or fault-injection tools in addition to `kill -9`.

## Summary

- The write-ahead rule (log before data, log before acknowledgement) lets systems make multi-page updates durable with a single sequential append; ARIES formalised it and nearly every database, consensus store and broker uses a variant.
- `write()` only reaches the page cache, which survives a process crash (500 of 500 records after `SIGKILL` here) but not power loss. Durability needs `fsync`, `fdatasync` or `O_DSYNC` and a device that honors flushes; new files also need a directory `fsync`.
- On this ext4 virtual disk a flush cost about 100 µs, cutting an append loop from about 366 000/s to 8-10 000 commits/s. Serial commit throughput is bounded by `1 / flush latency`.
- A crash leaves a torn tail. Length-plus-CRC framing detected truncation at any byte, a zero-filled body and a bit flip; recovery keeps the valid prefix. A failure followed by valid records is not a torn write and should stop recovery rather than be trimmed.
- Group commit makes one flush cover many commits. In the experiment, throughput rose from 8.7 k to 22.9 k commits/s going from 1 to 8 writers (3.8 commits per fsync), then flattened as the Python implementation became the limit, while p99 latency rose from 0.5 ms to 6.6 ms at 64 writers.
- Relaxed modes such as `synchronous_commit = off`, InnoDB `innodb_flush_log_at_trx_commit = 2` and SQLite `synchronous = NORMAL` lose a bounded recent suffix, not consistency; `fsync = off` risks corruption.
- fsync failures must be treated as fatal for the file, since retrying may report success without writing (fsyncgate).

## References

- C. Mohan, D. Haderle, B. Lindsay, H. Pirahesh, P. Schwarz, [ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging](https://dl.acm.org/doi/10.1145/128765.128770), ACM TODS 17(1), 1992
- D. DeWitt, R. Katz, F. Olken, L. Shapiro, M. Stonebraker, D. Wood, *Implementation Techniques for Main Memory Database Systems*, SIGMOD 1984 (group commit)
- T. S. Pillai et al., [All File Systems Are Not Created Equal: On the Complexity of Crafting Crash-Consistent Applications](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/pillai), OSDI 2014
- A. Rebello et al., [Can Applications Recover from fsync Failures?](https://www.usenix.org/conference/atc20/presentation/rebello), USENIX ATC 2020
- Dan Luu, [Files are hard](https://danluu.com/file-consistency/)
- PostgreSQL documentation: [Reliability and the Write-Ahead Log](https://www.postgresql.org/docs/current/wal.html), [WAL Configuration](https://www.postgresql.org/docs/current/wal-configuration.html), [Asynchronous Commit](https://www.postgresql.org/docs/current/wal-async-commit.html), [Write Ahead Log settings](https://www.postgresql.org/docs/current/runtime-config-wal.html) (`wal_sync_method`, `commit_delay`, `commit_siblings`, `synchronous_commit`, `full_page_writes`) and `data_sync_retry` in [Error Handling](https://www.postgresql.org/docs/current/runtime-config-error-handling.html)
- PostgreSQL hackers list, "PostgreSQL's handling of fsync() errors is unsafe and risks data loss at least on XFS" (2018, the fsyncgate thread)
- MySQL Reference Manual: [InnoDB redo log](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log.html), `innodb_flush_log_at_trx_commit`, [binary log group commit](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html) (`binlog_group_commit_sync_delay`)
- SQLite: [Write-Ahead Logging](https://www.sqlite.org/wal.html), [PRAGMA synchronous](https://www.sqlite.org/pragma.html#pragma_synchronous), [Atomic Commit In SQLite](https://www.sqlite.org/atomiccommit.html)
- Linux man-pages: [fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html), [open(2)](https://man7.org/linux/man-pages/man2/open.2.html) (`O_SYNC`, `O_DSYNC`); Linux kernel documentation, [Block layer: explicit volatile write cache control](https://www.kernel.org/doc/html/v6.12/block/writeback_cache_control.html)
- etcd documentation: [Hardware recommendations](https://etcd.io/docs/v3.5/op-guide/hardware/) and [Metrics](https://etcd.io/docs/v3.5/op-guide/monitoring/)
- RocksDB wiki: [Write Ahead Log](https://github.com/facebook/rocksdb/wiki/Write-Ahead-Log-%28WAL%29) and [WAL Recovery Modes](https://github.com/facebook/rocksdb/wiki/WAL-Recovery-Modes)
- Apache Kafka documentation: [Persistence and flushing](https://kafka.apache.org/documentation/#persistence)
