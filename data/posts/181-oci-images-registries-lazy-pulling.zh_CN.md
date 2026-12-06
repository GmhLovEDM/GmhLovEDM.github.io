---
title: "容器镜像究竟如何流动：OCI 清单、内容寻址、镜像仓库与懒加载拉取"
tag: devops
description: 容器镜像在网络上到底是什么——描述符、清单（manifest）、配置（config）与镜像索引（image index）；为什么一个层有三种身份（blob digest、DiffID 与 ChainID），它们各自用来做什么；层是变更集：whiteout 与 opaque 目录；为什么同一个 Dockerfile 会构建出不同的 digest，以及 SOURCE_DATE_EPOCH 和 rewrite-timestamp 如何解决；OCI 分发协议逐步拆解（清单协商、blob 的 HEAD 与 Range、上传会话、跨仓库挂载、可变 tag、referrers API 及其 tag 回退）；Kubernetes 实际拉取的是什么、何时拉取；拉取为什么慢，eStargz、SOCI、Nydus 与 zstd:chunked 如何让镜像可随机访问；镜像代理、拉取缓存与 P2P 分发；以及四组可复现实验：手工构建 OCI 布局、推送到本地镜像仓库、用一次 HTTP Range 请求从层中读出单个文件
date: "2026-12-06T12:39:37.000Z"
---

## 目标

`docker pull`、`crictl pull` 以及 Kubernetes 中每一次 Pod 启动，都建立在同一套小巧的机制之上：几份通过 SHA-256 互相引用的 JSON 文档、一堆压缩过的 tar 包，以及一个只有十来个端点的 HTTP API。在出问题之前，很容易把这套机制当成黑盒：

- 发布显示“已完成”，但一半 Pod 跑的是旧代码，因为某个 tag 在两个节点拉取之间被移动了；
- 同一个提交构建两次，得到两个不同的镜像 digest，导致签名或来源（provenance）校验失败；
- 一个应用两秒就能启动的 Pod，节点却要花四分钟才把它拉起来，因为它在单核上解压一个 3 GB 的层；
- 镜像仓库一次故障，让所有服务的自动扩容都停摆，哪怕其中有些镜像几个月都没变过；
- 在 Dockerfile 后面的步骤里删掉一个密钥文件，并不能把它从镜像里移除。

这些现象都直接源于镜像如何被寻址、存储和传输。本文从规范中的对象讲起，手工构建一个镜像，让它经过一个真实的镜像仓库实现，然后上升到生产问题：固定版本、拉取策略、慢拉取、懒加载以及大规模分发。它是 [容器究竟如何工作](/blog/138-container-internals-namespaces-cgroups/zh_CN) 一文中节点侧故事的“分发”部分——那篇文章讲的是运行时如何用 OverlayFS 把层变成根文件系统。

