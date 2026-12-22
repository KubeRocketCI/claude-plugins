---
name: Risk Register
description: This skill should be used when the user is creating, updating, or reviewing a project risk register (risk log) — identifying project risks and documenting responses to them. Produces or updates the central repository for risk management, covering identification, analysis, response strategies, and ownership assignments.
argument-hint: <project-name-or-path>
allowed-tools: [Read, Write, Edit, Grep, Glob, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Risk Register

## Workflow

1. **Confirm scope and target.** Identify the project from `$ARGUMENTS`. For a new register, confirm access to the project charter, scope documentation, and WBS. For an update, confirm the existing register path, recent risk review activities, and project performance data. If any required input is missing, report the exact path and HALT.
2. **Identify risks.** Categories: technical, schedule, cost, organizational, external, quality. Include opportunities as well as threats.
3. **Write the register.** Use `references/risk-register-template.md` as the output skeleton, including its probability and impact scales. Every risk has a single named owner. For updates, obtain approval for major response modifications.

## Risk Priority

Read Very High as High and Very Low as Low.

| Probability \ Impact | Low | Medium | High |
|----------------------|-----|--------|------|
| High | Medium | High | Critical |
| Medium | Low | Medium | High |
| Low | Low | Low | Medium |
