---
name: Status Report
description: This skill should be used when the user needs a project status or progress report, new or updated, or a stakeholder update on project performance. Creates or updates a comprehensive project status report communicating schedule, cost, scope, risk, and forecast information to stakeholders.
argument-hint: <project-name-or-path>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Status Report

## Workflow

1. **Confirm scope and target.** Identify the project from `$ARGUMENTS`. For a new report, confirm access to the project plan, schedule, budget documents, risk register, and quality metrics; use AskUserQuestion if performance data sources are unclear. For an update, confirm the previous report and current performance data are available. If any required input is missing, report the exact path and HALT.
2. **Write the report.** Use `references/status-report-template.md` as the output skeleton. Executive summary: 2–3 paragraphs. Reference the source of performance data. State forecast assumptions and confidence levels. For updates, keep the previous report's structure and preserve historical data.
3. **Distribute.** Obtain required approvals before distributing.

## EVM Thresholds

- Green: SPI and CPI > 0.95
- Yellow: SPI or CPI between 0.90–0.95
- Red: SPI or CPI < 0.90
