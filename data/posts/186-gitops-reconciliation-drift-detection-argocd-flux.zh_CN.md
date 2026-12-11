---
title: "深入 GitOps：拉取式交付、协调循环、漂移检测、Argo CD 与 Flux 对比、同步波次、资源清理与服务端 Apply"
tag: devops
description: "越过从 Git 部署这句口号，看 GitOps 到底如何工作：OpenGitOps 四项原则以及每项原则排除了什么；为什么集群内的拉取式代理与持有集群凭据的 CI 任务在安全边界上完全不同；期望状态如何从纯 YAML、Kustomize 和 Helm 渲染出来；Argo CD 如何在 repo server、application controller 与 Redis 之间分工，如何用 tracking-id 注解追踪资源归属，以及为什么同步状态与健康状态是两个独立维度；Flux 如何把源与应用器分离，并把拉取到的版本保存为制品；漂移的检测与纠正，包括为什么 Argo CD 默认的自动同步在未开启 selfHeal 时不会响应集群内的手工修改，以及 Flux 如何借助服务端 Apply 与字段所有权对忽略字段执行剥离或接管；一个 30 天离散事件模型，比较三种策略下漂移能存活多久；用同步波次与钩子控制顺序；资源清理的安全阀、allowEmpty 与 PruneLast；客户端 Apply、服务端 Apply 与 Replace 的区别；密钥、环境间晋级、回滚与多集群拓扑；以及一份实践清单"
date: "2026-12-11T13:35:49.000Z"
---

## 目标

大多数团队第一次接触 GitOps 时，听到的是一句口号：把 Kubernetes 清单放进 Git，集群里会有东西让集群与之保持一致。这句口号没有错，但它掩盖了决定 GitOps 在生产环境中是帮忙还是添乱的那些细节：

- 为什么事故处理期间的一次手工 `kubectl edit`，有时能保留好几天，有时几分钟内就消失了；
- 为什么一个应用在同步成功之后，仍然可能显示 `OutOfSync`；
- 为什么从 Git 删除一个文件，并不总会删除集群里对应的资源；
- 为什么 GitOps 控制器会和 Horizontal Pod Autoscaler 争夺 `spec.replicas`；
- 为什么把集群管理员的 kubeconfig 交给 CI，与让集群内部的控制器去读 Git，是两种不同的风险。

本文内容：

1. OpenGitOps 四项原则，以及每项原则排除了什么。
2. 推送式交付与拉取式交付。
3. 渲染期望状态：纯 YAML、Kustomize、Helm。
4. Argo CD：组件、资源追踪、同步与健康。
5. Flux：源、制品与应用器。
6. 漂移：检测、纠正与字段所有权。
7. 一个漂移存活时长的模型。
8. 顺序控制：同步波次与钩子。
9. 资源清理及其安全阀。
10. 应用变更：客户端 Apply、服务端 Apply 与 Replace。
11. 密钥、晋级、回滚与拓扑。
12. 实践清单。

## 1. 四项原则，以及每项原则排除了什么

OpenGitOps 是 CNCF 社区的一个项目，它用四项原则（v1.0.0）定义 GitOps：

1. **声明式。** 由 GitOps 管理的系统，其期望状态必须以声明式方式表达。
2. **版本化且不可变。** 期望状态的存储方式必须保证不可变性和版本化，并保留完整的版本历史。
3. **自动拉取。** 软件代理自动从源头拉取期望状态的声明。
4. **持续协调。** 软件代理持续观察系统的实际状态，并尝试应用期望状态。

每项原则都排除了一些经常被误认为是 GitOps 的做法：

| 原则 | 排除的做法 |
| --- | --- |
| 声明式 | 把命令式部署脚本（按顺序执行这些命令）当作事实来源 |
| 版本化且不可变 | 没有历史记录的共享 YAML 目录；内容可能被替换的可变标签 |
| 自动拉取 | 流水线用自己持有的凭据向集群推送 |
| 持续协调 | 只部署一次、之后不再检查集群是否仍然一致 |

真正改变运维方式的是第四项原则。一个只应用一次清单的部署工具，在 API Server 接受请求时就结束了工作。GitOps 代理则会持续比较，这正是漂移能够被发现、并在配置允许时被自动纠正的原因。

