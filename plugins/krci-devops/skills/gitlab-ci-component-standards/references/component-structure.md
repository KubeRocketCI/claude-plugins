# Component File Anatomy

## templates/common.yml

Hidden job templates:

| Template | Stage | Purpose |
|----------|-------|---------|
| `.common-variables` | — | Sets `CODEBASE_NAME` and `CHART_DIR` from inputs |
| `.dependency-cache` | — | Generic cache with `CACHE_DIR`, key from lock file |
| `.test-job` | test | Test execution, produces coverage artifacts |
| `.build-job` | build | Build execution, produces dist/ artifacts |
| `.lint-job` | test | Linting |
| `.type-check-job` | test | Type checking (optional) |
| `.sonar-base` | build | SonarQube scanner (image: `sonarsource/sonar-scanner-cli:11.4`, `entrypoint: [""]`) |
| `.helm-docs-job` | test | Helm docs generation (image: `jnorwood/helm-docs:v1.14.2`) |
| `.helm-lint-job` | test | Helm lint + template (image: `alpine/helm:3.19`) |
| `.dockerfile-lint-job` | test | Hadolint validation (image: `hadolint/hadolint:v2.14.0-alpine`) |
| `.buildkit-base` | — | Docker BuildKit base (image: `moby/buildkit:rootless`, `entrypoint: [""]`) |

## templates/review.yml

| Job | Stage | Extends | `needs:` | `dependencies:` | Purpose |
|-----|-------|---------|----------|-----------------|---------|
| `init-values` | prepare | — | — | — | Produces `branch.env` dotenv |
| `test` | test | `.test-job` | `[]` | `[]` | Runs tests, produces `coverage/`, `coverage.xml` |
| `build` | build | `.build-job` | `[test]` | `[]` | Builds application, produces `dist/` |
| `lint` | test | `.lint-job` | `[]` | | |
| `type-check` | test | `.type-check-job` | `[]` | | |
| `helm-docs` | test | `.helm-docs-job` | `[]` | | |
| `helm-lint` | test | `.helm-lint-job` | `[]` | | |
| `sonar` | build | `.sonar-base` | `[init-values, test]` | `[init-values, test]` | PR SonarQube analysis |
| `dockerfile-lint` | test | `.dockerfile-lint-job` | `[]` | | |
| `dockerbuild-verify` | verify | `.buildkit-base` | `[init-values, build, sonar, dockerfile-lint]` | `[build]` | Verify Docker build (`push=false`) |

## templates/build.yml

Review jobs except `dockerbuild-verify`, plus:

| Job | Stage | Extends | `needs:` | `dependencies:` | Purpose |
|-----|-------|---------|----------|-----------------|---------|
| `init-values` | prepare | — | — | — | Produces `build.env` dotenv |
| `buildkit-build` | package | `.buildkit-base` | `[init-values, build, sonar]` | `[init-values, build]` | Builds and pushes (`push=true`) `$IMAGE_REGISTRY/$CODEBASE_NAME:$IMAGE_TAG` |
| `package-publish` | package | `.dependency-cache` | `[init-values, build]` | | Optional artifact publishing (npm, PyPI, Maven) |
| `git-tag` | publish | — | `[buildkit-build, init-values]` | `[init-values]` | Create + push annotated git tag `${VCS_TAG}` |

`git-tag`: image `alpine/git:2.49.1` (`entrypoint: [""]`), `GIT_STRATEGY: clone`, remote configured with `GITLAB_ACCESS_TOKEN`.

## init-values

Image `alpine:3.21.4`; the dotenv artifact expires in 1 day.

Review (`branch.env`):

```bash
BRANCH_NAME=${CI_COMMIT_REF_NAME}
PROJECT_NAME=${CODEBASE_NAME}
MR_IID=${CI_MERGE_REQUEST_IID}
SOURCE_BRANCH=${CI_MERGE_REQUEST_SOURCE_BRANCH_NAME}
TARGET_BRANCH=${CI_MERGE_REQUEST_TARGET_BRANCH_NAME}
```

Build (`build.env`):

```bash
BRANCH_NAME=${CI_MERGE_REQUEST_TARGET_BRANCH_NAME:-${CI_COMMIT_REF_NAME}}
PROJECT_NAME=${CODEBASE_NAME}
BUILD_VERSION=${CI_COMMIT_SHORT_SHA}
BUILD_NUMBER=${CI_PIPELINE_ID}
BUILD_DATE=$(date -u +%Y-%m-%dT%H:%M:%SZ)
VCS_TAG=${CI_COMMIT_TAG:-v0.1.0-${CI_COMMIT_SHORT_SHA}}
IMAGE_TAG=${CI_COMMIT_TAG:-${CI_COMMIT_SHORT_SHA}}
```

