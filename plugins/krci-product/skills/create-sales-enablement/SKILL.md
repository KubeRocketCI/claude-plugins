---
name: Create Sales Enablement
description: This skill should be used when the user needs sales enablement material — sales scripts, objection handling guides, battle cards, ROI calculators, case studies, or other sales tools. Develops a comprehensive sales enablement package including discovery and demo scripts, objection handling, competitive battle cards, ROI calculators, and customer case studies that empower sales teams to communicate value and close deals. For a standalone product demonstration script, use the create-demo-script skill instead.
argument-hint: <product>
allowed-tools: [Read, Write, Edit, Grep, Glob, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Create Sales Enablement

## Workflow

1. **Confirm scope and target.** Identify the product from `$ARGUMENTS`. Confirm the marketing brief at `/docs/marketing/marketing-brief.md` and pitch deck at `/docs/marketing/pitch-deck.md` as source inputs. Confirm the output path (`/docs/marketing/sales-enablement.md`). If any referenced input is missing, report the exact path and HALT.
2. **Write the package.** Use `references/sales-enablement-template.md` as the output skeleton and populate every variable. Target length is 10-15 pages.
   - Objection handling: the template's objections plus product-specific ones, 10 in total; steps are acknowledge, clarify, prove, confirm
   - ROI calculator: conservative assumptions
   - Case studies: STAR method, before/after metrics
   - Also cover: follow-up communication templates, feature comparison matrices, value-based pricing conversations, business case templates
