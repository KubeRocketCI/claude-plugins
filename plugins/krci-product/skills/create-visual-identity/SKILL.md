---
name: Create Visual Identity
description: This skill should be used when the user is defining or documenting a product's visual identity — brand guidelines or style guide, logo usage rules, or a design system. Produces comprehensive visual identity guidelines covering logo system, color palette, typography, imagery style, layout and grid system, brand applications, and brand voice that create consistent professional credibility across all marketing materials.
argument-hint: <product-or-brand>
allowed-tools: [Read, Write, Edit, Grep, Glob, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Create Visual Identity

## Workflow

1. **Confirm scope and target.** Identify the product or brand from `$ARGUMENTS`. Confirm the marketing brief at `/docs/marketing/marketing-brief.md` for brand positioning and audience research. Confirm the output path (`/docs/marketing/visual-identity.md`). If any referenced input is missing, report the exact path and HALT.
2. **Write the guidelines.** Use `references/visual-identity-template.md` as the output skeleton and populate every variable. Target length is 6-10 pages.
   - Colors: hex, RGB, CMYK, Pantone, with psychological rationale
   - Accessibility: WCAG AA minimum contrast 4.5:1
   - Show correct and incorrect usage examples
   - Also cover: decorative elements and visual motifs, document and digital asset template specifications
