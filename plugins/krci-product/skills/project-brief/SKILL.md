---
name: Project Brief
description: This skill should be used when the user is working on a project brief or gathering project context for one. Supports standard rapid creation, advanced evidence-based creation with validation and assumption tracking, updates, context gathering, refinement, finalization, and upgrading a standard brief to advanced.
argument-hint: <project-name>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Project Brief

The root SDLC artifact, at `/docs/prd/project-brief.md`. It enables PRD creation at `/docs/prd/prd.md`.

## Workflow

1. **Confirm mode and references.** Identify the project from `$ARGUMENTS` and the operation: **create**, **update**, **gather context** (evidence collection before authoring), **refine** (integrate validation findings), **finalize** (quality gate and stakeholder approval), or **enhance** (upgrade standard → advanced). For any operation that touches an existing file, confirm the file exists at `/docs/prd/project-brief.md` (or discover the path). For updates, enhancements, refinements, and finalizations — use AskUserQuestion to ask what specific changes are needed and why, and wait for explicit confirmation before making any edits; document the change rationale and downstream PRD impact. If any required input is missing, report the exact path and HALT. Track the remaining steps.
2. **Choose the flow.** **Advanced** if any: budget >$100K, timeline >6 months, executive/board approval, uncertain market, high or strategic risk, 2-4 weeks of stakeholder validation. Otherwise **standard**. Both use `references/project-brief-template.md`.
3. **Gather context (advanced flow or when evidence is thin).** Follow `references/context-gathering-guide-template.md`. Methods: document analysis, stakeholder interviews, assumption inventory, evidence library. Frameworks: 5 Whys and SIPOC (problem); Jobs-to-be-Done and empathy mapping (users); Porter's Five Forces and TAM/SAM/SOM (market); SWOT and OKR alignment (business). Output context to `/docs/prd/project-context.md`. Track all assumptions using `references/assumption-tracker-template.md`, output to `/docs/prd/brief-assumptions.md`. Strip all XML-style tags from both outputs.
4. **Author the brief.** Populate all template sections.
5. **Refine with validation results (advanced flow).** Run the validate-product-requirements skill: problem (Lean Startup Problem-Solution Fit), users (Jobs-to-be-Done), metrics (SMART and OKR), business value (Value Proposition Canvas and ROI). Integrate findings: update confidence levels, evidence citations, the assumption tracker, and each section's validation status. Output a refinement summary to `/docs/prd/brief-refinement-summary.md`.
6. **Finalize and obtain approval.** Quality gates: validation confidence >70% for problem and users, SMART metrics validated, business value quantified, <3 high-risk unvalidated assumptions, 2-3 pages, all key stakeholders signed off. Mark status "APPROVED — Ready for PRD" and prepare the documentation package for PRD handoff.
7. **Save.** Write to `/docs/prd/project-brief.md` (exact path). Maximum 2-3 pages. Strip all `<instructions>` blocks and other XML-style tags from the output.
