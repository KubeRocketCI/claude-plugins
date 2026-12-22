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

## Exploration Commands

```bash
# Task names per file
rg -A2 '^kind: Task' charts/pipelines-library/templates/tasks/

# Params and workspaces of rendered tasks
helm template charts/pipelines-library | yq 'select(.kind == "Task" and .metadata.name == "maven") | .spec | pick(["params", "workspaces"])'

# Pipelines that use a task
rg -A2 'taskRef' charts/pipelines-library/templates/pipelines/java/maven/
```
