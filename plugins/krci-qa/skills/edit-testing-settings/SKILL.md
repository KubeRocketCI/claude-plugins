---
name: Edit Testing Settings
description: This skill should be used when a testing README already exists and needs changes — to its test tags, tagging strategy, testing conventions, or sections. Interactively edits README sections with a backup and per-section confirmation. If there is no testing README yet, use onboard-testing (when `.feature` files exist) or setup-testing (when starting fresh).
allowed-tools: [Read, Write, Edit, Grep, Glob, Bash]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Edit Testing Settings

Settings live in the testing README at the root of the features directory (`<features-dir>/README.md`). "Features directory" is auto-detected from where `.feature` files live (e.g. `src/main/resources/features/`, `features/`, or `tests/features/`).

## Workflow

1. **Locate the README.** Run `Glob` for `**/*.feature` to find the features directory, then check for `<features-dir>/README.md`. HALT if the README is missing: if `.feature` files exist, propose running `onboard-testing`; if none exist, propose `setup-testing`.

2. **Create a backup.** Before any edit, copy `<features-dir>/README.md` to `<features-dir>/README.md.bak` (overwrite if it exists).

3. **Select editing mode.** Ask the user to choose one of:
   - **Add new data** — append sections or notes without altering existing content
   - **Edit specific section** — pick one section by name and update only it
   - **Guided edit** — iterate all known sections in document order; preview each and ask to edit or skip

4. **Build Quick Section Index.** Detect headings by `#`, `##` and `###` markers; present a numbered list (e.g., `1) # Tests Directory Structure`, `2) ### Tagging system`). Only list sections that actually exist; offer to create unknown sections on demand.

5. **Execute the selected mode.**

   **Edit specific section:**
   - Show numbered section list.
   - Display current content of the chosen section.
   - Ask: "Edit this section? [yes/no]". If yes, accept new markdown text (multiline). HALT for confirmation before applying.

   **Guided edit:**
   - For each section in Quick Section Index order:
     - Show current content (trim to a reasonable length if very long).
     - Ask: "Edit this section? [yes/no]". If yes, accept new markdown text. HALT for confirmation.
     - Ask: "Continue to next section? [yes/no]". HALT.

   **Add new data:**
   - Ask for a new section title and markdown body.
   - Ask where to insert: after a chosen anchor section or at the end.
   - HALT for confirmation before writing.

6. **Validate and report.** Verify the resulting README is non-empty and contains the edited headings. Print a summary of edited section titles. Do not leave `README.md.bak` committed: ensure `*.md.bak` is gitignored or remove it after a successful edit.

Repositories onboarded from an existing suite may also have "Current tags in this repository" and "Discovery hints for this repository" subsections.

## Tag Recommendations (helper)

When editing the tagging section, preserve the project's real taxonomy first. If the suite uses composite suite tags (e.g. `@TektonGerritUI`, `@TektonBitbucketShortRegression`), keep that `@{Dim1}{Dim2}{Suite}` pattern as primary. Offer the core tag families of `${CLAUDE_PLUGIN_ROOT}/references/testing-readme-template.md` only to fill genuine gaps.

Present suggested lists and ask whether to insert or update the Tagging system section.
