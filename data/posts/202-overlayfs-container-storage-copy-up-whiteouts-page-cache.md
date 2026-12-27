---
title: "OverlayFS and Container Storage Internals: Union Mounts, Copy-Up, Whiteouts, Page Cache Sharing, Inode Semantics and Ephemeral Storage"
tag: devops
description: "How Linux OverlayFS actually powers container filesystems under containerd and Kubernetes: lowerdir, upperdir, workdir and why atomic renames require the same backing filesystem; file-level copy-up, why chmod -R inflates image layers and how metacopy defers data copies; 0/0 character-device whiteouts, opaque directories, redirect_dir and hardlink index semantics; how containers share Linux page cache across identical lower inodes and how copy-up breaks that sharing; xino inode numbering, open-FD divergence and volatile mounts; containerd snapshotters, Kubernetes ephemeral-storage eviction and XFS project quotas; comparing OverlayFS with EROFS, composefs, ZFS/Btrfs and DeviceMapper; plus ENOSPC diagnostics and a production checklist"
date: "2026-12-27T12:31:15.890Z"
---

## Goal

Every container appears to own a private root filesystem, yet a single Linux node can launch hundreds of containers from gigabyte-sized images in a fraction of a second without duplicating gigabytes of disk blocks. That illusion is provided by **OverlayFS**, the Linux kernel's union filesystem and the default storage backend for containerd, CRI-O and Docker (`overlay2`).

Because OverlayFS presents a POSIX-like directory tree, it is easy to assume it behaves identically to ext4 or XFS. In production, the differences surface in surprising ways:

- Running `chown -R` or `chmod -R` on a large directory inside a `Dockerfile` or entrypoint script suddenly doubles image size and stalls container startup.
- Writing a single byte to a 500 MiB file from the base image causes an unexpected I/O pause.
- A Pod hits `ENOSPC` even though `df -h` reports tens of gigabytes free.
- Renaming a directory inherited from a base image fails with `EXDEV` (Invalid cross-device link).
- Two processes reading and writing the same path observe different contents after the first write.

This article traces how OverlayFS works inside the Linux VFS, how container runtimes and Kubernetes wire it up, how it compares to block-level copy-on-write filesystems and newer read-only image formats such as EROFS and composefs, and how to diagnose and prevent common production failures.

---

## 1. Union Mount Architecture: `lowerdir`, `upperdir`, `workdir` and `merged`

OverlayFS does not manage disk blocks directly. It is a **stackable filesystem** that sits in the Linux Virtual File System (VFS) layer and combines directories from one or more underlying filesystems (typically ext4 or XFS) into a single unified view.

A standard OverlayFS mount takes four paths:

```bash
mount -t overlay overlay \
  -o lowerdir=/layers/layer2:/layers/layer1:/layers/base,upperdir=/containers/c1/upper,workdir=/containers/c1/work \
  /containers/c1/merged
```

| Component | Mutability | Role |
|---|---|---|
| **`lowerdir`** | Read-only | One or more colon-separated directories representing image layers. Precedence runs **left to right**: `layer2` overrides `layer1`, which overrides `base`. Linux supports stacking many lower layers (commonly up to 128 in container runtimes). |
| **`upperdir`** | Read-write | A single writable directory holding every file created, modified or deleted by the running container. |
| **`workdir`** | Internal (read-write) | An empty directory on the **exact same backing filesystem** as `upperdir`. OverlayFS stages files here during copy-up before atomically moving them into `upperdir`. |
| **`merged`** | Unified mount point | The directory presented as the container's root filesystem (`/`). |

### VFS Lookup Order

When a process inside the container resolves `/etc/app/config.yaml`, OverlayFS walks the stack from top to bottom:

```
Container process: open("/etc/app/config.yaml", O_RDONLY)
        |
        v
  [ merged view ]
        |
        +--> 1. Check upperdir/etc/app/config.yaml
        |        - Found regular file?  -> open upper inode directly
        |        - Found whiteout?      -> return ENOENT (stop search)
        |        - Not found?           -> continue down
        v
        +--> 2. Check lowerdir[0] (/layers/layer2/etc/app/config.yaml)
        |        - Found regular file?  -> open lower inode directly
        |        - Found whiteout?      -> return ENOENT (stop search)
        |        - Parent dir opaque?   -> stop search
        v
        +--> 3. Check lowerdir[1] ... lowerdir[N]
                 - First match wins; otherwise ENOENT
```

