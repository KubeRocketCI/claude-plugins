# BitBucket Trigger Reference

BitBucket Cloud. Files: `charts/pipelines-library/templates/triggers/bitbucket/`. Shared binding params and the Pipeline mapping: `parameter-flow.md`.

## Interceptor Chain

`bitbucket` (ClusterInterceptor) → `edp` (NamespacedInterceptor). There is no `cel` stage: `eventTypes` is the only event filter.

- `bitbucket` validates the `X-Hub-Signature` header against secret `ci-bitbucket`, key `secretString`.
- `ssh-creds` workspace: secret `ci-bitbucket`.

| Trigger | `eventTypes` |
|---------|--------------|
| `bitbucket-build` | `pullrequest:fulfilled` |
| `bitbucket-review` | `pullrequest:created`, `pullrequest:updated`, `pullrequest:comment_created` |

BitBucket sends `pullrequest:updated` for new commits and for metadata edits. The `edp` interceptor skips an update whose head commit already started a review (best effort: the record is in memory and expires).

## Comment Retrigger

A PR comment that starts with `/recheck` or `/ok-to-test`. The `edp` interceptor checks the text of `pullrequest:comment_created` events.

## TriggerBinding Paths

| Param | Build | Review |
|-------|-------|--------|
| `gitrevision` | `extensions.targetBranch` | `extensions.pullRequest.headSha` |
| `gitbranch` | `extensions.pullRequest.headRef` | - |
| `git-refspec` | - | `extensions.pullRequest.headRef` |
| `targetBranch` | `extensions.targetBranch` | `extensions.targetBranch` |
| `gitsha` | `extensions.pullRequest.headSha` | - |
| `gitrepositoryurl` | `git@ssh.bitbucket.org:$(body.repository.full_name).git` | same as build |
| `gitrepositoryname` | `body.repository.name` | `body.repository.name` |
| `gitfullrepositoryname` | `body.repository.full_name` | `body.repository.full_name` |
| `commitMessage` | `extensions.pullRequest.lastCommitMessage` | `extensions.pullRequest.lastCommitMessage` |

The payload has no SSH URL field, so the binding builds the URL from `full_name`.

## Webhook Settings

Repository settings → Webhooks. Set the secret. Pull request triggers: Created, Updated, Merged, Comment created.
