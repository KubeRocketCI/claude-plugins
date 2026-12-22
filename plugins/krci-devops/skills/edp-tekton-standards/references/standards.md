# Pipeline Composition Patterns

Existing files in the repository are the authoritative source for YAML structure.

## Build Pipeline Flow (Merged Commits)

```text
<vcs>-build-start (fetch-repository, status, init-values) → get-version → get-cache
    ↓
[Language tasks: compile → test → sonar → build → push artifact]
    ↓
container build → save-cache → git-tag → update-cbis
    ↓
finally: report status to VCS (semver builds also update the CodebaseBranch)
```

## Review Pipeline Flow (PRs/MRs)

```text
<vcs>-review-start (status, fetch-repository, init-values) → get-cache
    ↓
[Language tasks: compile → test → sonar]
    ↓
dockerfile lint and build verification, helm-lint → save-cache
    ↓
finally: report status or vote to VCS
```

## Validation Commands

```bash
helm lint charts/pipelines-library
helm template charts/pipelines-library | yq
helm template charts/pipelines-library | yq 'select(.metadata.name == "<name>") | .kind'   # one result
make helm-docs     # after values.yaml changes; CI fails on stale README
make test-chart    # pytest chart tests
```

Missing chart dependencies:

```bash
helm repo add epamedp https://epam.github.io/edp-helm-charts/stable
helm dependency update charts/pipelines-library
```

Templates are Helm, not plain YAML: `yamllint` fails on them.
