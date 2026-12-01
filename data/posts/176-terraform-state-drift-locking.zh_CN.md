---
title: "Terraform 状态、漂移与锁：plan 如何知道世界上有什么，以及如何让它保持诚实"
tag: devops
description: Terraform 状态文件里到底有什么（资源地址、Provider 返回的 ID、serial 与 lineage、schema 版本、依赖关系）；plan 如何把上一次的状态、对真实世界的刷新和你的配置三者合并；为什么同样的漂移在不同 Provider 下呈现方式完全不同（取决于 Read 实现）；refresh-only 计划如何让你“接受”而不是“回滚”漂移；本地 fcntl 锁与 S3 条件写入锁文件如何阻止并发写入；serial 与 lineage 如何拒绝过期或无关的状态；moved、import、removed 块如何在不销毁任何东西的前提下重构；为什么密钥会进入状态，以及临时资源、只写属性和 OpenTofu 状态加密带来了什么变化；生产环境如何做漂移检测——并附一组基于 Terraform 1.17.2 的可复现实验
date: "2026-12-01T12:38:00.000Z"
---

## 目标

Terraform 以声明式方式描述基础设施：你写下“应该存在什么”，`terraform plan` 展示差异，`terraform apply` 消除差异。这听起来很像 Kubernetes 控制器，但有一个关键区别：控制器始终在监视实时 API；而 Terraform 只有在有人运行它时才工作，两次运行之间，它用一个 JSON 文档记住整个世界——这就是**状态（state）**。

几乎所有让人头疼的 Terraform 事故，本质上都是状态事故：

- 有人只是重命名了一个 resource 块，plan 却要销毁并重建一个数据库；
- 故障期间在控制台做的紧急修改，被下一次 plan 悄悄回滚，而 apply 之前没人注意到；
- 两个 CI 任务同时 apply，后一个覆盖了前一个的状态；
- 某台笔记本把一周前的状态推送覆盖了当前状态；
- 数据库密码以明文躺在一个半个公司都能读的 S3 桶里；
- 自动扩缩容器和 Terraform 永远在争抢同一个字段。

本文解释这些现象背后的机制，让每一种情况都变得可预测：

1. 状态是什么，文件里有什么。
2. plan 是怎么算出来的：上一次状态、刷新、配置，以及 Provider 协议。
3. 漂移：如何被发现、为什么不同 Provider 呈现不同，以及“回滚”与“接受”之间的选择。
4. 锁：本地后端的 `fcntl` 锁与 S3 后端的条件写入锁文件。
5. serial 与 lineage：Terraform 如何拒绝过期和无关的状态。
6. 不销毁地重构：`moved`、`import`、`removed` 块。
7. 状态中的密钥、临时资源、只写属性与状态加密。
8. 如何拆分状态、控制爆炸半径。
9. 生产中的漂移检测，以及 Terraform 与持续调和类工具的对比。
10. 常见事故的处置手册与检查清单。

下文所有命令输出都来自同一台 Debian 13 x86-64 机器，运行 Terraform 1.17.2，Provider 为 `hashicorp/local` 2.9.1、`hashicorp/random` 3.9.1 和 `Mastercard/restapi` 3.0.0。为了得到一个会“自己漂移”的“云 API”，实验使用了一个约 30 行的 Python HTTP 服务，把 JSON 对象存在内存里；对它执行一次 `curl -X PUT`，就相当于有人在云控制台上点了一下。

## 1. 状态是什么，为什么需要它

