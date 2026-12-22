---
name: KRCI EDP-Tekton Triggers
description: This skill should be used whenever the user is configuring or troubleshooting webhook-to-pipeline automation in KubeRocketCI — EventListeners, TriggerBindings, TriggerTemplates, interceptor chains, CEL filters, and parameter flow, for GitHub, GitLab, Gerrit, or Bitbucket. It also covers the recurring failures — a webhook that fires but creates no PipelineRun, an EventListener returning 401, and the wrong pipeline being selected. For pipeline/task naming, onboarding, or Helm chart structure, defer to edp-tekton-standards. For GitLab CI components, defer to gitlab-ci-component-standards.
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# EDP-Tekton Triggers

Tekton Triggers in the EDP-Tekton repository (<https://github.com/epam/edp-tekton>) turn VCS events into PipelineRuns. Template paths below are relative to `charts/pipelines-library/`.

## What the Chart Ships

Each provider has one build and one review Trigger. They serve every codebase of that provider: the `edp` interceptor supplies the Pipeline name per CodebaseBranch.

- A new Pipeline needs no new Trigger. Set its name in `CodebaseBranch.spec.pipelines.build` or `.review`. If a key is missing, codebase-operator writes `<vcs>-<build tool>-<framework>-<codebase type>-build-<versioning>` or `<vcs>-<build tool>-<framework>-<codebase type>-review`, with the codebase type cut to 3 characters.
- To change which events run, or what a PipelineRun receives, edit the existing files. A second Trigger for the same event creates a second PipelineRun.
- Add a Trigger only for an event that build and review do not cover. See Custom Triggers.

## Flow

```
VCS webhook → EventListener → Trigger (interceptor chain) → TriggerBinding → TriggerTemplate → PipelineRun
```

| Provider | VCS validation | Event filter | Enrichment | Details |
|----------|----------------|--------------|------------|---------|
| GitHub | `github` | `eventTypes`, then `cel` | `edp` | `references/vcs-github.md` |
| GitLab | `gitlab` | `eventTypes`, then `cel` | `edp` | `references/vcs-gitlab.md` |
| Gerrit | none | `cel` | `edp` | `references/vcs-gerrit.md` |
| BitBucket | `bitbucket` | `eventTypes` | `edp` | `references/vcs-bitbucket.md` |

`github`, `gitlab`, `bitbucket` and `cel` are `kind: ClusterInterceptor` from Tekton Triggers. `edp` is `kind: NamespacedInterceptor`: the chart installs it in the release namespace (`templates/interceptor/`), and it takes no `secretRef`.

## Files and Names

Trigger files are in `templates/triggers/<vcs>/`, wrapped in `{{ if has "<vcs>" .Values.global.gitProviders }}`. `<type>` is `build` or `review`.

| Resource | File | `metadata.name` |
|----------|------|-----------------|
| Trigger | `trigger-<type>.yaml` | `<vcs>-<type>` |
| TriggerBinding | `triggerbinding-<type>.yaml` | `<vcs>-binding-<type>` |
| TriggerTemplate | `tt-<type>.yaml` | `<vcs>-<type>-template` |

- `tt-security.yaml`, `tt-autotests.yaml` and the files in `triggers/cd/` and `triggers/security/` are TriggerTemplates without a Trigger. No webhook starts them.
- EventListeners are not in the provider folders. `templates/resources/gitservers/eventlistener.yaml` renders one per entry in the `gitServers` value, and codebase-operator creates one for a GitServer without it. Names, hosts and conditions: `references/operations.md`.

## Interceptor Chain

GitHub build Trigger. Event types, filters and secrets of each provider are in its reference file.

```yaml
interceptors:
  - ref:
      name: "github"
      kind: ClusterInterceptor
    params:
      - name: "secretRef"
        value:
          secretName: ci-github
          secretKey: secretString
      - name: "eventTypes"
        value: ["pull_request"]
  - ref:
      name: "cel"
      kind: ClusterInterceptor
    params:
      - name: "filter"
        value: "<expression from references/vcs-github.md>"
  - ref:
      name: "edp"
      kind: NamespacedInterceptor
```

### The `edp` Interceptor

1. Finds the Codebase whose `spec.gitUrlPath` equals the repository path (`/org/repo`, case-insensitive).
2. For a comment event, stops unless the comment has `/recheck` or `/ok-to-test`.
3. Finds the CodebaseBranch whose `spec.branchName` equals the target branch. If there is none, stops.
4. Returns `extensions.*`: codebase, branch, Pipeline names, ServiceAccounts and PR data (`references/parameter-flow.md`).

Review Triggers pass it optional params, rendered by the `edp-tekton.reviewInterceptorParams` helper:

- `cancelInProgress`, from `pipelines.cancelInProgress`: cancels older review runs of the same change. It finds them by the label `app.edp.epam.com/git-change-number`.
- `queuedStatusReporting`, from `pipelines.queue.enabled`: posts a pending commit status. Not for Gerrit; its Trigger sets `cancelInProgress` directly.

## TriggerBinding and TriggerTemplate

Copy the binding and template of the same provider and type, then change what is needed. Parameter names differ between the binding and the Pipeline: `references/parameter-flow.md` has the map.

- `pipelineRef.name` is `$(tt.params.pipelineName)`, bound to `extensions.pipelines.<type>`. A fixed name would run one Pipeline for all codebases of the provider.
- `serviceAccountName` is `$(tt.params.serviceAccount)`, bound to `extensions.serviceAccounts.<type>`.
- `generateName` is `<type>-$(tt.params.codebasebranch)-`.
- Labels: `app.edp.epam.com/codebase`, `app.edp.epam.com/codebasebranch` and `app.edp.epam.com/pipelinetype`; in reviews also `app.edp.epam.com/git-change-number`. The portal and the interceptor find runs by them.
- Workspaces: `shared-workspace` (a `volumeClaimTemplate` per run, size `tekton.workspaceSize`, `subPath: codebase`) and `ssh-creds` (secret name in the provider reference).
- Keep the helper includes `edp-tekton.pipelineRunTimeouts` and, in reviews, `edp-tekton.reviewPipelineRunPending`.

## Custom Triggers

For another event, or another comment command:

- Register the Trigger with the label `app.edp.epam.com/gitServer: <GitServer name>`. codebase-operator sets a matching `labelSelector` on the EventListener `edp-<gitserver>`.
- If the GitServer has `spec.webhookUrl`, the operator does not set the selector. Add a `triggerRef` to the EventListener instead (`eventlistener.yaml` for the chart). Do not use both: the Trigger fires twice.
- Do not put the label on the build and review Triggers. The EventListener already lists them.
- A comment command other than `/recheck` and `/ok-to-test`, or an event without PR, MR or change data (push, tag), must not use the `edp` interceptor, which stops or rejects it. Without `edp` there are no `extensions.*`: bind from `body.*` and set a fixed Pipeline name and ServiceAccount.
- A GitHub comment Trigger needs a `cel` filter on `has(body.issue.pull_request)` and `body.comment.author_association`, as in the `edp-tekton.githubReviewCelFilter` helper. Without it, any commenter starts the run.
- The platform webhook sends PR or MR events and comments, and push for GitHub. Other events need a dedicated EventListener and webhook: <https://docs.kuberocketci.io/docs/user-guide/customize-ci-triggers>.

## Reference Files

- `references/vcs-<provider>.md`: event types, CEL filters, comment retrigger, `body.*` paths, secrets, webhook events. Read the one for the user's provider.
- `references/parameter-flow.md`: `extensions.*` fields and the map from binding param to Pipeline param. Read before a change to a binding or template.
- `references/operations.md`: EventListener resources, webhook setup, verification, troubleshooting.
