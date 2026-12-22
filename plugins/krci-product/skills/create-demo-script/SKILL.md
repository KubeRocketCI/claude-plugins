---
name: Create Demo Script
description: This skill should be used when the user needs a product demo or walkthrough script, including sales demos, demo flows, and demo scenarios. Produces a compelling product demonstration script that showcases product value through engaging storytelling, interactive scenarios, and WOW moments that convert prospects into customers. This produces a standalone demo script, distinct from the demo section within a create-sales-enablement package.
argument-hint: <product-or-feature>
allowed-tools: [Read, Write, Edit, Grep, Glob, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Create Demo Script

## Workflow

1. **Confirm scope and target.** Identify the product or feature from `$ARGUMENTS`. Confirm the PRD at `/docs/prd/prd.md` and marketing brief at `/docs/marketing/marketing-brief.md` as source inputs. Confirm the output path (`/docs/marketing/demo-script.md`) and that the demo environment is ready before proceeding. If any referenced input is missing, report the exact path and HALT.
2. **Write the script.** Use `references/demo-script-template.md` as the output skeleton and populate all variables. Include ROI metrics and customer testimonials. Target length is 4-8 pages.