注意，原则中说的是源头，而不是 Git。Flux 文档介绍了一种无 Git 的 GitOps 模式：控制器从 OCI 镜像仓库而不是 Git 拉取期望状态；Git 仍然可以是人们编辑的界面，而由镜像仓库负责分发制品。本质要求是一份版本化、不可变、可被拉取的声明。Git 是最常见的存储，但不是必要条件。

## 2. 推送与拉取

在经典的推送式流水线中，CI 构建镜像，然后对集群执行 `kubectl apply` 或 `helm upgrade`。为此，CI 必须持有能够修改集群的凭据。

在拉取模式中，CI 仍然构建并推送镜像，然后由它（或由人通过合并请求）更新 Git 中的期望状态，例如镜像标签。运行在集群**内部**的控制器读取 Git 并应用变更。能够修改集群的凭据始终不会离开集群。

Argo CD 的自动同步文档正是这样描述这一好处的：CI/CD 流水线不再需要直接访问 Argo CD API Server 来执行部署，而是向被追踪的 Git 仓库提交并推送变更。

| | CI 推送 | 集群内代理拉取 |
| --- | --- | --- |
| 集群凭据 | 存放在 CI 中，构建任务可以接触到 | 留在集群内 |
| 变更审计 | CI 日志，加上 Git（如果清单已提交） | Git 历史就是部署历史 |
| 发现事后的手工修改 | 在下次部署之前无人察觉 | 协调过程会发现 |
| 给流水线的反馈 | 直接：任务能看到应用结果 | 间接：流水线需要观察控制器的状态 |
| Git 不可用时 | 如果清单在工作区中，仍可推送部署 | 无法获取新的期望状态；集群继续运行最后一次应用的状态 |

最后一行对事故响应很重要。如果 Git 挂了，拉取式集群不会自行回滚或删除任何东西，它只是无法得知新的提交。Argo CD 的 FAQ 提到了一个相关的运维陷阱：如果仓库被删除或损坏，Argo CD 无法生成清单，这也会阻止删除应用，除非在删除时关闭级联删除。

## 3. 渲染期望状态

控制器应用的并不是 Git 仓库本身，而是由仓库内容生成的 Kubernetes 对象。常见的渲染方式有：

- **纯 YAML。** 文件按原样读取。
- **Kustomize。** 一个 base 加上每个环境的 overlay；通过 patch 修改镜像、副本数或配置。
- **Helm。** 用 values 把 chart 渲染成清单。Argo CD 会把 chart 渲染为清单，而不是像 `helm install` 那样管理一个 Helm release，因此部署由 Argo CD 追踪，而不是由 Helm 的 release 历史追踪。

渲染也是一些永久性差异的来源。Argo CD 的差异比较文档列出了一个原因：Helm chart 使用了 `randAlphaNum` 这类模板函数，每次渲染都会生成不同的数据，导致应用在同步成功后立刻又变成 `OutOfSync`。正确的修复是让渲染变得确定（例如只生成一次密钥并保存下来），而不是忽略这个差异。

## 4. Argo CD：组件、资源追踪、同步与健康

Argo CD 围绕 `Application` 自定义资源构建，它指向一个源（仓库、版本、路径）和一个目标（集群、命名空间）。

**组件。** Argo CD 的安全文档描述了三个组件：`argocd-server`、`argocd-repo-server` 和 `argocd-application-controller`，此外还有 Redis。大体上，repo server 负责获取 Git 内容并渲染清单，application controller 负责比较期望状态与实际状态并执行同步，API Server 负责提供 UI、CLI 和 API。

**追踪资源归属。** 为了知道哪些实际资源属于哪个应用，Argo CD 会给它们打标记。默认使用 `argocd.argoproj.io/tracking-id` 注解，其值记录了应用以及资源的 group、kind、命名空间和名称：

```yaml
metadata:
  annotations:
    argocd.argoproj.io/tracking-id: my-app:apps/Deployment:default/my-deployment
```

