---
title: "Terraform State, Drift and Locking: How Plan Knows What Exists and How to Keep It Honest"
tag: devops
description: What the Terraform state file actually contains (resource addresses, provider IDs, serial and lineage, schema versions, dependencies), how plan combines prior state, a refresh of the real world and your configuration, why drift shows up differently depending on the provider's Read implementation, how refresh-only plans let you accept instead of revert, how local fcntl locks and S3 conditional-write lockfiles stop concurrent writers, how serial and lineage reject stale or foreign state, how moved, import and removed blocks refactor without destroying anything, why secrets end up in state and what ephemeral resources, write-only attributes and OpenTofu encryption change, and how teams run drift detection in production, with reproducible experiments on Terraform 1.17.2
date: "2026-12-01T12:38:00.000Z"
---

## Goal

Terraform describes infrastructure declaratively: you write what should exist, `terraform plan` shows the difference, `terraform apply` closes it. That sounds like a Kubernetes controller, but there is a crucial difference. A controller watches the live API all the time. Terraform runs only when someone runs it, and between runs it remembers the world in a JSON document: the **state**.

Almost every painful Terraform incident is a state incident:

- a plan wants to destroy and recreate a database because someone renamed a resource block;
- a plan wants to undo an emergency console change made during an outage, and nobody notices before `apply`;
- two CI jobs apply at the same time and the second overwrites the first's state;
- a laptop pushes a week-old state over the current one;
- a database password sits in plaintext in an S3 bucket readable by half the company;
- an autoscaler and Terraform fight over the same field forever.

This article explains the mechanisms underneath, so that each of those becomes predictable:

1. What state is, and what is inside the file.
2. How a plan is computed: prior state, refresh, configuration, and the provider protocol.
3. Drift: how it is detected, why it looks different per provider, and the choice between reverting and accepting it.
4. Locking: the local backend's `fcntl` lock and the S3 backend's conditional-write lockfile.
5. Serial and lineage: how Terraform refuses stale and unrelated state.
6. Refactoring without destroying: `moved`, `import` and `removed` blocks.
7. Secrets in state, ephemeral resources, write-only attributes and state encryption.
8. How to split state and size the blast radius.
9. Drift detection in practice, and how Terraform compares with continuously reconciling tools.
10. Runbooks for common incidents, and a checklist.

Every command output below comes from one Debian 13 x86-64 machine running Terraform 1.17.2 with `hashicorp/local` 2.9.1, `hashicorp/random` 3.9.1 and `Mastercard/restapi` 3.0.0. To have a "cloud API" that can drift on its own, the experiments use a 30-line Python HTTP server that stores JSON objects in memory; a `curl -X PUT` against it plays the role of someone clicking in a cloud console.

## 1. What state is and why it exists

Terraform's documentation lists the purposes of state: [mapping configuration to real-world objects, tracking metadata such as dependencies, performance, and syncing between team members](https://developer.hashicorp.com/terraform/language/state/purpose). The first is the essential one. A block like

```hcl
resource "aws_instance" "web" { ... }
```

says nothing about *which* instance in your account it means. The cloud assigns an ID (`i-0abc...`) at creation time, and Terraform must remember that the address `aws_instance.web` is bound to that ID. Tags cannot do this reliably: not every API supports them, they can be edited by anyone, and two configurations could claim the same tag.

The second purpose is subtle. When you delete a resource block, the configuration no longer says what that resource depended on, but Terraform still needs to destroy it in the correct order (for example, delete the instance before the subnet it lives in). The state records each instance's `dependencies` so destroy ordering survives the removal of the configuration that created it.

### Anatomy of a state file

A small configuration with a random suffix, a generated password and a local file:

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

After `terraform apply`, a short Python script summarizes `terraform.tfstate`:

