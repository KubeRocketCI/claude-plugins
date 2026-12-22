---
name: Execute Testing
description: This skill should be used when the user wants a test run — executing test cases, recording pass/fail results, or producing a test execution report. Executes approved test cases, records results with evidence, and produces a test execution report with a quality assessment and release-readiness recommendation. To document the individual bugs found, use report-defects.
argument-hint: <test-plan-or-scope>
allowed-tools: [Read, Write, Edit, Grep, Glob]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Execute Testing

## Workflow

1. **Confirm readiness and inputs.** Identify the test scope from `$ARGUMENTS`. Confirm that approved test cases exist (e.g. `/docs/qa/test-cases.md`) and that the Story implementation is deployed to the test environment. Verify the environment is configured with required test data and dependencies. If any prerequisite is missing, report the exact gap and HALT.
2. **Execute functional tests.** Follow the documented steps; record pass/fail status with observations and evidence (screenshots, logs, data outputs) for each case.
3. **Execute non-functional tests** (performance, security, usability, compatibility) as defined in the test plan. Record measurements and findings.
4. **Flag defects.** For any failure or deviation, capture a defect reference with severity classification. Full defect documentation is handled by the `report-defects` skill.
5. **Write the report** from `references/test-report-template.md`; populate all executed sections. Save to `/docs/qa/test-report.md`.
6. **Assess quality.** Coverage percentage against acceptance criteria, open defect severity distribution, and a release readiness recommendation.
