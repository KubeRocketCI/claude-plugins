---
name: Gather Requirements
description: This skill should be used when the user needs business requirements elicited or documented, such as a BRD or BR/NFR definitions. Systematically elicits and documents business and non-functional requirements with testable acceptance criteria and traceability that enable Epic and Story creation.
argument-hint: <feature-or-prd-scope>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Gather Requirements

## Workflow

1. **Confirm scope and target.** Identify the capability from `$ARGUMENTS` and confirm the PRD location (conventionally `/docs/prd/prd.md`). Confirm the supporting outputs to create or update. If a referenced input is missing, report the exact path and HALT. Use AskUserQuestion if the capability scope or stakeholder list is unclear.
2. **Structure with the template.** Use `references/requirements-doc-template.md`.
3. **Document BR/NFR.** Business Requirements (BR-001, BR-002…) and Non-Functional Requirements (NFR-001, NFR-002…), each with a statement, business justification, and testable acceptance criteria. Prioritize as P0/P1/P2 (P0 = required for MVP).
4. **Integrate and trace.** Integrate the requirements and acceptance criteria into the PRD with traceability from business needs to solution requirements. If no PRD exists, produce a standalone BRD per BR (conventionally `/docs/br-001.md`, `/docs/br-002.md`, …) structured to slot into a future PRD.
5. **Validate.** Present the requirements for stakeholder review and capture sign-off.
