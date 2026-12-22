---
name: Create PRD
description: This skill should be used when the user is writing or revising a product requirements document (PRD), including adding or changing its requirements. Creates and updates PRDs with BR/NFR requirements, priority indicators, epic-level feature definitions, and measurable success metrics traceable to the project brief.
argument-hint: <product-or-feature>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Create PRD

## Workflow

1. **Confirm scope and references.** Identify the product or feature from `$ARGUMENTS`. For new PRDs, verify the project brief exists at `/docs/prd/project-brief.md` (or use AskUserQuestion to confirm an alternate path). For updates, verify `/docs/prd/prd.md` exists and use AskUserQuestion to confirm what specific changes are needed and why — get explicit approval before making any edits. If any required input file is missing, report the exact path and HALT. Track the remaining steps.
2. **Template.** Use `references/prd-template.md` as the output skeleton.
3. **Discovery and requirements.** Extract the core problem and opportunity from the project brief. Conduct or synthesize user research, competitive analysis, and stakeholder requirements. Define Business Requirements and Non-Functional Requirements, each with a P0/P1/P2 priority:

   ```text
   - BR-001 [P0]: ...
   - NFR-001 [P0]: ...
   ```

4. **Design and scope.** Define the solution direction (no implementation details), MVP scope (MoSCoW), out-of-scope items, and external dependencies or constraints.
5. **Epic groupings.** Organize requirements into epic-level feature themes. Each grouping maps to a future Epic: `{epic_number}-epic-{slug}.md`.
6. **Write and validate.** Populate all template sections. Maximum 6-8 pages. Every success metric is specific, testable, and time-bound.
7. **Save.** Write to `/docs/prd/prd.md` (exact path). Strip all `<instructions>` blocks and other XML-style tags from the output.

## Update Rules

- Identify the affected BR/NFR numbers and epic groupings before any change.
- Keep existing BR/NFR numbering; add new entries sequentially.
- Record what changed and why in a brief change note within the PRD.
- Note which epic areas require updates.
