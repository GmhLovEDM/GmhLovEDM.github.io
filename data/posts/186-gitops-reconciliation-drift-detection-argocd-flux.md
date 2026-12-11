---
title: "GitOps from the Inside: Pull-Based Delivery, Reconciliation Loops, Drift Detection, Argo CD vs Flux, Sync Waves, Pruning and Server-Side Apply"
tag: devops
description: "How GitOps actually works once you look past deploy-from-Git: the four OpenGitOps principles and what each one rules out; why a pull-based agent inside the cluster changes the security boundary compared with a CI job holding cluster credentials; how desired state is rendered from plain YAML, Kustomize and Helm; how Argo CD splits the work between the repo server, the application controller and Redis, tracks ownership with the tracking-id annotation, and separates sync status from health status; how Flux splits sources from appliers and stores fetched revisions as artifacts; drift detection and correction, including why Argo CD default automated sync does not react to live-cluster edits unless selfHeal is on, and how Flux uses server-side apply and field ownership to strip or adopt ignored fields; a 30-day discrete-event model of how long drift survives under three policies; ordering with sync waves and hooks; pruning safety, allowEmpty and PruneLast; client-side apply, server-side apply and replace; secrets, promotion between environments, rollbacks and multi-cluster topologies; and a practical checklist"
date: "2026-12-11T13:35:49.000Z"
---

## Goal

Most teams meet GitOps as a slogan: put your Kubernetes manifests in Git, and something in the cluster makes the cluster match. The slogan is accurate, but it hides the parts that decide whether GitOps helps or hurts in production:

- why a manual `kubectl edit` during an incident sometimes survives for days and sometimes disappears within minutes;
- why an application can show `OutOfSync` right after a successful sync;
- why deleting a file from Git does not always delete the resource from the cluster;
- why a GitOps controller and a Horizontal Pod Autoscaler can fight over `spec.replicas`;
- why giving CI a cluster-admin kubeconfig is a different risk from letting a controller inside the cluster read Git.

This article covers:

1. The four OpenGitOps principles, and what each one rules out.
2. Push-based versus pull-based delivery.
3. Rendering desired state: plain YAML, Kustomize, Helm.
4. Argo CD: components, tracking, sync and health.
5. Flux: sources, artifacts and appliers.
6. Drift: detection, correction and field ownership.
7. A model of how long drift survives.
8. Ordering: sync waves and hooks.
9. Pruning and its safety valves.
10. Applying changes: client-side apply, server-side apply and replace.
11. Secrets, promotion, rollbacks and topology.
12. A checklist.

## 1. The four principles, and what each one rules out

The OpenGitOps project, a CNCF community effort, defines GitOps with four principles (v1.0.0):

1. **Declarative.** The desired state of a system managed by GitOps must be expressed declaratively.
2. **Versioned and immutable.** Desired state is stored in a way that enforces immutability and versioning and retains a complete version history.
3. **Pulled automatically.** Software agents automatically pull the desired state declarations from the source.
4. **Continuously reconciled.** Software agents continuously observe actual system state and attempt to apply the desired state.

Each principle excludes something that is often confused with GitOps:

| Principle | What it excludes |
| --- | --- |
| Declarative | Imperative deployment scripts (run these commands in order) as the source of truth |
| Versioned and immutable | A shared folder of YAML with no history; mutable tags whose content can change |
| Pulled automatically | A pipeline that pushes into the cluster with credentials it holds |
| Continuously reconciled | A one-shot deploy that never checks again whether the cluster still matches |

The fourth principle is the one that changes operations. A deploy tool that applies manifests once has finished when the API server accepts them. A GitOps agent keeps comparing, which is what makes drift visible and, if configured, self-correcting.

Note that the principles say source, not Git. Flux documents a Gitless GitOps model in which controllers pull desired state from OCI registries instead of Git; Git can remain the interface people edit, while the registry distributes the artifacts. The essential property is a versioned, immutable, pullable declaration. Git is the most common store, not a requirement.

## 2. Push versus pull

In a classic push pipeline, CI builds an image and then runs `kubectl apply` or `helm upgrade` against the cluster. For that, CI needs credentials that can change the cluster.

In a pull model, CI still builds and pushes the image, and it (or a person, through a pull request) updates the desired state in Git, for example the image tag. A controller running **inside** the cluster reads Git and applies the change. The credentials that can modify the cluster never leave the cluster.

