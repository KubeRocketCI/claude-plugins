# Gerrit Trigger Reference

Files: `charts/pipelines-library/templates/triggers/gerrit/`. Shared binding params and the Pipeline mapping: `parameter-flow.md`.

## Interceptor Chain

`cel` (ClusterInterceptor) → `edp` (NamespacedInterceptor). There is no VCS stage: requests are not signed, and the Triggers have no `secretRef` or `eventTypes`.

`ssh-creds` workspace: secret `gerrit-ciuser-sshkey`.

## CEL Filters

**Build** (`gerrit-build`):

```
body.change.status in ['MERGED']
```

**Review** (`gerrit-review`):

```
body.change.status in ['NEW']
```

The filters check the change status, not the event type. The Gerrit webhook configuration selects the event types.

## Comment Retrigger

A comment that contains `/recheck` or `/ok-to-test`. Gerrit prepends `Patch Set N:` to the comment, so the `edp` interceptor matches anywhere in the text. On an open change it starts a review, on a merged change a build.

## TriggerBinding Paths

| Param | Build | Review |
|-------|-------|--------|
| `gitrevision` | `body.change.branch` | `FETCH_HEAD` (literal) |
| `gerritrefspec` | - | `body.patchSet.ref` |
| `targetBranch` | `body.change.branch` | `body.change.branch` |
| `gerritproject` | `body.change.project` | `body.change.project` |
| `changeNumber` | `body.change.number` | `body.change.number` |
| `patchsetNumber` | `body.patchSet.number` | `body.patchSet.number` |
| `commitMessage` | `body.change.commitMessage` | `body.change.commitMessage` |
| `gitauthor` | `body.change.owner.username` | `body.patchSet.uploader.username` |

- The TriggerTemplate builds the clone URL from `gerritproject`, `global.gerritHost` and `global.gerritSSHPort`.
- A review fetches `gerritrefspec` (`refs/changes/62/62/2`), then checks out `FETCH_HEAD`.
- For Gerrit, `extensions.pullRequest` has only `changeNumber`.

## Webhook Settings

Events come over HTTP from the Gerrit `webhooks` plugin. `webhooks.config` on the `refs/meta/config` branch of `All-Projects` has one remote per event: `change-merged`, `patchset-created`, `comment-added`.

```ini
[remote "patchsetcreated"]
  url = http://el-edp-gerrit:8080
  event = patchset-created
```

- The URL is the in-cluster EventListener Service, `el-edp-<gitserver>`.
- `edp-gerrit-operator` writes this configuration. codebase-operator does not create Gerrit webhooks.

## Status Reporting

Pipelines post review messages and `Verified` votes with the `gerrit-ssh-cmd` Task (`gerrit review` over SSH). The other providers set commit statuses.
