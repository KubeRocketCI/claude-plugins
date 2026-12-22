---
name: KRCI GitLab CI Component Standards
description: This skill should be used whenever the user is building, extending, or publishing a GitLab CI/CD component library for KubeRocketCI — scaffolding a component library, adding a language profile, writing or changing `common.yml` / `review.yml` / `build.yml`, configuring the 7-stage pipeline and its `needs`/`dependencies` chain, or publishing to the GitLab CI/CD Catalog. Use it for any work on component libraries under the kuberocketci GitLab group, even when the user does not say "component". For Tekton pipeline/task work, defer to edp-tekton-standards. For Tekton trigger/webhook configuration, defer to edp-tekton-triggers.
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# GitLab CI Component Standards for KubeRocketCI

Each component library provides reusable review and build pipelines for one technology stack, published as a CI/CD Catalog resource in the <https://gitlab.com/kuberocketci> group.

**Existing Components**:

- `ci-template` — Technology-agnostic golden reference (base template)
- `ci-golang` — Go applications
- `ci-java17-gradle` — Java 17 with Gradle
- `ci-java17-mvn` — Java 17 with Maven
- `ci-nodejs-npm` — Node.js with npm
- `ci-python-uv` — Python with uv

All new component libraries must follow the `ci-template` golden reference structure.

## Component Library Structure

```text
ci-<language>/
├── templates/              # common.yml, review.yml, build.yml
├── deploy-templates/       # Helm chart (optional)
├── .gitlab-ci.yml          # Root orchestrator + create-release job
├── Dockerfile              # Packaging-only (no build steps)
├── sonar-project.properties
├── README.md
└── LICENSE.md
```

**Naming Convention**: Repository name follows `ci-<language>` or `ci-<language>-<tool>` pattern.

- `templates/common.yml` — shared hidden job templates that the other two extend
- `templates/review.yml` — MR pipeline
- `templates/build.yml` — main branch pipeline

File anatomy, the jobs of each pipeline with their `needs:` and `dependencies:`, images and scripts: **`references/component-structure.md`**. Read it before creating or changing any component file.

## Mandatory 7-Stage Pipeline Architecture

```text
stages: [prepare, test, build, verify, package, publish, release]
```

- **Review pipeline** (MR events): `[prepare, test, build, verify]`
- **Build pipeline** (protected branches): `[prepare, test, build, package, publish]`
- **Release stage**: only the root `.gitlab-ci.yml`, for CI/CD Catalog publishing

NEVER combine test and build in a single job. `.test-job` produces coverage, `.build-job` produces application artifacts.

## Spec Inputs

Components use a `spec:` header with typed inputs, separated from the CI/CD body by `---`, and `$[[ inputs.name ]]` interpolation.

| Input             | Default                             | Used In               |
| ----------------- | ----------------------------------- | --------------------- |
| `stage_prepare`   | `'prepare'`                         | common, review, build |
| `stage_test`      | `'test'`                            | common, review, build |
| `stage_build`     | `'build'`                           | common, review, build |
| `stage_verify`    | `'verify'`                          | review only           |
| `stage_package`   | `'package'`                         | build only            |
| `stage_publish`   | `'publish'`                         | build only            |
| `codebase_name`   | `'my-application'`                  | common, review, build |
| `container_image` | `'alpine:latest'`                   | common, review, build |
| `chart_dir`       | `'deploy-templates'`                | common, review, build |
| `image_registry`  | `'docker.io/${DOCKERHUB_USERNAME}'` | build only            |

review.yml and build.yml include common.yml via `local: 'templates/common.yml'` and pass the inputs through.

## Technology Stack Customization

`# IMPLEMENT:` comments mark the tech-specific extension points in the template files. Take the values from the closest published component: clone it and read its `templates/`.

- `container_image` default in `spec:` inputs
- `.dependency-cache` — cache key file (lock file) and cache paths
- `.test-job` script — must produce coverage output (Cobertura XML preferred)
- `.build-job` script — must produce artifacts in a known directory (e.g., `dist/`, `target/`, `build/`)
- `.lint-job` script
- `init-values` in build.yml — version extraction from the project's metadata file
- `sonar-project.properties` — source paths, exclusions, coverage report path
- `Dockerfile` — runtime base image

## CI/CD Catalog Publishing

A semver tag without the `v` prefix (e.g., `1.0.0`) triggers the `create-release` job; GitLab then publishes the release to the Catalog. The release MUST be created using the `release:` keyword in CI/CD, not the Releases API.

**Prerequisites**: project description set, README.md at the project root, CI/CD Catalog toggle enabled in Settings > General > Visibility (requires Owner role). Turning the toggle off permanently removes all catalog metadata and published versions.

Consumers reference `gitlab.com/kuberocketci/ci-<language>/<component>@<version>` and pin to an exact version or commit SHA in production:

```yaml
include:
  - component: gitlab.com/kuberocketci/ci-golang/build@1.0.0
    inputs:
      codebase_name: my-go-app
      container_image: golang:1.24-bookworm
      image_registry: docker.io/myorg
```
