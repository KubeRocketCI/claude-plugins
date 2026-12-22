---
name: Manage Epic
description: This skill should be used when the user is creating, updating, or reviewing an epic — changing its scope, adding stories to it, or checking that it is ready for story breakdown. Creates new epics from PRD requirements and updates existing epics with new requirements or scope refinements while preserving story traceability. For work on an individual story, defer to manage-story.
argument-hint: <epic-name-or-path>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Manage Epic

## Workflow

1. **Confirm target and inputs.** Determine from `$ARGUMENTS` whether this is a create or update operation. For create: confirm the PRD exists (`/docs/prd/prd.md`) and take the next sequential epic number from `/docs/epics/` (e.g., `03`). For update: confirm the target file exists at `/docs/epics/{epic_number}-epic-{slug}.md`. If any referenced input is missing, report the exact path and HALT. Track the remaining steps.

2. **For update operations — consult the user first.** Before touching any content, use AskUserQuestion to ask what specific changes are needed, understand the trigger (new PRD requirements, scope clarification, story feedback), clarify which sections to update and why, explain the potential impact on existing stories, and obtain explicit approval. Do not proceed until the user confirms.

3. **Analyze PRD requirements.** Identify the BR/NFR requirements this epic addresses: problem, target users, quantifiable impact, scope boundaries, dependencies. For updates, review the current epic status and all dependent stories before proposing changes.

4. **Classify update changes (update mode only).** Categorize every proposed change:
   - **Allowed**: adding new stories, expanding acceptance criteria, adding non-conflicting dependencies, clarifying the problem statement, extending timeline with approval, adding target users
   - **Restricted** (requires validation): modifying goal metrics, changing scope boundaries, updating dependencies, altering timeline, modifying acceptance criteria
   - **Forbidden**: removing completed scope, deleting stories, changing the epic number, reducing problem scope, removing target users

5. **Author or update the epic.** Use `references/epic-template.md` as the structure. Populate all template variables. Strip all `<instructions>` and other XML-style tags from the final output.

6. **Validate template compliance.** All template sections, in template order. For updates, add a version timestamp and document the change rationale.

7. **Save.** Write `/docs/epics/{epic_number}-epic-{slug}.md` (create; slug lowercase hyphenated) or update in place. Report the saved path and summarize story impact.