Directories are **merged** across layers: listing `/etc/app` combines entries from `upperdir` and every `lowerdir` (deduplicating by name, filtering out whiteouts, and stopping at any opaque directory). Regular files are **not** merged: the highest layer containing a filename completely shadows any file of the same name below it.

### Why `workdir` Must Share the Backing Filesystem with `upperdir`

During a copy-up (Section 2), OverlayFS copies a file from a lower layer into `workdir`, replicates its permissions, ownership, timestamps and extended attributes, calls `fsync` if required, and then performs an in-filesystem `rename(2)` into `upperdir`. Because `rename(2)` within a single filesystem is atomic, a power loss or kernel crash can never expose a half-copied file in `upperdir`. If `workdir` lived on a different mount, `rename(2)` would fail with `EXDEV`, which is why the kernel rejects mounts where `upperdir` and `workdir` reside on different filesystems.

### The `d_type` Requirement on the Backing Filesystem

OverlayFS relies on the `d_type` field returned by `readdir` / `getdents64` to distinguish whiteout character devices and directories without issuing an extra `stat` for every entry. On ext4 this is enabled by default (`filetype`). On XFS, older formatting tools defaulted to `ftype=0`, which breaks whiteout detection and causes silent corruption or mount rejection. Always verify `ftype=1` on XFS nodes:

```bash
xfs_info /var/lib/containerd | grep ftype
# Expected: naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
```

---

## 2. Read, Write and Copy-Up Mechanics

Understanding OverlayFS performance comes down to one fundamental fact: **OverlayFS performs file-level copy-on-write, not block-level copy-on-write.**

### Read Path: Zero Copy

Opening a file that exists only in a `lowerdir` with `O_RDONLY` does not copy anything. OverlayFS resolves the path to the lower dentry and returns a file object backed directly by the lower inode. Subsequent `read(2)` and `mmap(2)` calls execute at native backing-filesystem speed with no extra data copies.

### Write Path: Full-File Copy-Up

The moment a process opens a lower-only file with `O_WRONLY`, `O_RDWR`, or `O_APPEND` — or mutates its metadata via `chmod`, `chown`, `utimensat`, `setxattr`, or `truncate` — the kernel triggers **copy-up** before the syscall returns:

1. **Parent directory chain**: OverlayFS ensures every ancestor directory of the target path exists in `upperdir`.
2. **Stage in `workdir`**: It creates a temporary file inside `workdir`, copies the **entire contents** of the lower file into it, and duplicates ownership, mode bits, timestamps and extended attributes.
3. **Atomic move**: It renames the staged file from `workdir` into its final path under `upperdir`.
4. **Mutation**: Only then does the original `open`, `write`, or `chmod` proceed against the new upper inode.

The cost is proportional to the **total file size**, not the size of the edit. Appending 20 bytes to a 1 GiB log or SQLite database stored in a lower layer copies all 1 GiB into `upperdir` synchronously on `open()`. Once the file is in `upperdir`, all subsequent writes hit the upper inode directly with no further copy-up.

### Why `chmod -R` and `chown -R` Blow Up Images and Startup Times

A classic container anti-pattern is:

```dockerfile
FROM node:22-slim
COPY --from=builder /app /app
RUN chown -R 1000:1000 /app
```

Because `COPY` and `RUN` create separate image layers, every file under `/app` lives in a read-only lower layer when `RUN chown -R` executes. Without metadata-only copy-up, `chown` copies every single file in `/app` into the new layer just to change UID/GID metadata — doubling the image size on disk and across the network.

The fix in a `Dockerfile` is to set ownership at copy time so no copy-up occurs:

```dockerfile
COPY --chown=1000:1000 --from=builder /app /app
```

### Metadata-Only Copy-Up (`metacopy=on`)

Linux 4.19 introduced the `metacopy=on` mount option (enabled by default in modern containerd configurations when the kernel supports it). With `metacopy=on`:

