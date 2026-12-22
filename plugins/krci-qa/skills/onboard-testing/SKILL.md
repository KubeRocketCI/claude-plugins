---
name: Onboard Testing
description: This skill should be used when `.feature` files already exist but there is no testing README — onboarding, analyzing, importing, or migrating an existing Gherkin/BDD suite, or setting up testing around it. Scans the suite, infers structure, tags, and conventions, and writes a populated testing README without prompting. If no `.feature` files exist yet, use setup-testing; if a testing README already exists, use edit-testing-settings.
allowed-tools: [Read, Write, Edit, Grep, Glob, Bash]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Onboard Testing

Onboarding is non-interactive. "Features directory" is auto-detected from where `.feature` files live. The testing README (single source of truth) is written at its root as `<features-dir>/README.md`.

## Workflow

1. **Locate the features directory.** Run `Glob` for `**/*.feature`. The common parent of the matches is the features directory (e.g. `src/main/resources/features/`, `features/`, or `tests/features/`). If no `.feature` files are found, HALT and propose `setup-testing`. If `<features-dir>/README.md` already exists, HALT and propose `edit-testing-settings`.

2. **Scan and infer** (Glob for files, Grep for tags/titles/steps):
   - **Test types**: UI presence (e.g. a `ui_tests/` segment or top-level functional features) and API presence (an `api_tests/` segment).
   - **Grouping dimensions**: nested path dimensions in use (e.g., CI tool such as `tekton`/`jenkins`; provider such as `gerrit`/`github`/`gitlab`/`bitbucket`; module/domain), in tree order.
   - **Naming convention**: `PascalCase`, `kebab-case`, or `snake_case`.
   - **Tags**: all `@tag` tokens across Feature, Scenario/Scenario Outline, and Examples blocks, with frequency and scope.
   - **Step vocabulary**: most frequent Given/When/Then/And phrasings, so generation reuses the existing step definitions.
   - **Topics/keywords**: top normalized tokens from filenames and scenario titles, stopwords removed.
   - **Characteristic artifacts**: recurring UPPER_CASE constants, URLs, and step markers.
   - **Directory priority**: subdirectories ranked by scenario density and tag richness, as the search order.

3. **Classify tags — composite pattern first.** Before mapping to generic families, detect whether the suite uses **composite tags**: path dimensions (CI tool, provider, module) followed by a suite scope (UI, API, Smoke, ShortRegression, Regression, DeployRegression, etc.), e.g. `@TektonGerritUI`, `@TektonBitbucketShortRegression`, `@JenkinsCriticalPath`. A dominant composite pattern is the **primary taxonomy**: derive the `@{Dim1}{Dim2}{Suite}` shape and dimension order from the tags and the directory tree, and list the real top tags with counts. Do not demote it into "Additional tags". Then map the remaining standalone tags to the template's core tag families; list unmapped tags under "Additional tags" without enforcing new conventions.

4. **Write the README.** Generate `<features-dir>/README.md` from `${CLAUDE_PLUGIN_ROOT}/references/testing-readme-template.md` using inferred values, then enrich it:
   - Replace the template "Directory structure" block with the actual on-disk tree under the features directory (limit depth for very large trees).
   - Set the naming convention to the detected style.
   - Insert a concise UI vs API coverage summary and the grouping dimensions in use.
   - Populate the composite-tag line with the detected pattern; add a "Current tags in this repository" subsection listing top tags with counts, grouped by family.
   - Append a "Discovery hints for this repository" subsection with preferred directory order, common topics/keywords, characteristic step artifacts, the most frequent step phrasings, and parity expectations if parallel provider/module trees exist.

5. **Safety constraints.** Do not move, rename, or modify existing `.feature` files. Onboarding is read-only analysis plus a single README write.

6. **Report and hand off.** Print a short summary with the README path and instruct the user to run `edit-testing-settings` to adjust any section interactively.