Tech-specific version extraction replaces the `CI_COMMIT_SHORT_SHA` defaults of `BUILD_VERSION`, `VCS_TAG`, and `IMAGE_TAG`.

## sonar

```bash
sonar-scanner \
  -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
  -Dsonar.projectName=${CODEBASE_NAME} \
  -Dsonar.host.url=${SONAR_HOST_URL} \
  -Dsonar.token=${SONAR_TOKEN} \
  <mode parameters>
```

- Review: `-Dsonar.pullrequest.key=${CI_MERGE_REQUEST_IID}`, `-Dsonar.pullrequest.branch=${CI_MERGE_REQUEST_SOURCE_BRANCH_NAME}`, `-Dsonar.pullrequest.base=${CI_MERGE_REQUEST_TARGET_BRANCH_NAME}`
- Build: `-Dsonar.branch.name=${CI_COMMIT_REF_NAME}`

## .gitlab-ci.yml (Root Orchestrator)

**Workflow rules** — Pipeline triggers only for:

- MR events (`$CI_PIPELINE_SOURCE == "merge_request_event"`)
- Protected branches (`$CI_COMMIT_REF_PROTECTED == "true"`)
- Semver tags (`$CI_COMMIT_TAG =~ /^\d+\.\d+\.\d+$/`)

**Global variables**: `CODEBASE_NAME`, `CONTAINER_IMAGE`, `IMAGE_REGISTRY`, `SONAR_ORG`, `CHART_DIR`

**Component inclusion** — `@$CI_COMMIT_SHA` tests the components of the current commit:

```yaml
include:
  - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/review@$CI_COMMIT_SHA
    rules:
      - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    inputs:
      codebase_name: $CODEBASE_NAME
      container_image: $CONTAINER_IMAGE

  - component: $CI_SERVER_FQDN/$CI_PROJECT_PATH/build@$CI_COMMIT_SHA
    rules:
      - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH || $CI_COMMIT_REF_PROTECTED == "true"
    inputs: { codebase_name: ..., container_image: ..., image_registry: ... }
```

**Additional jobs**:

- `visible-job-lint-fix` — Stage `.pre`, `when: never` (GitLab UI visibility only)
- `create-release`:

```yaml
create-release:
  stage: release
  image: registry.gitlab.com/gitlab-org/release-cli:latest
  script: echo "Creating release $CI_COMMIT_TAG"
  rules:
    - if: $CI_COMMIT_TAG =~ /^\d+\.\d+\.\d+$/
  release:
    tag_name: $CI_COMMIT_TAG
    description: "Release $CI_COMMIT_TAG of components repository $CI_PROJECT_PATH"
```

## Dockerfile

**Packaging-only** — no compilation or build steps inside Docker. CI jobs build the application; the Dockerfile copies the pre-built artifacts into a runtime image (`WORKDIR /app`, `EXPOSE 8080`).

## sonar-project.properties

- `sonar.projectKey=kuberocketci_ci-<language>`
- `sonar.organization=kuberocketci`
- `sonar.sources=.`
- Language-specific exclusions and coverage report paths

## README.md Structure

1. **Overview** — What the component does, key features
2. **Quick Start** — 6-step guide (clone, configure, implement, variables, test, publish)
3. **Components** — Description of common.yml, review.yml, build.yml
4. **Inputs Table** — All inputs with name, description, default
5. **Implementation Guide** — Tech-specific examples
6. **Workflow Diagrams** — Mermaid diagrams for MR and main branch flows
7. **Usage Examples** — Consumer `include:component` snippets
8. **Security Best Practices** — For maintainers and consumers

## Helm Chart (deploy-templates/)

Optional. Generate with `helm create`, then customize:

- **Chart.yaml**: apiVersion v2, type application, version 0.1.0
- **values.yaml**: image, service, ingress, resources, health checks, security, autoscaling, PDB, persistence, monitoring
- **README.md**: Auto-generated by helm-docs from README.md.gotmpl
- **templates/.gitkeep**

## Configuration Files

**.gitignore**: IDE files, build artifacts, dependency directories, cache, .env files, OS-specific files.

**.prettierrc**: `singleQuote: true`, `quoteProps: "consistent"`, YAML overrides for templates.

**LICENSE.md**: MIT License, Copyright KubeRocketCI.
