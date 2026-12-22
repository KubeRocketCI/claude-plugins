---
name: KRCI Documentation Review
description: This skill should be used when the user wants existing documentation reviewed, proofread, linted, or improved in writing style, including against the Microsoft Writing Style Guide. Reviews and refines Markdown documentation pages against the Microsoft Writing Style Guide and project documentation standards. For `.pptx` presentations, defer to ppt-review.
argument-hint: <file-path-or-content>
allowed-tools: [Read, Write, Edit, Grep, Glob, WebFetch, AskUserQuestion]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# Documentation Review

Review a documentation page against the Microsoft Writing Style Guide and align it with the project's documentation style.

## Review Workflow

1. **Confirm the target.** Identify the exact file to review from `$ARGUMENTS` (a path) or inline content. If the path is missing or ambiguous, use **AskUserQuestion** to confirm the file and whether to review-in-place or produce a separate edited copy. If the file is unreadable, report the exact path and HALT.
2. **Establish the project style baseline.** Inspect existing documentation in the repository (for example `README.md`, `CONTRIBUTING.md`, `docs/`) for terminology, heading patterns, admonition styles, and link formats. Do not assume a style the project does not already use. A project glossary or style note is authoritative over generic guidance.
3. **Apply the standards** below.
4. **Verify technical accuracy** of statements, commands, and API references; flag anything that needs author or maintainer confirmation.
5. **Validate links.** Use WebFetch to verify external links when reachability is in doubt. Replace or remove dead links.
6. **Edit the file in place.**
7. **Report.** Deliver the review summary as a chat message — do not write it into the reviewed file.

## Standards

On top of the Microsoft Writing Style Guide:

- Minimize second-person ("you", "your") and first-person plural ("we", "us", "our"); rewrite toward imperative or descriptive phrasing where it reads naturally.
- Never stack headings with no content between them: there must always be explanatory text between a heading and its first sub-heading.
- Use a single H1; do not skip heading levels.
- Use fenced code blocks with a language identifier.
- Prefer relative links for in-repository references.
- Images: alt text, a 1px border in color `#DCDCDC`, no sensitive or personal data.

## Review Output Format

### Summary

### Changes Made

For each change, state the location, what changed, and which guideline it satisfies.

### Remaining Recommendations

Improvements that need author or product input.
