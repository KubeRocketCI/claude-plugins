---
name: Create Pitch Deck
description: This skill should be used when the user wants a new pitch deck or presentation that persuades investors, buyers, or stakeholders. Crafts a concise, high-impact 3-5 slide pitch deck using proven persuasion frameworks (Pain-Gains-Reveals, PAS, BAB, SCRAP) that transforms product features into an emotional story driving immediate audience action.
argument-hint: <product-or-audience>
allowed-tools: [Read, Write, Edit, Grep, Glob, AskUserQuestion, TodoWrite]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Create Pitch Deck

## Workflow

1. **Confirm scope and target.** Identify the product and audience from `$ARGUMENTS`. Confirm the PRD location at `/docs/prd/prd.md` as the primary source. Confirm the output path (`/docs/marketing/pitch-deck.md`). If any referenced input is missing, report the exact path and HALT.
2. **Extract PRD information.** Select 3-5 key features.
3. **Ask interactive questions for gaps.** For information not covered in the PRD, use AskUserQuestion: Who is the specific presentation audience? What tone is preferred (professional, innovative, empathetic)? Who are the main competitors and what is the differentiation? What is the primary presentation objective (funding, partnerships, sales, alignment)?
4. **Select one framework** by audience and objective: **Pain-Gains-Reveals** (default for problem-aware audiences), **PAS** (urgency creation), **BAB** (transformation stories), **SCRAP** (structured executive narratives).
5. **Structure content.** Apply the framework across 3-5 slides. The opening hook lands within 30 seconds. Use at least two persuasion principles: Social Proof in problem validation, Authority in solution presentation, Scarcity in competitive differentiation. Apply STAR method for all proof points.
6. **Generate the pitch deck.** Use `references/pitch-deck-template.md`: select the 3-5 slides from its slide menu that fit the framework, and populate their variables. Include visual design descriptions for each slide.

## Framework Application

```text
Pain-Gains-Reveals (default):
  Slide 1: Pain — problem with emotional context
  Slide 2-3: Gains — value proposition with quantifiable benefits
  Slide 4-5: Reveals — differentiators and competitive advantages

PAS:
  Slide 1: Problem — identify specific pain point
  Slide 2: Agitation — amplify emotional impact and consequences
  Slide 3-5: Solution — present product with proof, demo, and action

BAB:
  Slide 1: Before — current undesirable state
  Slide 2: After — desired future state with benefits
  Slide 3-5: Bridge — solution connecting before to after, with proof

SCRAP:
  Slide 1: Situation — market context and opportunity
  Slide 2: Complication — problem preventing success
  Slide 3: Resolution — solution approach
  Slide 4: Action — specific next steps required
  Slide 5: Payoff — expected ROI and benefits
```