Terraform 文档列出了状态的用途：[把配置映射到真实世界的对象、记录依赖等元数据、性能，以及团队成员之间的同步](https://developer.hashicorp.com/terraform/language/state/purpose)。其中第一条最本质。像下面这样的一个块：

```hcl
resource "aws_instance" "web" { ... }
```

并没有说明它指的是你账号里的*哪一台*实例。云平台在创建时分配 ID（`i-0abc...`），Terraform 必须记住地址 `aws_instance.web` 绑定到了这个 ID。标签做不到这一点：不是所有 API 都支持标签，任何人都能修改标签，两份配置也可能声称拥有同一个标签。

第二条更微妙。当你删除一个 resource 块时，配置里已经不再说明这个资源依赖了什么，但 Terraform 仍然需要按正确顺序销毁它（比如先删实例，再删它所在的子网）。状态为每个实例记录了 `dependencies`，因此即使创建它的配置已经消失，销毁顺序依然正确。

### 状态文件的结构

一个包含随机后缀、生成的密码和本地文件的小配置：

```hcl
terraform {
  required_providers {
    local  = { source = "hashicorp/local" }
    random = { source = "hashicorp/random" }
  }
}

resource "random_id" "suffix" {
  byte_length = 4
}

resource "random_password" "db" {
  length  = 20
  special = false
}

resource "local_file" "config" {
  filename = "${path.module}/out/app-${random_id.suffix.hex}.conf"
  content  = "replicas = 3\n"
}
```

`terraform apply` 之后，用一小段 Python 脚本汇总 `terraform.tfstate`：

```text
{'version': 4, 'terraform_version': '1.17.2', 'serial': 4, 'lineage': '2515c8c8-3c51-fced-dc82-42e4bb788285'}
managed local_file config provider["registry.terraform.io/hashicorp/local"] ['schema_version', 'attributes', 'sensitive_attributes', 'identity_schema_version', 'dependencies']
   {'id': 'c375c7ca21cf7c39857cd96e597bf9ea5cc5d339', 'filename': './out/app-73dd23ea.conf', 'content_sha256': 'ec6ed013...'}
managed random_id suffix provider["registry.terraform.io/hashicorp/random"] ['schema_version', 'attributes', 'sensitive_attributes', 'identity_schema_version']
managed random_password db provider["registry.terraform.io/hashicorp/random"] ['schema_version', 'attributes', 'sensitive_attributes', 'identity_schema_version']
  result in state: LeIV... len 20 sensitive_attributes [[{'type': 'get_attr', 'value': 'bcrypt_hash'}], [{'type': 'get_attr', 'value': 'result'}]]
```

各字段的作用：

| 字段 | 含义 |
| --- | --- |
| `version: 4` | 状态*文件格式*版本（自 Terraform 0.12 起未变），不是 Terraform 版本。 |
| `terraform_version` | 最后一次写入该文件的 Terraform 版本。 |
| `serial` | 计数器，每当写入改变了快照内容就递增。这里一次 apply 三个资源后 serial 为 4：Terraform 在 apply 过程中可能写入中间快照，而不只是在结束时写一次。 |
| `lineage` | 状态首次创建时分配的 UUID，“同一份”状态之后的每个快照都保留它。 |
| `resources[].mode/type/name` | 地址（`managed` 或 `data`、`local_file`、`config`）。使用 `count`/`for_each` 时，`instances[]` 中带有 `index_key`。 |
| `provider` | 拥有该对象的完整 Provider 地址；即使配置已删除，也需要它来销毁对象。 |
| `attributes` | 每个属性最后一次已知的值，包括 `id` 这类计算出来的属性。 |
| `schema_version` | Provider 的 schema 变化时，用于升级已存储的属性（`UpgradeResourceState`）。 |
| `identity_schema_version` | 资源身份（resource identity），一种比不透明的 `id` 字符串更结构化的标识，用于导入与查找。 |
| `sensitive_attributes` | 在界面输出中需要脱敏的属性路径。它**不**意味着值被加密。 |
| `dependencies` | 创建时该实例依赖的地址（这里 `local_file.config` 依赖 `random_id.suffix`）。 |

注意输出的最后一行：生成的密码以明文存在文件里。第 7 节会回到这个问题。

## 2. plan 是如何计算的

`terraform plan` 是一次三方比较：

```text
          上一次的状态（Terraform 最后记录的内容）
                       |
                       v   对每个托管实例调用 ReadResource（刷新）
          刷新后的状态（Provider 报告的当前真实情况）
                       |
       配置  ---->  对每个实例调用 PlanResourceChange
                       |
                       v
          拟执行动作：create / update in-place / replace / destroy / no-op
```

Terraform Core 并不知道 EC2 实例或 DNS 记录是什么。所有与具体资源相关的操作都通过 [Provider 插件协议](https://developer.hashicorp.com/terraform/plugin/terraform-plugin-protocol) 进行，这是一个 gRPC 接口，托管资源相关的主要 RPC 包括：

- `UpgradeResourceState`：把已存储的属性改写为 Provider 当前的 schema。
- `ReadResource`：根据已存储的属性，返回真实世界的当前值，或表明对象已不存在。
- `PlanResourceChange`：根据旧值与期望值，返回计划值、哪些属性要到 apply 时才知道，以及变更是否需要替换。
- `ApplyResourceChange`：执行创建、更新或删除。
- `ImportResourceState`：把导入 ID 转换为初始状态对象。

由此有两个推论。第一，plan 的质量受限于 Provider 的 `ReadResource`：如果 Provider 不从 API 读回某个属性，Terraform 就无法检测这个属性的漂移。第二，“是否会被替换”由 Provider 的 schema（`RequiresReplace`）决定，而不是 Terraform Core。

Terraform 有三种规划模式（[plan 命令文档](https://developer.hashicorp.com/terraform/cli/commands/plan)）：

- **普通模式**：刷新，然后提出让现实与配置一致的变更。
- **销毁模式**（`-destroy`）：提出销毁状态中的全部对象。
- **仅刷新模式**（`-refresh-only`）：刷新，并只提出更新*状态*以匹配现实，不触碰基础设施。它在 Terraform 0.15.4 中加入，作为 `terraform refresh` 的可审查替代——后者会在不给你看任何东西的情况下直接写状态（[0.15.4 changelog](https://github.com/hashicorp/terraform/blob/v0.15/CHANGELOG.md)）。

另外还有 `-refresh=false`，它完全跳过 `ReadResource`，直接拿配置与已存储状态比较。在超大配置上更快，但对漂移视而不见。下面的实验正好展示了这一点。

## 3. 漂移：发现它，并决定如何处理

漂移指真实对象与状态记录的不再一致。原因通常很平常：紧急的控制台修改、其他自动化（自动扩缩容、Operator、会加标签的安全工具）、云端默认值改变，或者另一份 Terraform 配置也在管理同一个对象。

### 实验 A：看起来像“被删除”的漂移

在 Terraform 之外修改 `local_file.config` 管理的文件：

```bash
echo "replicas = 5" > out/app-73dd23ea.conf
terraform plan
```

```text
local_file.config: Refreshing state... [id=c375c7ca21cf7c39857cd96e597bf9ea5cc5d339]
  # local_file.config will be created
  + resource "local_file" "config" {
      + content              = <<-EOT
            replicas = 3
        EOT
      ...
Plan: 1 to add, 0 to change, 0 to destroy.
```

Terraform 并没有说“content 从 3 变成了 5”，而是说资源不存在、需要创建。仅刷新计划证实了 Provider 是如何理解这次漂移的：

```text
Note: Objects have changed outside of Terraform
  # local_file.config has been deleted
  - resource "local_file" "config" {
      - content              = <<-EOT
            replicas = 3
        EOT -> null
      ...
```

原因在 Provider 的 `Read` 里。[`local_file` 资源](https://github.com/hashicorp/terraform-provider-local/blob/main/internal/provider/resource_local_file.go) 用内容的 SHA-1 作为 ID，当磁盘上文件的哈希不再等于这个 ID 时，就把对象从状态中移除：

```go
outputChecksum := sha1.Sum(outputContent)
if hex.EncodeToString(outputChecksum[:]) != state.ID.ValueString() {
    resp.State.RemoveResource(ctx)
    return
}
```

而使用 `-refresh=false` 时，Terraform 根本不调用 `Read`，同样的漂移完全不可见：

```text
=== refresh=false
Terraform has compared your real infrastructure against your configuration
and found no differences, so no changes are needed.
```

这条经验可以推广：“漂移长什么样”是每个 Provider 读取逻辑的属性。有的报告精确的原地差异，有的报告删除，有的根本不读回某些字段。

### 实验 B：API 对象上的原地漂移

REST 实验模拟一个带最小和最大节点数的节点池：

```hcl
provider "restapi" {
  uri                  = "http://127.0.0.1:18080"
  write_returns_object = true
}

resource "restapi_object" "pool" {
  path              = "/pools"
  data              = jsonencode({ name = "web", min_nodes = 3, max_nodes = 10 })
  ignore_changes_to = ["id"]
}
```

（之所以有 `ignore_changes_to = ["id"]`，是因为服务器会往对象里加一个 `id` 字段。第一版实验没有它，结果出现了*永久差异*：接受漂移之后，每次 plan 仍然想把 `id` 从 `data` 中删掉。服务器添加的字段和 Provider 的规范化处理，是“plan 永远不干净”最常见的根源。）

`apply` 之后 plan 是干净的（`-detailed-exitcode` 返回 0）。然后有人“在控制台里扩容”：

```bash
curl -s -X PUT -d '{"name":"web","min_nodes":5,"max_nodes":10}' localhost:18080/pools/1
```

仅刷新计划报告了世界中发生的变化：

```text
Note: Objects have changed outside of Terraform
  # restapi_object.pool has changed
  ~ resource "restapi_object" "pool" {
      ~ data              = jsonencode(
          ~ {
              ~ min_nodes = 3 -> 5
                name      = "web"
                # (1 unchanged attribute hidden)
            }
        )
This is a refresh-only plan, so Terraform will not take any actions to undo
these.
```

普通 plan 则提出回滚：

```text
  # restapi_object.pool will be updated in-place
  ~ resource "restapi_object" "pool" {
      ~ data              = jsonencode(
          ~ {
              ~ min_nodes = 5 -> 3
...
Plan: 0 to add, 1 to change, 0 to destroy.
```

此时 `terraform plan -detailed-exitcode` 的退出码为 `2`（0 表示无变更，1 表示出错，2 表示有变更），定时漂移检查正是依据它来判断。

接下来有两种合理的应对。

**回滚**（配置是唯一事实来源）：`terraform apply`。

```text
restapi_object.pool: Modifying... [id=1]
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
{"max_nodes": 10, "min_nodes": 3, "name": "web", "id": "1"}
```

**接受**（这次修改是对的，比如是故障期间做的）：先把现实记录进状态，再让配置表达同样的内容。

```text
$ terraform apply -refresh-only -auto-approve
Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
$ terraform plan -detailed-exitcode     # 配置里仍是 3
exit 2
$ sed -i 's/min_nodes = 3/min_nodes = 5/' main.tf
$ terraform plan -detailed-exitcode
exit 0
```

注意顺序：只把现实接受进状态是不够的。只要配置里还写着 3，下一次普通 apply 就会把它改回 3。配置变更必须进入版本控制，否则这个“修复”会被下一次无关的发布撤销。紧急修改被悄悄回滚，最常见的就是这种方式。

### 由别的系统拥有的字段：`ignore_changes`

有时漂移是长期且有意为之的：自动扩缩容器拥有期望副本数，安全工具会添加标签。`lifecycle` 元参数 [`ignore_changes`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) 告诉 Terraform 不再为列出的属性提出更新：

```hcl
resource "restapi_object" "pool" {
  path = "/pools"
  data = jsonencode({ name = "web", min_nodes = 3, max_nodes = 10 })

  lifecycle {
    ignore_changes = [data]
  }
}
```

加上之后，同样的控制台修改得到 “No changes”，退出码为 0。代价在这个例子里一目了然：`data` 是一整个 JSON，忽略它就忽略了里面的*一切*，包括 `max_nodes`。对于类型良好的 Provider，你可以只忽略一个属性；例如 AWS Provider 的 [`aws_ecs_service` 文档](https://github.com/hashicorp/terraform-provider-aws/blob/main/website/docs/r/ecs_service.html.markdown) 就给出了 `ignore_changes = [desired_count]`，用于由 Application Auto Scaling 伸缩的服务。忽略粒度过粗的属性，正是真实漂移被忽视几个月的原因。

## 4. 锁：同一时间只允许一个写者

针对同一份状态的两次并发 apply 是典型的丢失更新问题：两者都读到 serial N，都写入 N+1，后者覆盖了前者对已创建对象的记录，对象就成了孤儿。因此 Terraform [对所有可能写状态的操作加锁](https://developer.hashicorp.com/terraform/language/state/locking)。

### 实验 C：本地后端

用一个 provisioner 会休眠 8 秒的资源，让锁保持足够长的时间以便观察：

```hcl
resource "terraform_data" "slow" {
  triggers_replace = ["v4"]
  provisioner "local-exec" {
    command = "sleep 8"
  }
}
```

一个 `apply` 在后台运行时，状态文件旁边出现了锁文件：

```text
{
    "ID": "e8f0925f-b3d8-cbce-1bc6-99f980483323",
    "Operation": "OperationTypeApply",
    "Info": "",
    "Who": "<user>@<host>",
    "Version": "1.17.2",
    "Created": "2026-12-01T12:36:23.246639525Z",
    "Path": "terraform.tfstate"
}
```

第二条命令立即失败（退出码 1）：

```text
Error: Error acquiring the state lock
Error message: resource temporarily unavailable
Lock Info:
  ID:        e8f0925f-b3d8-cbce-1bc6-99f980483323
  Path:      terraform.tfstate
  Operation: OperationTypeApply
  ...
Terraform acquires a state lock to protect the state from being written
by multiple users at the same time.
```

“resource temporarily unavailable” 就是内核返回的 `EAGAIN`：本地后端用 `fcntl(F_SETLK)` 获取 POSIX 记录锁（[`filesystem_lock_unix.go`](https://github.com/hashicorp/terraform/blob/v1.17.2/internal/states/statemgr/filesystem_lock_unix.go)）。那个 JSON 文件只是给人看的元数据，真正的互斥来自内核锁，进程退出时会自动释放。加上 `-lock-timeout=30s` 后，第二条命令不再失败，而是打印 `Acquiring state lock. This may take a few moments...` 并等待，7.0 秒后第一个 apply 释放锁，它随即成功。

### 远程后端

本地文件锁只能保护一台机器，所以团队会使用远程后端。对 S3 来说，先后有过两种锁机制：

- **DynamoDB**（`dynamodb_table`）：对一张以 `LockID` 为键的表做条件 `PutItem`。在 Terraform 1.11 中被弃用。
- **S3 原生锁文件**（`use_lockfile = true`）：自 Terraform 1.11 起正式可用（[1.11 changelog](https://github.com/hashicorp/terraform/blob/v1.11/CHANGELOG.md)）。Terraform 用带 `If-None-Match: *` 的条件 `PutObject` 写入 `<key>.tflock`（[`client.go`](https://github.com/hashicorp/terraform/blob/v1.17.2/internal/backend/remote-state/s3/client.go)）。如果对象已存在，S3 会拒绝写入，这就在不引入第二个服务的情况下得到了原子的“不存在才创建”。

```hcl
terraform {
  backend "s3" {
    bucket       = "example-bucket"
    key          = "network/prod/terraform.tfstate"
    region       = "us-east-1"
    use_lockfile = true
  }
}
```

[S3 后端文档](https://developer.hashicorp.com/terraform/language/backend/s3) 指出锁文件需要 `s3:GetObject`、`s3:PutObject` 和 `s3:DeleteObject` 权限，并强烈建议开启桶版本控制，以便恢复旧版本状态。HCP Terraform、Kubernetes 后端（使用 Lease 对象）、`gcs` 后端等都有各自的锁实现；并非所有后端都支持锁，依赖它之前要先确认。

与本地 `fcntl` 锁不同，远程锁**不会**在进程死亡时消失。一个在 apply 中途被杀掉的 CI Runner 会留下 `<key>.tflock`，之后的每次运行都会报锁错误。`terraform force-unlock <ID>` 可以移除它；ID 充当一次性随机数（nonce），防止你误删别人更新的锁。文档的警告很重要：只有在确定持锁者已经死掉时才能强制解锁，否则你亲手制造了锁本来要阻止的“双写者”局面。

## 5. serial 与 lineage：拒绝过期和外来的状态

锁让*此刻*正在运行的写者串行化。serial 和 lineage 防的是另一类问题：一个写者手里的状态已经过时，或者根本属于另一个项目。实验 D 先保存一份 serial 为 1 的状态副本，然后 apply 一次变更（serial 变为 3），再试图把旧副本推回去：

```text
current serial 3 old serial 1
=== push older serial
Failed to write state: cannot import state with serial 1 over newer state with serial 3
exit 1
```

一个 serial 更高、但 lineage 不同的状态（好像是从别的项目拷来的）同样被拒绝：

```text
=== push different lineage
Failed to write state: cannot import state with lineage "807ae714-..." over unrelated state with lineage "3767b6fd-..."
exit 1
```

`terraform state push -force` 会绕过这两项检查。它偶尔是正确的恢复工具（在状态损坏后恢复一个已知良好的版本），但也是让基础设施变成孤儿的最快途径之一。像对待共享分支上的 `git push --force` 一样对待它：先用 `terraform state pull > backup.tfstate` 备份，并确保没有其他任务在运行。

## 6. 不销毁地重构

由于状态把*地址*绑定到真实 ID，默认情况下重命名一个 resource 块就意味着“销毁旧地址上的对象，在新地址上创建一个”：

```text
=== rename without moved
  # restapi_object.pool will be destroyed
  # restapi_object.web_pool will be created
Plan: 1 to add, 0 to change, 1 to destroy.
```

对节点池来说这是停机，对数据库来说这是数据丢失。Terraform 提供了三种声明式块来修改地址映射，而不是动真实对象。

### `moved`（Terraform 1.1）

```hcl
moved {
  from = restapi_object.pool
  to   = restapi_object.web_pool
}
```

```text
=== with moved
  # restapi_object.pool has moved to restapi_object.web_pool
Plan: 0 to add, 0 to change, 0 to destroy.
```

`moved` 还能处理把资源移入模块（`module.pools.restapi_object.web`）、从 `count` 切换到 `for_each`（`restapi_object.pool[0]` 到 `restapi_object.pool["web"]`）以及重命名模块。模块作者应在发布后保留 `moved` 块一段时间，因为每个使用该模块的人在下一次 plan 时都需要它（[重构文档](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)）。

### `import`（Terraform 1.5）

接管手工创建的对象，过去需要命令式的 `terraform import`。从 1.5 开始，`import` 块让接管像其他变更一样可被规划和审查，`-generate-config-out` 还能生成一份起步配置：

```bash
curl -s -X POST -d '{"name":"batch","min_nodes":1,"max_nodes":4}' localhost:18080/pools
```

```hcl
import {
  to = restapi_object.batch
  id = "/pools/2"
}
```

```text
$ terraform plan -generate-config-out=generated.tf
...
Plan: 1 to import, 0 to add, 1 to change, 0 to destroy.
Warning: Config generation is experimental
```

生成的文件列出了 Provider 的每一个参数，包括 `debug = true` 和二十多个显式的 `null`。它只是脚手架，不应原样提交。把它改写成一个简短的 resource 块后，plan 仍显示 `1 to import, 1 to change`；这个 change 只涉及 Provider 侧的设置（`debug`、`object_id`、`ignore_changes_to`），它们存在于 Provider 状态中，而不在服务器上。apply 之后：

```text
Apply complete! Resources: 1 imported, 0 added, 1 changed, 0 destroyed.
plan exit after import: 0
```

一定要读 import 计划里“change”的部分。如果它触及真实字段，说明你的配置并没有准确描述现有对象，apply 会在“接管”的同时修改生产环境。从 Terraform 1.7 起，`import` 块还支持 `for_each`，可以一次接管大量对象。

### `removed`（Terraform 1.7）

反方向：停止管理一个对象但不销毁它，比如把它移交给另一个团队的配置。

```hcl
removed {
  from = restapi_object.batch
  lifecycle {
    destroy = false
  }
}
```

```text
 # restapi_object.batch will no longer be managed by Terraform, but will not be destroyed
Plan: 0 to add, 0 to change, 0 to destroy.
```

apply 之后，`terraform state list` 只剩 `restapi_object.web_pool`，而服务器仍然返回 `{"max_nodes": 4, "min_nodes": 1, "name": "batch", "id": "2"}`。

### 为什么块比 `terraform state mv/rm` 更好

`terraform state mv`、`state rm` 和 `terraform import` 依然存在，并且会立即完成同样的事。但在团队中块更好，因为它们是代码：经过代码审查，和其余变更一起出现在 plan 中，在同一次加锁的操作里执行，并且对所有使用该配置的环境都生效，而不只是某人敲过命令的那一个。

## 7. 状态中的密钥

实验 1 已经表明 `random_password.result` 以明文存储。`aws_db_instance` 返回的数据库密码、`tls_private_key` 生成的私钥，以及任何 Provider 作为属性返回的东西都是如此。`sensitive = true` 只是在 CLI 输出中隐藏值，并不会把它从文件里隐藏。[敏感数据文档](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) 明确要求把状态本身当作敏感数据。

Terraform 1.10 和 1.11 增加了两种让密钥完全不落盘的机制：

- **临时资源与临时值**（1.10）：`ephemeral` 块在每个阶段重新打开，永远不会持久化到计划或状态中（[1.10 changelog](https://github.com/hashicorp/terraform/blob/v1.10/CHANGELOG.md)）。
- **只写属性**（1.11）：资源参数（按惯例命名为 `*_wo`），Provider 把它发给 API 但从不存储；它们是临时值流入托管资源的主要入口。

实验 F 对比一个托管密码和一个临时密码：

```hcl
resource "random_password" "managed" {
  length  = 16
  special = false
}

ephemeral "random_password" "eph" {
  length  = 16
  special = false
}

resource "terraform_data" "consumer" {
  provisioner "local-exec" {
    command     = "echo eph_length=$${#PW}"
    environment = { PW = ephemeral.random_password.eph.result }
  }
}
```

```text
ephemeral.random_password.eph: Opening...
ephemeral.random_password.eph: Opening complete after 0s
terraform_data.consumer (local-exec): (output suppressed due to ephemeral value in config)
ephemeral.random_password.eph: Closing...
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
[('managed', 'random_password', 'managed'), ('managed', 'terraform_data', 'consumer')]
managed password in state: True
```

临时密码只在本次运行期间存在：它不出现在状态中，Terraform 甚至会屏蔽可能回显它的 provisioner 输出。代价是，Terraform 无法检测一个它不记得的值的漂移，也无法复用它。典型模式是：以临时方式生成或从密钥管理系统读取密钥，传给只写参数，需要轮换时递增一个版本参数。

对于仍然包含密钥的状态，要做纵深防御：

- 存放在开启服务端加密、IAM 权限收得很窄的后端（按状态 key 授权，而不是全员可读整个桶）。
- 用 CI 和短期凭证执行生产环境的 plan/apply，让人很少需要直接读原始状态。
- 在 OpenTofu（Terraform 的 Linux 基金会分支）中，可以开启[客户端状态与计划加密](https://opentofu.org/docs/language/state/encryption/)，使用 PBKDF2 或 KMS 密钥提供者与 AES-GCM。它的文档对局限说得很清楚：加密不能防止数据丢失，不能防止旧状态的重放，也不能防住运行 `tofu` 的那个人。

## 8. 拆分状态，控制爆炸半径

整个组织只用一份状态，简单但糟糕。每次 plan 都要刷新所有资源（每个至少一次 API 读取），每次 apply 都持有同一把锁，任何一个失误都可能波及一切。常见的拆分方式：

- **按环境**：`prod`、`staging` 用不同的状态，最好在不同的账号或项目中。workspace 能让一份配置对应多份状态；独立目录或根模块则还允许不同环境有不同代码。HashiCorp 文档指出，当各环境需要不同的凭证与访问控制时，CLI workspace 不是合适的隔离机制（[CLI workspaces](https://developer.hashicorp.com/terraform/cli/workspaces)）。
- **按层次和变更频率**：网络和 IAM 很少变更但影响巨大；应用服务每天都在变。拆开后，日常发布不会持有网络层的锁，也不必刷新几百个无关对象。
- **按归属**：一个团队、一组状态、一组凭证。

拆分会带来依赖问题：服务栈需要网络栈的 VPC ID。可选方案：

| 方案 | 做法 | 取舍 |
| --- | --- | --- |
| `terraform_remote_state` | 读取另一份状态的 outputs | 读取方需要整个状态文件的读权限，包括其中的密钥 |
| Provider 数据源 | 通过云 API 按标签或名称查找 VPC | 无需访问别的状态；依赖稳定的查找键 |
| 参数存储 | 生产方把 ID 写入 SSM/Consul，消费方读取 | 显式契约；多一个系统 |

不要把“少刷新以求更快”当成习惯。`-refresh=false` 和 `-target` 是应急工具：实验 A 表明 `-refresh=false` 会隐藏真实漂移；`-target` 只规划依赖图的一个子集，可能让其余部分处于不一致状态，Terraform 本身也会就此打印警告。

## 9. 生产中的漂移检测

因为 Terraform 只在运行时才观察世界，漂移检测本质上是一个调度问题。按集成程度由低到高：

1. **每份状态一个定时 CI 任务**：

```yaml
name: drift
on:
  schedule:
    - cron: "17 1 * * *"
jobs:
  plan:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - run: terraform init -input=false
      - id: plan
        run: |
          set +e
          terraform plan -refresh-only -detailed-exitcode -input=false -lock=false -no-color > drift.txt
          echo "code=$?" >> "$GITHUB_OUTPUT"
      - if: steps.plan.outputs.code == '2'
        run: |
          echo "::warning::Drift detected"
          cat drift.txt
      - if: steps.plan.outputs.code == '1'
        run: exit 1
```

   仅刷新计划回答的是“世界是否在背后变了？”；普通 plan 还能额外发现 main 分支上尚未 apply 的配置变更。这里之所以可以 `-lock=false`，只是因为它什么都不写；一个只读检查器持有锁，会阻塞真正的发布。

2. **HCP Terraform 健康评估**：周期性的漂移检测，以及对 `check` 块和前置/后置条件的持续校验（[health 文档](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/health)）。它要求远程或 Agent 执行模式，属于付费版本功能。

3. **持续调和**：放弃“有人运行才工作”，改用控制器。

几种工具的对比：

| 工具 | 两次运行之间对真实世界的认知来源 | 漂移处理 |
| --- | --- | --- |
| Terraform / OpenTofu | 状态文件 + plan 时刷新 | plan 运行时发现；只有 apply 时才回滚 |
| Pulumi | 自己的状态（checkpoint）+ `pulumi refresh` | 与 Terraform 同一模型：快照加显式刷新 |
| AWS CloudFormation | 由服务端保存的 Stack | 对 Stack 按需执行漂移检测；不会自动回滚 |
| Crossplane / Kubernetes 控制器 | 持续 watch 的实时 API（见博客 #153 关于控制器与 informer 的文章） | 由下一次调和自动回滚 |

持续调和听起来全面更优，直到某次故障中的紧急控制台修改在一分钟后被一个没人记得的控制器改了回去。Terraform 的模型给了人一个审查点：对高影响的基础设施（网络、IAM、数据库）这是优点，对本该自愈的东西则是负担。许多组织最终两者并用：Terraform 负责基础底座，控制器负责应用层资源。

无论用哪种工具，都要明确策略：

- **配置为准**（大多数字段的默认做法）：漂移会在下一次 apply 时被回滚，因此漂移告警必须在下一次发布之前送达某个人。
- **现实为准**：对其他系统拥有的字段，用最窄路径的 `ignore_changes` 表达出来。
- **接受并固化**：对合理的手工修改，先 `apply -refresh-only`，再提一个让配置与之一致的 PR，并在任何其他 apply 之前合入。

## 10. 事故处置手册

**“我只是重命名了资源，plan 却要销毁重建。”** 不要 apply。加一个 `moved` 块（一次性情况也可以用 `terraform state mv`），重新 plan，确认出现 `has moved to` 且没有任何销毁。

**“CI 被杀掉了，现在每次运行都说状态被锁。”** 先确认确实没有 apply 在跑（看 CI 面板，以及锁信息中的 `Who` 和 `Created`）。然后 `terraform force-unlock <ID>`。之后跑一次仅刷新计划：被杀掉的 apply 可能已经创建了对象并把 ID 写进了状态，更糟的情况是创建了对象但 ID 没写进去。

**“有人推送了旧状态。”** 如果开启了 S3 版本控制：找到上一个对象版本，下载，核对 serial 和 lineage，再推回去（这时可能需要 `-force`）。然后用仅刷新计划确认真实存在什么。没有版本控制的话，最后一次 apply 所在机器上的 `terraform.tfstate.backup` 就是唯一副本——这就是版本控制不可省略的原因。

**“故障期间有人在控制台做了紧急修改。”** 在下一次发布之前：用仅刷新计划看到它，决定回滚还是接受；如果接受，先合入配置变更。否则下一次无关的 apply 会把它改回去，而且可能恰好发生在流量高峰。

**“Provider 升级后，突然很多资源都显示有变更。”** 这往往是 Provider 修改了默认值或规范化方式，而不是漂移。阅读 Provider 的 changelog，在新旧两个版本上分别跑 plan，并在 `.terraform.lock.hcl` 中锁定 Provider 版本，让升级成为一次经过审查的变更，而不是 `init` 的副作用。

**“有一个永远消不掉的永久差异。”** 通常是 API 返回的值形式与你写的不同（服务器添加的字段、列表重排、大小写变化、JSON 空白）。让配置匹配规范化后的形式；对服务器拥有的字段使用 Provider 提供的选项（如上文的 `ignore_changes_to`）；万不得已再用 `ignore_changes`。

## 检查清单

- 使用支持锁、加密、版本控制并按状态授权 IAM 的远程后端，并确认你的后端确实会加锁。
- S3 后端设置 `use_lockfile = true`；趁 DynamoDB 锁还能并存，尽快迁移。
- 任何会写状态的操作都不要 `-lock=false`；CI 中用 `-lock-timeout` 代替在争用时直接失败。
- 把状态当作密钥对待；在 Provider 支持时优先使用临时资源和只写参数。
- 在 PR 中用 `moved`、`import`、`removed` 块重构；把 `state mv/rm/push` 留给恢复场景。
- 按环境、层次和归属拆分状态；尽量通过数据源或参数存储共享输出，而不是读取整个状态。
- 定时运行带 `-detailed-exitcode` 的仅刷新计划，并把退出码 2 路由给具体的人。
- `ignore_changes` 只用于确实由其他系统拥有的属性，并使用最窄的路径。
- 锁定 Terraform 与 Provider 版本；用 plan 审查 Provider 升级。

## 总结

- 状态是从配置地址到真实世界 ID 的映射，加上管理“配置已消失的对象”所需的元数据（依赖、schema 版本、Provider 地址）。它以明文存储每个属性，包括密钥。
- plan = 上一次状态，经每个 Provider 的 `ReadResource` 刷新，再通过 `PlanResourceChange` 与配置比较。漂移的样子取决于 Provider：`local_file` 把被修改的文件报告为已删除，REST Provider 给出精确的原地差异，而 `-refresh=false` 什么都看不到。
- 漂移有两种合理应对：用普通 apply 回滚，或用 `apply -refresh-only` 接受并随后修改配置。只接受进状态，会被下一次 apply 撤销。
- 锁让写者串行化：本地用 `fcntl` 锁（进程退出即释放），S3 用 `If-None-Match` 条件写入 `.tflock`（Runner 被杀后依然存在，需要 `force-unlock`）。push 时，serial 和 lineage 会拒绝过期和无关的状态。
- `moved`、`import`、`removed` 块把地址变更、接管和放弃管理变成可审查、可规划的操作；实验中不加 `moved` 的重命名就是一次销毁加创建。
- 临时资源和只写属性让密钥不进入状态；OpenTofu 还提供客户端状态加密。
- Terraform 的漂移处理在设计上就是周期性的、由人把关的。要调度检测，逐字段决定谁拥有事实，并在自愈比审查更重要的地方选用持续调和的控制器。

## 参考资料

- Terraform 文档：[State purpose](https://developer.hashicorp.com/terraform/language/state/purpose)、[State locking](https://developer.hashicorp.com/terraform/language/state/locking)、[Backend: s3](https://developer.hashicorp.com/terraform/language/backend/s3)、[plan 命令与规划模式](https://developer.hashicorp.com/terraform/cli/commands/plan)、[lifecycle 元参数](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)、[使用 moved 块重构](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)、[import 块](https://developer.hashicorp.com/terraform/language/import)、[removed 块](https://developer.hashicorp.com/terraform/language/block/removed)、[管理敏感数据](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)、[临时值](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/ephemeral)、[Workspaces](https://developer.hashicorp.com/terraform/language/state/workspaces) 与 [CLI workspaces 使用场景](https://developer.hashicorp.com/terraform/cli/workspaces)
- [Terraform 插件协议](https://developer.hashicorp.com/terraform/plugin/terraform-plugin-protocol) 与 [tfplugin protobuf 定义](https://github.com/hashicorp/terraform/tree/main/docs/plugin-protocol)
- Terraform 源码（v1.17.2）：[本地后端 fcntl 锁](https://github.com/hashicorp/terraform/blob/v1.17.2/internal/states/statemgr/filesystem_lock_unix.go)、[S3 后端 IfNoneMatch 锁文件](https://github.com/hashicorp/terraform/blob/v1.17.2/internal/backend/remote-state/s3/client.go)
- Terraform changelog：[0.15.4 仅刷新模式](https://github.com/hashicorp/terraform/blob/v0.15/CHANGELOG.md)、[1.1 moved 块](https://github.com/hashicorp/terraform/blob/v1.1/CHANGELOG.md)、[1.5 import 块与配置生成](https://github.com/hashicorp/terraform/blob/v1.5/CHANGELOG.md)、[1.7 removed 块与 import for_each](https://github.com/hashicorp/terraform/blob/v1.7/CHANGELOG.md)、[1.10 临时资源](https://github.com/hashicorp/terraform/blob/v1.10/CHANGELOG.md)、[1.11 只写属性与 S3 原生锁 GA](https://github.com/hashicorp/terraform/blob/v1.11/CHANGELOG.md)
- [hashicorp/terraform-provider-local，`local_file` 的 Read 实现](https://github.com/hashicorp/terraform-provider-local/blob/main/internal/provider/resource_local_file.go)
- [hashicorp/terraform-provider-aws，`aws_ecs_service` 文档](https://github.com/hashicorp/terraform-provider-aws/blob/main/website/docs/r/ecs_service.html.markdown)
- [HCP Terraform 健康评估](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/health)
- [OpenTofu 状态与计划加密](https://opentofu.org/docs/language/state/encryption/)
- AWS，[Amazon S3 now supports conditional writes](https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-s3-conditional-writes/)（2024）
- AWS，[AWS CloudFormation Now Supports Drift Detection](https://aws.amazon.com/about-aws/whats-new/2018/11/aws-cloudformation-now-supports-drift-detection/)（2018）；[Crossplane managed resources](https://docs.crossplane.io/master/managed-resources/managed-resources/)；[Pulumi refresh](https://www.pulumi.com/docs/iac/cli/commands/pulumi_refresh/)
