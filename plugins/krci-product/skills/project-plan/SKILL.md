---
name: Project Plan
description: This skill should be used when the user is creating or revising a project plan (integrated project management plan) or planning project execution. Produces or updates the comprehensive project management plan integrating all subsidiary plans for project execution, monitoring, and control.
argument-hint: <project-name-or-path>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Project Plan

## Workflow

1. **Confirm scope and target.** Identify the project from `$ARGUMENTS`. For a new plan, confirm access to the project charter, WBS, and stakeholder analysis; use AskUserQuestion if inputs are missing or ambiguous. For an update, confirm the existing plan path, approved change requests, and impact assessment documentation. If any required input is missing, report the exact path and HALT.
2. **Write the plan.** Use `references/project-plan-template.md` as the output skeleton. Executive summary: 2-3 paragraphs maximum. Status: Draft, In Review, Approved, Active, or Closed. Integrate the risk management plan with the risk register. For updates, update the revision history and keep all subsidiary plans consistent.
3. **Finalize.** Obtain formal sign-off before the plan becomes the execution baseline.
