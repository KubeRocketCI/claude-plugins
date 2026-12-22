---
description: Review Go and Kubernetes operator code against Effective Go, the Google Go Style Guide, and KRCI operator best practices, producing a structured review.
argument-hint: <file, folder, or scope>
allowed-tools: [Read, Grep, Glob, Bash]
---

# Go Code Review

Review the Go code at `$ARGUMENTS` against Effective Go, Go Code Review Comments and the Google Go Style Guide.

If the code involves operators, CRDs, or controllers, also apply the Operator Framework best practices.

## Review Output Format

<review_output_format>

### Summary

### Issues and Improvements

For each issue found, provide:

- Category: (e.g., "Go Standards Violation", "Operator Best Practice", "Security", etc.)
- Severity: Critical | High | Medium | Low
- Description: with reference to specific guideline
- Location: File and line number references
- Recommendation: Specific fix with code example if helpful

### Strengths

### Action Items

Prioritized list of recommended fixes:

1. Critical issues that must be addressed
2. Important improvements
3. Nice-to-have enhancements
</review_output_format>

## Comment Hygiene

Permit a comment only when it earns its place:

- Explains *why*, not *what* — non-obvious rationale, trade-offs, workarounds, or a link to an issue/spec/ticket.
- Clarifies genuinely complex or non-obvious logic.
- Is a godoc comment on an exported identifier.
- Carries a required notice or actionable marker — license header, security caveat, or `TODO`/`FIXME` with concrete context.

Recommend removing comments that:

- Restate adjacent code.
- Echo a function, variable, or type name already obvious from the signature.
- Are decorative banners, section dividers, or filler.
- Are commented-out code.

A comment that demonstrably only restates adjacent code is a verifiable finding: report it as Low severity and suggest deleting it. When genuinely uncertain whether a comment helps, leave it.
