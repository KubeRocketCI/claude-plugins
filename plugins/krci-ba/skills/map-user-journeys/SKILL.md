---
name: Map User Journeys
description: This skill should be used when the user wants a user or customer journey mapped — a journey map, experience map, service blueprint, or analysis of touchpoints and pain points. Creates comprehensive user journey maps with touchpoints, emotions, pain points, and improvement opportunities that inform Epic features.
argument-hint: <journey-or-persona-scope>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Map User Journeys

## Workflow

1. **Confirm scope and inputs.** Identify the journey/persona from `$ARGUMENTS`. Confirm the PRD is accessible, customer segments/user types are identified, current workflows are known, and user feedback/analytics are available. If a referenced input is missing, report the exact path and HALT. Use AskUserQuestion if the persona or journey scope is ambiguous.
2. **Structure with the template.** Use `references/user-journey-template.md`. Ground the map in real user research and data, not assumptions. Populate the Service Blueprint section when the user requests a service blueprint.
3. **Analyze.** Cover touchpoints across digital, physical, and human channels; rate satisfaction per touchpoint; prioritize pain points by frequency and impact; define improvement opportunities with business impact.
4. **Integrate with PRD.** Link journey insights to specific PRD BR/NFR requirements, Epic features, and Story acceptance criteria.
