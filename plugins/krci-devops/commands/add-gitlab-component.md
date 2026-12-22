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
     - For any other stack: ask for container image, test command, build command, lint command, cache key file

   - Question 2: "Include Helm chart (deploy-templates/)?"
     - Options: "Yes, include Helm chart (Recommended)" / "No, skip Helm chart"

3. **Use devops agent to scaffold the component library:**

   Use the devops agent to scaffold a complete GitLab CI/CD component library. Tell it to load krci-devops:gitlab-ci-component-standards first; that skill contains the required patterns and templates.

   **Arguments Parsing**:
   - Parse `$ARGUMENTS` as: `<language>` (e.g., `golang`, `java17-mvn`, `python-uv`)
   - Derive repository name: `ci-<language>` (e.g., `ci-golang`, `ci-java17-mvn`)

   **Scaffolding Workflow**:
   1. Create the project directory `ci-<language>/`
   2. Generate `templates/common.yml`:
      - Include all hidden job templates from the skill reference
      - Implement tech-specific extension points (`.test-job`, `.build-job`, `.lint-job`, `.dependency-cache`)
      - Take per-language values from the closest published component, as the skill's `references/language-profiles.md` describes
   3. Generate `templates/review.yml`:
      - MR pipeline stages: `[prepare, test, build, verify]`
      - Jobs and `needs:` as listed in the skill's `references/component-structure.md`
      - PR-mode SonarQube analysis (`-Dsonar.pullrequest.*`)
      - `dockerbuild-verify` with `push=false`
   4. Generate `templates/build.yml`:
      - Main branch pipeline stages: `[prepare, test, build, package, publish]`
      - Jobs and `needs:` as listed in the skill's `references/component-structure.md`
      - Branch-mode SonarQube analysis (`-Dsonar.branch.name`)
      - `buildkit-build` with `push=true`
      - `git-tag` for version tagging
      - Optional `package-publish` for artifact registries
   5. Generate `.gitlab-ci.yml`:
      - Workflow rules (MR events, protected branches, semver tags)
      - Conditional component inclusion (review for MR, build for protected)
      - Global variables (CODEBASE_NAME, CONTAINER_IMAGE, IMAGE_REGISTRY, SONAR_ORG, CHART_DIR)
      - `create-release` job for CI/CD Catalog publishing
   6. Generate `README.md`:
      - Overview, quick start, components documentation
      - Inputs table with all spec inputs
      - Implementation guide for the tech stack
      - Consumer usage examples
   7. Generate `Dockerfile`:
      - Packaging-only pattern (no build steps)
      - Language-appropriate runtime base image
   8. Generate `sonar-project.properties`:
      - Language-specific source paths, exclusions, coverage report paths
   9. Generate supporting files:
      - `.gitignore` (IDE, build artifacts, dependencies, cache, .env)
      - `.prettierrc` (YAML formatting config)
      - `LICENSE.md` (MIT License, Copyright KubeRocketCI)
   10. If Helm chart requested: Generate `deploy-templates/`:
       - `Chart.yaml` (apiVersion v2, type application, version 0.1.0)
       - `values.yaml` (comprehensive Kubernetes deployment config)
       - `README.md` + `README.md.gotmpl` (helm-docs)
       - `templates/.gitkeep`
   11. Validate all generated files:
       - All three template files exist in `templates/`
       - `spec:` sections have typed inputs with defaults
       - `$[[ inputs.name ]]` interpolation used correctly
       - 7-stage architecture followed
       - Mandatory dependency chain preserved
       - `create-release` job present
   12. Report created file paths and validation status

   The agent should deliver a complete, publishable component library ready for CI/CD Catalog registration.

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

---

## Task Overview

<task_overview>
Automate the creation of a new GitLab CI/CD component library following KubeRocketCI's standardized patterns. The component library provides reusable review and build pipeline templates for a specific technology stack, publishable to the GitLab CI/CD Catalog at gitlab.com/kuberocketci.

The user provides:

- *language* — Technology stack identifier (e.g., `golang`, `java17-mvn`, `python-uv`, `nodejs-npm`)

The agent generates a complete component library with:

- 3 pipeline template files (common.yml, review.yml, build.yml)
- Root orchestrator (.gitlab-ci.yml) with CI/CD Catalog release job
- Documentation (README.md), Dockerfile, SonarQube config

All generated files must follow the `ci-template` golden reference patterns:

- Mandatory 7-stage pipeline: `[prepare, test, build, verify, package, publish, release]`
- Mandatory job dependencies: the `needs:` in the job tables of the skill's `references/component-structure.md`
- Spec inputs with `$[[ inputs.name ]]` interpolation
- `needs:` for execution order, `dependencies:` for artifact download
- Packaging-only Dockerfile (no build steps inside Docker)
</task_overview>

---

## Reference Assets (Prerequisites)

<prerequisites>
**Golden Reference**: The `ci-template` repository at gitlab.com/kuberocketci/ci-template serves as the base template. All new component libraries must match its structure and patterns.

**Skill Reference**: The `gitlab-ci-component-standards` skill contains:

- Component structure and file anatomy
- 7-stage pipeline architecture with job dependencies
- Per-language extension points and how to fill them from a published component
- CI/CD Catalog publishing workflow

**Existing Component Libraries** (at gitlab.com/kuberocketci):

- ci-template — Base template (technology-agnostic)
- ci-golang — Go
- ci-java17-gradle — Java 17 + Gradle
- ci-java17-mvn — Java 17 + Maven
- ci-nodejs-npm — Node.js + npm
- ci-python-uv — Python + uv

**Validation**: Check that a published component above covers the user's stack. For any other stack, gather all required configuration from the user.
</prerequisites>

---

## Acceptance Criteria

<success_criteria>

- Repository name follows `ci-<language>` pattern
- All three template files exist in `templates/` (common.yml, review.yml, build.yml)
- Each template has `spec:` section with typed inputs and defaults
- `$[[ inputs.name ]]` interpolation used (NOT `${{ }}`)
- Review and build pipelines have the stages, jobs and `needs:` listed in the skill
- `needs:` and `dependencies:` used correctly per job
- Root `.gitlab-ci.yml` has conditional component inclusion
- `create-release` job present with semver tag trigger
- Dockerfile follows packaging-only pattern
- `sonar-project.properties` configured for the language
- README.md documents all inputs with usage examples
- Generated structure matches ci-template golden reference
</success_criteria>

---

## Post-Implementation Steps

<post_implementation>

- Validate YAML syntax:

```bash
yamllint templates/
```

- Initialize git repository:

```bash
cd ci-<language>
git init
git add .
git commit -m "feat: initial component library for <language>"
```

- Push to GitLab:

```bash
git remote add origin git@gitlab.com:kuberocketci/ci-<language>.git
git push -u origin main
```

- Enable CI/CD Catalog:
  1. Set project description in Settings > General
  2. Enable CI/CD Catalog toggle in Settings > General > Visibility
  3. Create first release tag:

     ```bash
     git tag 0.1.0
     git push origin 0.1.0
     ```

  4. Verify release pipeline runs and version appears in CI/CD Catalog
</post_implementation>

## Quality Review

<quality_review>
See Step 4 above for the quality review workflow using 4 parallel code-reviewer agents.
</quality_review>
