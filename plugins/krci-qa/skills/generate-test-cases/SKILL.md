---
name: Generate Test Cases
description: This skill should be used when the user needs manual test cases — a test cases document with steps and expected results, often derived from acceptance criteria — and it is the default for a bare "write test cases" / "generate test cases" when no automation format is specified. Produces detailed, executable manual test cases as structured Markdown (functional, negative, edge, and non-functional) with traceability to Story acceptance criteria. For executable Gherkin/`.feature` automation use generate-auto-test-cases; for the overarching plan use create-test-plan.
argument-hint: <feature-or-story>
allowed-tools: [Read, Write, Edit, Grep, Glob]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Generate Test Cases

Every test case must be independently executable by any team member without additional context.

## Workflow

1. **Confirm scope and inputs.** Identify the target Story or feature from `$ARGUMENTS`. Confirm the approved test plan location (e.g. `/docs/qa/test-plan.md`) and the Story file. If the test plan or Story is missing, report the exact path and HALT.
2. **Map acceptance criteria.** For each Story acceptance criterion: at least one positive case, plus negative and edge cases. Add non-functional cases and cross-story end-to-end workflows (Epic-level).
3. **Structure with the template.** Use `references/test-cases-template.md`. Test Case ID: `TC-<module>-<NNN>`. Priority: Critical, High, Medium, Low. Automation candidate: Yes, No, Deferred. Save to `/docs/qa/test-cases.md`.
4. **Build traceability matrix.** Map every test case ID to the acceptance criterion it validates.
5. **Peer review and approve.** Present test cases to the development team for review. Obtain approval before execution begins.
