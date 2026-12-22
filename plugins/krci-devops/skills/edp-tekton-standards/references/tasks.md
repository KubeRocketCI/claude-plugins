# Task Discovery Guide

## Where to Find Tasks

```text
charts/pipelines-library/templates/tasks/
├── *.yaml                    # Top-level tasks
├── cd/                       # Deployment and quality gates
├── sonar/                    # SonarQube variants
├── getversion/               # defaulttype/ and edptype/ version tasks
├── helm-libraries/           # Helm library chart tasks
├── autotests/                # Test runner
├── autotest-cd-pipeline/     # CD pipeline autotests
└── gitops/                   # GitOps tasks
```

## Task Structure

```yaml
{{ if .Values.pipelines.deployableResources.tasks }}   # Feature flag wrapper
apiVersion: tekton.dev/v1
kind: Task
metadata:
  name: <task-name>
spec:
  workspaces:
    - name: source
  params:
    - name: PARAM_NAME
      type: string
      default: "value"
  steps:
    - name: step-name
      image: <container-image>
      script: |
        ...
{{ end }}
```

## Exploration Commands

```bash
# Task names per file
rg -A2 '^kind: Task' charts/pipelines-library/templates/tasks/

# Params and workspaces of rendered tasks
helm template charts/pipelines-library | yq 'select(.kind == "Task" and .metadata.name == "maven") | .spec | pick(["params", "workspaces"])'

# Pipelines that use a task
rg -A2 'taskRef' charts/pipelines-library/templates/pipelines/java/maven/
```

## Task Areas

| Area | Files |
|------|-------|
| Language build and test | `maven`, `gradle`, `npm`, `go`, `python`, `dotnet`, `ansible`, `edp-*` |
| Quality and security | `sonar/`, `helm-lint`, `hadolint`, `gitops/yaml-lint`, `image-scan*`, `trivy-scan`, `security` |
| VCS and status | `git-clone`, `git-cli`, `*-set-status`, `gitlab-set-label`, `gerrit-ssh-cmd` |
| Build and deploy | `kaniko`, `buildkit`, `helm-push`, `cd/`, `update-cbis`, `promote-images` |
| Infrastructure and utility | `terraform`, `get-cache`, `save-cache`, `getversion/`, `ecr-to-docker` |
| Specialized | `init-values`, `check-helm-chart-name`, `commit-validate`, `autotests/` |
