---
description: Onboard a new Tekton Task to EDP-Tekton repository
argument-hint: <task-name>
allowed-tools: [Bash, Skill]
---

# Task: Onboard New Tekton Task

Follow this workflow to onboard the Tekton Task:

1. **Load required skill using Skill tool:**
   - Load krci-devops:edp-tekton-standards skill

2. **Ask user about task category using AskUserQuestion:**
   - If `$ARGUMENTS` is empty, ask the user for the kebab-case task name first (for example, `ansible-run`).
   - Question: "What category does this task belong to?" AskUserQuestion takes 2-4 options: offer the four most likely for the task name and name the other two in the question.
     - Categories:
       1. "Language-Specific (compile/build/test)" - For language-specific build tasks
       2. "Quality & Analysis (linting/scanning)" - For code quality and security
       3. "VCS & Commit (git operations)" - For Git and VCS status reporting
       4. "Build & Deployment (containers/helm)" - For building images and deploying
       5. "Infrastructure & Utility (cache/version)" - For infrastructure and utilities
       6. "Specialized (init/validation)" - For initialization and validation tasks
   - Based on category, provide guidance on:
     - Common parameters for that category
     - Typical workspace usage
     - Examples of similar tasks

3. **Use devops agent to onboard the task:**

   Use the devops agent to onboard a new Tekton Task named `$ARGUMENTS`. Tell it to load krci-devops:edp-tekton-standards first; that skill contains all required conventions.

   **Repository Context**:
   - Working in EDP-Tekton repository (<https://github.com/epam/edp-tekton>)
   - Task category guidance provided by user in step 2

   **Onboarding Workflow**:
   1. Verify repository structure (./hack/onboarding-component.sh must exist)
   2. Execute onboarding script: `./hack/onboarding-component.sh --type task --name $ARGUMENTS`
   3. The script generates a TEMPLATE file at: `./charts/pipelines-library/templates/tasks/$ARGUMENTS.yaml`
   4. Read the generated template and fill in placeholders:
      - `<LABELS_BLOCK>`: Add labels on new indented lines, like similar tasks
      - `<TASK_DESCRIPTION>`: Write clear description of task functionality
      - `<PROJECT_DIR_DEFAULT>`: Set default project directory (typically '.')
      - `<BASE_IMAGE_SUFFIX>`: Set image path and tag after the registry (for example `library/alpine:<tag>`)
      - Rewrite the Ansible wording in the generated param descriptions
      - `EXTRA_COMMANDS` has no default: add one unless every caller passes it
   5. Use task category patterns and similar task examples from skill references to determine values
   6. Validate final file:
      - No remaining `<...>` placeholder tags
      - Valid YAML structure with `apiVersion: tekton.dev/v1` and `kind: Task`
      - `metadata.name` matches task name
   7. Report created file path and summarize the configuration

   The agent should deliver a complete, ready-to-use task file with all placeholders properly filled based on task category and repository patterns.

---

## Task Overview

<task_overview>
Automate the process of adding a new Tekton **Task** to the `edp-tekton` repository.
The agent uses the onboarding script to generate a Helm-templated Task file under
`./charts/pipelines-library/templates/tasks`, follows repository conventions, and
prepares the file for review.
</task_overview>

---

## Reference Assets (Prerequisites)

<prerequisites>
This command must run from inside the **EDP-Tekton repository**: https://github.com/epam/edp-tekton

If the user is not in the EDP-Tekton repository, inform them:

- Clone the repository: `git clone https://github.com/epam/edp-tekton.git`
- Navigate into it: `cd edp-tekton`
- Then run this command

Dependencies:

- Tekton overview: [tekton-overview](https://docs.kuberocketci.io/docs/operator-guide/ci/tekton-overview)
- User guide: [tekton-pipelines](https://docs.kuberocketci.io/docs/user-guide/tekton-pipelines)
- Custom pipelines flow: [custom-pipelines-flow](https://docs.kuberocketci.io/docs/use-cases/custom-pipelines-flow)

**Repository structure & constants:**

- Target repository: <https://github.com/epam/edp-tekton>
- Directory for new tasks: `./charts/pipelines-library/templates/tasks`
- Onboarding script: `./hack/onboarding-component.sh`

**Validation (mandatory before starting):**

1. Verify current directory is within the EDP-Tekton repository clone.
2. Ensure the directory `./charts/pipelines-library/templates/tasks` exists. If not — inform user and halt command execution.
3. Ensure the onboarding script exists at `./hack/onboarding-component.sh`. If missing — inform user of exact path and halt command execution.
</prerequisites>

---

## Acceptance Criteria

<success_criteria>

- [ ] The onboarding script is executed with `--type task` parameter
- [ ] Task name follows kebab-case convention
- [ ] New Task file exists under './charts/pipelines-library/templates/tasks/'
- [ ] Task file contains proper Helm template wrapping
- [ ] Task file contains `apiVersion: tekton.dev/v1`, `kind: Task`
- [ ] Task file has proper metadata, labels and descriptions
- [ ] The agent reports back the created file path
</success_criteria>

---

## Task Category Guidance

<task_categories>

Based on the task category, provide the following guidance. Take example tasks from `${CLAUDE_PLUGIN_ROOT}/skills/edp-tekton-standards/references/tasks.md`.

### 1. Language-Specific Tasks

**Common Parameters**:

- `BASE_IMAGE` - Runtime image (`MAVEN_IMAGE` in maven)
- `EXTRA_COMMANDS` - Build commands (`GOALS` in maven, `EXTRA_ARGS` in gradle)
- `PROJECT_DIR` / `PATH_CONTEXT` / `CONTEXT_DIR` - Project directory

**Workspaces**: `source`

### 2. Quality & Analysis Tasks

**Common Parameters**:

- `SONAR_PROJECT_KEY`, `SONAR_PROJECT_NAME`, `ci-sonarqube` - SonarQube tasks
- `CHART_DIR`, `CT_CONFIGS_DIR` - Helm lint

**Workspaces**: `source`

### 3. VCS & Commit Tasks

**Common Parameters**:

- `REPO_FULL_NAME`, `SHA`, `STATE`, `TARGET_URL`, `DESCRIPTION` - Status tasks
- `url`, `revision` - git-clone

**Workspaces**: `source` or `output`, `ssh-directory`; status tasks have none

### 4. Build & Deployment Tasks

**Common Parameters**:

- `dockerfile`, `context`, `image-tag`, `builder-image` - Image builds
- `chart-dir`, `image-tag` - helm-push
- `APPLICATIONS_PAYLOAD`, `DEPLOYMENT_FLOW`, `ENVIRONMENT` - CD tasks

**Workspaces**: `source` (build tasks), `dockerconfig` (build verification)

### 5. Infrastructure & Utility Tasks

**Common Parameters**:

- `PROJECT_DIR`, `EXTRA_COMMANDS` - terraform, ansible
- `CACHE_NAME` - Cache tasks
- `BRANCH_NAME` / `CODEBASEBRANCH_NAME` - Version tasks

**Workspaces**: `cache` (cache tasks), `source`

### 6. Specialized Tasks

**Common Parameters**:

- `CODEBASE_NAME`, `BRANCH_NAME` - init-values

**Workspaces**: `source` or none

</task_categories>

## Post-Implementation Steps

<post_implementation>

- Validate Helm template syntax:

```sh
helm template charts/pipelines-library | yq
```

- Review generated task structure for completeness
- Verify task integration with existing pipelines if applicable
- For similar tasks, follow `${CLAUDE_PLUGIN_ROOT}/skills/edp-tekton-standards/references/tasks.md`
</post_implementation>
