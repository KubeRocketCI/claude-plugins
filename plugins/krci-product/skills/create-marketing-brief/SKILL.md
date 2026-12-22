---
name: Create Marketing Brief
description: This skill should be used when the user needs a marketing brief, a go-to-market (GTM) strategy or plan, or market positioning. Builds a comprehensive go-to-market strategy and marketing brief that transforms product features into compelling market positioning, target audience segmentation, and a channel strategy that enables all downstream promotional materials.
argument-hint: <product-or-launch>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Create Marketing Brief

## Workflow

1. **Confirm scope and target.** Identify the product or launch from `$ARGUMENTS` and confirm the PRD location (conventionally `/docs/prd/prd.md`). Confirm the output path (`/docs/marketing/marketing-brief.md`). If any referenced input is missing, report the exact path and HALT. Use AskUserQuestion to fill gaps around audience specifics, competitive context, or positioning preferences not covered in the PRD.
2. **Write the brief.** Use `references/marketing-brief-template.md` as the output skeleton. Limits:
   - 4-6 pages maximum
   - Executive summary: 3-4 sentences
   - Market opportunity sized as TAM and SAM
   - 3-5 content themes
   - Marketing risks rated HIGH/MEDIUM/LOW
   - Positioning claims evidence-based
