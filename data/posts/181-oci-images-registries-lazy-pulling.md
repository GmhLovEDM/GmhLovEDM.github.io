---
title: "How Container Images Really Move: OCI Manifests, Content Addressing, Registries and Lazy Pulling"
tag: devops
description: What a container image actually is on the wire — descriptors, manifests, configs and image indexes; why one layer has three identities (blob digest, DiffID and ChainID) and what each one is for; layers as changesets with whiteouts and opaque directories; why the same Dockerfile produces a different digest and how SOURCE_DATE_EPOCH and rewrite-timestamp fix it; the OCI distribution protocol step by step (manifest negotiation, HEAD and Range on blobs, upload sessions, cross-repository mounts, mutable tags, the referrers API and its tag fallback); what Kubernetes really pulls and when; why pulls are slow and how eStargz, SOCI, Nydus and zstd:chunked make images seekable; mirrors, pull-through caches and peer-to-peer distribution; and four reproducible experiments that build an OCI layout by hand, push it to a local registry and read a single file out of a layer with one HTTP Range request
date: "2026-12-06T12:39:37.000Z"
---

## Goal

`docker pull`, `crictl pull` and every Pod start in Kubernetes rest on the same small machinery: a handful of JSON documents that point at each other by SHA-256, a pile of compressed tarballs, and an HTTP API with about a dozen endpoints. It is easy to treat that machinery as a black box until something goes wrong:

- a rollout is "done" but half the Pods run old code, because a tag moved between two node pulls;
- the same commit, built twice, produces two different image digests and breaks a signature or a provenance check;
- a node takes four minutes to start a Pod whose application boots in two seconds, because it is decompressing a 3 GB layer on one core;
- a registry outage takes down autoscaling for every service, even ones whose images have not changed in months;
- deleting a secret in a later Dockerfile step does not remove it from the image at all.

All of these follow directly from how images are addressed, stored and moved. This article starts from the specification objects, builds an image by hand, pushes it through a real registry implementation, and then climbs to the production questions: pinning, pull policy, slow pulls, lazy loading and distribution at scale. It is the distribution side of the node-level story in [How Containers Really Work](/blog/138-container-internals-namespaces-cgroups/en), which covered how a runtime turns layers into a root filesystem with OverlayFS.