- Metadata-only operations (`chmod`, `chown`, `utimensat`, `setxattr`) create an **empty** sparse file in `upperdir` with the new metadata and attach the extended attribute `trusted.overlay.metacopy` (plus `trusted.overlay.origin` pointing to the lower file).
- Reading the file reads metadata from `upperdir` and data blocks from `lowerdir`.
- Full data copy-up is deferred until the file is actually opened for data modification.

Trade-offs of `metacopy=on`:

- **Pros**: `chown -R` / `chmod -R` on large trees becomes nearly instantaneous and consumes minimal disk space in `upperdir`.
- **Cons**: Not compatible with NFS export (`nfs_export=on`), and older container image differ implementations that inspect `upperdir` naively must be `metacopy`-aware so they do not archive empty files as zero-byte regular files.

### Observing Copy-Up Directly

You can observe OverlayFS copy-up and inode transitions on any Linux host:

```bash
mkdir -p /tmp/ovl/{lower,upper,work,merged}
dd if=/dev/zero of=/tmp/ovl/lower/blob.bin bs=1M count=10 status=none

mount -t overlay overlay \
  -o lowerdir=/tmp/ovl/lower,upperdir=/tmp/ovl/upper,workdir=/tmp/ovl/work \
  /tmp/ovl/merged

# Before write: upper is empty, merged points to lower inode
stat -c "ino=%i size=%s" /tmp/ovl/merged/blob.bin
ls -la /tmp/ovl/upper

# Append 1 byte -> triggers full 10 MiB copy-up into upper
printf "x" >> /tmp/ovl/merged/blob.bin

# After write: upper holds a full 10 MiB + 1 byte copy
du -sh /tmp/ovl/upper/blob.bin
stat -c "ino=%i size=%s" /tmp/ovl/merged/blob.bin
```

---

## 3. Deletions, Renames, Whiteouts and Opaque Directories

Because `lowerdir` is strictly read-only, OverlayFS cannot unlink files from lower layers. Instead, it records deletions in `upperdir` using special filesystem markers.

### Whiteouts: Character Device `0/0`

When a container deletes `/etc/app/legacy.conf` that exists in a lower layer, OverlayFS creates a **whiteout** at `upperdir/etc/app/legacy.conf`: a character device with major number `0` and minor number `0` (`mknod c 0 0`).

```bash
ls -l /tmp/ovl/upper/legacy.conf
# c--------- 1 root root 0, 0 Dec 27 12:00 /tmp/ovl/upper/legacy.conf
```

When a VFS lookup encounters a `0/0` character device in a layer, OverlayFS hides any lower entry with the same name and returns `ENOENT`.

Note the distinction between **on-disk OverlayFS whiteouts** and **OCI image tar whiteouts**:

| Representation | File deletion | Directory replacement (opaque) |
|---|---|---|
| **OverlayFS on disk** | Character device `0/0` at `upperdir/<path>` | Directory in `upperdir` with xattr `trusted.overlay.opaque="y"` |
| **OCI Image Layer (`.tar`)** | Empty file named `.wh.<filename>` | Empty file named `.wh..wh..opq` inside the directory |

When `containerd` unpacks an OCI image layer, its differ translates `.wh.*` tar entries into OverlayFS `0/0` whiteouts and `trusted.overlay.opaque` xattrs; when committing a container layer back to an OCI tar, it translates them in reverse.

### Opaque Directories

Suppose a container runs `rm -rf /var/cache/pkg && mkdir /var/cache/pkg`. Creating individual whiteouts for thousands of deleted files would be slow and wasteful. Instead, OverlayFS creates a fresh directory at `upperdir/var/cache/pkg` and sets the extended attribute:

```
trusted.overlay.opaque = "y"
```

Any lookup or `readdir` stops at that upper directory and ignores all lower layers beneath `/var/cache/pkg`.

### Directory Renames and `redirect_dir`

Renaming a regular file from a lower layer simply copies it up to the new path and leaves a whiteout at the old path. Renaming a **merged directory** (a directory present in a lower layer) is much harder: copying up an entire directory tree recursively could move gigabytes during a single `rename(2)` syscall.