较早的 `label` 方式使用 `app.kubernetes.io/instance`。追踪文档列出了它的局限：标签会被截断到 63 个字符，而且其他工具或 Helm chart 也可能写入同一个标签，从而混淆归属。如果多个 Argo CD 实例管理同一个集群，可以设置 `installationID`，它会添加 `argocd.argoproj.io/installation-id` 注解，避免实例之间冲突。

**同步状态与健康状态。** 这是两个独立的维度：

- **同步状态**回答的是：实际状态是否与从 Git 渲染出的期望状态一致？取值包括 `Synced` 和 `OutOfSync`。
- **健康状态**回答的是：资源是否正常工作？对 Deployment 来说，这取决于它的滚动更新情况，而不是是否与 Git 一致。

一个应用可能是 `Synced` 但 `Degraded`（Git 已应用，但 Pod 崩溃），也可能是 `OutOfSync` 但 `Healthy`（有人改了实际对象，但它仍在正常提供服务）。在事故中把两者当成同一个状态，是常见的困惑来源。

**为什么同步成功后仍然 `OutOfSync`。** 差异比较文档列出了几种原因：清单中包含 API Server 会丢弃的未知字段；在关闭清理的情况下存在需要删除的资源；控制器或 mutating webhook 在对象提交后修改了它；渲染不确定；以及会重排列表的控制器，例如 HPA 控制器会重排 `spec.metrics`。当上游行为无法修复时，可以用 `ignoreDifferences` 排除 JSON 路径、由 JQ 选中的列表项，或由特定字段管理者拥有的字段：

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
```

忽略 `spec.replicas` 是常见做法，它让 HPA 管理副本数，而 Argo CD 不会报告漂移，也不会在开启自愈时与 HPA 对抗。

## 5. Flux：源、制品与应用器

Flux 采用更分解的方式，称为 GitOps Toolkit：多个独立的控制器，各自拥有独立的自定义资源。

- **源**定义期望状态来自哪里以及如何获取：`GitRepository`、`OCIRepository`、`HelmRepository`、`Bucket`。源会按固定间隔检查；当出现符合条件的更新版本时，它会生成一个**制品**供其他组件使用。一个源可以被多个消费者共享。
- **应用器**消费制品。Flux 的 `Kustomization` 负责获取、解密、构建、校验并应用 Kustomize overlay 或纯清单。`HelmRelease` 负责协调一个 Helm release。

一个最小的组合如下：

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: podinfo
spec:
  interval: 1m
  url: https://github.com/stefanprodan/podinfo
  ref:
    branch: master
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: podinfo
spec:
  interval: 10m
  sourceRef:
    kind: GitRepository
    name: podinfo
  path: "./kustomize"
  prune: true
```

这种分离有实际影响。获取与应用相互独立，因此缓慢的应用过程不会阻塞对新提交的发现，而且源的状态会记录它保存的版本。应用器之间的依赖可以显式表达，因此基础设施可以先于应用完成协调。而且由于源和应用器都是普通的自定义资源，它们的状态条件和事件都可以用 `kubectl` 查看。

Flux 也能管理自身：引导过程会安装控制器，为 Flux 组件创建 `GitRepository` 和 `Kustomization`，并把这些清单推送到 Git，因此 Flux 自身的升级也走与其他一切相同的路径。

## 6. 漂移：检测、纠正与字段所有权

漂移指 Git 中的期望状态与实际状态之间的任何差异，通常由手工修改、其他控制器或准入 webhook 造成。

### Argo CD

Argo CD 区分两类事件：

- **Git 发生了变化。** 开启自动同步后，当应用因为新的期望状态变为 `OutOfSync` 时，会被同步。
- **实际集群发生了变化。** 默认情况下，对实际集群所做的修改**不会**触发自动同步。必须通过 `selfHeal: true` 显式开启自愈。

还有几条文档中写明的规则会影响行为：

- 对于每一种提交 SHA 与应用参数的组合，自动同步只会尝试一次。如果最近一次成功的同步已经使用了相同的 SHA 和参数，就不会再次尝试，除非设置了 `selfHeal`。
- 开启 `selfHeal` 后，会在自愈超时之后再次尝试同步，默认超时为 5 秒。
- 协调间隔来自 `argocd-cm` 中的 `timeout.reconciliation`，默认为 120 秒，并加上最多 60 秒的抖动。

