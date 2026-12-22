# GitHub Trigger Reference

Files: `charts/pipelines-library/templates/triggers/github/`. Shared binding params and the Pipeline mapping: `parameter-flow.md`.

## Interceptor Chain

`github` (ClusterInterceptor) → `cel` (ClusterInterceptor) → `edp` (NamespacedInterceptor)

- `github` validates the `X-Hub-Signature-256` header against secret `ci-github`, key `secretString`.
- `ssh-creds` workspace: secret `ci-github`.

| Trigger | `eventTypes` |
|---------|--------------|
| `github-build` | `pull_request` |
| `github-review` | `pull_request`, `issue_comment` |

## CEL Filters

**Build** (merged PRs):

```
body.action in ['closed'] && body.pull_request.merged == true
```

**Review**: rendered by the `edp-tekton.githubReviewCelFilter` helper in `templates/_helpers.tpl`. Change the helper, not the Trigger.

With `githubAcl.enabled: true` (default), `<allowed>` is the `githubAcl.allowedAssociations` list:

```
(body.action in ['opened', 'synchronize'] && has(body.pull_request) && body.pull_request.author_association in <allowed>)
|| (body.action == 'created' && has(body.comment) && has(body.issue.pull_request) && body.comment.author_association in <allowed>)
```

With `githubAcl.enabled: false`:

```
body.action in ['opened', 'synchronize', 'created']
```

- The ACL checks the PR author for PR events and the comment author for comments. An allowed member starts the review of an outside contributor's PR with `/ok-to-test`.
- A reopened PR does not start a review. Use `/recheck`.
- `githubOwners.enabled: true` (deprecated, default `false`) adds the `githubOwners` param to the `github` interceptor of the review Trigger. It blocks `/recheck`; only `/ok-to-test` passes.

## Comment Retrigger

A PR comment that starts with `/recheck` or `/ok-to-test`. The CEL filter passes every PR comment from an allowed author; the `edp` interceptor checks the text.

## TriggerBinding Paths

| Param | Build | Review |
|-------|-------|--------|
| `gitrevision` | `body.pull_request.base.ref` | `extensions.pullRequest.headRef` |
| `gitbranch` | `body.pull_request.head.ref` | - |
| `targetBranch` | `body.pull_request.base.ref` | `extensions.targetBranch` |
| `gitsha` | `extensions.pullRequest.headSha` | `extensions.pullRequest.headSha` |
| `gitrepositoryurl` | `body.repository.ssh_url` | `body.repository.ssh_url` |
| `gitrepositoryname` | `body.repository.name` | `body.repository.name` |
| `gitfullrepositoryname` | `body.repository.full_name` | `body.repository.full_name` |
| `commitMessage` | `body.pull_request.title` | `extensions.pullRequest.lastCommitMessage` |

An `issue_comment` payload has no `body.pull_request`. Review bindings take PR data from `extensions.pullRequest`.

## Webhook Settings

Repository → Settings → Webhooks. Content type `application/json`; events: Pull requests, Issue comments.