- **Default (`redirect_dir=off`)**: OverlayFS refuses to rename a lower/merged directory and returns `EXDEV`. Programs like `mv` handle `EXDEV` by falling back to recursive copy-and-delete, while applications calling `rename(2)` directly (such as `dpkg`, `rpm`, or build tools) may fail unexpectedly.
- **With `redirect_dir=on`**: OverlayFS creates an empty upper directory at the destination, sets `trusted.overlay.redirect="<old-path>"` on it, and leaves a whiteout at the old path. Lookups in the renamed directory transparently follow the redirect to the lower directory without copying its contents.

### Hardlinks and `index=on`

If a lower layer contains two hardlinks `/a` and `/b` pointing to the same inode, copying up `/a` normally creates a brand-new upper inode, silently **breaking the hardlink** so mutations to `/a` are no longer visible through `/b`.

Enabling `index=on` solves this by maintaining an index directory inside `workdir/index` keyed by the lower file's file handle (`trusted.overlay.origin`). When `/a` is copied up, OverlayFS records an index entry; when `/b` is later accessed or modified, OverlayFS resolves it through the index to the same upper inode, preserving hardlink semantics at the cost of a small lookup overhead and stricter mount compatibility requirements.

---

## 4. Page Cache Sharing, Inode Numbers and VFS Quirks

### Page Cache Sharing Across Containers

One of the largest memory savings in Linux container density comes from how OverlayFS interacts with the kernel **page cache**.

The Linux page cache is indexed by `(inode, page_offset)`. When 50 containers on the same node run from the same base image (for example, `python:3.12-slim` or `debian:bookworm-slim`), their OverlayFS mounts all point their `lowerdir` at the **exact same unpacked snapshot directories** on the host filesystem.

- For read-only files (the Python interpreter binary, `libc.so.6`, shared libraries, static assets), every container opens the **same lower inode**.
- Therefore, the kernel keeps **one copy** of those pages in RAM and maps them into all 50 containers' page tables.
- The moment a container triggers copy-up on a file, OverlayFS allocates a **new inode** in that container's `upperdir`. From that point on, that container's pages are cached under the new upper inode and are no longer shared with any other container.

This is why keeping container root filesystems read-only (`readOnlyRootFilesystem: true`) and avoiding unnecessary in-place modifications to shared binaries directly reduces node RAM consumption as well as disk I/O.

### Inode Numbering and `xino`

POSIX applications (such as `tar`, `find`, `rsync`, or language runtimes) expect every file on a single mount to have a unique `(st_dev, st_ino)` pair that remains stable across opens.

Because OverlayFS merges multiple backing filesystems (each with its own inode number space), two unrelated files in different layers can share the same underlying `st_ino`. Worse, when a file is copied up from `lowerdir` to `upperdir`, its underlying inode changes.

Linux addresses this with `xino=on` (extended inode numbers, enabled automatically when the backing filesystem uses 32-bit inodes on a 64-bit kernel):

- OverlayFS reserves the high bits of the 64-bit `st_ino` to encode a **layer ID** and places the underlying inode number in the low bits.
- Combined with `trusted.overlay.origin`, a copied-up file can continue reporting its original lower `st_ino`, keeping `st_dev` and `st_ino` consistent across the mount.

### Open File Descriptor Divergence

A subtle POSIX deviation occurs when two processes access the same lower file concurrently:

1. Process A opens `/etc/app/state.json` with `O_RDONLY` — it receives a file descriptor pointing to the **lower inode**.
2. Process B opens `/etc/app/state.json` with `O_WRONLY` — OverlayFS copies the file up and gives Process B a file descriptor pointing to the **new upper inode**.
3. Process B writes new data and flushes.
4. Process A calls `pread()` on its existing file descriptor and **still reads the old lower inode**, never seeing Process B's writes unless Process A re-opens the path!

Applications that rely on concurrent readers keeping an open FD while another process mutates the file (for instance, certain embedded key-value stores or append-only WAL files) break if those files start in a lower layer. Placing mutable state on a mounted volume avoids this completely.

### `volatile` Mounts for Ephemeral Workloads

Linux 5.10 added the `volatile` mount option for OverlayFS. When enabled, OverlayFS **skips all `fsync`, `fdatasync`, and `syncfs` calls** against the upper filesystem.