因此，一个开启了自动同步但没有开启自愈的应用，在手工修改后会显示 `OutOfSync`，并一直保持这个状态，直到 Git 发生变化或有人手动同步。当运维人员需要在事故期间做临时的线上修改、又不希望控制器把它撤销时，这是一个合理的选择，但前提是有人在关注 `OutOfSync` 状态。

### Flux

Flux 的 `Kustomization` 按照 `spec.interval` 进行协调；文档说明默认每五分钟协调一次，并建议最小值为 60 秒。每次协调都会应用清单并纠正已有的漂移。资源 spec 的变化或源版本的变化会立即处理，不受间隔限制。`spec.suspend: true` 会同时暂停应用新版本和纠正漂移。

Flux 的忽略规则允许外部控制器管理某些字段。文档解释了被忽略的路径如何与服务端 Apply 的字段所有权交互：

- **剥离（Strip）。** 如果被忽略的字段由另一个 Apply 类型的字段管理者拥有，该字段会从应用载荷中移除，从而让另一个管理者继续掌控它。
- **接管（Adopt）。** 如果 Flux 控制器是该字段唯一的 Apply 类型管理者，集群中的当前值会被复制到载荷中，在保留当前值的同时保持所有权。

### 字段所有权

服务端 Apply 在 `metadata.managedFields` 中记录每个字段由哪个字段管理者拥有。修改由其他管理者拥有的字段会产生冲突，除非请求强制取得所有权。这就是为什么 GitOps 控制器与自动伸缩器之间需要明确的约定：要么 GitOps 一侧不再声明该字段，要么忽略该字段上的差异。Kubernetes 文档指出，当两个应用者把同一个字段设为相同的值时，它们会共享所有权，之后任何一方再修改都会产生冲突。

## 7. 一个漂移存活时长的模型

为了让这些策略更具体，我写了一个小型离散事件模型。它是对文档中时间规则的模拟，而不是在真实集群上的测量。漂移事件和 Git 提交作为相互独立的泊松过程到达。每种策略在其文档语义所暗示的时刻纠正漂移：

- **Argo CD 自动同步、不开启自愈：** 漂移在下一次 Git 提交时被纠正，因为由此触发的同步会重新应用所有清单。
- **Argo CD 开启自愈：** 漂移在下一个协调时刻被纠正，每次运行的间隔在 120 到 180 秒之间取值。
- **Flux：** 漂移在下一次周期性协调（默认间隔 5 分钟）或下一次 Git 版本变化时被纠正，以先到者为准。

每个场景模拟 30 天，重复 20 个随机种子，每天 3 次漂移事件。

| 每天 Git 提交数 | 策略 | 漂移平均时长 | 中位数 | p95 | 最大值 |
| --- | --- | --- | --- | --- | --- |
| 1 | Argo CD，不自愈 | 23.8 小时 | 16.0 小时 | 74.3 小时 | 155.7 小时 |
| 1 | Argo CD，自愈 | 74 秒 | 73 秒 | 2.4 分钟 | 2.9 分钟 |
| 1 | Flux，5 分钟间隔 | 2.5 分钟 | 2.5 分钟 | 4.8 分钟 | 5.0 分钟 |
| 4 | Argo CD，不自愈 | 6.2 小时 | 4.4 小时 | 19.0 小时 | 45.0 小时 |
| 4 | Argo CD，自愈 | 74 秒 | 73 秒 | 2.4 分钟 | 2.9 分钟 |
| 4 | Flux，5 分钟间隔 | 2.5 分钟 | 2.5 分钟 | 4.8 分钟 | 5.0 分钟 |
| 24 | Argo CD，不自愈 | 60.7 分钟 | 42.3 分钟 | 3.0 小时 | 6.7 小时 |
| 24 | Argo CD，自愈 | 74 秒 | 73 秒 | 2.4 分钟 | 2.9 分钟 |
| 24 | Flux，5 分钟间隔 | 2.5 分钟 | 2.4 分钟 | 4.7 分钟 | 5.0 分钟 |

模型说明了什么，又没有说明什么：

