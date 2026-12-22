---
name: run-golangci-lint
description: This skill should be used when the user wants a Go project linted or its lint findings fixed, with `golangci-lint`, `make lint` or `make lint-fix`. This skill runs tools — for conceptual Go coding guidance or a structured review, defer to the `/krci-godev:review-code` command.
allowed-tools: Bash(make:*)
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

Run `make lint-fix` and fix the remaining errors. Repeat until it reports none, then run `make test` (or equivalent) and fix what the changes broke.

- Move every function parameter in the new line if you're fixing line length issues.
- Use //nolint:dupl with description to suppress the duplicate code warnings in test files where the duplication aids readability.
- Ask for user approval before making subjective changes.
- Report any linting rules that were intentionally violated.