- **Use case**: Short-lived CI build containers or disposable workers whose entire upperdir is discarded if the host crashes anyway. Package managers like `dpkg` and `apt` issue hundreds of `fsync` calls; mounting with `volatile` can cut build times dramatically.
- **Constraint**: Once mounted `volatile`, OverlayFS creates an `incompat/volatile` marker in `workdir`. The kernel refuses to remount that upperdir cleanly after a crash because data integrity is not guaranteed.

---

## 5. How containerd, Docker and Kubernetes Wire OverlayFS

### containerd OverlayFS Snapshotter Layout

In a modern Kubernetes node running `containerd`, image layers and container writable layers are managed by the **overlayfs snapshotter** under:

```
/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/
├── metadata.db                # BoltDB tracking snapshot parent/child chains
└── snapshots/
    ├── 101/fs/                # Committed (read-only) image layer 0 (base)
    ├── 102/fs/                # Committed (read-only) image layer 1
    ├── 103/fs/                # Committed (read-only) image layer 2
    └── 205/                   # Active (read-write) container snapshot
        ├── fs/                # upperdir for container
        └── work/              # workdir for container
```

When a container starts, `containerd` walks the parent chain in `metadata.db` (`205 -> 103 -> 102 -> 101`) and builds the mount options:

- `lowerdir=snapshots/103/fs:snapshots/102/fs:snapshots/101/fs`
- `upperdir=snapshots/205/fs`
- `workdir=snapshots/205/work`

When the container exits and is removed, `containerd` unmounts the merged view and deletes `snapshots/205/`. The committed lower snapshots remain untouched and shared across every other container using those layers.

### Rootfs vs Volumes: Why Databases Never Belong on OverlayFS

A container's OverlayFS mount only covers paths that are **not** shadowed by another mount. Bind mounts, Kubernetes `emptyDir`, `tmpfs`, and CSI persistent volumes bypass OverlayFS completely and talk directly to their underlying filesystem (ext4, XFS, NVMe, EBS, etc.):

```
/                  -> OverlayFS (lowerdir + upperdir)   [copy-up, extra VFS lookup]
/var/lib/postgresql -> CSI PV (ext4/XFS directly)       [native I/O, no copy-up]
/tmp               -> emptyDir (host ext4/XFS or tmpfs) [native I/O, no copy-up]
```

Running write-heavy databases, message brokers or high-throughput caches on the container rootfs triggers copy-up storms, inode divergence on open FDs, and double-buffering overhead. Always mount mutable data directories on a dedicated volume.

### Kubernetes Ephemeral Storage Accounting and XFS Project Quotas

A container's writable layer (`upperdir`), container logs (`/var/log/pods`), and disk-backed `emptyDir` volumes all count toward **Kubernetes ephemeral storage** (`resources.requests.ephemeral-storage` and `resources.limits.ephemeral-storage`).

How kubelet enforces limits depends on the node filesystem configuration:

1. **Default scanning (no filesystem quota)**: Kubelet periodically runs a directory walk (similar to `du`) over container writable layers and `emptyDir` paths. If a Pod exceeds `limits.ephemeral-storage`, kubelet evicts the Pod. Because scanning is periodic, a fast-writing container can fill the node's disk between scan intervals and trigger node-wide `DiskPressure` eviction before kubelet catches it.
2. **XFS Project Quotas (`pquota`)**: When `/var/lib/containerd` resides on an XFS filesystem mounted with `pquota` (and `LocalStorageCapacityIsolationFSQuotaMonitoring` is enabled in kubelet), the kernel enforces per-directory project quotas in real time. A runaway container immediately receives `ENOSPC` once its `upperdir` hits its quota — protecting neighboring Pods on the same node from disk exhaustion.

```yaml
resources:
  requests:
    ephemeral-storage: "1Gi"
  limits:
    ephemeral-storage: "4Gi"
```

---

## 6. Storage Backends Compared: OverlayFS, EROFS + composefs, ZFS/Btrfs and DeviceMapper

OverlayFS is the default because it is simple, fast for reads and built into every modern Linux kernel, but it is not the only model. As container fleets scale and supply-chain security tightens, newer read-only image formats have emerged alongside traditional block-level CoW filesystems.

