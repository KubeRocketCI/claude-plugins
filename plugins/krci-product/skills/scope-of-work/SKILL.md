---
name: Scope of Work
description: This skill should be used when the user is writing or revising a scope of work (SOW), including its project deliverables or work breakdown structure (WBS). Produces or updates the SOW that defines deliverables, acceptance criteria, timeline, and governance for a project.
argument-hint: <project-name-or-path>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Scope of Work

## Workflow

1. **Confirm scope and target.** Identify the project from `$ARGUMENTS`. For a new SOW, confirm access to the project charter and any requirements documentation; use AskUserQuestion if inputs are missing or stakeholder expectations are unclear. For an update, confirm the existing SOW path plus the approved change request or scope modification. If any required input is missing, report the exact path and HALT.
2. **Write the SOW.** Use `references/sow-template.md` as the output skeleton. For updates, update the revision history.
3. **Finalize.** Obtain formal stakeholder sign-off before the SOW becomes the scope baseline and is distributed.
