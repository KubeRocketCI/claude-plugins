---
description: Generate a conventional commit message from staged changes, named files, or this session's changes
argument-hint: "[files]"
allowed-tools: [Bash]
---

**Files named by the user:** $ARGUMENTS

Select what to commit. Use the first case that applies:

1. **Files are named**: stage them. Commit only those files (`git commit -- <paths>`).
2. **Changes are staged** (`git diff --cached`): commit the staged changes. If this session changed other files that are not staged, list them.
3. **Nothing is staged**: stage the files this session changed (created, edited, deleted or renamed by you or your subagents). Check the list against `git status --short`.
   - Stage by path. Never use `git add -A`, `git add .` or `git commit -a`.
   - Leave other modified and untracked files unstaged and list them.
   - If a session file also holds changes made outside this session, ask before staging it.
   - If the conversation does not show which files changed, show `git status --short` and ask.
   - If the session changed nothing, say so, suggest `git add <files>`, and stop.

Then:

1. **Detect repo commit convention**: Run `git log --oneline -15` and identify the pattern used (e.g., `PROJ-123: type: subject` with ticket prefix, `type(scope): subject` with scope, or plain `type: subject`). Adopt the detected convention.

2. **Resolve ticket ID** (only if the detected convention includes Jira/issue IDs): Try extracting from branch name (`git branch --show-current`). If not found, use AskUserQuestion to ask the user for the ticket ID and **stop until they respond**.

3. Generate a conventional commit message matching the detected convention from step 1.

**Subject line:** maximum 180 characters, imperative mood, no period at the end. Describe WHAT changed.

**Body:** maximum 120 characters per line. Explain WHY the change was made and WHAT it implements or addresses.

Do NOT include file names in the commit message.

Present the generated commit message in a markdown code block, then offer to commit it.