Argo CD's automated sync documentation describes exactly this benefit: CI/CD pipelines no longer need direct access to the Argo CD API server to perform the deployment; instead, the pipeline makes a commit and push to the tracking Git repository.

| | Push from CI | Pull by an in-cluster agent |
| --- | --- | --- |
| Cluster credentials | Stored in CI, reachable from build jobs | Stay in the cluster |
| Audit trail of changes | CI logs plus Git, if manifests are committed | Git history is the deployment history |
| Detecting later manual changes | Nothing notices until the next deploy | Reconciliation notices |
| Feedback to the pipeline | Direct: the job sees the apply result | Indirect: the pipeline must watch the controller status |
| If Git is unavailable | A deploy can still be pushed if manifests are in the workspace | No new desired state can be fetched; the cluster keeps running the last applied state |

The last row matters for incident response. If Git is down, a pull-based cluster does not roll back or delete anything by itself; it simply cannot learn about new commits. Argo CD's FAQ notes a related operational trap: if a repository is deleted or corrupted, Argo CD cannot generate manifests, which also blocks deletion of the application unless it is deleted with cascading disabled.

## 3. Rendering desired state

The controller does not apply a Git repository as such; it applies Kubernetes objects produced from it. Common renderers:

- **Plain YAML.** Files are read as they are.
- **Kustomize.** A base plus overlays for each environment; patches change images, replicas or configuration.
- **Helm.** A chart is rendered with values into manifests. Argo CD renders charts into manifests rather than managing a Helm release the way `helm install` does, so the deployment is tracked by Argo CD, not by Helm release history.

Rendering is also where some permanent diffs come from. Argo CD's diffing documentation lists a Helm chart that uses a template function such as `randAlphaNum`, which generates different data every time the chart is rendered, as a reason an application can be `OutOfSync` immediately after a successful sync. The fix is to make rendering deterministic (for example, generate a secret once and keep it), not to ignore the difference.

## 4. Argo CD: components, tracking, sync and health

Argo CD is built around the `Application` custom resource, which points at a source (repository, revision, path) and a destination (cluster, namespace).

**Components.** Argo CD's security documentation describes three components, `argocd-server`, `argocd-repo-server` and `argocd-application-controller`, plus Redis. In broad terms, the repo server fetches Git content and renders manifests, the application controller compares desired and live state and performs syncs, and the API server serves the UI, CLI and API.

**Tracking ownership.** To know which live resources belong to which application, Argo CD marks them. By default it uses the `argocd.argoproj.io/tracking-id` annotation, whose value records the application and the resource's group, kind, namespace and name:

```yaml
metadata:
  annotations:
    argocd.argoproj.io/tracking-id: my-app:apps/Deployment:default/my-deployment
```

The older `label` method uses `app.kubernetes.io/instance`. The tracking documentation lists its limitations: labels are truncated to 63 characters, and other tools or Helm charts may write the same label, confusing ownership. If several Argo CD instances manage one cluster, an `installationID` adds an `argocd.argoproj.io/installation-id` annotation so they do not collide.

**Sync status versus health status.** These are independent axes:

- **Sync status** answers: does the live state match the desired state rendered from Git? Values include `Synced` and `OutOfSync`.
- **Health status** answers: is the resource working? For a Deployment, that depends on its rollout, not on whether Git matches.

An application can be `Synced` but `Degraded` (Git is applied, but pods crash), or `OutOfSync` but `Healthy` (someone changed the live object, but it still serves traffic). Treating the two as one status is a common source of confusion during incidents.

