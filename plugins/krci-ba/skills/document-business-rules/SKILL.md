---
name: Document Business Rules
description: This skill should be used when the user needs business rules captured — business logic, constraints, decision rules, a rules catalog, or rule governance. Documents business rules and constraints that govern system behavior with conditions, actions, exceptions, and business rationale.
argument-hint: <domain-or-scope>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Document Business Rules

## Workflow

1. **Confirm scope and target.** Identify the business domain from `$ARGUMENTS` and confirm the output path (conventionally `/docs/business-rules.md`). Verify the PRD is accessible, decision points are identified, subject matter experts are available, and compliance/policy requirements are understood. If a referenced input file is missing, report the exact path and HALT. If an SME is unavailable or a compliance requirement is undefined, document the gap as an open question, flag the associated risk, and proceed with the available information. If a process map exists (from the analyze-processes skill), consult it to locate decision points. Use AskUserQuestion if the domain scope or SME contacts are unclear.
2. **Structure with the template.** Use `references/business-rules-template.md`. Each rule carries: Rule ID (`RULE-001`; `BR-` is reserved for business requirements), Rule Name, Rule Type (Business Logic/Validation/Calculation/Constraint/Authorization/Workflow), Business Domain, Rule Statement, Business Rationale, Conditions, Actions, Exceptions.
3. **Validate.** Test rule logic against business scenarios and edge cases; resolve conflicts.
4. **Integrate with PRD.** Link rules to specific PRD BR/NFR requirements and Epic features.
5. **Establish governance.** Assign rule ownership, define approval/change-management workflows, and obtain stakeholder sign-off.