| Storage Model | CoW Granularity | Page Cache Sharing | `chmod -R` Amplification | Runtime Integrity (`fs-verity`) | Primary Trade-offs |
|---|---|---|---|---|---|
| **OverlayFS (ext4/XFS)** | File-level | Yes (shared lower inodes) | High without `metacopy`; low with `metacopy=on` | No (unpacked files on writable host FS) | Best general-purpose default; unpacks tar layers into millions of host inodes |
| **EROFS + OverlayFS** (containerd EROFS snapshotter) | Read-only EROFS lower + file-level upper | Yes (shared EROFS image pages) | Low with `metacopy=on` | Supported via image digests / fs-verity | Eliminates unpacked tar inode explosion; native compression and direct file-backed kernel mounts |
| **composefs + OverlayFS** | Read-only EROFS metadata + content-addressed objects + writable upper | Yes (deduplicated across **different** images by content hash) | Low with `metacopy=on` | Strong (`fs-verity` verified per file at read time) | Requires Linux 6.6+ data-only OverlayFS lower layers; strong defense against host-layer tampering |
| **ZFS / Btrfs** | Block / extent-level | Limited (varies by clone/ARC implementation) | Low (only metadata blocks change) | Checksums (ZFS/Btrfs native) | Great for write-heavy mutable layers; higher memory overhead (ZFS ARC) and operational complexity |
| **DeviceMapper (thin-pool)** | Block-level (64 KiB+ chunks) | **No** (each container gets its own block device) | Low | No | Deprecated in Docker; poor memory density because identical files are cached separately per container |

### Why EROFS and composefs Are Gaining Adoption

Standard OverlayFS requires `containerd` to **unpack every OCI layer tar** into ordinary files on the host filesystem. On a node running dozens of large AI/ML or Node.js/Python images, unpacking creates millions of host inodes, fragments metadata, and allows a compromised host process to silently modify an unpacked layer file without changing its image digest.

