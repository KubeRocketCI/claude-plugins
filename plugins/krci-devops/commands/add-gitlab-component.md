---
description: Scaffold a new GitLab CI/CD component library for KubeRocketCI
argument-hint: <language>
allowed-tools: [Bash, Skill]
---

# Task: Scaffold GitLab CI/CD Component Library

Follow this workflow to scaffold the component library:

1. **Load required skill using Skill tool:**
   - Load krci-devops:gitlab-ci-component-standards skill

2. **Ask user about requirements using AskUserQuestion:**
   - Question 1: "Which technology stack?"
     - Options (AskUserQuestion takes 2-4): "Go" / "Java 17" / "Node.js npm" / "Python uv". Say in the question that any other stack can be typed in. For "Java 17", ask Gradle or Maven.
     - Use `$ARGUMENTS` if provided (e.g., `golang`, `java17-gradle`, `java17-mvn`, `nodejs-npm`, `python-uv`)
     - For any stack without a published component: ask for container image, test command, build command, lint command, cache key file

   - Question 2: "Include Helm chart (deploy-templates/)?"
     - Options: "Yes, include Helm chart (Recommended)" / "No, skip Helm chart"

3. **Use devops agent to scaffold the component library:**

   Tell it to load krci-devops:gitlab-ci-component-standards first and to follow the skill's `references/component-structure.md`. The repository name is `ci-<language>` (e.g., `ci-golang`, `ci-java17-mvn`).

   **Scaffolding Workflow**:
   1. Create the project directory `ci-<language>/`, matching the structure of the golden reference, gitlab.com/kuberocketci/ci-template
   2. Generate `templates/common.yml`, `templates/review.yml` and `templates/build.yml`. Take per-language values from the closest published component
   3. Generate `.gitlab-ci.yml`, `README.md`, `Dockerfile`, `sonar-project.properties`, `.gitignore`, `.prettierrc` and `LICENSE.md`
   4. If Helm chart requested: generate `deploy-templates/`
   5. Validate all generated files:
      - `spec:` sections have typed inputs with defaults
      - `$[[ inputs.name ]]` interpolation used (NOT `${{ }}`)
      - Stages, jobs, `needs:` and `dependencies:` match the tables in the skill
      - `create-release` job present with semver tag trigger
      - README.md documents all inputs with usage examples
      - `yamllint templates/` passes
   6. Report created file paths and validation status

4. **Quality review via parallel code-reviewer agents:**

   After files are scaffolded, launch **4 code-reviewer agents in parallel** using the Agent tool:

   - Agent 1 (subagent_type: `krci-general:code-reviewer`): "Review the recent changes for simplicity, DRY violations, and code elegance. Focus on readability and maintainability."
   - Agent 2 (subagent_type: `krci-general:code-reviewer`): "Review the recent changes for bugs, logic errors, security vulnerabilities, race conditions, and functional correctness."
   - Agent 3 (subagent_type: `krci-general:code-reviewer`): "Review the recent changes for project convention violations (check CLAUDE.md), architectural consistency, naming patterns, and import organization."
   - Agent 4 (subagent_type: `krci-general:code-reviewer`): "Apply your Comment Hygiene and Fragile State responsibilities to the recent changes. Quote the replacement text for each comment rewrite, and name the source of truth (or argue deletion) for each fragile value."

   After all 4 agents complete:

   1. Consolidate findings — merge and deduplicate issues, sort by severity
   2. Filter to only issues with confidence >= 80
   3. Present unified review report to the user
   4. Ask the user how to proceed: "Fix all issues now" / "Fix critical only" / "Proceed as-is"
   5. Address issues based on user decision

5. **Give the user the remaining steps:**
   1. Initialize the git repository and push it to `git@gitlab.com:kuberocketci/ci-<language>.git`
   2. Set the project description and enable the CI/CD Catalog toggle
   3. Push the first release tag, `0.1.0`
   4. Verify the release pipeline runs and the version appears in the CI/CD Catalog
