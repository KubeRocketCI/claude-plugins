# Epic {{epic_number}}: {{epic_title}}

## Status

<status>
| Field                | Value                    |
|----------------------|--------------------------|
| Status               | {{status}}               |
| Priority             | {{priority}}            |
| Epic Owner           | {{owner}}               |
| Timeline             | {{timeline}}            |
| Epic Key/Link        | {{epic_key}}            |

<instructions>
Status: Planning -> Approved -> In Progress -> Done -> Completed
Priority: Critical, High, Medium, Low
Only these fields; no Dependencies here.
</instructions>
</status>

## Overview

### Problem Statement

<problem_statement>
{{problem_statement}}

<instructions>
Cite PRD BR/NFR. No solution language.
</instructions>

</problem_statement>

### Goal

<goal>
{{goal}}

<instructions>
Capability that defines Epic completion, verifiable immediately after implementation in a controlled environment. No speculative long-horizon metrics.
</instructions>

</goal>

### Target Users

<target_users>
{{target_users}}

<instructions>
PRD personas only: primary, secondary, tertiary, with context.
</instructions>

</target_users>

## Scope

### What's Included

<in_scope>
{{in_scope}}

<instructions>
Numbered; each item cites BR/NFR and is independently verifiable.
</instructions>

</in_scope>

### What's Not Included

<out_of_scope>
{{out_of_scope}}

<instructions>
Numbered, with rationale (deferred, future epic) and related epics. Cross-cutting concerns (audit, observability, security hardening) go here, as their own stories.
</instructions>

</out_of_scope>

### Dependencies

<dependencies>
{{dependencies}}

<instructions>
Group as Epic, System/Test, External. Use stubs/mocks instead of third-party or production-only services; specify versions.
</instructions>

</dependencies>

## Solution Approach

<solution_approach>
{{solution_approach}}

<instructions>
Architecture and capability level: integration points, feature flags for rollout, stubs/test doubles. No commands.
</instructions>

</solution_approach>

## Risks & Assumptions

<risks_and_assumptions>
{{risks_and_assumptions}}

<instructions>
Label each "Risk:" (with impact and mitigation) or "Assumption:" (testable). Do not duplicate Dependencies.
</instructions>

</risks_and_assumptions>

## Acceptance Criteria

<acceptance_criteria>
{{acceptance_criteria}}

<instructions>
Numbered, outcome-focused, verifiable immediately after implementation. No verification commands or tools. Each criterion:

1. Scenario
2. Expected Behavior
3. Measurement/Method
4. Preconditions/Assumptions (feature flags, environment, stubs/mocks, test users)
5. Guardrails (e.g., no P0/P1 defects in core flow; performance/security thresholds)
6. Deferred (non-blocking), sparingly: does not gate epic closure; track in analytics/ops epics or release notes
7. Traceability: BR/NFR
</instructions>

</acceptance_criteria>

## User Stories

<user_stories>
{{planned_stories}}

<instructions>
INVEST stories grouped by phase:

Phase 1: Foundation

- Story {epic_number}.01: {title}
  - As a {persona}, I want {goal}, so that {value}

</instructions>
</user_stories>
