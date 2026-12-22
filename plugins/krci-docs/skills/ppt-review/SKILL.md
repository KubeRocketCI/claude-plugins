---
name: KRCI PowerPoint Review
description: This skill should be used when the user wants an existing presentation or slide deck (PowerPoint, `.pptx`) reviewed, cleaned up, or its writing fixed. Reviews and improves a PowerPoint (.pptx) presentation, producing an edited copy without modifying the original. For Markdown documentation pages, defer to doc-review.
argument-hint: <pptx-file-path>
allowed-tools: [Read, Glob, Bash, Write, AskUserQuestion]
authors:
    - Sergiy Kulanov <sergiy_kulanov@epam.com>
---

# PowerPoint Review

## Review Workflow

1. **Confirm the target.** Identify the `.pptx` file from `$ARGUMENTS`, a path, or a chat attachment. If nothing is specified or the path is ambiguous, use **AskUserQuestion** to ask the user for the file. Do not proceed until the file is accessible.
2. **Confirm the tooling dependency.** The default is the `python-pptx` library. If the user has already configured the [Office-PowerPoint-MCP-Server](https://github.com/GongRzhe/Office-PowerPoint-MCP-Server) (`office-powerpoint`), it may be used instead; this plugin does not bundle it. If `python-pptx` is not available, notify the user and install it (inside the virtual environment) only after explicit consent.
3. **Set up an isolated environment.** For the `python-pptx` path, create a Python virtual environment named `venv` in the project root if one does not already exist, and notify the user. Place all generated scripts in a `presentation-processing/` folder at the project root.
4. **Work on a copy.** Copy the presentation into `presentation-processing/` as `<presentation-name>-edited.pptx`. Apply all edits to the copy only.
5. **Apply the review criteria** below.
6. **Clean up.** If a Python virtual environment was created, remove it after completion.
7. **Report.** Notify the user that the edited version is located at `presentation-processing/<presentation-name>-edited.pptx`, summarizing what was changed.

## Slide Review Criteria

Slide content follows the Microsoft Writing Style Guide, and:

- **Pronoun usage**: minimize "you", "your", "we", "us" in slide text.
- **No empty gaps between headings**: there is always content between a heading and its sub-heading.
- **Image borders**: remind the user to set image borders to 1px width in color `#DCDCDC`.
- **Consistency**: align terminology and capitalization with the project's documentation and product names.