Everything below follows the [OCI Image Format Specification](https://github.com/opencontainers/image-spec) and the [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec) (both at v1.1). Docker's older "schema 2" formats are structurally identical with different media types (`application/vnd.docker.distribution.manifest.v2+json`, `application/vnd.docker.distribution.manifest.list.v2+json`), and every mainstream tool reads both.

## 1. An image is a graph of content-addressed blobs

The central idea is the **descriptor**: a tiny JSON object that says "the thing I point to has this media type, this size and this digest".

```json
{
  "mediaType": "application/vnd.oci.image.layer.v1.tar+gzip",
  "digest": "sha256:fcac8c1ce5bae3bbbe27418e784e6e3b197dbe96ce658171eb1d6f1b53f8a3a2",
  "size": 225
}
```

The digest is `algorithm:hex(hash(bytes))` over the **exact bytes** of the target. Because a reference includes the hash of what it refers to, the whole image is a Merkle DAG: if you trust the top digest, you can verify every byte below it, no matter which mirror, cache or peer served it. The size is there so a client can refuse to read more than it expects, which bounds the damage a malicious server can do before the hash check fails.

Four kinds of documents use descriptors:

| Object | Media type | Contains |
| --- | --- | --- |
| Image index | `application/vnd.oci.image.index.v1+json` | a list of manifest descriptors, usually one per platform (`linux/amd64`, `linux/arm64`, …) |
| Image manifest | `application/vnd.oci.image.manifest.v1+json` | one config descriptor plus an ordered list of layer descriptors |
| Image config | `application/vnd.oci.image.config.v1+json` | runtime defaults (entrypoint, env, user, working dir), `rootfs.diff_ids` and history |
| Layer | `application/vnd.oci.image.layer.v1.tar`, `+gzip`, `+zstd` | a tar changeset, optionally compressed |

A "multi-arch image" is simply an index. When you pull `nginx:1.27`, the client fetches the index, picks the manifest matching its platform, fetches that manifest, then the config and the layers. Each step is a lookup by digest, except the very first one, which resolves a **tag**. Tags are the only mutable names in the system.

On disk the same graph is stored as an [OCI image layout](https://github.com/opencontainers/image-spec/blob/main/image-layout.md): an `oci-layout` marker file, an `index.json` entry point, and `blobs/sha256/<hex>` files. That is also what `docker buildx --output type=oci`, `skopeo copy oci:...` and `crane push <dir>` read and write.

### Experiment A: building an image by hand

To make the structure concrete, here is a short Python program (standard library only) that writes a valid OCI layout with two layers. The first layer creates `/app/run`, `/app/debug.log` and two files in `/etc/conf.d`; the second overwrites `/app/run`, deletes `/app/debug.log`, and replaces the whole of `/etc/conf.d`.

```python
import gzip, hashlib, io, json, os, shutil, tarfile

def sha256(b): return "sha256:" + hashlib.sha256(b).hexdigest()

def make_tar(entries, mtime=0):
    """entries: list of (path, bytes or None for a directory). Deterministic tar."""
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
        desc = write_blob(root, gz(raw))                     # what the registry stores
        desc["mediaType"] = "application/vnd.oci.image.layer.v1.tar+gzip"
        layer_descs.append(desc)
        diff_ids.append(sha256(raw))                          # hash of the *uncompressed* tar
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

All experiments in this article ran on an 8-vCPU x86-64 Linux 6.12 machine with Python 3.13.5 and `crane` v0.20.6 from [go-containerregistry](https://github.com/google/go-containerregistry), built with Go 1.27.3. The output:

```text
manifest digest : sha256:adccee03551126c7f5e589e5d387496ceb5f80279a61311fe6ce2a5abdebdafb 555 bytes
config digest   : sha256:81c371501876eb74ed269d6a8697a24168e554226dce5dcfea2bdc41a3c90a6b
layer 0: blob sha256:fcac8c1ce5ba.. size 225 | diffID sha256:73cb2768631c.. | chainID sha256:73cb2768631c..
layer 1: blob sha256:c4097cafe7aa.. size 221 | diffID sha256:6b0b93aca9f2.. | chainID sha256:87edc38397a3..
```

The manifest the program wrote is exactly what a registry later serves back:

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

## 2. One layer, three identities

The output above shows three different hashes per layer, and confusing them is behind a surprising number of tooling bugs.

1. **Blob digest** (in the manifest): the hash of the bytes as stored and transferred, i.e. the *compressed* tarball. Registries, caches and CDNs deal only in these.
2. **DiffID** (in the config's `rootfs.diff_ids`): the hash of the *uncompressed* tar. It identifies the changeset independently of how it was compressed. A runtime verifies it after decompression, so a layer can be recompressed (gzip to zstd, for example) without changing what the config promises.
3. **ChainID**: identifies the result of applying a *stack* of layers in order. The [image spec](https://github.com/opencontainers/image-spec/blob/main/config.md#layer-chainid) defines it recursively:

```text
ChainID(L0)          = DiffID(L0)
ChainID(L0|...|Ln)   = Digest(ChainID(L0|...|Ln-1) + " " + DiffID(Ln))
```

ChainIDs are what containerd uses to name unpacked **snapshots**. Two images that share their first three layers share the first three snapshots on a node, and only the fourth needs unpacking. The same layers in a different order yield a different ChainID, because the result can differ (a later layer may delete or overwrite a file from an earlier one). The experiment confirms the order dependence:

```text
same layers, reversed order  -> top chainID sha256:87edc38397a3 vs sha256:62bdca0d3309
```

A practical consequence: "deduplicate by layer" only works when the bytes are identical. Registries deduplicate by blob digest; nodes deduplicate unpacked content by ChainID. An identical file in two otherwise different layers is stored twice in both places, which is exactly the gap that file-level and chunk-level formats (section 8) try to close.

## 3. Layers are changesets: whiteouts and opaque directories

A layer tar cannot express "this file no longer exists" with an ordinary tar entry, so the [layer spec](https://github.com/opencontainers/image-spec/blob/main/layer.md#whiteouts) reserves two filename conventions:

- `.wh.<name>`: a **whiteout**. The entry `<name>` in the same directory of a *lower* layer is deleted.
- `.wh..wh..opq`: an **opaque whiteout**. All children of this directory in lower layers are hidden; only entries from this layer and the ones above survive.

Whiteouts apply only to lower layers, never to siblings in the same layer. A minimal applier therefore processes whiteouts first and regular entries second:

```python
def apply_layer(rootfs, raw):
    with tarfile.open(fileobj=io.BytesIO(raw)) as tf:
        members = tf.getmembers()
        for m in members:                                   # 1) whiteouts against lower layers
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
        for m in members:                                   # 2) regular entries
            if os.path.basename(m.name).startswith(".wh."): continue
            dst = os.path.join(rootfs, m.name)
            if m.isdir(): os.makedirs(dst, exist_ok=True)
            else:
                os.makedirs(os.path.dirname(dst), exist_ok=True)
                with open(dst, "wb") as f: f.write(tf.extractfile(m).read())
```

Applying both layers of Experiment A gives:

```text
rootfs: ['app/run=v2', 'etc/conf.d/c.conf=c']
```

`debug.log` is gone, `a.conf` and `b.conf` are hidden by the opaque marker, and `run` holds the upper version. A production snapshotter does the same thing without copying: the overlayfs snapshotter turns whiteouts into overlayfs character-device whiteouts and the opaque marker into the `trusted.overlay.opaque` extended attribute, then stacks the layer directories as `lowerdir`s.

Two consequences matter every day:

- **Deleting a file in a later layer does not shrink the image.** The bytes are still in the lower blob, and anyone who can pull the image can extract that blob directly. A secret copied in one `RUN` and removed in the next is published. Use BuildKit secret mounts (`RUN --mount=type=secret`) or multi-stage builds so the secret never lands in any layer.
- **Changing one byte of a large file copies the whole file** into the upper layer (a "copy-up" at build time), so `chmod -R` or `chown -R` in a late step can duplicate an entire directory tree. Set ownership with `COPY --chown`/`--chmod` in the step that creates the files.

## 4. Why the same Dockerfile gives a different digest

Because every identity is a hash of exact bytes, anything that perturbs a byte changes the digest. The second half of Experiment A varies one thing at a time:

```text
gzip header mtime 0 vs 1700000000 -> same diffID, blob digests: sha256:fcac8c1ce5ba sha256:2d0b4732037d
gzip level 6 vs 9            -> blob digests: sha256:fcac8c1ce5ba sha256:e45b54042df7
tar entry mtime 0 vs 1       -> diffIDs: sha256:73cb2768631c sha256:14a16012654f
```

- The gzip header has its own 4-byte MTIME field. Same tar, different timestamp in the wrapper: identical DiffID, different blob digest.
- A different compression level (or a different gzip implementation, or a different version of the same one) changes the compressed bytes. Even on this tiny input, level 9 sets a different flag byte in the header.
- A file modification time inside the tar changes the DiffID itself, and through it the config digest, the manifest digest and the index digest.

Real builds add more sources of variation: the `created` timestamps in the config and its history, file mtimes written during `RUN` steps, package-manager caches and logs, the order in which a tool walks a directory, and unpinned base images or packages. The [Reproducible Builds](https://reproducible-builds.org/docs/timestamps/) project standardised [`SOURCE_DATE_EPOCH`](https://reproducible-builds.org/specs/source-date-epoch/) for this. In BuildKit (per its [reproducibility guide](https://github.com/moby/buildkit/blob/master/docs/build-repro.md)):

```bash
export SOURCE_DATE_EPOCH=$(git log -1 --pretty=%ct)
docker buildx build \
  --output type=image,name=registry.example.com/app:1.4.2,push=true,rewrite-timestamp=true .
```

- Since BuildKit 0.11 the Dockerfile frontend uses `SOURCE_DATE_EPOCH` for the `created` fields in the config, history and index annotation; Buildx (≥ 0.10) and `buildctl` (≥ 0.13) propagate the environment variable automatically.
- Since BuildKit 0.13, `rewrite-timestamp=true` also clamps file timestamps inside the layers.
- Pin the base image by digest (`FROM debian:bookworm-slim@sha256:...`) and pin the BuildKit version itself. The [Dangerzone project reported](https://dangerzone.rocks/news/2026-03-02-repro-build/) that a BuildKit upgrade added a field to the image config and changed their digests, and that BuildKit and Buildah produce different digests from the same inputs.

Reproducibility is worth the effort when you need independent rebuilds to match a published digest (supply-chain verification), or when CI rebuilds unchanged services and you want "no change" to mean "same digest, nothing to roll out". When you do not need it, at least do not *depend* on rebuild stability: promote the digest you built, rather than rebuilding per environment.

## 5. The registry protocol

The [distribution spec](https://github.com/opencontainers/distribution-spec/blob/main/spec.md) is a small HTTP API rooted at `/v2/`. The core endpoints:

| Operation | Request | Success |
| --- | --- | --- |
| Resolve a tag or fetch a manifest | `GET /v2/<name>/manifests/<tag-or-digest>` with `Accept` | `200`, `Docker-Content-Digest` header |
| Check a blob | `HEAD /v2/<name>/blobs/<digest>` | `200` with `Content-Length` |
| Fetch a blob (optionally a byte range) | `GET /v2/<name>/blobs/<digest>` | `200` or `206` (often a redirect to object storage or a CDN) |
| Start an upload | `POST /v2/<name>/blobs/uploads/` | `202` with `Location` |
| Upload in chunks / finish | `PATCH <location>` … `PUT <location>?digest=<d>` | `202` … `201` |
| Cross-repository mount | `POST /v2/<name>/blobs/uploads/?mount=<d>&from=<other>` | `201` if mounted, `202` to fall back to upload |
| Push a manifest | `PUT /v2/<name>/manifests/<tag-or-digest>` | `201` |
| List referrers | `GET /v2/<name>/referrers/<digest>` | `200` with an image index |

A pull is therefore: resolve the tag (one manifest GET, or a HEAD to read only the digest), optionally walk an index, fetch the config, then fetch layers in parallel. A push is the reverse, and it is **bottom-up**: blobs first, manifest last. The registry may reject a manifest whose blobs are missing, so a half-finished push never yields a tag that points at nothing.

### Experiment B: the protocol against a real registry

`crane registry serve` runs go-containerregistry's in-memory registry implementation. After pushing the layout from Experiment A as `demo/app:v1`, plain `curl` shows each step:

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

What each line teaches:

- **The digest is computed by the client, not trusted from the server.** The manifest digest is the same value our Python program computed, and the same as `sha256sum` of the response body. A client pulling by digest must hash the body and compare; a client pulling by tag should record the digest it got and use it for everything after that. Pretty-printing or re-serialising a manifest changes its digest, which is why tools always store and forward the original bytes.
- **`Accept` negotiation matters.** A client lists the manifest and index media types it understands. Old clients that only accepted Docker schema 2 manifests were the reason some registries served converted manifests (with different digests) for the same tag.
- **Blobs support `HEAD` and `Range`.** `HEAD` is how push avoids uploading layers the registry already has; `Range` is how interrupted downloads resume, and what lazy-pulling formats build on (section 8).
- **Cross-repository mounts can quietly fall back.** The spec says a successful mount returns `201`; a registry that cannot or will not mount returns `202` and opens an ordinary upload session, and the client uploads the bytes. This registry returned `202`. In production registries the mount also requires pull permission on the source repository, which is why CI pipelines that push the same base layers into many repositories sometimes upload everything every time.
- **Optional APIs need fallbacks.** The referrers API (OCI v1.1) lists artifacts such as signatures and SBOMs whose `subject` field points at a manifest. This registry does not implement it, and the spec requires clients that see `404` to fall back to the **referrers tag schema**: an image index stored under the tag `sha256-<hex of the subject digest>`. Tools like ORAS, cosign and Notation do exactly that, which is why such tags appear in repositories.

A side observation: in this registry a `HEAD` for that blob under a repository it was never pushed to also returned `200`, because the in-memory store is global. Production registries such as [distribution/distribution](https://github.com/distribution/distribution) link blobs into each repository and check authorization per repository; never assume that a digest you know is a digest you may read.

### Tags move, digests do not

```bash
OLD=$(crane digest $R/demo/app:v1)
crane mutate --label build=2 $R/demo/app:v1        # pushes a new config + manifest to the same tag
NEW=$(crane digest $R/demo/app:v1)
curl -s -o /dev/null -w '%{http_code}\n' http://$R/v2/demo/app/manifests/$OLD
```

```text
old sha256:adccee03551126c7f5e589e5d387496ceb5f80279a61311fe6ce2a5abdebdafb
new sha256:22a44da7d2d7d5455b9d023fbbeab35f36eb47624b96996ec5dec43657133fec
old digest still: 200
layers of new manifest: ['sha256:fcac8c1ce5ba', 'sha256:c4097cafe7aa'], config sha256:11868a8cbcac
```

Adding a label rewrote only the config, so the new manifest reuses both layer blobs (no upload), gets a new digest, and the tag now points at it. The old manifest is still pullable by digest. Two operational facts follow: anything that resolved the tag earlier keeps running different content than anything that resolves it now; and deleting or moving tags frees no storage until the registry runs **garbage collection**, which in `distribution` is an offline mark-and-sweep (run in read-only mode or with the registry stopped).

## 6. What Kubernetes actually pulls

The kubelet asks the CRI runtime (containerd or CRI-O) to pull the image reference in the Pod spec, then starts containers from the resulting local image. The [Kubernetes images documentation](https://kubernetes.io/docs/concepts/containers/images/) pins down the defaults:

- If `imagePullPolicy` is omitted and the image is referenced **by digest**, it defaults to `IfNotPresent`.
- If it is omitted and the reference has **no tag**, or uses the conventional floating default tag, it defaults to `Always`.
- If it is omitted and any other tag is used, it defaults to `IfNotPresent`.
- The defaulting happens once, when the object is created, and is not recomputed if you later change the tag.

`Always` does not mean "download every layer every time": the kubelet resolves the reference against the registry and only fetches blobs it lacks. It does mean that every Pod start depends on the registry being reachable, so a registry outage stops scale-ups and rescheduling for every workload using `Always`, even with images already cached on the node.

`IfNotPresent` with a mutable tag is the classic mixed-fleet bug: nodes that pulled `app:v1` before the tag moved keep the old content forever, nodes that pull later get the new one, and `kubectl get pods` shows the same image string on both. The robust pattern, recommended by the documentation itself, is to deploy by digest:

```yaml
containers:
  - name: api
    # The tag is informational; when a digest is present, only the digest is used.
    image: registry.example.com/team/api:1.4.2@sha256:22a44da7d2d7d5455b9d023fbbeab35f36eb47624b96996ec5dec43657133fec
```

Tools like Kustomize's `images:` transformer, Argo CD Image Updater and Flux image automation can rewrite tags into digests at deploy time, so humans keep readable tags and the cluster runs immutable references. One subtlety: for a multi-arch image, pin the **index** digest (the one `crane digest` or `docker buildx imagetools inspect` reports for the tag) if your nodes have mixed architectures; pinning a per-platform manifest digest makes `arm64` nodes fail to start an `amd64`-only manifest.

Two kubelet settings shape pull behaviour on busy nodes:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
serializeImagePulls: false      # default true: one pull at a time per node
maxParallelImagePulls: 4        # stable since v1.35; requires serializeImagePulls: false when >= 2
```

With serial pulls, a large image for one Pod delays every other Pod on the node that needs a new image. Parallel pulls fix that head-of-line blocking at the cost of competing for disk and network; the limit keeps a node from overloading itself during a mass reschedule.

Finally, `IfNotPresent` used to have a security hole: a Pod without registry credentials could start a private image that another Pod had already pulled onto the node. The `KubeletEnsureSecretPulledImages` feature (alpha in 1.33, beta and on by default in 1.35) makes the kubelet verify that the requesting Pod's credentials were the ones that pulled the image, controlled by `imagePullCredentialsVerificationPolicy` (default `NeverVerifyPreloadedImages`).

## 7. Why pulls are slow

A classic pull of a layer is a strictly sequential pipeline: download the whole blob, decompress it (gzip decompression of a single stream is inherently single-threaded), verify the DiffID, and unpack every file into a snapshot directory, often with an `fsync` per layer. Only when every layer is unpacked can the container start.

The FAST '16 paper [Slacker: Fast Distribution with Lazy Docker Containers](https://www.usenix.org/conference/fast16/technical-sessions/presentation/harter) measured 57 containerized applications and found that pulling accounted for 76% of container start time, while only 6.4% of the pulled data was read before the containers began useful work. The images and tools have changed since 2016, but the shape is still familiar: images carry compilers, locales, documentation and libraries the process never touches during start-up.

Before reaching for new formats, the cheap levers are usually larger:

- **Make images smaller.** Multi-stage builds, distroless or minimal bases, no build toolchains in runtime images, no package-manager caches. Every byte not shipped is a byte not downloaded, decompressed, unpacked and scanned.
- **Order layers by change frequency.** Base image, then system packages, then language dependencies, then application code. A code change then invalidates only the top layer, and nodes already have the rest under the same ChainIDs.
- **Avoid one giant layer.** Download and unpack of different layers proceed in parallel; a single 3 GB layer is a single sequential stream.
- **Consider zstd.** `application/vnd.oci.image.layer.v1.tar+zstd` is a standard media type, and zstd generally decompresses much faster than gzip. BuildKit can emit it with `--output type=image,compression=zstd`. Older runtimes cannot read it, so check your node fleet (and every scanner and mirror in the path) first.
- **Keep bytes close to nodes** (section 9) and pre-pull large, stable images (for example with a DaemonSet or a node image that already contains them).

## 8. Lazy pulling: making layers seekable

Lazy pulling starts the container *before* the layers are local, fetching file contents on demand with HTTP Range requests and filling in the rest in the background. The obstacle is gzip: a gzip stream can only be decompressed from the beginning, and tar has no index, so "read `/usr/lib/libfoo.so`" means decompressing everything before it.

Every lazy format solves the same two problems: **find** a file (a table of contents with offsets) and **decompress** it independently (compression restarted at file or chunk boundaries).

### Experiment C: a seekable gzip layer in 40 lines

A gzip file may consist of several *members* concatenated back to back, and a standard decoder treats the concatenation as one stream. So if every tar entry is compressed as its own member, the blob is still a perfectly ordinary `tar+gzip` layer, but a reader holding a table of contents can decompress any single file in isolation. This is the core trick of [stargz/eStargz](https://github.com/containerd/stargz-snapshotter/blob/main/docs/estargz.md).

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
        member = gzip.compress(hdr + body, mtime=0)          # one gzip member per file
        toc.append({"name": name, "offset": len(blob), "csize": len(member),
                    "inner": len(hdr), "size": len(data),
                    "digest": "sha256:" + hashlib.sha256(data).hexdigest()})
        blob += member
    blob += gzip.compress(b"\0" * 2 * tarfile.BLOCKSIZE, mtime=0)   # tar end-of-archive
    return bytes(blob), toc

def read_via_range(url, e):
    req = urllib.request.Request(url, headers={
        "Range": f"bytes={e['offset']}-{e['offset'] + e['csize'] - 1}"})
    with urllib.request.urlopen(req) as r:
        assert r.status == 206, r.status
        chunk = r.read()
    data = gzip.decompress(chunk)[e["inner"]:e["inner"] + e["size"]]
    assert "sha256:" + hashlib.sha256(data).hexdigest() == e["digest"]   # verify per file
    return data, len(chunk)
```

The layer holds 32 files of 256 KiB of pseudo-random (incompressible) data plus a small `app/run` script. It was pushed with `crane append -f lazy.tar.gz`, which kept the compressed blob unchanged, and then read back from the registry's blob endpoint:

```text
blob digest sha256:930da57f19fe731821c67f9c0d6e061906d211552497aa8de083f1b74b507a51 8395114 bytes
plain tar.gz reader: 33 entries, contents match: True
layer in registry sha256:930da57f19fe731821c67f9c0d6e061906d211552497aa8de083f1b74b507a51
Range read of app/run: 94 bytes fetched of 8395114 (0.001%) -> echo ready
```

- A legacy reader (Python's `tarfile` in `r:gz` mode) extracts all 33 entries correctly, so the layer is backwards compatible.
- With the table of contents, starting `app/run` needed one 94-byte Range request instead of 8 MB.
- The price is compression ratio: each member restarts the compressor with an empty dictionary. Here the blob was only 561 bytes larger than a single-member gzip of the same tar, but that is because random data does not compress anyway; with many small, compressible files the loss is larger, which is why real formats also split large files into chunks and keep small files together where possible.

What the toy leaves out is exactly what makes the real formats work: storing the TOC *inside* the layer and locating it via a fixed-size footer, verifying the TOC itself against a digest recorded in the manifest, per-chunk digests, a FUSE or kernel filesystem that serves reads while fetching, background prefetch of the files the application will need first, and a local cache.

### The real formats

| Format | Where the index lives | Needs image conversion | How files are served | Ecosystem |
| --- | --- | --- | --- | --- |
| [eStargz](https://github.com/containerd/stargz-snapshotter/blob/main/docs/estargz.md) | TOC inside the gzip layer, footer at the end; TOC digest in a layer annotation | Yes (`ctr-remote`, `nerdctl image convert --estargz`, BuildKit) | FUSE, via the stargz snapshotter | containerd; Podman/CRI-O via additional layer store |
| [SOCI](https://github.com/awslabs/soci-snapshotter) | Separate index artifact (zTOC per layer with decompression checkpoints) | v1: no; v2: lightweight conversion that binds the index to the image | FUSE, via the SOCI snapshotter | containerd, AWS Fargate |
| [Nydus](https://github.com/dragonflyoss/nydus) | RAFS metadata blob separate from chunked data blobs | Yes (`nydusify`) | FUSE, virtiofs, or in-kernel EROFS with fscache on-demand reads (Linux 5.19+) | containerd via nydus snapshotter, Dragonfly |
| [zstd:chunked](https://github.com/containers/storage/blob/main/docs/containers-storage-zstd-chunked.md) | TOC in zstd skippable frames at the end of a standard `+zstd` layer | Yes (at push time) | Not lazy: **partial** pull of only the chunks not already on disk, deduplicated against local files | Podman, CRI-O, Buildah; BuildKit export |

The design choices are real trade-offs:

- **Conversion vs. separate index.** eStargz, Nydus and zstd:chunked produce new layer bytes, hence new digests, so signatures made over the original image do not cover the converted one. SOCI v1 avoided conversion by attaching an index through the referrers API, but then an index could appear or disappear under an image that was already deployed and change its runtime behaviour. [SOCI Index Manifest v2](https://github.com/awslabs/soci-snapshotter/blob/main/docs/soci-index-manifest-v2.md) (snapshotter v0.10.0) reversed that choice: the image and its SOCI index are bound together by a new image index, and v1 indexes are no longer consumed by default.
- **Lazy vs. partial.** Lazy loading cuts time-to-start but moves registry latency into the application's first file reads; a slow or unavailable registry now shows up as stalled I/O inside a running container. Partial pulling (zstd:chunked) still downloads everything it needs before starting, but skips files the node already has from other images, which helps most when many images share content at file level but not at layer level.
- **Integrity.** A classic pull verifies the DiffID of the whole layer before anything runs. A lazy pull cannot do that, so every format must verify the TOC and each chunk as it is read, and the TOC must be bound to the trusted manifest. containers/storage is explicit about the risk: its `insecure_allow_unpredictable_image_contents` option, which permits eStargz and early zstd:chunked layers, warns that a partial pull and a full pull of such layers may not produce the same content. Recent containers-storage releases also ship with `enable_partial_images` disabled by default.
- **Which workloads benefit.** Large images with small start-up working sets (ML runtimes carrying CUDA libraries, language images with full toolchains, CI job images) gain the most. Small, already-minimal images gain little and add a FUSE daemon to the data path of every file read.

## 9. Moving bytes closer to nodes

Even with perfect images, a thousand nodes pulling the same new release at once means a thousand identical downloads from one registry. Content addressing makes caching easy, because a blob identified by its digest can be served by *anyone* and verified by the client.

**Mirrors and pull-through caches.** containerd configures them per upstream registry in [`hosts.toml`](https://github.com/containerd/containerd/blob/main/docs/hosts.md) (with `config_path = "/etc/containerd/certs.d"` set in the CRI registry configuration):

```toml
# /etc/containerd/certs.d/docker.io/hosts.toml
server = "https://registry-1.docker.io"

[host."https://mirror.internal.example.com"]
  capabilities = ["pull", "resolve"]
```

Hosts are tried in order and the upstream `server` is the fallback. Giving a mirror only `pull` (not `resolve`) means tags are still resolved upstream, so a stale mirror cannot serve an old tag, while blobs, which are immutable, come from the mirror. That split is usually what you want for mutable tags; for digest references, `resolve` on the mirror is safe. Most managed registries (ECR, Artifact Registry, ACR, Harbor) also offer pull-through cache repositories, which double as protection against upstream rate limits and outages.

**Peer-to-peer.** In large clusters the node that just pulled a blob is the closest copy for its neighbours. [Spegel](https://github.com/spegel-org/spegel) runs a stateless mirror on every node that serves blobs from the local containerd content store and finds peers through a DHT; [Dragonfly](https://d7y.io/) and Uber's [Kraken](https://github.com/uber/kraken) split blobs into pieces and distribute them like BitTorrent. All of them rely on the client verifying digests, so a compromised peer can slow you down but not substitute content.

**Shrinking the dependency on the registry.** Pin by digest and use `IfNotPresent` so restarts and reschedules onto warm nodes do not need the registry at all; pre-pull critical images (CNI, CSI, ingress, log agents) into node images; and replicate images into a registry in the same region or cloud as the cluster rather than pulling across the internet at scale-up time.

## 10. Incident runbooks

- **"Same tag, different behaviour on different nodes."** Compare `crictl inspecti <image>` (or `crictl images --digests`) across nodes; different `repoDigests` confirm a moved tag. Fix by deploying by digest; short term, roll the Deployment after forcing a fresh resolve.
- **`ErrImagePull` / `ImagePullBackOff`.** `kubectl describe pod` shows the registry's response: `401/403` (credentials, or the new credential verification), `404` (wrong repository, tag or platform: "no matching manifest for linux/arm64"), `429` (upstream rate limit; add a pull-through cache or mirror), or timeouts (network or a cold, huge layer).
- **Pods slow to start but images unchanged.** Check whether the node had to pull at all (events show "Pulling" vs "Container image ... already present"), whether `serializeImagePulls` is blocking behind another large image, and whether image garbage collection (`imageGCHighThresholdPercent`) evicted layers you need.
- **"Our rebuild produced a different digest."** Diff the configs first (`crane config` on both), then the layer lists; if DiffIDs match but blob digests differ, it is compression; if DiffIDs differ, it is content or timestamps inside the tar.
- **A secret was committed into a layer.** Removing it in a later build does not help for any image already pushed. Rotate the secret, delete the affected manifests, and run registry garbage collection; assume every mirror and cache has a copy.
- **Registry storage keeps growing after deleting tags.** Untagged manifests and their unreferenced blobs remain until garbage collection runs; schedule it, and set retention rules for CI tags.

## Checklist

- Deploy by digest (index digest for multi-arch); keep tags for humans. Never let an environment depend on a tag not moving.
- Promote the digest you built through environments rather than rebuilding per environment.
- Pin base images by digest, set `SOURCE_DATE_EPOCH`, and use `rewrite-timestamp=true` if you need reproducible digests. Pin the builder version too.
- Order Dockerfile steps by change frequency, use multi-stage builds, set ownership at `COPY` time, and keep secrets out of layers with secret mounts.
- Measure image size and pull time per service; split giant layers; evaluate zstd once every consumer supports it.
- Configure a regional mirror or pull-through cache with `pull`-only capability for mutable tags; consider P2P distribution for large clusters or large images.
- Tune `serializeImagePulls: false` with a sensible `maxParallelImagePulls` on nodes that start many different images.
- Pilot lazy pulling (SOCI, eStargz or Nydus) only for large images with small start-up working sets, and monitor registry latency as application latency.
- Run registry garbage collection and retention policies; treat image storage as a lifecycle, not an append-only log.

## Summary

- An image is a Merkle DAG of content-addressed blobs: an index points to per-platform manifests, a manifest points to a config and ordered layers, and every pointer carries a media type, size and SHA-256 digest of exact bytes. Tags are the only mutable names.
- Each layer has three identities: the blob digest of the compressed bytes (transfer and registry dedup), the DiffID of the uncompressed tar (verification after decompression), and the ChainID of the ordered stack (snapshot reuse on nodes).
- Layers are changesets. Whiteouts and opaque directories hide lower content but never remove it from the image, so deletions in later layers neither shrink images nor hide secrets.
- Any perturbed byte (a gzip header timestamp, a compression level, a file mtime) changes digests up the chain; `SOURCE_DATE_EPOCH`, `rewrite-timestamp` and pinned inputs make builds reproducible.
- The distribution API is a dozen HTTP endpoints. Clients verify digests themselves, push bottom-up, reuse blobs with `HEAD` and cross-repository mounts, and must implement fallbacks such as `202` on mount and the `sha256-<hex>` referrers tag.
- In Kubernetes, pull policy defaults depend on how the image is referenced; digests plus `IfNotPresent` give consistent fleets and less registry dependency.
- Slow pulls come from downloading, decompressing and unpacking everything before start, although containers read only a small part at start-up. Seekable formats (eStargz, SOCI, Nydus) make start lazy, zstd:chunked makes pulls partial, and each trades conversion, integrity and runtime dependencies differently. Mirrors and peer-to-peer distribution work because content addressing lets any copy be verified.

## References

- OCI Image Format Specification: [overview](https://github.com/opencontainers/image-spec/blob/main/spec.md), [descriptors](https://github.com/opencontainers/image-spec/blob/main/descriptor.md), [image manifest](https://github.com/opencontainers/image-spec/blob/main/manifest.md), [image index](https://github.com/opencontainers/image-spec/blob/main/image-index.md), [image configuration and ChainID](https://github.com/opencontainers/image-spec/blob/main/config.md), [layers and whiteouts](https://github.com/opencontainers/image-spec/blob/main/layer.md), [image layout](https://github.com/opencontainers/image-spec/blob/main/image-layout.md)
- [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec/blob/main/spec.md), including cross-repository mounting, the referrers API and the referrers tag schema
- Kubernetes documentation: [Images](https://kubernetes.io/docs/concepts/containers/images/) (pull policy defaulting, serial and parallel pulls, image pull credential verification); [KEP-3673: kubelet limit of parallel image pulls](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/3673-kubelet-parallel-image-pull-limit); [Kubernetes 1.27: updates on speeding up Pod startup](https://kubernetes.io/blog/2023/05/15/speed-up-pod-startup/)
- Tyler Harter et al., [Slacker: Fast Distribution with Lazy Docker Containers](https://www.usenix.org/conference/fast16/technical-sessions/presentation/harter), FAST '16
- containerd: [stargz snapshotter and the eStargz format](https://github.com/containerd/stargz-snapshotter/blob/main/docs/estargz.md), [registry host configuration (`hosts.toml`)](https://github.com/containerd/containerd/blob/main/docs/hosts.md)
- AWS: [SOCI snapshotter](https://github.com/awslabs/soci-snapshotter), [SOCI Index Manifest v2](https://github.com/awslabs/soci-snapshotter/blob/main/docs/soci-index-manifest-v2.md), [Improving Amazon ECS deployment consistency with SOCI Index Manifest v2](https://aws.amazon.com/blogs/containers/improving-amazon-ecs-deployment-consistency-with-soci-index-manifest-v2/)
- [Nydus image service](https://github.com/dragonflyoss/nydus) and [Dragonfly](https://d7y.io/)
- containers/storage: [zstd:chunked](https://github.com/containers/storage/blob/main/docs/containers-storage-zstd-chunked.md), [containers-storage.conf pull options](https://github.com/containers/container-libs/blob/main/storage/docs/containers-storage.conf.5.md)
- BuildKit: [build reproducibility and `SOURCE_DATE_EPOCH`](https://github.com/moby/buildkit/blob/master/docs/build-repro.md); Reproducible Builds: [timestamps](https://reproducible-builds.org/docs/timestamps/) and the [`SOURCE_DATE_EPOCH` specification](https://reproducible-builds.org/specs/source-date-epoch/); Dangerzone, [Reproducing the reproducible images](https://dangerzone.rocks/news/2026-03-02-repro-build/)
- [go-containerregistry and crane](https://github.com/google/go-containerregistry), [distribution/distribution](https://github.com/distribution/distribution), [Spegel](https://github.com/spegel-org/spegel), [Kraken](https://github.com/uber/kraken)
