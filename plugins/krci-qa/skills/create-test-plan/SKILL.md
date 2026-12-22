---
name: Create Test Plan
description: This skill should be used when the user needs a test plan, or test scope, entry/exit criteria, or quality gates for a story, epic, or release. Produces one test-plan document — scope, risk-based strategy, resource plan, and measurable quality gates — at the planning stage, before individual cases exist. For the cases themselves use generate-test-cases.
argument-hint: <feature-or-release>
allowed-tools: [Read, Write, Edit, Grep, Glob]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Create Test Plan

## Workflow

1. **Confirm scope and target.** Identify the feature or release from `$ARGUMENTS` and confirm the Stories/Epics to be covered (conventionally `/docs/stories/` or `/docs/epics/`). Confirm the output document path (e.g. `/docs/qa/test-plan.md`). If any referenced Story, Epic, or PRD is missing, report the exact path and HALT. Keep the strategy within the Epic/Story scope.
2. **Structure with the template.** Use `references/test-plan-template.md`. Executive Summary: 2-3 paragraphs maximum.
3. **Analyze requirements and risks.** Map each Story acceptance criterion to a test scenario. Prioritize with the risk matrix below. Define the automation vs manual split; test pyramid ~70% unit, ~20% integration, ~10% end-to-end.
4. **Define quality gates.** Measurable entry and exit criteria for each testing phase.
5. **Validate and obtain approval.** Present the test plan for development team and stakeholder review. Obtain formal approval before moving to test case generation.

## Risk-Based Priority Matrix

```text
Critical: Core business workflows, authentication/authorization, data integrity
High:     Primary user journeys, API integrations, payment/financial flows
Medium:   Secondary features, UI consistency, error message accuracy
Low:      Edge cases, cosmetic issues, rarely-used configuration paths
```

## Quality Gate Format

```text
Entry Criteria:
- Implementation complete and deployed to test environment
- Test data seeded and environment verified
- Test cases reviewed and approved

Exit Criteria:
- 100% of planned test cases executed
- Zero open Critical or High defects
- Acceptance criteria coverage ≥ 95%
- Performance benchmarks met
```