- 不开启自愈时，漂移能存活多久取决于 **Git 变化的频率**，而不是协调间隔。一个每天只变更一次的仓库，可能让一次手工修改保留一天甚至更久；长尾来自提交之间的间隔。
- 开启自愈或使用 Flux 的周期性纠正时，漂移时长受间隔约束，与提交频率无关。平均值大约是间隔的一半，这符合事件均匀落在两个协调时刻之间的预期。
- 模型假设每次纠正性同步都会成功，并重新应用每一个发生漂移的字段。它没有模拟被忽略的字段、失败的同步，或持续改写某个字段的控制器。在这些情况下，无论采用哪种策略，漂移都可能持续存在或反复出现。

运维上的启示：如果你依赖 `OutOfSync` 作为告警，那么不开启自愈的自动同步是可以的，前提是告警真的有人看。如果你依赖集群自行收敛，就开启自愈，或者使用每个间隔都会纠正漂移的控制器。

## 8. 顺序控制：同步波次与钩子

Kubernetes 独立地应用各个对象，但部署常常需要顺序：先有 CRD 再有自定义资源，先做数据库结构迁移再上新版本，先创建命名空间再创建其中的一切。

Argo CD 提供两种机制。

**钩子**按阶段运行：`PreSync` 在清单之前，`Sync` 与清单同时，`PostSync` 在所有资源健康之后，`SyncFail` 在同步失败时，`PreDelete`/`PostDelete` 在整个应用被删除时。`PreSync` 钩子失败会中止同步。钩子可以是任何资源类型，但通常是 Job。钩子删除策略（`HookSucceeded`、`HookFailed`、`BeforeHookCreation`）控制清理；文档警告不要在钩子 Job 上使用 `ttlSecondsAfterFinished`，因为 Kubernetes 可能在 Argo CD 读取结果之前就删除了这个 Job。

**同步波次**使用 `argocd.argoproj.io/sync-wave` 注解，值为整数；波次小的先执行，允许负数，默认为 0。Argo CD 依次按阶段、波次、类型、名称对资源排序。它会等待一个波次变为健康后再继续，波次之间默认有 2 秒延迟（`ARGOCD_SYNC_WAVE_DELAY`）。清理时波次顺序相反，因此波次较大的资源先被删除。

Flux 通过 `dependsOn` 表达 `Kustomization` 对象之间的顺序，并通过健康检查（`spec.healthChecks`）判断依赖何时算作就绪。

## 9. 资源清理及其安全阀

清理（pruning）会删除集群中已经不在 Git 里的资源。它很强大，也很危险。

- 在 Argo CD 中，自动同步默认**不会**清理；必须通过 `prune: true` 开启。
- 即使开启了清理，当渲染出的期望状态为空时，自动同步也会拒绝删除全部资源，除非设置了 `allowEmpty: true`。这可以防止渲染错误或路径写错导致生成零个清单。
- `PruneLast=true` 把清理移到同步的最后，在新资源部署完成并变为健康之后执行。
- 默认情况下，被清理的资源使用前台删除；可以通过 `PrunePropagationPolicy` 修改。
- 在 Flux 中，清理需要在每个 `Kustomization` 上通过 `prune: true` 选择开启；此前应用过、但当前版本中已不存在的对象会被删除。

生产环境的一个稳妥默认是开启清理，但保留空状态保护，并在合并会删除资源的变更之前，在差异中审查这些删除。

## 10. 应用变更：客户端 Apply、服务端 Apply 与 Replace

Argo CD 默认使用客户端 `kubectl apply` 应用变更，它会把上一次的配置保存在 `kubectl.kubernetes.io/last-applied-configuration` 注解中。以下选项可以改变这一点：

- **`ServerSideApply=true`** 使用服务端 Apply 并强制解决冲突。它避开了注解大小限制（262,144 字节），并追踪字段所有权，而不是上一次应用的状态。
- **`Replace=true`** 使用 replace 或 create。文档警告它可能具有破坏性，可能重建资源并导致服务中断。
- **`ApplyOutOfSyncOnly=true`** 只应用处于不同步状态的资源，同时仍然运行钩子并记录历史。

Flux 使用服务端 Apply 进行应用，这也是它的漂移检测和忽略规则能够基于字段所有权工作的原因。

## 11. 密钥、晋级、回滚与拓扑

