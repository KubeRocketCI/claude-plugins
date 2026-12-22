---
name: Manage Story
description: This skill should be used when the user is creating, updating, or reviewing a user story — its requirements, acceptance criteria, business value, or alignment with its epic. Creates new stories from epic scope, updates existing stories with requirement changes, and reviews stories from a Product Owner perspective. For epic-level scope or readiness, defer to manage-epic.
argument-hint: <story-name-or-path>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Manage Story

## Workflow

1. **Confirm target, mode, and inputs.** Determine from `$ARGUMENTS` whether this is a create, update, or review operation. For create: confirm the parent epic exists at `/docs/epics/{epic_number}-epic-{slug}.md` and take the next story number within the epic from `/docs/stories/` (zero-padded, e.g., `03.02.story.md`). For update or review: confirm the target file exists at `/docs/stories/{epic_number}.{story_number}.story.md`. If any referenced input is missing, report the exact path and HALT. Track the remaining steps.

2. **For update operations — consult the user first.** Before modifying any content, use AskUserQuestion to ask what specific changes are needed, understand the trigger (new requirements, scope clarification, task feedback), clarify which sections to update and why, explain the potential impact on existing tasks/subtasks, and obtain explicit approval. Do not proceed until the user confirms.

3. **For create — analyze the epic.** Extract problem statement, goal, target users, scope boundaries, and acceptance criteria. Identify the epic deliverable this story addresses, the persona, and the user value.

4. **For update — classify changes (update mode only).** Categorize every proposed change:
   - **Allowed**: adding tasks/subtasks, expanding acceptance criteria, adding non-conflicting dependencies, clarifying story description, extending story points with team validation, enhancing QA checklist
   - **Restricted** (requires validation): modifying the story goal, changing acceptance criteria, updating dependencies, altering story points, modifying task structure
   - **Forbidden**: removing completed tasks/subtasks, deleting completed acceptance criteria, changing the story number, reducing story scope, removing the epic reference

5. **Author, update, or review the story.** Use `references/story-template.md` as the structure. Strip all `<instructions>` and other XML-style tags from the final output.

6. **For create — write the content.** Stories are self-contained: implementable without external research.
   - Acceptance criteria carry verification commands and expected outputs. Scope each to THIS story's capability; cross-cutting concerns (audit/logging, observability, security hardening, the broader approval or lifecycle workflow) belong to their own stories or platform NFRs — note them under Out of Scope or Dependencies, not as ACs

7. **For review — validate from a business perspective.**
   - **Story format**: "As a [user], I want [goal], so that [value]" with a specific persona and tangible benefit
   - **Business value**: the "so that" clause is explicit, measurable, and user-centered
   - **Acceptance criteria**: each has a scenario and expected behavior that a business stakeholder can judge, and measures user value
   - **Epic alignment**: goal supports epic objectives, user matches epic personas, scope fits epic boundaries
   - **Implementation readiness**: requirements are complete

8. **Save or report.** For create/update: write to `/docs/stories/{epic_number}.{story_number}.story.md`; for updates, add version timestamp and change rationale. For review: document validation findings in the story's Implementation Results section with business approval noted. Report the saved path and any downstream impacts.
