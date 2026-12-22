---
name: Report Defects
description: This skill should be used when the user needs a defect or bug report written or logged, or a defect's severity, priority, or impact assessed. Produces structured defect reports — reproduction steps, severity/priority, impact analysis, and release-readiness recommendation — one per defect. For the overall pass/fail run summary use execute-testing.
argument-hint: <defect-or-scope>
allowed-tools: [Read, Write, Edit, Grep, Glob]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Report Defects

## Workflow

1. **Confirm inputs and readiness.** Identify the defect or testing scope from `$ARGUMENTS`. Confirm that test execution results are available (e.g. `/docs/qa/test-report.md`) and that screenshots, logs, and supporting evidence are collected. If required inputs are missing, report the exact gap and HALT.
2. **Classify defects** by severity and priority using the standards below.
3. **Document each defect** with `references/defect-report-template.md`. Defect ID: `DEF-<NNN>`; priority P1-P4.
4. **Assess Story/Epic impact.** Which acceptance criteria and Epic functionality are affected; whether the defect blocks release or can be deferred.
5. **Assess quality.** Risk analysis, release readiness recommendation, and resolution priority guidance.

## Defect Severity Classification

```text
Critical: System crash, data loss, security breach, complete feature failure
          — blocks release; must be resolved before any further testing
High:     Major functionality broken, significant user impact, no workaround
          — blocks Story acceptance; resolve before release
Medium:   Feature partially broken, workaround available, moderate user impact
          — should be resolved before release; may be deferred with PM approval
Low:      Minor UI issue, cosmetic defect, negligible user impact
          — may be deferred to a future sprint with documented acceptance
```
