# KRCI SDLC Pipeline — Artifacts, Dependencies, Gates

Each artifact is a Markdown file under `/docs/`. Agents discover prior work by reading these files, so the directory layout and the dependency order are part of the framework.

**PM** (Brief + PRD) → **BA** (refine requirements) → **PO** (Epics + Stories) → **Architect** (design) → **Dev** (code) → **QA** (test) → **PMM** (marketing). Project Manager runs alongside from the brief/PRD onward (charter, plan, risk). Technical Writer is cross-cutting (documents any artifact). DevOps is cross-cutting on the implementation side (CI/CD for the code).

## Dependencies (hard)

- **Project Brief**: no dependencies — the root artifact.
- **PRD**: requires the Project Brief.
- **Epic**: requires the PRD (approved).
- **Story**: requires its Epic **and** the relevant Architecture.
- **Code**: requires Stories and Architecture.
- **Tests**: requires Stories and Code.
- **Marketing**: requires the PRD and an MVP.

## Artifact definitions

| Artifact | Owner role | Contains | Conventional location |
|----------|-----------|----------|-----------------------|
| Project Brief | Product Manager | Problem statement, target users, success metrics, constraints, risks | `/docs/prd/project-brief.md` |
| PRD | Product Manager | Numbered business requirements (BR-001, BR-002…) and system/non-functional requirements (NFR-001…), priorities, epic-level features, success metrics | `/docs/prd/prd.md` |
| Project Charter | Project Manager | Objectives, scope, stakeholders, success criteria | `/docs/prd/project-charter.md` |
| Epic | Product Owner | Feature description, acceptance criteria, story breakdown | `/docs/epics/{epic_number}-epic-{slug}.md` |
| Story | Product Owner | User story, acceptance criteria, tasks, deployment info | `/docs/stories/{epic_number}.{story_number}.story.md` |
| Architecture | Architect | Technical specs, patterns, decisions (ADRs) | `/docs/architecture/*.md`, ADRs in `adr/` |
| Code | Developer / Go Developer | Source, configs, deployment manifests | repository root & subdirs |
| Test Results | QA | Execution results, defect reports, metrics | `/docs/qa/test-report.md` |
| Marketing Materials | Product Marketing Manager | Pitch decks, sales enablement, campaigns | `/docs/marketing/{marketing-brief,pitch-deck,launch-materials,sales-enablement,demo-script,visual-identity}.md` |

## Quality gates

1. **Project Brief approved** → enables PRD creation.
2. **PRD approved** → enables Epic and Architecture creation.
3. **Architecture reviewed** → enables implementation.
4. **Code reviewed** → enables testing.
5. **Tests validated** → enables MVP delivery.

A gate is passed when the upstream artifact is complete (all required sections filled, dependencies referenced) and approved.