**密钥。** 任何有仓库访问权限的人都能读取 Git，因此明文密钥不应该放在那里。常见做法是只把加密后的内容放进 Git，在集群内解密（例如 Flux 可以在协调过程中解密经 SOPS 加密的文件），或者完全不把密钥放进 Git，而是由 operator 从密钥管理系统拉取。

**晋级。** Flux 的仓库结构指南描述了一种 monorepo 布局，包含 `apps`、`infrastructure` 和 `clusters` 目录，并为每个环境提供 overlay。从预发布环境晋级到生产环境就是一次 Git 变更，通常是一个复制镜像标签或 overlay 变更的合并请求，像其他代码变更一样接受审查。按环境拆分仓库可以限制谁能读取或修改生产配置。

**回滚。** 由于期望状态是版本化的，回滚就意味着回退一个提交。Argo CD 文档指出，在开启自动同步时无法对应用执行回滚，因为自动同步会重新应用当前的 Git 版本；应先关闭自动同步，或者在 Git 中回退。

**拓扑。** 一套控制器可以管理多个集群。中心辐射式布局把控制器放在管理集群上，并向远程集群应用配置；Flux 通过 `Kustomization` 上的 `kubeConfig` 引用支持这种方式。另一种方式是每个集群都运行控制器，它让故障和凭据按集群隔离，代价是需要维护更多安装。

**App of apps。** 在 Argo CD 中，一个应用可以生成其他 `Application` 资源，因此新增一个服务就是一次创建其应用定义的 Git 变更。Flux 通过让顶层 `Kustomization` 应用其他 `Kustomization` 的定义，达到类似效果。

## 12. 实践清单

- 期望状态是声明式的，并且渲染结果是确定的。
- CI 只更新 Git，不持有能够修改生产集群的凭据。
- 在希望 Git 变更无需人工操作即可应用的地方开启自动同步。
- 明确决定线上漂移应该被恢复（自愈）还是只被报告。
- 由其他控制器拥有的字段，例如由 HPA 管理的副本数，应被忽略或不在清单中声明。
- 有意识地开启清理，并保留空状态保护。
- 用波次、钩子或 `dependsOn` 安排 CRD、迁移和依赖的顺序。
- Git 中的密钥必须加密，或者根本不放进 Git。
- 生产变更经过审查的合并请求；回滚就是回退提交。
- 告警覆盖 `OutOfSync`、健康状态降级和协调失败。

## 总结

- GitOps 由四项原则定义：声明式、版本化且不可变、自动拉取、持续协调。最后一项是它与脚本式部署的区别所在。
- 拉取式交付把能够修改集群的凭据留在集群内部，并让 Git 历史成为部署记录。
- Argo CD 以 `Application` 资源为中心，并把同步状态与健康状态分开；Flux 把源与应用器分开，并在它们之间传递制品。
- 漂移纠正是一种策略选择：Argo CD 的自动同步在未开启自愈时不会响应线上修改，而 Flux 在每个协调间隔都会纠正漂移。
- 在一个 30 天模型中，每天一次 Git 提交时，不自愈的漂移中位数持续 16 小时；开启自愈后约为 73 秒，Flux 默认间隔下为 2.5 分钟。
- 波次、钩子、清理保护和服务端 Apply 的字段所有权，是决定协调在生产中是否安全的细节。

## 参考资料

- OpenGitOps，[GitOps Principles v1.0.0](https://opengitops.dev/)
- Argo CD，[Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- Argo CD，[Diffing Customization](https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/)
- Argo CD，[Resource Tracking](https://argo-cd.readthedocs.io/en/stable/user-guide/resource_tracking/)
- Argo CD，[Sync Phases and Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/)
- Argo CD，[Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)
- Argo CD，[FAQ](https://argo-cd.readthedocs.io/en/stable/faq/)
- Argo CD，[Security](https://argo-cd.readthedocs.io/en/stable/operator-manual/security/)
- Flux，[Core Concepts](https://fluxcd.io/flux/concepts/)
- Flux，[Kustomization](https://fluxcd.io/flux/components/kustomize/kustomizations/)
- Flux，[Ways of structuring your repositories](https://fluxcd.io/flux/guides/repository-structure/)
- Kubernetes，[Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)
