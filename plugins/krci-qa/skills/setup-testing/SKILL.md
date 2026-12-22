---
name: Setup Testing
description: This skill should be used only when no `.feature` files exist yet (a greenfield BDD setup) — initializing BDD testing from scratch, including the feature directory structure. Runs a wizard to choose a features directory, create the structure, and generate the testing README. If `.feature` files already exist, use onboard-testing; if a testing README already exists, use edit-testing-settings.
allowed-tools: [Read, Write, Edit, Grep, Glob, Bash]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Setup Testing

Run an interactive first-run wizard to initialize a Gherkin testing workspace: collect configuration choices, get approval of the plan, create the directory structure, and generate the testing README from the template using the approved selections.

Throughout this skill, "features directory" means the auto-detected or user-chosen root that holds `.feature` files. The testing README (single source of truth) lives at the root of that directory as `<features-dir>/README.md`.

## When to Use

- Fresh project with no `.feature` files and no testing README.
- Reconfiguring testing strategy, structure, or tagging conventions from scratch.

If `.feature` files already exist but no README, prefer `onboard-testing` (non-interactive analysis). If both exist, prefer `edit-testing-settings`.

## Workflow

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
   - Tagging approach — default: generic families (see below). If composite suite tags are desired, capture the pattern (e.g. `@{Dim1}{Dim2}{Suite}`).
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

6. **Generate the README.** Use `references/testing-readme-template.md`; replace all `{{placeholder}}` tokens with the approved values. Write the README to `<features-dir>/README.md` with these sections:
   - Tests Directory Structure (reflect the structure just created)
   - How the QA agent works with tests
   - Discovery and search workflow
   - Tagging system (incorporate chosen families and any composite pattern; if none, set the composite line to "Not used — see core families above")
   - How to add your existing tests (include chosen naming convention)
   - Integration with the QA agent

7. **Optional starter file.** Create a starter example `.feature` file only if requested, placed in the correct directory and using the chosen naming convention.

## Recommended Default Tags

Generic families (use only those that apply):

- Type: `@UI`, `@API`, `@E2E`, `@Integration`, `@Unit`
- Scope/Suite: `@Smoke`, `@Regression`, `@ShortRegression`, `@Critical`, `@Negative`
- Non-functional: `@Performance`, `@Security`, `@Accessibility`, `@Compatibility`
- Lifecycle/Utilities: `@Cleanup`, `@DataSetup`, `@Migration`, `@Flaky`

Composite suite tags (optional): concatenate grouping dimensions with a suite scope, e.g. `@TektonGerritUI`, `@TektonBitbucketShortRegression`. Capture the pattern as `@{Dim1}{Dim2}{Suite}` so future scenarios stay consistent.

## Success Criteria

<success_criteria>

- Features directory chosen and approved by the user as part of the plan
- README created at `<features-dir>/README.md` with the approved structure, tags, and conventions
- Feature directories created and match the selected test types and grouping dimensions
- All template placeholders replaced; no unpopulated `{{...}}` tokens remain in the output
- Agent can operate in BDD-only mode using the created README and features directory
- No files written or moved before plan approval; only files listed in the approved plan moved
</success_criteria>

## Quality Standards and Pitfalls

The wizard stops only for the existing-suite decision (step 1, only when `.feature` files exist), the configuration round (step 2), and the plan approval (step 3). Avoid these common pitfalls:

- Asking configuration questions one at a time, or adding stops beyond these
- Writing or moving files before the plan is approved, or on an ambiguous reply
- Presenting a plan without the directories, file moves, or README preview
- Leaving `{{placeholder}}` tokens in the generated README
- Emitting `<instructions>` tags from the template into the final README

## Reference Files

- **`references/testing-readme-template.md`** — Testing README template with section structure and internal `<instructions>` guidance. Strip all `<instructions>` blocks from the final output; they are for agent guidance only.
