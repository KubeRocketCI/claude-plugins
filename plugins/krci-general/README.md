# krci-general

General-purpose KubeRocketCI development utilities for common workflows across the platform.

## Overview

This Claude Code plugin consolidates general-purpose development utilities used across KubeRocketCI projects. It provides tools for commit message generation, code review, and other cross-cutting development tasks.

## Features

### Commit Message Generation

- Commits the files you name, else the staged changes, else the files changed in the current session
- Generates conventional commit messages with appropriate types (feat, fix, docs, refactor, etc.)
- Focuses on **why** changes were made and **what** they implement/address (not file listings)
- Short subject lines (max 180 characters) with detailed body when needed
- Runs on the session model, reusing the conversation prompt cache
- Output in code block format for easy copy-paste

### Code Review

- Launches 4 parallel review agents with different focuses (simplicity, bugs, conventions, comment hygiene and fragile state)
- Confidence scoring: all bug, security and convention findings are reported; comment and fragile-state fixes need confidence >= 80
- Enforces comment hygiene in both directions: comments that restate the code, and comments that argue instead of instruct — saying what the code is not, defending a rejected alternative, narrating history, or storing counts and timings in prose
- Finds fragile state: values a human must bump by hand when something else changes (pinned counts, hand-copied derived values, empty allowlists, defaults repeated across signatures)
- Purges and applies the comment and fragile-state fixes directly, then runs the project's lint and test gates; bugs and behaviour changes are reported for the user to decide
- Reviews unstaged changes by default, or specific files/scope
- Produces unified report grouped by severity (Critical vs Important)
- Used standalone via `/krci-general:review` or by the quality-review steps of other plugins' commands

## Installation

Install from the KubeRocketCI marketplace:

```bash
claude plugin install krci-general
```

Or load a local copy for one session:

```bash
claude --plugin-dir /path/to/krci-general
```

## Usage

### Generate Commit Message

In Claude Code:

```
/krci-general:commit
/krci-general:commit src/app.ts
```

The command will:

1. Select the named files, else the staged changes, else the files changed in the current session
2. Analyze the changes to understand purpose and impact
3. Generate a conventional commit message
4. Display it in a code block for easy copying

### Example Output

```
feat: add user authentication middleware

Implement JWT-based authentication middleware for API endpoints.
Add token validation and user session management.
```

You can then:

- Copy the message and commit manually: `git commit -m "..."`
- Ask Claude to commit for you: "Please commit with this message"

### Code Review

Review your code changes:

```
/krci-general:review
```

Or review a specific file or scope:

```
/krci-general:review src/app.ts
```

The command will:

1. Launch 4 code-reviewer agents in parallel (simplicity, bugs, conventions, comment hygiene and fragile state)
2. Consolidate and deduplicate findings, dropping any that do not survive a cheap verification
3. Apply the comment and fragile-state fixes, then run the project's lint and test gates
4. Present a unified report sorted by severity, listing what was applied and what was dropped
5. Offer to fix the remaining issues

## Conventional Commit Format

The plugin generates commits following the standard format:

```
<type>: <subject>

<body>
```

**Supported types:**

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements
- `ci`: CI/CD changes
- `build`: Build system changes
- `revert`: Revert previous commit

**Subject line:** Max 180 characters, describes **what** changed
**Body:** Explains **why** and provides additional context

## Requirements

- Git repository with changes to commit
- Claude Code CLI

## Contributing

Part of the KubeRocketCI plugin marketplace. For issues and contributions, see the [repository](https://github.com/KubeRocketCI/claude-plugins).

## License

Apache-2.0
