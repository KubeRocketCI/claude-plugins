---
name: Validate Product Requirements
description: This skill should be used when the user asks to validate or quality-check the content of a project brief or PRD — the problem statement, target users, success metrics, business value, or value proposition. Applies Lean Startup Problem-Solution Fit, Jobs-to-be-Done, SMART/OKR, and Value Proposition Canvas frameworks to validate problem statements, user segments, success metrics, and business value in a project brief or PRD.
argument-hint: <brief-or-prd-path>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Validate Product Requirements

## Workflow

1. **Confirm scope and inputs.** Identify the target artifact from `$ARGUMENTS` (typically `/docs/prd/project-brief.md` or `/docs/prd/prd.md`). Verify the file is accessible and the sections to validate are present. If any required input is missing, report the exact path and HALT. Track each validation dimension as a step.
2. **Select validation dimensions.** Determine which of the four dimensions apply based on user request — or run all four for a comprehensive validation. Use AskUserQuestion if the scope is ambiguous. Each dimension uses a distinct framework and outputs a separate report.
3. **Execute validation by dimension** (below). For each: extract the hypothesis from the artifact, collect or assess supporting evidence (including disconfirming evidence), apply the scoring framework, and document findings.
4. **Write validation reports.** Use `references/validation-report-template.md` for each report. Save to: `/docs/prd/brief-validation-problem.md`, `/docs/prd/brief-validation-users.md`, `/docs/prd/brief-validation-metrics.md`, and `/docs/prd/brief-validation-value.md` as applicable. Strip all `<instructions>` blocks and other XML-style tags from the output.
5. **Update the project brief and assumption tracker.** Integrate high-confidence findings: update confidence levels per section, add validated evidence citations, set assumption status (`VALIDATED`, `IN_PROGRESS`, `PLANNED`, `DEFERRED`, `FAILED`), add new assumptions, and flag gaps requiring further research.
6. **Report findings.** Present fit scores, key findings, evidence gaps with a recommended action for each, and the next step (proceed, refine, or revisit fundamentals).

## Validation Dimensions

### 1. Problem Statement — Lean Startup Problem-Solution Fit

Hypothesis: `[user_segment] experiences [problem] when [situation], resulting in [negative_impact]`.

Evidence: minimum 10 target user interviews, quantified problem metrics, competitive analysis. Root-cause depth: 5 Whys.

Problem Score: average of Problem Intensity, Frequency, Reach, Urgency (1-10 each).
Solution Score: average of Root Cause Fit, Feasibility, Differentiation, Deliverability (1-10 each).
Overall Fit = (Problem Score + Solution Score) / 2. Strong (8-10), Moderate (6-7.9), Weak (4-5.9), Poor (<4).

### 2. Target Users — Jobs-to-be-Done

Hypothesis: `[demographic] who [behavior] because they need to [goal]`.

Per segment: job statements (functional, emotional, social) and user journey.

Score Segment Validation, Job Accuracy, Pain Intensity, Adoption Likelihood (1-10 each). Threshold: >7 to proceed with confidence.

### 3. Success Metrics — SMART and OKR Alignment

Cover all metrics (business, user, performance, operational). Score each SMART criterion 1-5. Check OKR alignment and leading/lagging balance.

Minimum: all primary metrics score ≥4/5 on Specific and Measurable; every metric has a baseline or a plan to establish one.

### 4. Business Value — Value Proposition Canvas and ROI

Hypothesis: `[project] creates value by delivering [customer_benefit] to [target_customers], resulting in [business_outcome] through [value_mechanism]`.

Score Pain Relief Effectiveness and Gain Creation Effectiveness (1-10 each).

ROI: investment (development, operations, change management), benefits (revenue, cost savings, risk reduction, strategic value), ROI %, payback period; optimistic and conservative scenarios.

Market: TAM/SAM sizing, competitive differentiation rating, strategic alignment score.

Threshold: Value Proposition Fit >7/10, positive ROI in base scenario, at least one primary competitive differentiator validated with evidence.

## Evidence Confidence

High 80-100%, Medium 60-79%, Low 40-59%, Very Low <40%.