```text
{'version': 4, 'terraform_version': '1.17.2', 'serial': 4, 'lineage': '2515c8c8-3c51-fced-dc82-42e4bb788285'}
managed local_file config provider["registry.terraform.io/hashicorp/local"] ['schema_version', 'attributes', 'sensitive_attributes', 'identity_schema_version', 'dependencies']
   {'id': 'c375c7ca21cf7c39857cd96e597bf9ea5cc5d339', 'filename': './out/app-73dd23ea.conf', 'content_sha256': 'ec6ed013...'}
managed random_id suffix provider["registry.terraform.io/hashicorp/random"] ['schema_version', 'attributes', 'sensitive_attributes', 'identity_schema_version']
managed random_password db provider["registry.terraform.io/hashicorp/random"] ['schema_version', 'attributes', 'sensitive_attributes', 'identity_schema_version']
  result in state: LeIV... len 20 sensitive_attributes [[{'type': 'get_attr', 'value': 'bcrypt_hash'}], [{'type': 'get_attr', 'value': 'result'}]]
```

What each field is for:

| Field | Meaning |
| --- | --- |
| `version: 4` | The state *file format* version (unchanged since Terraform 0.12), not the Terraform version. |
| `terraform_version` | The Terraform version that last wrote the file. |
| `serial` | A counter that increases when a write changes the snapshot. A single `apply` of three resources left serial 4 here: Terraform can write intermediate snapshots during an apply, not only one at the end. |
| `lineage` | A UUID assigned when the state is first created. Every later snapshot of "the same" state keeps it. |
| `resources[].mode/type/name` | The address (`managed` vs `data`, `local_file`, `config`). With `count`/`for_each`, `instances[]` carries an `index_key`. |
| `provider` | The fully qualified provider that owns the object; needed to destroy it even if the configuration is gone. |
| `attributes` | The last known values of every attribute, including computed ones such as `id`. |
| `schema_version` | Lets a provider upgrade stored attributes when its schema changes (`UpgradeResourceState`). |
| `identity_schema_version` | Resource identity, a newer structured alternative to the opaque `id` string for import and lookups. |
| `sensitive_attributes` | Paths that should be redacted in UI output. It does **not** mean the value is encrypted. |
| `dependencies` | Addresses this instance depended on at creation time (here `local_file.config` depends on `random_id.suffix`). |

Look at the last line of the output: the generated password is in the file in plaintext. Section 7 returns to that.

## 2. How a plan is computed

`terraform plan` is a three-way comparison:

```text
          prior state (what Terraform last recorded)
                       |
                       v   ReadResource for every managed instance (refresh)
          refreshed state (what the provider says exists now)
                       |
 configuration  ---->  PlanResourceChange per instance
                       |
                       v
          proposed actions: create / update in-place / replace / destroy / no-op
```

