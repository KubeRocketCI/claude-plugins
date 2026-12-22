---
name: Setup Testing
description: This skill should be used only when no `.feature` files exist yet (a greenfield BDD setup) — initializing BDD testing from scratch, including the feature directory structure. Runs a wizard to choose a features directory, create the structure, and generate the testing README. If `.feature` files already exist, use onboard-testing; if a testing README already exists, use edit-testing-settings.
allowed-tools: [Read, Write, Edit, Grep, Glob, Bash]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Setup Testing

"Features directory" is the auto-detected or user-chosen root that holds `.feature` files. The testing README (single source of truth) lives at its root as `<features-dir>/README.md`.

## Workflow

The wizard stops only for the existing-suite decision (step 1, only when `.feature` files exist), the configuration round (step 2), and the plan approval (step 3).

1. **Check for an existing suite.** Run `Glob` for `**/*.feature`. If matches are found, report them and propose running `onboard-testing` instead; HALT for the user's decision. If none are found, continue to step 2 without stopping.

2. **Gather configuration in one round.** State the expected outputs (features directory, structure, README, optional starter file), ask all questions below together, grouped and with their defaults, and HALT once for the answers. Unanswered questions take the default. Do not echo or confirm answers one by one; the plan in step 3 shows the interpreted values.

   Location:
   - Features directory — default by project type:
     - Maven/Gradle/JVM project (a `pom.xml`, `build.gradle`, or `src/main` exists): `src/main/resources/features/`
     - Otherwise: `features/`

   Structure:
   - Test types to include — multi-select; default: `UI, API`. If both, use a `ui_tests/` and `api_tests/` split; if one, keep it flat.
   - Grouping dimensions under each test type — ordered list; default: none. Examples: CI tool (`tekton`, `jenkins`), provider (`gerrit`, `github`, `gitlab`, `bitbucket`), or module/domain. These become nested subdirectories.
   - Include a utilities/cleanup area? — default: `yes` (creates `api_tests/utility/cleanup/` or `features/utility/cleanup/`).

   Conventions:
   - Tagging approach — default: the core tag families in the README template. If composite suite tags are desired, capture the pattern (e.g. `@{Dim1}{Dim2}{Suite}`).
   - Naming convention for feature files — default: `PascalCase` (e.g., `PromoteApplication.feature`).
   - Create a starter example feature file? — default: `no`.

3. **Present the full plan and HALT for approval.** Write and move nothing before approval. Show:
   - The features directory and configuration values
   - Directories to create
   - Files to import or move, with source and destination (`.feature` files outside the chosen features directory), or "none"
   - Starter example file path, if requested
   - A preview of the README: the first 20–30 lines of the rendered content and the remaining section headings. State whether an existing `<features-dir>/README.md` is overwritten.

   If the user requests changes, revise and present the plan again. If the user declines, stop without writing or moving any files. An ambiguous reply is not approval.

4. **Create directory structure.** Based on selections, under the chosen features directory `<features-dir>/`:
   - If UI selected: `<features-dir>/ui_tests/<dim1>/<dim2>/...` (only the dimensions chosen)
   - If API selected: `<features-dir>/api_tests/<dim1>/<dim2>/...`
   - If only one test type: keep it flat at `<features-dir>/<dim1>/...`
   - If utilities enabled: `<features-dir>/api_tests/utility/cleanup/` (or `<features-dir>/utility/cleanup/` when there is no API split)

5. **Move files.** Move only the files listed in the approved plan.

6. **Generate the README.** Write `<features-dir>/README.md` from `${CLAUDE_PLUGIN_ROOT}/references/testing-readme-template.md`; replace all `{{placeholder}}` tokens with the approved values. Reflect the structure just created, the chosen tag families and naming convention, and any composite pattern; if there is none, set the composite line to "Not used — see core families above".

7. **Optional starter file.** Create a starter example `.feature` file only if requested, placed in the correct directory and using the chosen naming convention.
