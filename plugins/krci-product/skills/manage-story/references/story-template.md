# Story {{story_number}}: {{story_title}}

## Status

<status>
| Field                  | Value                       |
|------------------------|-----------------------------|
| Status                 | {{status}}                  |
| Epic                   | {{epic_reference}}          |
| Priority               | {{priority}}                |
| Estimated Story Points | {{story_points}}            |
| Jira                   | {{jira_ticket}}             |
</status>

<instructions>
Status: Draft -> Approved -> In Progress -> Done -> Completed
Priority: Critical, High, Medium, Low
Story Points: Fibonacci
Jira: ticket link or "None"
Only these 5 fields; no Dependencies here.
</instructions>

## Dependencies

<dependencies>
**Blocking:**
{{blocking_dependencies}}

**Blocked By:**
{{blocked_by_dependencies}}

**System/Test Dependencies:**
{{system_test_dependencies}}

<instructions>
Blocking = depends on this story; Blocked By = this story depends on (stories, approvals). Exact story numbers and versions; stubs/mocks instead of production-only services. State "None" if empty.
</instructions>

</dependencies>

## Story

<user_story>
**As a** {{persona}},
**I want** {{goal}},
**so that** {{business_value}}.

<instructions>
Persona from the Epic. Goal is implementation-agnostic.
</instructions>

</user_story>

## Acceptance Criteria

<acceptance_criteria>
{{acceptance_criteria}}

<instructions>
Numbered list: bold title, then one sub-bullet per field. Omit fields that do not apply:

1. Scenario (Given/When/Then)
2. Expected Behavior
3. Verification Command: non-interactive, with expected exit code/output
4. Files Created/Changed: exact paths
5. Guardrails: NFR limits this story must respect
6. Test Data/Fixtures
7. Environment/Flags
8. Evidence: required artifacts
9. Non-automatable at story-level: true/false (rationale if true)
10. Traceability: Epic AC id(s), PRD BR/NFR
11. Out of Scope: non-goals, including cross-cutting concerns owned by other stories
</instructions>

</acceptance_criteria>

## Description

<description>
{{description}}

</description>

## Technical Context

<technical_context>
{{technical_context}}

</technical_context>

## Tasks/Subtasks

<tasks_subtasks>
{{tasks_subtasks}}

<instructions>
Format:

- [ ] **Task N: Description (AC: X, Y)**
  - [ ] Implementation step with deliverable
  - [ ] Command: `command` - Expected: result

Include testing and validation steps.
</instructions>

</tasks_subtasks>

## Implementation Results

<implementation_results>
{{implementation_results}}

<instructions>
Filled after implementation (evidence per AC id, files created/updated, commands with outputs and exit codes, validation summary) or by a PO review (findings, business approval).
</instructions>

</implementation_results>

## QA Checklist

<qa_checklist>
{{qa_checklist}}

<instructions>
Groups: Functional, Integration, Security & Privacy, Accessibility (if UI). Item format:

- [ ] Schema Validation: `python hack/validate-agents.py` (Expect: exit 0)
</instructions>

</qa_checklist>