Terraform Core does not know what an EC2 instance or a DNS record is. Every resource-specific operation goes through the [provider plugin protocol](https://developer.hashicorp.com/terraform/plugin/terraform-plugin-protocol), a gRPC interface whose main RPCs for managed resources are:

- `UpgradeResourceState`: rewrite stored attributes to the provider's current schema.
- `ReadResource`: given the stored attributes, return the current real-world values, or signal that the object is gone.
- `PlanResourceChange`: given prior and desired values, return the planned values, which attributes are unknown until apply, and whether a change requires replacement.
- `ApplyResourceChange`: perform the create, update or delete.
- `ImportResourceState`: turn an import ID into an initial state object.

Two consequences follow. First, a plan's quality is bounded by the provider's `ReadResource`: if a provider does not read some attribute back from the API, Terraform cannot detect drift on it. Second, "will this be replaced?" is decided by the provider schema (`RequiresReplace`), not by Terraform Core.

Terraform has three planning modes ([plan command docs](https://developer.hashicorp.com/terraform/cli/commands/plan)):

- **Normal**: refresh, then propose changes to make reality match the configuration.
- **Destroy** (`-destroy`): propose destroying everything in state.
- **Refresh-only** (`-refresh-only`): refresh and propose only updating the *state* to match reality, without touching infrastructure. Added in Terraform 0.15.4 as a reviewable replacement for `terraform refresh`, which writes state without showing you anything first ([0.15.4 changelog](https://github.com/hashicorp/terraform/blob/v0.15/CHANGELOG.md)).

There is also `-refresh=false`, which skips `ReadResource` entirely and diffs configuration against the stored state. It is faster on huge configurations, and it is blind to drift. The experiment below shows exactly that.

## 3. Drift: detecting it, and deciding what to do about it

Drift means the real object no longer matches what the state says. The causes are mundane: emergency console changes, other automation (autoscalers, operators, security tooling that adds tags), cloud-side defaults that change, or another Terraform configuration managing the same object.

### Experiment A: drift that looks like deletion

Edit the file managed by `local_file.config` outside Terraform:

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

Terraform does not say "content changed from 3 to 5". It says the resource does not exist and must be created. The refresh-only plan confirms how the provider interpreted the drift:

```text
Note: Objects have changed outside of Terraform
  # local_file.config has been deleted
  - resource "local_file" "config" {
      - content              = <<-EOT
            replicas = 3
        EOT -> null
      ...
```

The reason is in the provider's `Read`. The [`local_file` resource](https://github.com/hashicorp/terraform-provider-local/blob/main/internal/provider/resource_local_file.go) uses the SHA-1 of the content as its ID, and when the file on disk no longer hashes to that ID it removes the object from state:

```go
outputChecksum := sha1.Sum(outputContent)
if hex.EncodeToString(outputChecksum[:]) != state.ID.ValueString() {
    resp.State.RemoveResource(ctx)
    return
}
```

And with `-refresh=false`, Terraform does not call `Read` at all, so the same drift is invisible:

```text
=== refresh=false
Terraform has compared your real infrastructure against your configuration
and found no differences, so no changes are needed.
```

The lesson generalizes: "what drift looks like" is a property of each provider's read logic. Some report a precise in-place diff, some report deletion, some do not read certain fields back at all.

### Experiment B: in-place drift on an API object

The REST experiment models a node pool with a minimum and maximum size:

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

(`ignore_changes_to = ["id"]` exists because the server adds an `id` field to the object. Without it, the first version of this experiment produced a *perpetual diff*: after accepting drift, every plan still wanted to remove `id` from `data`. Server-added fields and provider normalization are the most common source of plans that never become clean.)

After `apply`, the plan is clean (`-detailed-exitcode` returns 0). Then someone "scales up in the console":

```bash
curl -s -X PUT -d '{"name":"web","min_nodes":5,"max_nodes":10}' localhost:18080/pools/1
```

The refresh-only plan reports what changed in the world:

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

The normal plan proposes reverting it:

```text
  # restapi_object.pool will be updated in-place
  ~ resource "restapi_object" "pool" {
      ~ data              = jsonencode(
          ~ {
              ~ min_nodes = 5 -> 3
...
Plan: 0 to add, 1 to change, 0 to destroy.
```

`terraform plan -detailed-exitcode` exits with `2` here (0 means no changes, 1 means error, 2 means changes present), which is what scheduled drift checks key on.

Now there are two legitimate responses.

**Revert** (configuration is the source of truth): `terraform apply`.

```text
restapi_object.pool: Modifying... [id=1]
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
{"max_nodes": 10, "min_nodes": 3, "name": "web", "id": "1"}
```

**Accept** (the change was right, e.g. made during an incident): record reality in state, then make the configuration say the same thing.

```text
$ terraform apply -refresh-only -auto-approve
Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
$ terraform plan -detailed-exitcode     # config still says 3
exit 2
$ sed -i 's/min_nodes = 3/min_nodes = 5/' main.tf
$ terraform plan -detailed-exitcode
exit 0
```

Note the order: accepting into state alone is not enough. As long as the configuration says 3, the next normal apply will revert to 3. The configuration change must land in version control, or the "fix" is undone by the next unrelated deploy. This is the most common way emergency changes get silently rolled back.

### Fields that something else owns: `ignore_changes`

Sometimes drift is permanent and intended: an autoscaler owns the desired count, a security tool adds tags. The `lifecycle` meta-argument [`ignore_changes`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) tells Terraform to stop proposing updates for listed attributes:

```hcl
resource "restapi_object" "pool" {
  path = "/pools"
  data = jsonencode({ name = "web", min_nodes = 3, max_nodes = 10 })

  lifecycle {
    ignore_changes = [data]
  }
}
```

With this, the same console edit produced "No changes" and exit code 0. The cost is visible in the example: `data` is one JSON blob, so ignoring it ignores *everything* inside, including `max_nodes`. With well-typed providers you can ignore exactly one attribute; the AWS provider's [`aws_ecs_service` documentation](https://github.com/hashicorp/terraform-provider-aws/blob/main/website/docs/r/ecs_service.html.markdown), for instance, shows `ignore_changes = [desired_count]` for services scaled by Application Auto Scaling. Ignoring coarse attributes is how real drift goes unnoticed for months.

## 4. Locking: one writer at a time

Two concurrent applies against the same state are a lost-update problem: both read serial N, both write N+1, the second overwrites the first's record of what it created, and objects become orphaned. Terraform therefore [locks state for every operation that could write it](https://developer.hashicorp.com/terraform/language/state/locking).

### Experiment C: the local backend

A resource whose provisioner sleeps for eight seconds holds the lock long enough to observe it:

```hcl
resource "terraform_data" "slow" {
  triggers_replace = ["v4"]
  provisioner "local-exec" {
    command = "sleep 8"
  }
}
```

While one `apply` runs in the background, a lock file appears next to the state:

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

A second command fails immediately (exit code 1):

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

"resource temporarily unavailable" is `EAGAIN` from the kernel: the local backend takes a POSIX record lock with `fcntl(F_SETLK)` ([`filesystem_lock_unix.go`](https://github.com/hashicorp/terraform/blob/v1.17.2/internal/states/statemgr/filesystem_lock_unix.go)). The JSON file is only metadata for humans; the kernel lock is the real mutual exclusion, and it is released automatically if the process dies. With `-lock-timeout=30s` the second command waited instead, printed `Acquiring state lock. This may take a few moments...`, and succeeded after 7.0 seconds when the first apply released the lock.

### Remote backends

A local file lock protects only one machine, so teams use a remote backend. For S3, there have been two lock mechanisms:

- **DynamoDB** (`dynamodb_table`): a conditional `PutItem` on a table with a `LockID` key. Deprecated in Terraform 1.11.
- **S3 native lockfile** (`use_lockfile = true`): generally available since Terraform 1.11 ([1.11 changelog](https://github.com/hashicorp/terraform/blob/v1.11/CHANGELOG.md)). Terraform writes `<key>.tflock` with an `If-None-Match: *` conditional `PutObject` ([`client.go`](https://github.com/hashicorp/terraform/blob/v1.17.2/internal/backend/remote-state/s3/client.go)). S3 rejects the write if the object already exists, which gives an atomic "create if absent" without a second service.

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

The [S3 backend docs](https://developer.hashicorp.com/terraform/language/backend/s3) note that the lock file needs `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject`, and strongly recommend bucket versioning so earlier state versions can be recovered. HCP Terraform, the Kubernetes backend (a Lease object), the `gcs` backend and others implement their own locks; not every backend supports locking, so check before you rely on it.

Unlike the local `fcntl` lock, a remote lock does **not** disappear when the process dies. A CI runner killed mid-apply leaves `<key>.tflock` behind, and every later run fails with the lock error. `terraform force-unlock <ID>` removes it; the ID acts as a nonce so you cannot accidentally remove someone else's newer lock. The docs' warning matters: only force-unlock when you are sure the holder is dead, otherwise you create exactly the two-writer situation the lock prevents.

## 5. Serial and lineage: refusing stale and foreign state

Locks serialize writers that are running *now*. Serial and lineage protect against something else: a writer whose idea of the state is old or belongs to a different project. Experiment D saves a copy of the state at serial 1, applies a change (serial 3), and then tries to push the old copy back:

```text
current serial 3 old serial 1
=== push older serial
Failed to write state: cannot import state with serial 1 over newer state with serial 3
exit 1
```

A state with a higher serial but a different lineage (as if copied from another project) is also refused:

```text
=== push different lineage
Failed to write state: cannot import state with lineage "807ae714-..." over unrelated state with lineage "3767b6fd-..."
exit 1
```

`terraform state push -force` bypasses both checks. That is occasionally the correct recovery tool (restoring a known-good version after corruption), and it is also the quickest way to orphan infrastructure. Treat it like `git push --force` on a shared branch: take a backup with `terraform state pull > backup.tfstate` first, and make sure nothing else is running.

## 6. Refactoring without destroying anything

Because state binds *addresses* to real IDs, renaming a resource block is, by default, "destroy the object at the old address, create one at the new address":

```text
=== rename without moved
  # restapi_object.pool will be destroyed
  # restapi_object.web_pool will be created
Plan: 1 to add, 0 to change, 1 to destroy.
```

For a node pool that is downtime; for a database it is data loss. Terraform has three declarative blocks that change the address mapping instead.

### `moved` (Terraform 1.1)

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

`moved` also covers moving resources into modules (`module.pools.restapi_object.web`), switching from `count` to `for_each` (`restapi_object.pool[0]` to `restapi_object.pool["web"]`) and renaming modules. Module authors should keep `moved` blocks for a while after a release, because every consumer of the module needs them during their next plan ([refactoring docs](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)).

### `import` (Terraform 1.5)

Adopting an object that was created by hand used to require the imperative `terraform import` command. Since 1.5, an `import` block lets the adoption be planned and reviewed like any other change, and `-generate-config-out` writes a starting configuration:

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

The generated file listed every provider argument, including `debug = true` and two dozen explicit `null`s. It is a scaffold, not something to commit unchanged. After rewriting it as a short resource block, the plan still showed `1 to import, 1 to change`; the change was only provider-side settings (`debug`, `object_id`, `ignore_changes_to`) that exist in the provider's state but not on the server. After apply:

```text
Apply complete! Resources: 1 imported, 0 added, 1 changed, 0 destroyed.
plan exit after import: 0
```

Always read the "change" part of an import plan. If it touches real fields, your configuration does not describe the existing object and the apply will modify production as part of "adoption". Since Terraform 1.7, `import` blocks also accept `for_each` for adopting many objects at once.

### `removed` (Terraform 1.7)

The reverse: stop managing an object without destroying it, for example when handing it to another team's configuration.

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

After apply, `terraform state list` shows only `restapi_object.web_pool`, while the server still returns `{"max_nodes": 4, "min_nodes": 1, "name": "batch", "id": "2"}`.

### Why blocks beat `terraform state mv/rm`

`terraform state mv`, `state rm` and `terraform import` still exist and do the same things immediately. The blocks are better in teams because they are code: they go through review, they show up in the plan with the rest of the change, they apply in the same locked operation, and they work for every environment that uses the configuration rather than only the one where someone typed the command.

## 7. Secrets in state

Experiment 1 already showed that `random_password.result` is stored in plaintext. The same is true for database passwords returned by `aws_db_instance`, private keys from `tls_private_key`, and anything else a provider returns as an attribute. `sensitive = true` hides values from CLI output, not from the file. The [sensitive data documentation](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) is explicit about treating state itself as sensitive.

Terraform 1.10 and 1.11 added two mechanisms to keep secrets out entirely:

- **Ephemeral resources and values** (1.10): an `ephemeral` block is opened anew in each phase and is never persisted to plan or state ([1.10 changelog](https://github.com/hashicorp/terraform/blob/v1.10/CHANGELOG.md)).
- **Write-only attributes** (1.11): resource arguments (conventionally named `*_wo`) that the provider sends to the API but never stores; they are the main place ephemeral values can flow into managed resources.

Experiment F compares a managed and an ephemeral password:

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

The ephemeral password exists only during the run: it does not appear in the state, and Terraform even suppresses provisioner output that might echo it. The trade-off is that Terraform can no longer detect drift on, or reuse, a value it does not remember. A typical pattern is to generate or fetch the secret from a secret manager ephemerally, pass it to a write-only argument, and bump a version argument when you want to rotate.

Defense in depth for the state that still holds secrets:

- Store it in a backend with server-side encryption and narrow IAM (per-state-key policies, not bucket-wide access for everyone).
- Run production plan/apply from CI with short-lived credentials, so humans rarely need read access to the raw state.
- In OpenTofu (the Linux Foundation fork of Terraform), you can enable [client-side state and plan encryption](https://opentofu.org/docs/language/state/encryption/) with PBKDF2 or a KMS key provider and AES-GCM. Its docs are careful about the limits: it does not protect against data loss, replay of an old state, or the person running `tofu`.

## 8. Splitting state and sizing the blast radius

One state per organization is simple and terrible. Each plan refreshes every resource (one or more API reads each), every apply holds a single lock, and any mistake can touch everything. Common split lines:

- **By environment**: `prod`, `staging` in separate states, ideally separate accounts or projects. Workspaces give you multiple states per configuration; separate directories or root modules give you different code per environment as well. HashiCorp's docs note that CLI workspaces are not a suitable isolation mechanism when environments need different credentials and access controls.
- **By layer and change rate**: network and IAM change rarely and are high-impact; application services change daily. Splitting them keeps routine deploys from holding the network lock or refreshing hundreds of unrelated objects.
- **By ownership**: one team, one set of states, one set of credentials.

Splitting creates a dependency problem: the service stack needs the VPC ID from the network stack. Options:

| Approach | How | Trade-off |
| --- | --- | --- |
| `terraform_remote_state` | Read the other state's outputs | Reader needs read access to the whole state file, secrets included |
| Provider data sources | Look the VPC up by tag or name through the cloud API | No access to the other state; depends on a stable lookup key |
| A parameter store | Producer writes IDs to SSM/Consul; consumer reads them | Explicit contract; one more system |

Do not refresh less to go faster as a habit. `-refresh=false` and `-target` are emergency tools: Experiment A showed `-refresh=false` hiding real drift, and `-target` produces a plan of a subset of the graph that can leave the rest inconsistent; Terraform prints a warning saying so.

## 9. Drift detection in practice

Because Terraform only looks at the world when run, drift detection is a scheduling problem. Options in increasing order of integration:

1. **A scheduled CI job** per state:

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

   A refresh-only plan answers "did the world change behind our back?"; a normal plan additionally catches unapplied configuration changes on the main branch. `-lock=false` is acceptable here only because nothing is written; a lock held by a read-only checker would block real deploys.

2. **HCP Terraform health assessments**: periodic drift detection and continuous validation of `check` blocks and pre/postconditions ([health docs](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/health)). They require remote or agent execution and are a paid feature.

3. **Continuous reconciliation**: abandon "run when someone runs it" and use a controller.

How the options compare:

| Tool | Source of real-world truth between runs | Drift handling |
| --- | --- | --- |
| Terraform / OpenTofu | State file + refresh at plan time | Detected when a plan runs; reverted only on apply |
| Pulumi | Its own state (checkpoint) + `pulumi refresh` | Same model as Terraform: snapshot plus explicit refresh |
| AWS CloudFormation | Stack held by the service | On-demand drift detection on the stack; no automatic revert |
| Crossplane / Kubernetes controllers | The live API, watched continuously (see blog #153 on controllers and informers) | Reverted automatically by the next reconcile |

Continuous reconciliation sounds strictly better until an emergency console change during an incident gets reverted a minute later by a controller nobody remembered. The Terraform model gives a human a review point, which is a feature for high-impact infrastructure (networks, IAM, databases) and a liability for things that should self-heal. Many organizations end up with both: Terraform for foundations, controllers for application-level resources.

Whatever the tool, decide the policy explicitly:

- **Configuration wins** (default for most fields): drift is reverted on the next apply, so the drift alert must reach someone before the next deploy.
- **Reality wins** for fields owned by other systems: encode it with `ignore_changes` on the narrowest attribute possible.
- **Accept and codify** for legitimate manual changes: `apply -refresh-only`, then a pull request that makes the configuration match, merged before anything else is applied.

## 10. Incident runbooks

**"The plan wants to destroy and recreate a resource I only renamed."** Do not apply. Add a `moved` block (or, for one-off cases, `terraform state mv`), re-plan, and confirm `has moved to` with zero destroys.

**"CI was killed and now every run says the state is locked."** Check that no apply is actually running (CI dashboard, the `Who` and `Created` fields in the lock info). Then `terraform force-unlock <ID>`. Afterwards run a refresh-only plan: the killed apply may have created objects whose IDs reached the state, or, worse, created objects that did not.

**"Someone pushed an old state."** With S3 versioning: find the previous object version, download it, verify its serial and lineage, and push it back (this is a case where `-force` may be needed). Then refresh-only plan to see what really exists. Without versioning, `terraform.tfstate.backup` on whichever machine ran the last apply is your only copy, which is why versioning is not optional.

**"An emergency console change was made during an outage."** Before the next deploy: refresh-only plan to see it, decide revert vs accept, and if accepting, merge the configuration change first. Otherwise the next unrelated apply reverts it, possibly during peak traffic.

**"A provider upgrade suddenly shows changes on many resources."** Often this is a provider changing defaults or normalization, not drift. Read the provider changelog, run a plan on the old and new provider versions, and pin providers in `.terraform.lock.hcl` so upgrades are a reviewed change rather than a side effect of `init`.

**"There is a perpetual diff that never goes away."** Usually the API returns a value in a different form than you wrote it (server-added fields, reordered lists, case changes, JSON whitespace). Make the configuration match the normalized form, use a provider option for server-owned fields (as with `ignore_changes_to` above), or as a last resort `ignore_changes`.

## Checklist

- Remote backend with locking, encryption, versioning and per-state IAM. Verify that your backend actually locks.
- For S3, `use_lockfile = true`; migrate off DynamoDB locking while it still works side by side.
- Never `-lock=false` for anything that writes. Use `-lock-timeout` in CI instead of failing on contention.
- Treat state as a secret. Prefer ephemeral resources and write-only arguments where the provider supports them.
- Refactor with `moved`, `import` and `removed` blocks in pull requests; reserve `state mv/rm/push` for recovery.
- Split state by environment, layer and ownership; share outputs through data sources or a parameter store rather than whole-state reads where possible.
- Run scheduled refresh-only plans with `-detailed-exitcode` and route exit code 2 to a person.
- Use `ignore_changes` only for attributes truly owned by another system, at the narrowest path.
- Pin Terraform and provider versions; review provider upgrades with a plan.

## Summary

- State is the mapping from configuration addresses to real-world IDs, plus the metadata (dependencies, schema versions, provider addresses) needed to manage objects whose configuration is gone. It stores every attribute in plaintext, including secrets.
- A plan is prior state, refreshed through each provider's `ReadResource`, compared with configuration through `PlanResourceChange`. What drift looks like depends on the provider: `local_file` reports a modified file as deleted, the REST provider reports a precise in-place diff, and `-refresh=false` sees nothing at all.
- Drift has two valid responses: revert with a normal apply, or accept with `apply -refresh-only` followed by a configuration change. Accepting only into state is undone by the next apply.
- Locks serialize writers: an `fcntl` lock locally (released when the process dies), an `If-None-Match` conditional write of `.tflock` on S3 (which survives a killed runner and needs `force-unlock`). Serial and lineage reject stale and unrelated state on push.
- `moved`, `import` and `removed` blocks turn address changes, adoption and abandonment into reviewable, planned operations; renaming without `moved` was a destroy-and-create in the experiment.
- Ephemeral resources and write-only attributes keep secrets out of state; OpenTofu adds client-side state encryption.
- Terraform's drift handling is periodic and human-gated by design. Schedule detection, decide per field who owns the truth, and pick continuous controllers where self-healing matters more than review.

## References

- Terraform docs: [State purpose](https://developer.hashicorp.com/terraform/language/state/purpose), [State locking](https://developer.hashicorp.com/terraform/language/state/locking), [Backend: s3](https://developer.hashicorp.com/terraform/language/backend/s3), [plan command and planning modes](https://developer.hashicorp.com/terraform/cli/commands/plan), [lifecycle meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle), [Refactoring with moved blocks](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring), [import block](https://developer.hashicorp.com/terraform/language/import), [removed block](https://developer.hashicorp.com/terraform/language/block/removed), [Manage sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data), [Ephemeral values](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/ephemeral), [Workspaces](https://developer.hashicorp.com/terraform/language/state/workspaces) and [CLI workspaces use cases](https://developer.hashicorp.com/terraform/cli/workspaces)
- [Terraform plugin protocol](https://developer.hashicorp.com/terraform/plugin/terraform-plugin-protocol) and [tfplugin protobuf definitions](https://github.com/hashicorp/terraform/tree/main/docs/plugin-protocol)
- Terraform source (v1.17.2): [local backend fcntl lock](https://github.com/hashicorp/terraform/blob/v1.17.2/internal/states/statemgr/filesystem_lock_unix.go), [S3 backend client with IfNoneMatch lockfile](https://github.com/hashicorp/terraform/blob/v1.17.2/internal/backend/remote-state/s3/client.go)
- Terraform changelogs: [0.15.4 refresh-only mode](https://github.com/hashicorp/terraform/blob/v0.15/CHANGELOG.md), [1.1 moved blocks](https://github.com/hashicorp/terraform/blob/v1.1/CHANGELOG.md), [1.5 import blocks and config generation](https://github.com/hashicorp/terraform/blob/v1.5/CHANGELOG.md), [1.7 removed blocks and import for_each](https://github.com/hashicorp/terraform/blob/v1.7/CHANGELOG.md), [1.10 ephemeral resources](https://github.com/hashicorp/terraform/blob/v1.10/CHANGELOG.md), [1.11 write-only attributes and S3 native locking GA](https://github.com/hashicorp/terraform/blob/v1.11/CHANGELOG.md)
- [hashicorp/terraform-provider-local, `local_file` Read](https://github.com/hashicorp/terraform-provider-local/blob/main/internal/provider/resource_local_file.go)
- [HCP Terraform health assessments](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/health)
- [OpenTofu state and plan encryption](https://opentofu.org/docs/language/state/encryption/)
- AWS, [Amazon S3 now supports conditional writes](https://aws.amazon.com/about-aws/whats-new/2024/08/amazon-s3-conditional-writes/) (2024)
- AWS, [AWS CloudFormation Now Supports Drift Detection](https://aws.amazon.com/about-aws/whats-new/2018/11/aws-cloudformation-now-supports-drift-detection/) (2018); [Crossplane managed resources](https://docs.crossplane.io/master/managed-resources/managed-resources/); [Pulumi refresh](https://www.pulumi.com/docs/iac/cli/commands/pulumi_refresh/)
