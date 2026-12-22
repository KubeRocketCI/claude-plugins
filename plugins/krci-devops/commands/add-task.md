---
description: Onboard a new Tekton Task to EDP-Tekton repository
argument-hint: <task-name>
allowed-tools: [Bash, Skill]
---

# Task: Onboard New Tekton Task

Run this command from the root of an EDP-Tekton clone (<https://github.com/epam/edp-tekton>). If `./hack/onboarding-component.sh` or `./charts/pipelines-library/templates/tasks` does not exist, tell the user what is missing and stop.

1. **Load required skill using Skill tool:**
   - Load krci-devops:edp-tekton-standards skill

2. **Ask user about task category using AskUserQuestion:**
   - If `$ARGUMENTS` is empty, ask the user for the kebab-case task name first (for example, `ansible-run`).
   - Question: "What category does this task belong to?" AskUserQuestion takes 2-4 options: offer the four most likely for the task name and name the other two in the question. The categories are in "Task Category Guidance" below.

3. **Use devops agent to onboard the task:**

   Use the devops agent to onboard a new Tekton Task named `$ARGUMENTS`. Tell it to load krci-devops:edp-tekton-standards first; that skill contains all required conventions. Pass it the guidance for the category from step 2.

   **Onboarding Workflow**:
   1. Execute onboarding script: `./hack/onboarding-component.sh --type task --name $ARGUMENTS`
   2. The script generates a TEMPLATE file at: `./charts/pipelines-library/templates/tasks/$ARGUMENTS.yaml`
   3. Read the generated template and complete it as the skill's "Task Onboarding" section describes:
      - `<LABELS_BLOCK>`: Add labels on new indented lines, like similar tasks
      - `<PROJECT_DIR_DEFAULT>`: Set default project directory (typically '.')
      - `<BASE_IMAGE_SUFFIX>`: Set image path and tag after the registry (for example `library/alpine:<tag>`)
   4. Use task category patterns and similar tasks to determine values
   5. Validate final file:
      - No remaining `<...>` placeholder tags
      - `metadata.name` matches task name
      - `helm template charts/pipelines-library | yq` renders
   6. Report created file path and summarize the configuration

## Task Category Guidance

<task_categories>

Find example tasks with the commands in `${CLAUDE_PLUGIN_ROOT}/skills/edp-tekton-standards/references/tasks.md`.

### 1. Language-Specific (compile/build/test)

**Common Parameters**:

- `BASE_IMAGE` - Runtime image (`MAVEN_IMAGE` in maven)
- `EXTRA_COMMANDS` - Build commands (`GOALS` in maven, `EXTRA_ARGS` in gradle)
- `PROJECT_DIR` / `PATH_CONTEXT` / `CONTEXT_DIR` - Project directory

**Workspaces**: `source`

### 2. Quality & Analysis (linting/scanning)

**Common Parameters**:

- `SONAR_PROJECT_KEY`, `SONAR_PROJECT_NAME`, `ci-sonarqube` - SonarQube tasks
- `CHART_DIR`, `CT_CONFIGS_DIR` - Helm lint

**Workspaces**: `source`

### 3. VCS & Commit (git operations)

**Common Parameters**:

- `REPO_FULL_NAME`, `SHA`, `STATE`, `TARGET_URL`, `DESCRIPTION` - Status tasks
- `url`, `revision` - git-clone

**Workspaces**: `source` or `output`, `ssh-directory`; status tasks have none

### 4. Build & Deployment (containers/helm)

**Common Parameters**:

- `dockerfile`, `context`, `image-tag`, `builder-image` - Image builds
- `chart-dir`, `image-tag` - helm-push
- `APPLICATIONS_PAYLOAD`, `DEPLOYMENT_FLOW`, `ENVIRONMENT` - CD tasks

**Workspaces**: `source` (build tasks), `dockerconfig` (build verification)

### 5. Infrastructure & Utility (cache/version)

**Common Parameters**:

- `PROJECT_DIR`, `EXTRA_COMMANDS` - terraform, ansible
- `CACHE_NAME` - Cache tasks
- `BRANCH_NAME` / `CODEBASEBRANCH_NAME` - Version tasks

**Workspaces**: `cache` (cache tasks), `source`

### 6. Specialized (init/validation)

**Common Parameters**:

- `CODEBASE_NAME`, `BRANCH_NAME` - init-values

**Workspaces**: `source` or none

</task_categories>
