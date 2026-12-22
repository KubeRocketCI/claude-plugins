---
description: Generate conventional commit message from staged changes
allowed-tools: [Bash]
---

Check for staged changes: `git diff --cached`.

If there are NO staged files, say so, suggest `git add <files>`, and stop.

If there ARE staged files:

1. **Detect repo commit convention**: Run `git log --oneline -15` and identify the pattern used (e.g., `PROJ-123: type: subject` with ticket prefix, `type(scope): subject` with scope, or plain `type: subject`). Adopt the detected convention.

2. **Resolve ticket ID** (only if the detected convention includes Jira/issue IDs): Try extracting from branch name (`git branch --show-current`). If not found, use AskUserQuestion to ask the user for the ticket ID and **stop until they respond**.

3. Generate a conventional commit message matching the detected convention from step 1.

**Subject line:** maximum 180 characters, imperative mood, no period at the end. Describe WHAT changed.

**Body:** maximum 120 characters per line. Explain WHY the change was made and WHAT it implements or addresses.

Do NOT include file names in the commit message.

Present the generated commit message in a markdown code block, then offer to commit it.
