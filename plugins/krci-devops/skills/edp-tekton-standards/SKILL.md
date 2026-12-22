---
name: KRCI EDP-Tekton Standards
description: This skill should be used whenever the user is working on Tekton pipelines or tasks inside the EDP-Tekton repository — onboarding a new pipeline or task, applying the pipeline/task naming conventions, structuring or templating the Tekton Helm chart, running the onboarding script, configuring workspaces, or checking and extending the supported language list. Use it for any pipeline or task work in that repository, even when the user does not say "standards". For trigger/webhook/EventListener configuration, defer to edp-tekton-triggers. For GitLab CI components, defer to gitlab-ci-component-standards.
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# EDP-Tekton Standards and Best Practices

Standards for Tekton Pipelines and Tasks in <https://github.com/epam/edp-tekton>. Work from the root of a clone.

## Repository Structure

```text
edp-tekton/
├── hack/
│   └── onboarding-component.sh      # Task scaffolding
└── charts/
    ├── common-library/templates/    # Shared fragments: VCS start/vote, cache, build end
    └── pipelines-library/
        ├── values.yaml
        ├── tests/                   # pytest chart tests
        └── templates/
            ├── _helpers.tpl         # Labels, framework-to-image mappings
            ├── pipelines/           # Pipeline manifests, _common_*.yaml task sequences
            ├── tasks/               # Task manifests
            ├── triggers/            # Triggers, TriggerBindings, TriggerTemplates
            └── resources/           # ConfigMaps, roles, settings, EventListeners
```

## Naming Conventions

### Pipeline Names

`metadata.name`:

- Build: `<vcs>-<tool>-<framework>-app-build-default`, `<vcs>-<tool>-<framework>-app-build-semver`
- Review: `<vcs>-<tool>-<framework>-app-review`

| Segment | Value |
|---------|-------|
| `vcs` | `github`, `gitlab`, `bitbucket`, `gerrit` |
| `tool` | Build tool for Java, JavaScript, C, .NET (`maven`, `gradle`, `npm`, `pnpm`, `cmake`, `make`, `dotnet`); language for Go and Python (`go`, `python`) |
| `framework` | `java17`, `react`, `fastapi`, `gin`; `none` for `cmake` and `make` |

Other application types replace `app`: `lib`, `aut`, `sys`, `inf`.

Examples: `github-maven-java17-app-build-default`, `gitlab-python-fastapi-app-build-semver`, `bitbucket-npm-react-app-review`.

### Pipeline Files

Existing pipelines: `templates/pipelines/<language>/[<build-tool or framework>/]<file>`. The filename differs from `metadata.name`.

| File | Name suffix | Version task |
|------|-------------|--------------|
| `<vcs>-build-default.yaml` | `-build-default` | `get-version-default` |
| `<vcs>-build-edp.yaml` | `-build-semver` | `get-version-edp` |
| `<vcs>-review.yaml` | `-review` | none |

Library variants: `<vcs>-build-lib-default.yaml`, `<vcs>-build-lib-edp.yaml`, `<vcs>-review-lib.yaml`.

One file can render a pipeline per framework with `range` over an `edp-tekton.resourceMapping.*` helper.

### Task Names

kebab-case, no version suffix: `ansible`, `get-cache`, `sonarqube-maven`. A script-generated file has the filename equal to `metadata.name`. Some existing files differ (`go.yaml` holds `golang`): search by `name:`.

Where tasks live and how to inspect them: **`references/tasks.md`**.

## Pipeline Onboarding

Follow the nested layout of the closest existing framework, also for a new language or build tool.

- Its files `range` over a mapping: add the flag to `values.yaml`, then add the framework to each mapping in `_helpers.tpl` and each `if` condition that lists the sibling frameworks (`rg 'deployableResources.<language>' charts/pipelines-library/templates`). The existing files render the new pipelines.
- It has a dedicated directory (`c/make`, `js/npm/antora`, `python/python3.13`): copy the files into a sibling directory, rename the pipelines, set the new flag.

## Task Onboarding

```bash
./hack/onboarding-component.sh --type task -n <task-name>
```

Output: `templates/tasks/<task-name>.yaml`, wrapped in the `deployableResources.tasks` flag.

- Fill `<LABELS_BLOCK>`, `<TASK_DESCRIPTION>`, `<PROJECT_DIR_DEFAULT>`, `<BASE_IMAGE_SUFFIX>`.
- Rewrite the Ansible wording in the generated param descriptions.
- `EXTRA_COMMANDS` has no default: add one unless every caller passes it.

## Helm Chart Structure

`values.yaml` keys: `pipelines.deployableResources` (what is installed), `global.gitProviders`, `tekton.*` (ConfigMap names, workspace size), `krci-cache` (subchart).

Manifests use `tekton.dev/v1` and order tasks with `runAfter`. Pipeline metadata:

```yaml
metadata:
  name: <pipeline-name>
  labels:
    app.edp.epam.com/pipelinetype: review
    app.edp.epam.com/triggertemplate: <vcs>-review-template
    {{- include "edp-tekton.labels" . | nindent 4 }}
```

Chart validation and composition patterns: **`references/standards.md`**.

## Workspace Patterns

Build and review pipelines declare two workspaces:

```yaml
workspaces:
  - name: shared-workspace    # Source and cache
  - name: ssh-creds           # Git credentials
```

Tasks mount subdirectories:

```yaml
workspaces:
  - name: source
    workspace: shared-workspace
    subPath: source           # cache tasks use subPath: cache
```

Each PipelineRun gets its own PVC of size `.Values.tekton.workspaceSize`, deleted with the PipelineRun.

## VCS Providers and Languages

GitHub, GitLab, Gerrit, BitBucket. Trigger architecture and webhooks: the **edp-tekton-triggers** skill.

Supported languages and frameworks: the `pipelines.deployableResources` keys in `charts/pipelines-library/values.yaml`. Adding one: **`references/languages.md`**.
