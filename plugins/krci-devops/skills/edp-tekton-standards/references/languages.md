# Language Support and Onboarding

## Discovering Supported Languages

- Flags: the `pipelines.deployableResources` section of `charts/pipelines-library/values.yaml`. The tree is `<language>.<framework>`, with `js.<npm|pnpm>.<framework>`. Some entries are a single boolean (`docker`, `helm`).
- Pipeline files: `ls charts/pipelines-library/templates/pipelines/` and one level below.

## Feature Flags

Set the flag to `true` or `false` in `values.yaml`, then `helm upgrade --install edp-tekton charts/pipelines-library`.

## Adding a Language or Framework

1. **Pipelines**: follow "Pipeline Onboarding" in SKILL.md. Reusable task sequences go to `templates/pipelines/_common_<language>.yaml`.
2. **Task**, only if no existing task fits: `templates/tasks/<name>.yaml`. Read `maven.yaml` or `go.yaml` as reference.
3. **Flags**: add the key under `pipelines.deployableResources`, then run `make helm-docs`.
4. **Images**: add or extend the `edp-tekton.resourceMapping.<language>` helper in `templates/_helpers.tpl` when pipelines `range` over frameworks.

Read a complete set for a similar language first:

```bash
ls charts/pipelines-library/templates/pipelines/go/
cat charts/pipelines-library/templates/pipelines/go/github-build-default.yaml
```
