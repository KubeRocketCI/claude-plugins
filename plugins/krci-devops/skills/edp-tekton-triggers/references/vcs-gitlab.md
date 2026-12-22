# GitLab Trigger Reference

Files: `charts/pipelines-library/templates/triggers/gitlab/`. Shared binding params and the Pipeline mapping: `parameter-flow.md`.

## Interceptor Chain

`gitlab` (ClusterInterceptor) → `cel` (ClusterInterceptor) → `edp` (NamespacedInterceptor)

- `gitlab` compares the `X-Gitlab-Token` header with secret `ci-gitlab`, key `secretString`.
- `ssh-creds` workspace: secret `ci-gitlab`.

| Trigger | `eventTypes` |
|---------|--------------|
| `gitlab-build` | `Merge Request Hook` |
| `gitlab-review` | `Merge Request Hook`, `Note Hook` |

## CEL Filters

**Build** (merged MRs):

```
body.object_attributes.action in ['merge']
```

**Review** (MR opened, reopened, new commits, comments):

```
body.object_attributes.action in ['open', 'reopen']
|| (body.object_attributes.action == 'update' && has(body.object_attributes.oldrev))
|| (body.object_kind == 'note' && has(body.merge_request))
```

GitLab sends `oldrev` only when an update carries new commits. An `update` without it is a metadata edit (labels, title, assignees, resolved threads) and must not start a review.

## Comment Retrigger

An MR comment that starts with `/recheck` or `/ok-to-test`. The CEL filter passes every MR comment; the `edp` interceptor checks the text.

## TriggerBinding Paths

| Param | Build | Review |
|-------|-------|--------|
| `gitrevision` | `extensions.pullRequest.headSha` | `extensions.pullRequest.headSha` |
| `gitbranch` | `extensions.pullRequest.headRef` | `extensions.pullRequest.headRef` |
| `targetBranch` | `extensions.targetBranch` | `extensions.targetBranch` |
| `gitrepositoryurl` | `body.project.git_ssh_url` | `body.project.git_ssh_url` |
| `gitrepositoryname` | `body.project.name` | `body.project.name` |
| `gitfullrepositoryname` | `body.object_attributes.target.path_with_namespace` | `body.project.path_with_namespace` |
| `commitMessage` | `body.object_attributes.title` | `extensions.pullRequest.lastCommitMessage` |

- `extensions.pullRequest.headSha` is the merge commit SHA when the event has one, else the last commit SHA (fast-forward merge).
- In a `Note Hook` payload `body.object_attributes` is the comment. Review bindings take MR data from `extensions.pullRequest`.

## Webhook Settings

Project → Settings → Webhooks. Triggers: Merge request events, Comments.