**composefs** (and containerd's **EROFS snapshotter**) changes the lower-layer architecture while keeping OverlayFS for the writable upper layer:

1. Image metadata (directory tree, permissions, xattrs) is stored in a compact, immutable **EROFS** image.
2. File contents live in a content-addressed object store protected by Linux **`fs-verity`** (Merkle-tree verification enforced by the kernel on every page read).
3. Using Linux 6.6+ **data-only lower layers** (`lowerdir+=/erofs-meta,datadir+=/object-store`) with `metacopy=on` and `verity=require`, OverlayFS resolves paths from the EROFS superblock, fetches verified data pages from the content-addressed store, and directs container writes to a normal `upperdir`.

The result is cross-image file-level deduplication, shared page cache even between unrelated images that bundle identical libraries, far fewer host inodes, and kernel-enforced tamper detection.

---

## 7. Production Failure Modes, Diagnostics and Checklist

### Failure Mode 1: `ENOSPC` When `df -h` Shows Plenty of Free Space

When a container throws `No space left on device` despite free gigabytes in `df -h`, check three distinct causes in order:

1. **Inode exhaustion**: Unpacked images with hundreds of thousands of tiny files (for example, `node_modules` or Python virtualenvs) exhaust ext4's fixed inode table.
   ```bash
   df -i /var/lib/containerd
   ```
2. **Deleted-but-open files**: A process unlinked a multi-gigabyte log file in `upperdir`, so `du` no longer sees it, but the process still holds an open FD so the blocks remain allocated.
   ```bash
   lsof +L1 | head -n 20
   ```
3. **XFS project quota (`pquota`) or ephemeral-storage cap**: The host partition has space, but the container's `upperdir` hit its assigned quota.
   ```bash
   xfs_quota -x -c 'report -p -h' /var/lib/containerd
   ```

### Failure Mode 2: `EXDEV` on Directory Rename

If an application fails with `Invalid cross-device link` when renaming a directory that came from the base image:

- Inspect active mount options: `findmnt -t overlay -o TARGET,OPTIONS`.
- Check whether `redirect_dir=on` is enabled in the kernel (`/sys/module/overlay/parameters/redirect_dir`), or move the mutable directory onto a dedicated volume (`emptyDir` / PV) so it is never a merged lower directory.

### Failure Mode 3: Rootless / User-Namespace Containers and `chown` Overhead

Historically, running containers with user namespaces (`userns`) required shifting UID/GID ownership across every file in the image layers (copying up everything). Modern Linux kernels solve this with two features:

- **`userxattr`** (Linux 5.11+): Allows unprivileged OverlayFS mounts inside user namespaces by storing OverlayFS xattrs under `user.overlay.*` instead of `trusted.overlay.*`.
- **ID-mapped mounts** (Linux 5.12+ VFS, Linux 5.19+ OverlayFS support, Kubernetes `hostUsers: false`): Remaps UIDs/GIDs dynamically in the VFS without modifying a single byte or inode on disk, eliminating `chown` copy-up entirely.

### Diagnostic Command Reference

```bash
# 1. Inspect all active OverlayFS mounts and their lowerdir/upperdir/options
findmnt -t overlay -o TARGET,OPTIONS

# 2. Check OverlayFS kernel module defaults (metacopy, redirect_dir, index, xino)
grep -H . /sys/module/overlay/parameters/*

# 3. Verify XFS ftype=1 and pquota mount flags on the container storage partition
xfs_info /var/lib/containerd
findmnt -no OPTIONS /var/lib/containerd

# 4. Inspect OverlayFS extended attributes on an upperdir entry
getfattr -d -m '^trusted\.overlay\.' /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/205/fs/path

# 5. Check containerd snapshotter configuration and active driver
crictl info | jq '.config.containerd.defaultRuntimeName, .status'
```

### Production Checklist

- **Backing filesystem**: Use XFS with `ftype=1` and `pquota` enabled (or ext4 with ample inode ratio `-i 8192` if hosting many small-file images) on a dedicated partition for `/var/lib/containerd`.
- **Keep rootfs read-only**: Set `securityContext.readOnlyRootFilesystem: true` on application containers and mount `emptyDir` (or `tmpfs`) for `/tmp` and scratch directories to eliminate accidental copy-up and preserve page cache sharing.
- **Keep stateful I/O off OverlayFS**: Never store databases, WALs, search indices, or high-churn queues inside the container writable layer; always use CSI volumes or `emptyDir`.
- **Build clean layers**: Use `COPY --chown=...` instead of a separate `RUN chown -R`, and combine file creation and cleanup in the same `RUN` step so deleted artifacts do not leave whiteouts over bulky lower layers.
- **Enforce ephemeral storage**: Set `requests.ephemeral-storage` and `limits.ephemeral-storage` on every workload, and alert on both byte usage and inode usage (`node_filesystem_files_free`) for `imagefs` and `nodefs`.
- **Evaluate EROFS / composefs**: For large fleets with heavy images or strict supply-chain integrity requirements, evaluate containerd's EROFS snapshotter or composefs with `fs-verity`.

---

## Summary

OverlayFS makes Linux containers fast and memory-efficient by stacking read-only image layers under a per-container writable `upperdir`, letting dozens of containers share a single copy of read-only binaries in the Linux page cache. Its quirks — full-file copy-up latency, `chown -R` layer inflation, `0/0` whiteouts, `EXDEV` directory renames, inode shifts, and open-FD divergence — all stem directly from its file-level union design. Knowing how `workdir`, `metacopy`, `redirect_dir`, `xino`, XFS `pquota`, and modern EROFS/composefs lower layers fit together turns mysterious storage stalls and `ENOSPC` incidents into predictable, diagnosable engineering problems.

---

## References

- [Linux Kernel Documentation — Overlay Filesystem](https://docs.kernel.org/filesystems/overlayfs.html)
- [Docker Engine Storage — Use the OverlayFS storage driver](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/)
- [OCI Image Format Specification — Filesystem Changesets and Whiteouts](https://github.com/opencontainers/image-spec/blob/main/layer.md)
- [containerd Documentation — Snapshotters Overview](https://github.com/containerd/containerd/blob/main/docs/snapshotters/README.md)
- [composefs — A File System for Mounting Container Images with fs-verity](https://github.com/containers/composefs/blob/main/README.md)
- [Kubernetes Documentation — Resource Management for Pods and Containers (Ephemeral Storage)](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