**Why `OutOfSync` persists after a successful sync.** The diffing documentation lists several causes: unknown fields in the manifest that the API server drops; resources that need deletion while pruning is disabled; a controller or mutating webhook altering the object after submission; non-deterministic rendering; and controllers that reorder lists, such as the HPA controller reordering `spec.metrics`. When the upstream behaviour cannot be fixed, `ignoreDifferences` can exclude JSON paths, JQ-selected list items, or fields owned by specific field managers:

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
```

Ignoring `spec.replicas` is the usual way to let an HPA manage replicas without Argo CD reporting drift and, with self-heal, fighting it.

## 5. Flux: sources, artifacts and appliers

Flux takes a more decomposed approach, described as the GitOps Toolkit: separate controllers with separate custom resources.

- **Sources** define where desired state comes from and how to obtain it: `GitRepository`, `OCIRepository`, `HelmRepository`, `Bucket`. A source is checked on an interval; when a newer revision matching its criteria appears, it produces an **artifact** that other components consume. One source can be shared by several consumers.
- **Appliers** consume artifacts. A Flux `Kustomization` fetches, decrypts, builds, validates and applies Kustomize overlays or plain manifests. A `HelmRelease` reconciles a Helm release.

A minimal pair looks like this:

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

The split has practical consequences. Fetching is independent of applying, so a slow apply does not block detecting new commits, and the source status records the revision it stored. Dependencies between appliers are expressed explicitly, so infrastructure can be reconciled before applications. And because sources and appliers are ordinary custom resources, their status conditions and events are visible with `kubectl`.

Flux also manages itself: bootstrapping installs the controllers, creates a `GitRepository` and `Kustomization` for the Flux components, and pushes those manifests to Git, so upgrades of Flux itself go through the same path as everything else.

## 6. Drift: detection, correction and field ownership

Drift is any difference between the desired state in Git and the live state, usually caused by a manual change, another controller, or an admission webhook.

### Argo CD

Argo CD distinguishes two events:

- **Git changed.** With automated sync enabled, the application is synced when it becomes `OutOfSync` because of a new desired state.
- **The live cluster changed.** By default, changes made to the live cluster do **not** trigger automated sync. Self-healing must be enabled explicitly with `selfHeal: true`.

More documented rules shape the behaviour:

- An automated sync is attempted only once per unique combination of commit SHA and application parameters. If the most recent successful sync already used the same SHA and parameters, a second sync is not attempted, unless `selfHeal` is set.
- With `selfHeal`, sync is attempted again after the self-heal timeout, 5 seconds by default.
- The reconciliation interval comes from `timeout.reconciliation` in `argocd-cm`, defaulting to 120 seconds plus up to 60 seconds of jitter.

So an application that is automated but not self-healing will show `OutOfSync` after a manual edit, and will stay that way until Git changes or someone syncs manually. That is a reasonable choice when operators need to make temporary live changes during an incident without the controller undoing them, but only if someone watches the `OutOfSync` status.

### Flux

A Flux `Kustomization` reconciles on its `spec.interval`; the documentation says reconciliation runs every five minutes by default and suggests a minimum of 60 seconds. Every reconciliation applies the manifests and corrects existing drift. Changes to the resource's spec or to the source revision are handled immediately, outside the interval. `spec.suspend: true` pauses both applying new revisions and drift correction.

Flux ignore rules allow external controllers to manage certain fields. The documentation explains how ignored paths interact with server-side apply field ownership:

- **Strip.** If the ignored field is owned by another apply-type field manager, the field is removed from the apply payload, so the other manager keeps control.
- **Adopt.** If the Flux controller is the sole apply-type manager for the field, the in-cluster value is copied into the payload, preserving the current value while keeping ownership.

### Field ownership

Server-side apply records which field manager owns each field in `metadata.managedFields`. Changing a field owned by another manager is a conflict unless the request forces ownership. This is why GitOps controllers and autoscalers need an explicit arrangement: either the GitOps side stops declaring the field, or it ignores differences on it. Kubernetes documentation notes that when two appliers set a field to the same value they share ownership, and a later change by either becomes a conflict.

## 7. A model of how long drift survives

To make the policies concrete, I wrote a small discrete-event model. It is a simulation of the documented timing rules, not a measurement on a real cluster. Drift events and Git commits arrive as independent Poisson processes. Each policy corrects drift at the moments its documented semantics imply:

- **Argo CD automated, no self-heal:** drift is corrected at the next Git commit, when the resulting sync re-applies the manifests.
- **Argo CD with self-heal:** drift is corrected at the next reconciliation tick, with the interval drawn between 120 and 180 seconds per run.
- **Flux:** drift is corrected at the next periodic reconciliation (5-minute default interval) or at the next Git revision change, whichever comes first.

Each scenario ran 30 simulated days, repeated over 20 seeds, with 3 drift events per day.

| Git commits per day | Policy | Mean drift duration | Median | p95 | Max |
| --- | --- | --- | --- | --- | --- |
| 1 | Argo CD, no self-heal | 23.8 h | 16.0 h | 74.3 h | 155.7 h |
| 1 | Argo CD, self-heal | 74 s | 73 s | 2.4 min | 2.9 min |
| 1 | Flux, 5 min interval | 2.5 min | 2.5 min | 4.8 min | 5.0 min |
| 4 | Argo CD, no self-heal | 6.2 h | 4.4 h | 19.0 h | 45.0 h |
| 4 | Argo CD, self-heal | 74 s | 73 s | 2.4 min | 2.9 min |
| 4 | Flux, 5 min interval | 2.5 min | 2.5 min | 4.8 min | 5.0 min |
| 24 | Argo CD, no self-heal | 60.7 min | 42.3 min | 3.0 h | 6.7 h |
| 24 | Argo CD, self-heal | 74 s | 73 s | 2.4 min | 2.9 min |
| 24 | Flux, 5 min interval | 2.5 min | 2.4 min | 4.7 min | 5.0 min |

What the model shows, and what it does not:

- Without self-heal, how long drift survives depends on **how often Git changes**, not on the reconciliation interval. A repository that changes once a day can leave a manual edit in place for a day or more; the long tail comes from gaps between commits.
- With self-heal or Flux's periodic correction, drift duration is bounded by the interval and independent of commit frequency. The mean is roughly half the interval, as expected for an event that lands uniformly between ticks.
- The model assumes each correcting sync succeeds and re-applies every drifted field. It does not model ignored fields, failed syncs, or controllers that continuously rewrite a field. In those cases drift can persist or flap regardless of policy.

The operational lesson: if you rely on `OutOfSync` as an alert, automated sync without self-heal is fine, provided alerts are actually watched. If you rely on the cluster converging on its own, enable self-heal or use a controller that corrects drift every interval.

## 8. Ordering: sync waves and hooks

Kubernetes applies objects independently, but deployments often need order: CRDs before custom resources, a schema migration before the new version, namespaces before everything inside them.

Argo CD provides two mechanisms.

**Hooks** run in phases: `PreSync` before the manifests, `Sync` together with them, `PostSync` after all resources are healthy, `SyncFail` when the sync fails, and `PreDelete`/`PostDelete` when the whole application is deleted. A failing `PreSync` hook stops the sync. Hooks can be any resource kind but are usually Jobs. The hook delete policy (`HookSucceeded`, `HookFailed`, `BeforeHookCreation`) controls cleanup; the documentation warns against `ttlSecondsAfterFinished` on hook Jobs, because Kubernetes may delete the Job before Argo CD reads its result.

**Sync waves** use the `argocd.argoproj.io/sync-wave` annotation with an integer; lower waves go first, negative waves are allowed, and the default is 0. Argo CD orders resources by phase, then wave, then kind, then name. It waits for a wave to become healthy before moving on, with a delay between waves of 2 seconds by default (`ARGOCD_SYNC_WAVE_DELAY`). During pruning, wave order is reversed, so higher waves are deleted first.

Flux expresses ordering between `Kustomization` objects with `dependsOn`, and health checks (`spec.healthChecks`) decide when a dependency counts as ready.

## 9. Pruning and its safety valves

Pruning deletes live resources that are no longer in Git. It is powerful and dangerous.

- In Argo CD, automated sync does **not** prune by default; pruning must be enabled with `prune: true`.
- Even with pruning, automated sync refuses to delete everything when the rendered desired state is empty, unless `allowEmpty: true` is set. This protects against a rendering error or a wrong path producing zero manifests.
- `PruneLast=true` moves pruning to the end of the sync, after new resources are deployed and healthy.
- By default, pruned resources use foreground deletion; `PrunePropagationPolicy` can change it.
- In Flux, pruning is opt-in per `Kustomization` with `prune: true`; objects applied earlier but missing from the current revision are then deleted.

A safe default for production is to enable pruning but keep the empty-state protection, and to review deletions in the diff before merging changes that remove resources.

## 10. Applying changes: client-side apply, server-side apply and replace

Argo CD applies with client-side `kubectl apply` by default, which stores the previous configuration in the `kubectl.kubernetes.io/last-applied-configuration` annotation. Options change this:

- **`ServerSideApply=true`** uses server-side apply with conflict forcing. It avoids the annotation size limit (262,144 bytes) and tracks field ownership instead of the last applied state.
- **`Replace=true`** uses replace or create. The documentation warns it can be destructive and may recreate resources, causing an outage.
- **`ApplyOutOfSyncOnly=true`** applies only resources that are out of sync, while still running hooks and recording history.

Flux applies with server-side apply, which is what makes its drift detection and ignore rules work in terms of field ownership.

## 11. Secrets, promotion, rollbacks and topology

**Secrets.** Git is readable by everyone with repository access, so plaintext secrets do not belong there. Common patterns keep only encrypted material in Git and decrypt it in the cluster (for example, SOPS-encrypted files that Flux can decrypt during reconciliation), or keep secrets out of Git entirely and have an operator pull them from a secret manager.

**Promotion.** Flux's repository guide describes a monorepo layout with `apps`, `infrastructure` and `clusters` directories, and overlays per environment. Promotion from staging to production is a Git change, often a pull request that copies an image tag or overlay change, reviewed like any other code change. Separate repositories per environment can restrict who can read or change production configuration.

**Rollbacks.** Because desired state is versioned, rolling back means reverting a commit. Argo CD's documentation notes that a rollback cannot be performed against an application while automated sync is enabled, because automated sync would re-apply the current Git revision; disable automated sync first, or revert in Git.

**Topology.** One controller installation can manage many clusters. A hub-and-spoke layout keeps the controllers on a management cluster and applies to remote clusters; Flux supports this with a `kubeConfig` reference on a `Kustomization`. The alternative, controllers in every cluster, isolates failures and credentials per cluster at the cost of more installations to maintain.

**App of apps.** In Argo CD, an application can generate other `Application` resources, so adding a new service is a Git change that creates its application definition. Flux achieves a similar effect by having a top-level `Kustomization` apply the definitions of others.

## 12. Checklist

- Desired state is declarative and rendered deterministically.
- CI updates Git; it does not hold credentials that can change production clusters.
- Automated sync is enabled where you want Git changes applied without manual action.
- Decide explicitly whether live drift should be reverted (self-heal) or only reported.
- Fields owned by other controllers, such as HPA-managed replicas, are ignored or not declared.
- Pruning is enabled deliberately, with empty-state protection left on.
- CRDs, migrations and dependencies are ordered with waves, hooks or `dependsOn`.
- Secrets in Git are encrypted, or not in Git at all.
- Production changes go through reviewed pull requests; rollback is a revert.
- Alerts cover `OutOfSync`, degraded health and failed reconciliations.

## Summary

- GitOps is defined by four principles: declarative, versioned and immutable, pulled automatically, continuously reconciled. The last one is what separates it from scripted deployment.
- Pull-based delivery keeps cluster-changing credentials inside the cluster and makes Git history the deployment record.
- Argo CD centres on the `Application` resource and separates sync status from health; Flux separates sources from appliers and passes artifacts between them.
- Drift correction is a policy choice: Argo CD automated sync does not react to live changes unless self-heal is enabled, while Flux corrects drift on every reconciliation interval.
- In a 30-day model, drift without self-heal lasted a median of 16 hours with one Git commit per day, versus about 73 seconds with self-heal and 2.5 minutes with Flux's default interval.
- Waves, hooks, pruning safeguards and server-side apply field ownership are the details that decide whether reconciliation is safe in production.

## References

- OpenGitOps, [GitOps Principles v1.0.0](https://opengitops.dev/)
- Argo CD, [Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- Argo CD, [Diffing Customization](https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/)
- Argo CD, [Resource Tracking](https://argo-cd.readthedocs.io/en/stable/user-guide/resource_tracking/)
- Argo CD, [Sync Phases and Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/)
- Argo CD, [Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)
- Argo CD, [FAQ](https://argo-cd.readthedocs.io/en/stable/faq/)
- Argo CD, [Security](https://argo-cd.readthedocs.io/en/stable/operator-manual/security/)
- Flux, [Core Concepts](https://fluxcd.io/flux/concepts/)
- Flux, [Kustomization](https://fluxcd.io/flux/components/kustomize/kustomizations/)
- Flux, [Ways of structuring your repositories](https://fluxcd.io/flux/guides/repository-structure/)
- Kubernetes, [Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)
