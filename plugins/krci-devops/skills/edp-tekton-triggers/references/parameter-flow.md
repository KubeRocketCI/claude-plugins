# Parameter Flow: Webhook to PipelineRun

Each step has its own parameter names:

1. TriggerBinding: `body.*` and `extensions.*` → binding param (`gitrepositoryurl`, `codebase`).
2. TriggerTemplate: declares the same name under `spec.params` and reads it as `$(tt.params.<name>)`.
3. PipelineRun: passes the value under the name that the Pipeline declares (`git-source-url`, `CODEBASE_NAME`).

A binding path that does not resolve fails the event: no PipelineRun, and an error in the EventListener log.

## Extensions from the `edp` Interceptor

| Path | Value |
|------|-------|
| `extensions.codebase` | Codebase name |
| `extensions.codebasebranch` | CodebaseBranch name |
| `extensions.spec.*` | `Codebase.spec`, for example `commitMessagePattern` |
| `extensions.targetBranch` | Target branch of the PR, MR or change |
| `extensions.pipelines.<key>` | `CodebaseBranch.spec.pipelines[<key>]`; keys `build` and `review` |
| `extensions.serviceAccounts.build`, `.review` | Annotation `app.edp.epam.com/service-account` of that Pipeline, else `tekton.defaultServiceAccount` |
| `extensions.pullRequest.changeNumber` | PR, MR or change number |
| `extensions.pullRequest.headRef`, `.headSha` | Source branch and head commit |
| `extensions.pullRequest.title`, `.lastCommitMessage`, `.url` | PR or MR data |
| `extensions.pullRequest.author`, `.authorAvatarUrl` | Author; for GitLab, the user who caused the event |

## Binding Params

Paths that differ per provider are in the TriggerBinding Paths table of `vcs-<provider>.md`. These are the same in every binding:

| Binding param | Path |
|---------------|------|
| `codebase` | `extensions.codebase` |
| `codebasebranch` | `extensions.codebasebranch` |
| `commitMessagePattern` | `extensions.spec.commitMessagePattern` |
| `pipelineName` | `extensions.pipelines.build` or `.review` |
| `serviceAccount` | `extensions.serviceAccounts.build` or `.review` |

These are the same for GitHub, GitLab and BitBucket:

| Binding param | Path |
|---------------|------|
| `changeNumber` | `extensions.pullRequest.changeNumber` |
| `gitauthor` | `extensions.pullRequest.author` |
| `gitavatar` | `extensions.pullRequest.authorAvatarUrl` |
| `gitchangeurl` | `extensions.pullRequest.url` |

## Binding Param to PipelineRun

| Binding and TriggerTemplate param | PipelineRun field or Pipeline param |
|-----------------------------------|-------------------------------------|
| `pipelineName` | `spec.pipelineRef.name` |
| `serviceAccount` | `spec.taskRunTemplate.serviceAccountName` |
| `gitrepositoryurl` | `git-source-url` |
| `gerritproject` | `git-source-url`, as `ssh://edp-ci@<gerritHost>:<gerritSSHPort>/<project>` |
| `gitrevision` | `git-source-revision` |
| `git-refspec` (BitBucket review), `gerritrefspec` (Gerrit review) | `git-refspec` |
| `codebase` | `CODEBASE_NAME`, label `app.edp.epam.com/codebase` |
| `codebasebranch` | `CODEBASEBRANCH_NAME`, label `app.edp.epam.com/codebasebranch`, `generateName` |
| `changeNumber` | `changeNumber`; in reviews also label `app.edp.epam.com/git-change-number` |
| `patchsetNumber` (Gerrit) | `patchsetNumber` |
| `gitfullrepositoryname` | `gitfullrepositoryname` |
| `targetBranch` | `targetBranch` (reviews and the GitLab build) |
| `gitsha` | `gitsha` (GitHub review) |
| `commitMessage` | `COMMIT_MESSAGE` |
| `commitMessagePattern` | `COMMIT_MESSAGE_PATTERN` |
| `gitbranch`, `gitauthor`, `gitavatar`, `gitchangeurl` | `results.tekton.dev/resultAnnotations` only |

The annotation `results.tekton.dev/resultAnnotations` also repeats the revision, target branch, change number and repository. Pipeline params that no trigger passes, such as `pipelineUrl`, need a default in the Pipeline.

## Example: Merged GitHub PR

```yaml
# TriggerBinding github-binding-build
- name: gitrepositoryurl
  value: "$(body.repository.ssh_url)"      # git@github.com:myorg/myapp.git
- name: gitrevision
  value: "$(body.pull_request.base.ref)"   # main
- name: pipelineName
  value: $(extensions.pipelines.build)     # github-python-fastapi-app-build-default

# TriggerTemplate github-build-template, resourcetemplates[0].spec
pipelineRef:
  name: $(tt.params.pipelineName)
params:
  - name: git-source-url
    value: $(tt.params.gitrepositoryurl)
  - name: git-source-revision
    value: $(tt.params.gitrevision)
```
