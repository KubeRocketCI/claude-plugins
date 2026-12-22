---
name: Project Charter
description: This skill should be used when the user is creating or revising a project charter, or formally authorizing a project and documenting the Project Manager's authority. Produces or updates the formal document that authorizes a project and grants the Project Manager authority to apply organizational resources.
argument-hint: <project-name-or-path>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Project Charter

## Workflow

1. **Confirm scope and target.** Identify the project from `$ARGUMENTS`. For a new charter, confirm that initiating inputs (business case, stakeholder data, budget/timeline context) are available or explicitly provided; use AskUserQuestion if inputs are missing or ambiguous. For an update, confirm the existing charter path and the approved change request or update rationale. If any required input is missing, report the exact path and HALT.
2. **Write the charter.** Use `references/project-charter-template.md` as the output skeleton. Executive summary: 1–2 paragraphs. Success criteria: measurable and time-bound. For updates, maintain version history.
3. **Finalize.** Obtain formal sponsor approval before distributing.