下文遵循 [OCI 镜像格式规范](https://github.com/opencontainers/image-spec) 和 [OCI 分发规范](https://github.com/opencontainers/distribution-spec)（均为 v1.1）。Docker 较早的 “schema 2” 格式在结构上完全一致，只是媒体类型不同（`application/vnd.docker.distribution.manifest.v2+json`、`application/vnd.docker.distribution.manifest.list.v2+json`），主流工具都能同时读取两者。

## 1. 镜像是一张由内容寻址 blob 组成的图

核心概念是**描述符（descriptor）**：一个很小的 JSON 对象，表示“我指向的东西有这个媒体类型、这个大小和这个 digest”。

```json
{
  "mediaType": "application/vnd.oci.image.layer.v1.tar+gzip",
  "digest": "sha256:fcac8c1ce5bae3bbbe27418e784e6e3b197dbe96ce658171eb1d6f1b53f8a3a2",
  "size": 225
}
```

digest 的形式是 `algorithm:hex(hash(bytes))`，计算对象是目标的**精确字节**。由于每个引用都包含被引用对象的哈希，整个镜像就是一棵 Merkle DAG：只要信任顶层 digest，就能校验它下面的每一个字节，无论是哪个镜像代理、缓存还是对等节点提供的数据。size 字段的作用是让客户端拒绝读取超出预期的数据，从而在哈希校验失败之前限制恶意服务器能造成的损害。

有四类文档使用描述符：

| 对象 | 媒体类型 | 内容 |
| --- | --- | --- |
| 镜像索引 | `application/vnd.oci.image.index.v1+json` | 一组清单描述符，通常每个平台一个（`linux/amd64`、`linux/arm64`……） |
| 镜像清单 | `application/vnd.oci.image.manifest.v1+json` | 一个 config 描述符加上一个有序的层描述符列表 |
| 镜像配置 | `application/vnd.oci.image.config.v1+json` | 运行时默认值（entrypoint、env、user、工作目录）、`rootfs.diff_ids` 和 history |
| 层 | `application/vnd.oci.image.layer.v1.tar`、`+gzip`、`+zstd` | 一个 tar 变更集，可选压缩 |

所谓“多架构镜像”就是一个索引。拉取 `nginx:1.27` 时，客户端先获取索引，选出与自己平台匹配的清单，获取该清单，再获取配置和各个层。每一步都是按 digest 查找，只有第一步例外：它要解析一个 **tag**。tag 是整个体系里唯一可变的名字。

在磁盘上，同一张图以 [OCI 镜像布局（image layout）](https://github.com/opencontainers/image-spec/blob/main/image-layout.md) 存储：一个 `oci-layout` 标记文件、一个入口 `index.json`，以及 `blobs/sha256/<hex>` 文件。`docker buildx --output type=oci`、`skopeo copy oci:...` 和 `crane push <dir>` 读写的都是这种格式。

### 实验 A：手工构建一个镜像

为了让结构更具体，下面这段 Python 程序（只用标准库）写出一个包含两个层的合法 OCI 布局。第一层创建 `/app/run`、`/app/debug.log` 和 `/etc/conf.d` 下的两个文件；第二层覆盖 `/app/run`，删除 `/app/debug.log`，并整体替换 `/etc/conf.d`。

```python
import gzip, hashlib, io, json, os, shutil, tarfile

def sha256(b): return "sha256:" + hashlib.sha256(b).hexdigest()

def make_tar(entries, mtime=0):
    """entries: (路径, 字节；目录则为 None) 的列表。生成确定性的 tar。"""
    buf = io.BytesIO()
    with tarfile.open(fileobj=buf, mode="w", format=tarfile.PAX_FORMAT) as tf:
        for path, data in entries:
            ti = tarfile.TarInfo(path)
            ti.mtime, ti.uid, ti.gid, ti.uname, ti.gname = mtime, 0, 0, "", ""
            if data is None:
                ti.type, ti.mode = tarfile.DIRTYPE, 0o755
                tf.addfile(ti)
            else:
                ti.size, ti.mode = len(data), 0o644
                tf.addfile(ti, io.BytesIO(data))
    return buf.getvalue()

def gz(raw, mtime=0):
    return gzip.compress(raw, compresslevel=6, mtime=mtime)

def chain_ids(diff_ids):
    out = [diff_ids[0]]
    for d in diff_ids[1:]:
        out.append(sha256(f"{out[-1]} {d}".encode()))
    return out

def write_blob(root, data):
    d = sha256(data)
    p = os.path.join(root, "blobs", "sha256", d.split(":")[1])
    os.makedirs(os.path.dirname(p), exist_ok=True)
    with open(p, "wb") as f: f.write(data)
    return {"digest": d, "size": len(data)}

def build_layout(root, layers_raw):
    shutil.rmtree(root, ignore_errors=True); os.makedirs(root)
    layer_descs, diff_ids = [], []
    for raw in layers_raw:
        desc = write_blob(root, gz(raw))                     # 镜像仓库存储的内容
        desc["mediaType"] = "application/vnd.oci.image.layer.v1.tar+gzip"
        layer_descs.append(desc)
        diff_ids.append(sha256(raw))                          # *未压缩* tar 的哈希
    config = {"architecture": "amd64", "os": "linux",
              "config": {"Entrypoint": ["/app/run"], "Env": ["PATH=/usr/bin:/bin"]},
              "rootfs": {"type": "layers", "diff_ids": diff_ids},
              "history": [{"created_by": "layer %d" % i} for i in range(len(diff_ids))]}
    cfg_desc = write_blob(root, json.dumps(config, separators=(",", ":"), sort_keys=True).encode())
    cfg_desc["mediaType"] = "application/vnd.oci.image.config.v1+json"
    manifest = {"schemaVersion": 2, "mediaType": "application/vnd.oci.image.manifest.v1+json",
                "config": cfg_desc, "layers": layer_descs}
    man_desc = write_blob(root, json.dumps(manifest, separators=(",", ":"), sort_keys=True).encode())
    man_desc["mediaType"] = manifest["mediaType"]
    man_desc["platform"] = {"architecture": "amd64", "os": "linux"}
    index = {"schemaVersion": 2, "mediaType": "application/vnd.oci.image.index.v1+json",
             "manifests": [man_desc]}
    with open(os.path.join(root, "index.json"), "w") as f: json.dump(index, f, indent=2)
    with open(os.path.join(root, "oci-layout"), "w") as f: json.dump({"imageLayoutVersion": "1.0.0"}, f)
    return man_desc, cfg_desc, layer_descs, diff_ids

base = make_tar([("app", None), ("app/run", b"v1\n"), ("app/debug.log", b"noise\n"),
                 ("etc", None), ("etc/conf.d", None),
                 ("etc/conf.d/a.conf", b"a\n"), ("etc/conf.d/b.conf", b"b\n")])
top = make_tar([("app", None), ("app/.wh.debug.log", b""), ("app/run", b"v2\n"),
                ("etc", None), ("etc/conf.d", None), ("etc/conf.d/.wh..wh..opq", b""),
                ("etc/conf.d/c.conf", b"c\n")])
build_layout("work/layout", [base, top])
```

本文所有实验都在一台 8 vCPU 的 x86-64 Linux 6.12 机器上运行，使用 Python 3.13.5，以及用 Go 1.27.3 构建的 [go-containerregistry](https://github.com/google/go-containerregistry) 中的 `crane` v0.20.6。输出如下：

```text
manifest digest : sha256:adccee03551126c7f5e589e5d387496ceb5f80279a61311fe6ce2a5abdebdafb 555 bytes
config digest   : sha256:81c371501876eb74ed269d6a8697a24168e554226dce5dcfea2bdc41a3c90a6b
layer 0: blob sha256:fcac8c1ce5ba.. size 225 | diffID sha256:73cb2768631c.. | chainID sha256:73cb2768631c..
layer 1: blob sha256:c4097cafe7aa.. size 221 | diffID sha256:6b0b93aca9f2.. | chainID sha256:87edc38397a3..
```

程序写出的清单，正是之后镜像仓库原样返回的内容：

```json
{
  "schemaVersion": 2,
  "mediaType": "application/vnd.oci.image.manifest.v1+json",
  "config": {
    "mediaType": "application/vnd.oci.image.config.v1+json",
    "digest": "sha256:81c371501876eb74ed269d6a8697a24168e554226dce5dcfea2bdc41a3c90a6b",
    "size": 353
  },
  "layers": [
    { "mediaType": "application/vnd.oci.image.layer.v1.tar+gzip",
      "digest": "sha256:fcac8c1ce5bae3bbbe27418e784e6e3b197dbe96ce658171eb1d6f1b53f8a3a2", "size": 225 },
    { "mediaType": "application/vnd.oci.image.layer.v1.tar+gzip",
      "digest": "sha256:c4097cafe7aac922cc44eafe3ce2e56bffb0239c4c01e1fdcdc00523b9ee1f33", "size": 221 }
  ]
}
```

## 2. 一个层，三种身份

上面的输出中，每个层都有三个不同的哈希。把它们搞混，是相当多工具 bug 的根源。

1. **Blob digest**（在清单里）：按存储和传输时的字节计算的哈希，也就是*压缩后*的 tar 包。镜像仓库、缓存和 CDN 只认这个。
2. **DiffID**（在配置的 `rootfs.diff_ids` 里）：*未压缩* tar 的哈希。它标识变更集本身，与压缩方式无关。运行时在解压之后校验它，因此一个层可以重新压缩（比如从 gzip 换成 zstd），而配置所承诺的内容不变。
3. **ChainID**：标识按顺序应用一*叠*层之后的结果。[镜像规范](https://github.com/opencontainers/image-spec/blob/main/config.md#layer-chainid) 用递归定义：

```text
ChainID(L0)          = DiffID(L0)
ChainID(L0|...|Ln)   = Digest(ChainID(L0|...|Ln-1) + " " + DiffID(Ln))
```

containerd 用 ChainID 来命名解包后的**快照（snapshot）**。两个镜像如果前三层相同，在节点上就共享前三个快照，只需解包第四层。同样的层换个顺序，ChainID 就不同，因为结果可能不同（上层可能删除或覆盖下层的文件）。实验验证了这种顺序依赖：

```text
same layers, reversed order  -> top chainID sha256:87edc38397a3 vs sha256:62bdca0d3309
```

一个实际后果是：“按层去重”只有在字节完全一致时才有效。镜像仓库按 blob digest 去重；节点按 ChainID 对解包内容去重。两个原本不同的层里若有同一个文件，在这两处都会被存两份——这正是文件级和块级格式（第 8 节）想要填补的空白。

## 3. 层是变更集：whiteout 与 opaque 目录

普通的 tar 条目无法表达“这个文件不存在了”，因此 [层规范](https://github.com/opencontainers/image-spec/blob/main/layer.md#whiteouts) 保留了两种文件名约定：

- `.wh.<name>`：**whiteout**。删除*下层*同一目录中的 `<name>` 条目。
- `.wh..wh..opq`：**opaque whiteout**。隐藏该目录在下层中的所有子项，只有本层及更上层的条目保留下来。

whiteout 只作用于下层，从不作用于同一层中的兄弟条目。因此一个最小的应用器先处理 whiteout，再处理普通条目：

```python
def apply_layer(rootfs, raw):
    with tarfile.open(fileobj=io.BytesIO(raw)) as tf:
        members = tf.getmembers()
        for m in members:                                   # 1) 针对下层的 whiteout
            base, name = os.path.split(m.name)
            if name == ".wh..wh..opq":
                d = os.path.join(rootfs, base)
                for child in os.listdir(d) if os.path.isdir(d) else []:
                    p = os.path.join(d, child)
                    shutil.rmtree(p) if os.path.isdir(p) else os.remove(p)
            elif name.startswith(".wh."):
                p = os.path.join(rootfs, base, name[4:])
                if os.path.isdir(p): shutil.rmtree(p)
                elif os.path.exists(p): os.remove(p)
        for m in members:                                   # 2) 普通条目
            if os.path.basename(m.name).startswith(".wh."): continue
            dst = os.path.join(rootfs, m.name)
            if m.isdir(): os.makedirs(dst, exist_ok=True)
            else:
                os.makedirs(os.path.dirname(dst), exist_ok=True)
                with open(dst, "wb") as f: f.write(tf.extractfile(m).read())
```

依次应用实验 A 的两个层，得到：

```text
rootfs: ['app/run=v2', 'etc/conf.d/c.conf=c']
```

`debug.log` 消失了，`a.conf` 和 `b.conf` 被 opaque 标记隐藏，`run` 是上层的版本。生产环境的 snapshotter 做的是同一件事，只是不复制：overlayfs snapshotter 把 whiteout 转换成 overlayfs 的字符设备 whiteout，把 opaque 标记转换成 `trusted.overlay.opaque` 扩展属性，然后把各层目录作为 `lowerdir` 叠起来。

有两个后果每天都会遇到：

- **在后面的层里删除文件，不会让镜像变小。** 字节仍然在下层的 blob 里，任何能拉取镜像的人都可以直接解出那个 blob。在一个 `RUN` 中拷入、下一个 `RUN` 中删除的密钥，等于已经公开。请使用 BuildKit 的 secret 挂载（`RUN --mount=type=secret`）或多阶段构建，让密钥根本不进入任何层。
- **修改一个大文件的一个字节，会把整个文件复制到上层**（构建时的 copy-up），因此在靠后的步骤里执行 `chmod -R` 或 `chown -R` 可能把整棵目录树复制一遍。请在创建文件的那一步用 `COPY --chown`/`--chmod` 设置所有权和权限。

## 4. 为什么同一个 Dockerfile 会得到不同的 digest

由于每种身份都是对精确字节的哈希，任何改变一个字节的因素都会改变 digest。实验 A 的后半部分每次只改变一件事：

```text
gzip header mtime 0 vs 1700000000 -> same diffID, blob digests: sha256:fcac8c1ce5ba sha256:2d0b4732037d
gzip level 6 vs 9            -> blob digests: sha256:fcac8c1ce5ba sha256:e45b54042df7
tar entry mtime 0 vs 1       -> diffIDs: sha256:73cb2768631c sha256:14a16012654f
```

- gzip 头部有自己的 4 字节 MTIME 字段。同一个 tar、外层时间戳不同：DiffID 相同，blob digest 不同。
- 不同的压缩级别（或不同的 gzip 实现，甚至同一实现的不同版本）会改变压缩后的字节。即使在这么小的输入上，级别 9 也会在头部设置一个不同的标志字节。
- tar 内部文件的修改时间会改变 DiffID 本身，并经由它改变配置 digest、清单 digest 和索引 digest。

真实构建还有更多变化来源：配置及其 history 中的 `created` 时间戳、`RUN` 步骤中写入的文件 mtime、包管理器的缓存和日志、工具遍历目录的顺序，以及未固定版本的基础镜像或软件包。[Reproducible Builds](https://reproducible-builds.org/docs/timestamps/) 项目为此标准化了 [`SOURCE_DATE_EPOCH`](https://reproducible-builds.org/specs/source-date-epoch/)。在 BuildKit 中（见其 [可复现构建指南](https://github.com/moby/buildkit/blob/master/docs/build-repro.md)）：

```bash
export SOURCE_DATE_EPOCH=$(git log -1 --pretty=%ct)
docker buildx build \
  --output type=image,name=registry.example.com/app:1.4.2,push=true,rewrite-timestamp=true .
```

- 从 BuildKit 0.11 起，Dockerfile 前端会把 `SOURCE_DATE_EPOCH` 用于配置、history 和索引注解中的 `created` 字段；Buildx（≥ 0.10）和 `buildctl`（≥ 0.13）会自动传递该环境变量。
- 从 BuildKit 0.13 起，`rewrite-timestamp=true` 还会把层内文件的时间戳钳制到该值。
- 用 digest 固定基础镜像（`FROM debian:bookworm-slim@sha256:...`），并固定 BuildKit 本身的版本。[Dangerzone 项目报告](https://dangerzone.rocks/news/2026-03-02-repro-build/) 过：一次 BuildKit 升级在镜像配置里多加了一个字段，导致他们的 digest 改变；而且 BuildKit 和 Buildah 用相同输入会构建出不同的 digest。

当你需要独立重建的结果与已发布的 digest 一致（供应链校验），或者 CI 会重建未改动的服务、而你希望“没有变化”就意味着“digest 相同、无需发布”时，可复现性值得投入。如果不需要，至少不要*依赖*重建的稳定性：把构建出的那个 digest 在各环境间晋级，而不是每个环境各自重建。

## 5. 镜像仓库协议

[分发规范](https://github.com/opencontainers/distribution-spec/blob/main/spec.md) 是一个以 `/v2/` 为根的小型 HTTP API。核心端点如下：

| 操作 | 请求 | 成功响应 |
| --- | --- | --- |
| 解析 tag 或获取清单 | `GET /v2/<name>/manifests/<tag-or-digest>`，带 `Accept` | `200`，带 `Docker-Content-Digest` 头 |
| 检查 blob | `HEAD /v2/<name>/blobs/<digest>` | `200`，带 `Content-Length` |
| 获取 blob（可选字节范围） | `GET /v2/<name>/blobs/<digest>` | `200` 或 `206`（常常重定向到对象存储或 CDN） |
| 开始上传 | `POST /v2/<name>/blobs/uploads/` | `202`，带 `Location` |
| 分块上传 / 完成 | `PATCH <location>` … `PUT <location>?digest=<d>` | `202` … `201` |
| 跨仓库挂载 | `POST /v2/<name>/blobs/uploads/?mount=<d>&from=<other>` | 挂载成功 `201`，回退为上传则 `202` |
| 推送清单 | `PUT /v2/<name>/manifests/<tag-or-digest>` | `201` |
| 列出 referrers | `GET /v2/<name>/referrers/<digest>` | `200`，返回一个镜像索引 |

因此一次拉取就是：解析 tag（一次清单 GET，或者只读 digest 的 HEAD），必要时遍历索引，获取配置，然后并行获取各层。推送则反过来，并且是**自底向上**的：先推 blob，最后推清单。镜像仓库可以拒绝引用了缺失 blob 的清单，所以推到一半的操作不会产生一个指向空无的 tag。

### 实验 B：对真实镜像仓库走一遍协议

`crane registry serve` 运行的是 go-containerregistry 的内存版镜像仓库实现。把实验 A 的布局推送为 `demo/app:v1` 之后，用普通的 `curl` 就能看到每一步：

```bash
crane registry serve --address 127.0.0.1:5055 &
R=127.0.0.1:5055
crane push work/layout $R/demo/app:v1
curl -s -D - -o man.json -H 'Accept: application/vnd.oci.image.manifest.v1+json' \
  http://$R/v2/demo/app/manifests/v1
sha256sum man.json
curl -s -I http://$R/v2/demo/app/blobs/$L0
curl -s -D - -o /dev/null -H 'Range: bytes=0-9' http://$R/v2/demo/app/blobs/$L0
curl -s -D - -o /dev/null -X POST "http://$R/v2/other/svc/blobs/uploads/?mount=$L0&from=demo/app"
curl -s -D - http://$R/v2/demo/app/referrers/$DIGEST
```

```text
crane push   -> 127.0.0.1:5055/demo/app:v1: digest: sha256:adccee0355…dafb size: 555
manifest GET -> Content-Type: application/vnd.oci.image.manifest.v1+json
                Docker-Content-Digest: sha256:adccee03551126c7f5e589e5d387496ceb5f80279a61311fe6ce2a5abdebdafb
sha256sum    -> adccee03551126c7f5e589e5d387496ceb5f80279a61311fe6ce2a5abdebdafb  man.json
HEAD blob    -> HTTP/1.1 200 OK, Content-Length: 225
Range 0-9    -> HTTP/1.1 206 Partial Content, Content-Range: bytes 0-9/225
mount        -> HTTP/1.1 202 Accepted, Location: /v2/other/svc/blobs/uploads/6253313764567213607
referrers    -> HTTP/1.1 404 Not Found
```

每一行说明了什么：

- **digest 由客户端计算，而不是相信服务器。** 清单 digest 与我们的 Python 程序算出的值相同，也与响应体的 `sha256sum` 相同。按 digest 拉取的客户端必须对响应体求哈希并比对；按 tag 拉取的客户端应记录拿到的 digest，并在之后的所有操作中使用它。对清单做美化输出或重新序列化都会改变它的 digest，所以工具总是保存并转发原始字节。
- **`Accept` 协商很重要。** 客户端列出自己能理解的清单和索引媒体类型。当年一些只接受 Docker schema 2 清单的旧客户端，正是某些镜像仓库对同一个 tag 返回转换后清单（digest 不同）的原因。
- **blob 支持 `HEAD` 和 `Range`。** `HEAD` 让推送可以跳过仓库已有的层；`Range` 让中断的下载可以续传，也是懒加载格式的基础（第 8 节）。
- **跨仓库挂载可能悄悄回退。** 规范规定挂载成功返回 `201`；不能或不愿挂载的仓库返回 `202` 并开启一个普通的上传会话，客户端随后上传字节。这个仓库返回的就是 `202`。在生产仓库中，挂载还要求对源仓库有拉取权限，这就是为什么把相同基础层推送到许多仓库的 CI 流水线，有时每次都要把所有内容重新上传一遍。
- **可选 API 需要回退方案。** referrers API（OCI v1.1）列出 `subject` 字段指向某个清单的制品，例如签名和 SBOM。这个仓库没有实现它，而规范要求客户端在收到 `404` 时回退到 **referrers tag schema**：存放在 tag `sha256-<subject digest 的十六进制>` 下的一个镜像索引。ORAS、cosign 和 Notation 等工具正是这么做的，这也是仓库里会出现这类 tag 的原因。

一个顺带的观察：在这个仓库中，对一个从未推送过该 blob 的仓库发 `HEAD` 同样返回 `200`，因为它的内存存储是全局的。[distribution/distribution](https://github.com/distribution/distribution) 这样的生产仓库会把 blob 链接到各个仓库中，并按仓库检查授权；永远不要假设“知道某个 digest”就等于“可以读取它”。

### tag 会移动，digest 不会

```bash
OLD=$(crane digest $R/demo/app:v1)
crane mutate --label build=2 $R/demo/app:v1        # 向同一个 tag 推送新的 config + 清单
NEW=$(crane digest $R/demo/app:v1)
curl -s -o /dev/null -w '%{http_code}\n' http://$R/v2/demo/app/manifests/$OLD
```

```text
old sha256:adccee03551126c7f5e589e5d387496ceb5f80279a61311fe6ce2a5abdebdafb
new sha256:22a44da7d2d7d5455b9d023fbbeab35f36eb47624b96996ec5dec43657133fec
old digest still: 200
layers of new manifest: ['sha256:fcac8c1ce5ba', 'sha256:c4097cafe7aa'], config sha256:11868a8cbcac
```

添加一个 label 只重写了配置，所以新清单复用了两个层 blob（无需上传），得到一个新的 digest，tag 现在指向它。旧清单仍可按 digest 拉取。由此得出两个运维事实：之前解析过该 tag 的一切，与现在解析它的一切，运行的是不同的内容；删除或移动 tag 不会释放任何存储，直到仓库执行**垃圾回收**——在 `distribution` 中这是一次离线的标记-清除（需要在只读模式下或停止仓库时运行）。

## 6. Kubernetes 实际拉取的是什么

kubelet 请求 CRI 运行时（containerd 或 CRI-O）拉取 Pod spec 中的镜像引用，然后用得到的本地镜像启动容器。[Kubernetes 镜像文档](https://kubernetes.io/docs/concepts/containers/images/) 明确了默认行为：

- 如果省略 `imagePullPolicy`，且镜像**按 digest** 引用，默认为 `IfNotPresent`。
- 如果省略它，且引用**没有 tag**，或者使用约定俗成的那个浮动默认 tag，默认为 `Always`。
- 如果省略它，且使用了其他任何 tag，默认为 `IfNotPresent`。
- 默认值只在对象创建时设置一次，之后修改 tag 也不会重新计算。

`Always` 并不意味着“每次都下载所有层”：kubelet 会向仓库解析引用，只获取本地缺失的 blob。但它确实意味着每次 Pod 启动都依赖仓库可达，所以一次仓库故障会让所有使用 `Always` 的工作负载都无法扩容和重新调度，即使镜像已经缓存在节点上。

`IfNotPresent` 搭配可变 tag 是经典的“混合机群”bug：在 tag 移动之前拉过 `app:v1` 的节点会永远保留旧内容，之后拉取的节点拿到新内容，而 `kubectl get pods` 在两边显示的是同一个镜像字符串。文档本身推荐的稳妥做法是按 digest 部署：

```yaml
containers:
  - name: api
    # tag 只是说明性的；只要有 digest，拉取时只使用 digest。
    image: registry.example.com/team/api:1.4.2@sha256:22a44da7d2d7d5455b9d023fbbeab35f36eb47624b96996ec5dec43657133fec
```

Kustomize 的 `images:` 转换器、Argo CD Image Updater 和 Flux 镜像自动化都能在部署时把 tag 改写为 digest，让人继续使用可读的 tag，而集群运行不可变的引用。一个细节：对于多架构镜像，如果节点架构混杂，应该固定**索引**的 digest（即 `crane digest` 或 `docker buildx imagetools inspect` 为该 tag 报告的那个）；固定某个平台清单的 digest，会让 `arm64` 节点无法启动一个只有 `amd64` 的清单。

有两个 kubelet 设置决定繁忙节点上的拉取行为：

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
serializeImagePulls: false      # 默认 true：每个节点同一时间只拉一个镜像
maxParallelImagePulls: 4        # 自 v1.35 起 stable；>= 2 时要求 serializeImagePulls: false
```

在串行拉取下，一个 Pod 的大镜像会拖慢该节点上所有需要新镜像的其他 Pod。并行拉取消除了这种队头阻塞，代价是争用磁盘和网络；上限则防止节点在大规模重新调度时把自己压垮。

最后，`IfNotPresent` 曾经有一个安全漏洞：一个没有仓库凭据的 Pod，可以启动另一个 Pod 已经拉到节点上的私有镜像。`KubeletEnsureSecretPulledImages` 特性（1.33 alpha，1.35 beta 并默认开启）让 kubelet 校验请求方 Pod 的凭据是否正是当初拉取该镜像的凭据，由 `imagePullCredentialsVerificationPolicy` 控制（默认 `NeverVerifyPreloadedImages`）。

## 7. 拉取为什么慢

传统的层拉取是一条严格串行的流水线：下载整个 blob，解压（单个 gzip 流的解压本质上是单线程的），校验 DiffID，把每个文件解包到快照目录（通常每层还要 `fsync`）。只有所有层都解包完毕，容器才能启动。

FAST '16 论文 [Slacker: Fast Distribution with Lazy Docker Containers](https://www.usenix.org/conference/fast16/technical-sessions/presentation/harter) 测量了 57 个容器化应用，发现拉取占容器启动时间的 76%，而在容器开始有效工作之前，只读取了拉取数据的 6.4%。自 2016 年以来镜像和工具都变了，但形态依然熟悉：镜像里带着编译器、locale、文档和进程启动时根本不会碰的库。

在采用新格式之前，便宜的手段通常收益更大：

- **把镜像做小。** 多阶段构建、distroless 或最小基础镜像、运行时镜像里不带构建工具链、不留包管理器缓存。每少发一个字节，就少下载、少解压、少解包、少扫描一个字节。
- **按变化频率排列层。** 基础镜像，然后系统包，然后语言依赖，最后应用代码。这样代码改动只会使最顶层失效，节点上已有的其余层仍对应相同的 ChainID。
- **避免一个巨大的层。** 不同层的下载和解包可以并行；一个 3 GB 的层只能是一个串行流。
- **考虑 zstd。** `application/vnd.oci.image.layer.v1.tar+zstd` 是标准媒体类型，zstd 的解压通常比 gzip 快得多。BuildKit 可以用 `--output type=image,compression=zstd` 生成。较旧的运行时无法读取，所以先检查节点机群（以及路径上的每一个扫描器和镜像代理）。
- **让字节靠近节点**（第 9 节），并预拉取大而稳定的镜像（例如用 DaemonSet，或者直接内置在节点镜像中）。

## 8. 懒加载拉取：让层可随机访问

懒加载拉取在层还没完全到本地*之前*就启动容器，用 HTTP Range 请求按需获取文件内容，其余部分在后台补齐。障碍在于 gzip：gzip 流只能从头解压，而 tar 没有索引，所以“读取 `/usr/lib/libfoo.so`”意味着要把它前面的所有内容都解压一遍。

所有懒加载格式解决的都是同样两个问题：**找到**文件（一个带偏移量的目录表，TOC），以及**独立解压**它（在文件或块边界处重新开始压缩）。

### 实验 C：40 行实现一个可随机访问的 gzip 层

一个 gzip 文件可以由多个首尾相接的 *member* 组成，标准解码器把它们的拼接视为一个流。所以，如果每个 tar 条目都单独压缩成一个 member，这个 blob 仍然是一个完全普通的 `tar+gzip` 层，但持有目录表的读取方可以单独解压任意一个文件。这正是 [stargz/eStargz](https://github.com/containerd/stargz-snapshotter/blob/main/docs/estargz.md) 的核心技巧。

```python
import gzip, hashlib, io, json, tarfile, urllib.request

def entry_bytes(name, data):
    ti = tarfile.TarInfo(name)
    ti.size, ti.mode, ti.mtime = len(data), 0o644, 0
    pad = (-len(data)) % tarfile.BLOCKSIZE
    return ti.tobuf(tarfile.PAX_FORMAT), data + b"\0" * pad

def build(files):
    blob, toc = bytearray(), []
    for name, data in files:
        hdr, body = entry_bytes(name, data)
        member = gzip.compress(hdr + body, mtime=0)          # 每个文件一个 gzip member
        toc.append({"name": name, "offset": len(blob), "csize": len(member),
                    "inner": len(hdr), "size": len(data),
                    "digest": "sha256:" + hashlib.sha256(data).hexdigest()})
        blob += member
    blob += gzip.compress(b"\0" * 2 * tarfile.BLOCKSIZE, mtime=0)   # tar 归档结束标记
    return bytes(blob), toc

def read_via_range(url, e):
    req = urllib.request.Request(url, headers={
        "Range": f"bytes={e['offset']}-{e['offset'] + e['csize'] - 1}"})
    with urllib.request.urlopen(req) as r:
        assert r.status == 206, r.status
        chunk = r.read()
    data = gzip.decompress(chunk)[e["inner"]:e["inner"] + e["size"]]
    assert "sha256:" + hashlib.sha256(data).hexdigest() == e["digest"]   # 逐文件校验
    return data, len(chunk)
```

这个层包含 32 个 256 KiB 的伪随机（不可压缩）数据文件，外加一个小的 `app/run` 脚本。用 `crane append -f lazy.tar.gz` 推送（它保持压缩 blob 不变），然后从仓库的 blob 端点读回：

```text
blob digest sha256:930da57f19fe731821c67f9c0d6e061906d211552497aa8de083f1b74b507a51 8395114 bytes
plain tar.gz reader: 33 entries, contents match: True
layer in registry sha256:930da57f19fe731821c67f9c0d6e061906d211552497aa8de083f1b74b507a51
Range read of app/run: 94 bytes fetched of 8395114 (0.001%) -> echo ready
```

- 传统读取方（Python `tarfile` 的 `r:gz` 模式）能正确解出全部 33 个条目，所以这个层向后兼容。
- 有了目录表，启动 `app/run` 只需要一次 94 字节的 Range 请求，而不是 8 MB。
- 代价是压缩率：每个 member 都用空字典重新开始压缩。这里的 blob 只比同一个 tar 的单 member gzip 大 561 字节，但那是因为随机数据本来就压不动；如果有大量可压缩的小文件，损失会更大，所以真实格式还会把大文件切成块，并尽量把小文件放在一起。

这个玩具省略的，恰恰是让真实格式能用起来的部分：把 TOC 存在层*内部*并通过固定大小的 footer 定位、用清单中记录的 digest 校验 TOC 本身、逐块 digest、一边获取一边提供读取的 FUSE 或内核文件系统、对应用最先需要的文件做后台预取，以及本地缓存。

### 真实的格式

| 格式 | 索引存放位置 | 是否需要转换镜像 | 文件如何提供 | 生态 |
| --- | --- | --- | --- | --- |
| [eStargz](https://github.com/containerd/stargz-snapshotter/blob/main/docs/estargz.md) | TOC 在 gzip 层内部，footer 在末尾；TOC digest 记录在层注解中 | 是（`ctr-remote`、`nerdctl image convert --estargz`、BuildKit） | FUSE，经由 stargz snapshotter | containerd；Podman/CRI-O 通过 additional layer store |
| [SOCI](https://github.com/awslabs/soci-snapshotter) | 独立的索引制品（每层一个 zTOC，含解压检查点） | v1：否；v2：轻量转换，把索引与镜像绑定 | FUSE，经由 SOCI snapshotter | containerd、AWS Fargate |
| [Nydus](https://github.com/dragonflyoss/nydus) | RAFS 元数据 blob，与分块的数据 blob 分离 | 是（`nydusify`） | FUSE、virtiofs，或内核 EROFS + fscache 按需读取（Linux 5.19+） | containerd（nydus snapshotter）、Dragonfly |
| [zstd:chunked](https://github.com/containers/storage/blob/main/docs/containers-storage-zstd-chunked.md) | TOC 在标准 `+zstd` 层末尾的 zstd skippable frame 中 | 是（推送时） | 不是懒加载：**部分**拉取，只取磁盘上还没有的块，并与本地文件去重 | Podman、CRI-O、Buildah；BuildKit 导出 |

这些设计选择是真实的权衡：

- **转换 vs. 独立索引。** eStargz、Nydus 和 zstd:chunked 都会产生新的层字节，因而有新的 digest，原镜像上的签名不覆盖转换后的镜像。SOCI v1 通过 referrers API 附加索引来避免转换，但这样一来，一个已经部署的镜像下面可能凭空出现或消失一个索引，从而改变它的运行时行为。[SOCI Index Manifest v2](https://github.com/awslabs/soci-snapshotter/blob/main/docs/soci-index-manifest-v2.md)（snapshotter v0.10.0）推翻了这个选择：镜像与其 SOCI 索引由一个新的镜像索引绑定在一起，并且默认不再消费 v1 索引。
- **懒加载 vs. 部分拉取。** 懒加载缩短了启动时间，却把仓库延迟转移到了应用的首次文件读取上；仓库变慢或不可用，会表现为运行中容器里卡住的 I/O。部分拉取（zstd:chunked）仍然要在启动前下载所需的一切，但会跳过节点上其他镜像已有的文件，当许多镜像在文件级（而非层级）共享内容时帮助最大。
- **完整性。** 传统拉取在运行任何东西之前都会校验整个层的 DiffID。懒加载做不到这一点，所以每种格式都必须在读取时校验 TOC 和每个块，而且 TOC 必须与受信任的清单绑定。containers/storage 对风险说得很直白：它的 `insecure_allow_unpredictable_image_contents` 选项允许 eStargz 和早期 zstd:chunked 层，并警告这类层的部分拉取与完整拉取可能得到不同的内容。较新的 containers-storage 版本还默认关闭了 `enable_partial_images`。
- **哪些工作负载受益。** 镜像大、启动工作集小的场景收益最大（带 CUDA 库的 ML 运行时、带完整工具链的语言镜像、CI 任务镜像）。本来就很精简的小镜像收益很少，反而让每一次文件读取的数据路径上多了一个 FUSE 守护进程。

## 9. 让字节更靠近节点

即使镜像完美，一千个节点同时拉取同一个新版本，也意味着从一个仓库做一千次相同的下载。内容寻址让缓存变得容易：一个由 digest 标识的 blob 可以由*任何人*提供，并由客户端校验。

**镜像代理与拉取缓存。** containerd 在 [`hosts.toml`](https://github.com/containerd/containerd/blob/main/docs/hosts.md) 中按上游仓库配置它们（需要在 CRI 的 registry 配置里设置 `config_path = "/etc/containerd/certs.d"`）：

```toml
# /etc/containerd/certs.d/docker.io/hosts.toml
server = "https://registry-1.docker.io"

[host."https://mirror.internal.example.com"]
  capabilities = ["pull", "resolve"]
```

各个 host 按顺序尝试，上游 `server` 是最终回退。如果只给镜像代理 `pull`（不给 `resolve`），tag 仍然向上游解析，过期的代理就不会返回旧 tag，而不可变的 blob 从代理获取。对于可变 tag，这种拆分通常正是你想要的；对于 digest 引用，在代理上开启 `resolve` 是安全的。大多数托管仓库（ECR、Artifact Registry、ACR、Harbor）也提供拉取缓存（pull-through cache）仓库，它同时还能抵御上游限流和故障。

**P2P。** 在大集群里，刚拉完某个 blob 的节点就是邻居们最近的副本。[Spegel](https://github.com/spegel-org/spegel) 在每个节点上运行一个无状态的镜像代理，从本地 containerd 内容存储提供 blob，并通过 DHT 发现对等节点；[Dragonfly](https://d7y.io/) 和 Uber 的 [Kraken](https://github.com/uber/kraken) 把 blob 切成分片，像 BitTorrent 一样分发。它们都依赖客户端校验 digest，所以一个被攻破的对等节点可以拖慢你，却无法替换内容。

**降低对仓库的依赖。** 按 digest 固定并使用 `IfNotPresent`，让重启和调度到“热”节点时完全不需要仓库；把关键镜像（CNI、CSI、ingress、日志代理）预置进节点镜像；把镜像复制到与集群同区域或同云的仓库，而不是在扩容时跨公网拉取。

## 10. 故障处置手册

- **“同一个 tag，在不同节点上行为不同。”** 在各节点上比较 `crictl inspecti <image>`（或 `crictl images --digests`）；`repoDigests` 不同即可确认 tag 被移动过。根本解决是按 digest 部署；短期内可以在强制重新解析之后滚动重启 Deployment。
- **`ErrImagePull` / `ImagePullBackOff`。** `kubectl describe pod` 会显示仓库的响应：`401/403`（凭据问题，或新的凭据校验）、`404`（仓库、tag 或平台错误：“no matching manifest for linux/arm64”）、`429`（上游限流；加拉取缓存或镜像代理），或超时（网络问题，或一个冷的巨大层）。
- **镜像没变，但 Pod 启动很慢。** 检查节点是否真的需要拉取（事件里是 “Pulling” 还是 “Container image ... already present”）、`serializeImagePulls` 是否让它排在另一个大镜像后面，以及镜像垃圾回收（`imageGCHighThresholdPercent`）是否清掉了你需要的层。
- **“重建出来的 digest 不一样。”** 先比较两者的配置（`crane config`），再比较层列表；若 DiffID 相同而 blob digest 不同，是压缩问题；若 DiffID 不同，是 tar 内的内容或时间戳问题。
- **密钥被提交进了某个层。** 对任何已推送的镜像，在后续构建中删除它都无济于事。轮换密钥，删除受影响的清单，运行仓库垃圾回收；并假定每个镜像代理和缓存里都有一份副本。
- **删除 tag 之后仓库存储仍在增长。** 无 tag 的清单及其不再被引用的 blob 会一直保留到垃圾回收运行为止；安排定期回收，并为 CI tag 设置保留策略。

## 检查清单

- 按 digest 部署（多架构镜像用索引 digest）；tag 留给人看。不要让任何环境依赖“tag 不会移动”。
- 在各环境之间晋级你构建出的那个 digest，而不是每个环境各自重建。
- 用 digest 固定基础镜像，设置 `SOURCE_DATE_EPOCH`；如需可复现的 digest，使用 `rewrite-timestamp=true`，同时固定构建器版本。
- 按变化频率排列 Dockerfile 步骤，使用多阶段构建，在 `COPY` 时设置所有权，用 secret 挂载让密钥不进入层。
- 按服务度量镜像大小和拉取时间；拆分巨大的层；在所有消费方都支持之后评估 zstd。
- 配置一个区域内的镜像代理或拉取缓存，对可变 tag 只授予 `pull` 能力；对大集群或大镜像考虑 P2P 分发。
- 在需要启动许多不同镜像的节点上，设置 `serializeImagePulls: false` 并配合合理的 `maxParallelImagePulls`。
- 只对“镜像大、启动工作集小”的场景试点懒加载（SOCI、eStargz 或 Nydus），并把仓库延迟当作应用延迟来监控。
- 运行仓库垃圾回收和保留策略；把镜像存储当作有生命周期的东西，而不是只追加的日志。

## 总结

- 镜像是一棵由内容寻址 blob 组成的 Merkle DAG：索引指向各平台的清单，清单指向一个配置和有序的层，每个指针都带有媒体类型、大小和针对精确字节的 SHA-256 digest。tag 是唯一可变的名字。
- 每个层有三种身份：压缩字节的 blob digest（用于传输和仓库去重）、未压缩 tar 的 DiffID（用于解压后校验）、有序层叠的 ChainID（用于节点上的快照复用）。
- 层是变更集。whiteout 和 opaque 目录会隐藏下层内容，但从不把它从镜像中移除，所以在后续层中删除文件既不能缩小镜像，也不能藏住密钥。
- 任何一个字节的扰动（gzip 头部时间戳、压缩级别、文件 mtime）都会沿着链条改变 digest；`SOURCE_DATE_EPOCH`、`rewrite-timestamp` 和固定的输入让构建可复现。
- 分发 API 只有十来个 HTTP 端点。客户端自己校验 digest，自底向上推送，用 `HEAD` 和跨仓库挂载复用 blob，并且必须实现回退，例如挂载返回 `202` 时，以及 `sha256-<hex>` 形式的 referrers tag。
- 在 Kubernetes 中，拉取策略的默认值取决于镜像的引用方式；digest 加 `IfNotPresent` 能让机群保持一致，并降低对仓库的依赖。
- 拉取慢，是因为启动前要下载、解压、解包全部内容，而容器启动时只读取其中一小部分。可随机访问的格式（eStargz、SOCI、Nydus）让启动变成懒加载，zstd:chunked 让拉取变成部分拉取，它们在转换、完整性和运行时依赖上各有取舍。镜像代理和 P2P 分发之所以可行，是因为内容寻址让任何副本都能被校验。

## 参考资料

- OCI 镜像格式规范：[概览](https://github.com/opencontainers/image-spec/blob/main/spec.md)、[描述符](https://github.com/opencontainers/image-spec/blob/main/descriptor.md)、[镜像清单](https://github.com/opencontainers/image-spec/blob/main/manifest.md)、[镜像索引](https://github.com/opencontainers/image-spec/blob/main/image-index.md)、[镜像配置与 ChainID](https://github.com/opencontainers/image-spec/blob/main/config.md)、[层与 whiteout](https://github.com/opencontainers/image-spec/blob/main/layer.md)、[镜像布局](https://github.com/opencontainers/image-spec/blob/main/image-layout.md)
- [OCI 分发规范](https://github.com/opencontainers/distribution-spec/blob/main/spec.md)，包括跨仓库挂载、referrers API 与 referrers tag schema
- Kubernetes 文档：[Images](https://kubernetes.io/docs/concepts/containers/images/)（拉取策略默认值、串行与并行拉取、镜像拉取凭据校验）；[KEP-3673：kubelet 并行镜像拉取上限](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/3673-kubelet-parallel-image-pull-limit)；[Kubernetes 1.27: updates on speeding up Pod startup](https://kubernetes.io/blog/2023/05/15/speed-up-pod-startup/)
- Tyler Harter 等，[Slacker: Fast Distribution with Lazy Docker Containers](https://www.usenix.org/conference/fast16/technical-sessions/presentation/harter)，FAST '16
- containerd：[stargz snapshotter 与 eStargz 格式](https://github.com/containerd/stargz-snapshotter/blob/main/docs/estargz.md)、[镜像仓库 host 配置（`hosts.toml`）](https://github.com/containerd/containerd/blob/main/docs/hosts.md)
- AWS：[SOCI snapshotter](https://github.com/awslabs/soci-snapshotter)、[SOCI Index Manifest v2](https://github.com/awslabs/soci-snapshotter/blob/main/docs/soci-index-manifest-v2.md)、[Improving Amazon ECS deployment consistency with SOCI Index Manifest v2](https://aws.amazon.com/blogs/containers/improving-amazon-ecs-deployment-consistency-with-soci-index-manifest-v2/)
- [Nydus 镜像服务](https://github.com/dragonflyoss/nydus) 与 [Dragonfly](https://d7y.io/)
- containers/storage：[zstd:chunked](https://github.com/containers/storage/blob/main/docs/containers-storage-zstd-chunked.md)、[containers-storage.conf 拉取选项](https://github.com/containers/container-libs/blob/main/storage/docs/containers-storage.conf.5.md)
- BuildKit：[构建可复现性与 `SOURCE_DATE_EPOCH`](https://github.com/moby/buildkit/blob/master/docs/build-repro.md)；Reproducible Builds：[时间戳](https://reproducible-builds.org/docs/timestamps/) 与 [`SOURCE_DATE_EPOCH` 规范](https://reproducible-builds.org/specs/source-date-epoch/)；Dangerzone，[Reproducing the reproducible images](https://dangerzone.rocks/news/2026-03-02-repro-build/)
- [go-containerregistry 与 crane](https://github.com/google/go-containerregistry)、[distribution/distribution](https://github.com/distribution/distribution)、[Spegel](https://github.com/spegel-org/spegel)、[Kraken](https://github.com/uber/kraken)
