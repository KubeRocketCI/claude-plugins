---
name: Create Launch Materials
description: This skill should be used when the user needs product launch campaign content — press release, website copy, social media posts, email campaign, or other launch assets. Produces comprehensive multi-channel product launch campaign materials including press releases, website copy, social media content, email sequences, promotional assets, and a media kit that generate buzz and drive user adoption.
argument-hint: <product-or-launch>
allowed-tools: [Read, Write, Edit, Grep, Glob, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Create Launch Materials

## Workflow

1. **Confirm scope and target.** Identify the product and launch scope from `$ARGUMENTS`. Confirm the marketing brief at `/docs/marketing/marketing-brief.md` as the strategy source and the PRD at `/docs/prd/prd.md` as context. Confirm the output path (`/docs/marketing/launch-materials.md`). If any referenced input is missing, report the exact path and HALT.
2. **Write the materials.** Use `references/launch-materials-template.md` as the output skeleton and populate every variable. Also cover: target media list, influencer outreach, partner co-marketing assets, internal sales and customer success materials. Target length is 8-12 pages.
