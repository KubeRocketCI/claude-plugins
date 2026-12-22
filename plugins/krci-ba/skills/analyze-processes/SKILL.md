---
name: Analyze Processes
description: This skill should be used when the user wants a business process analyzed or improved — current-state and future-state mapping, bottlenecks, value stream mapping, or gap analysis. Analyzes current business processes, identifies improvement opportunities, and designs optimized future-state flows.
argument-hint: <process-name-or-scope>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Analyze Processes

## Workflow

1. **Confirm scope and target.** Identify the process and analysis scope from `$ARGUMENTS`, and confirm the output location and (if integrating) the PRD at `/docs/prd/prd.md`. If a referenced input is missing, report the exact path and HALT. Use AskUserQuestion if the scope or process boundaries are unclear.
2. **Structure with the template.** Use `references/process-map-template.md`; populate all template variables and follow the structure exactly. Process Overview: 2-3 sentences.
3. **Map current state** with quantified baselines (cycle time, throughput, error rates, resource utilization).
4. **Analyze.** Performance gaps, value-add vs non-value-add activities, root causes of inefficiencies.
5. **Design future state** with measurable improvement targets and an implementation roadmap. Address process optimization before technology.
6. **Validate** the analysis with process participants.
7. **Integrate with PRD.** Link improvements to specific PRD BR/NFR requirements and Epic features; quantify business benefits.
