---
name: KRCI Video Presentation App Builder
description: This skill should be used when the user wants a React slide app for a video, including one that replaces PowerPoint slides, or changes to an existing video app such as new slides or updated steps. Scaffolds or extends a single-purpose, keyboard-driven React slide deck used to record the theory segment of a KubeRocketCI overview video, in an established dark, animated visual style. For writing the narration script/slide breakdown itself, defer to create-video-scenario.
argument-hint: <scenario-file-or-topic>
allowed-tools: [Read, Write, Edit, Grep, Glob, Bash, WebFetch, AskUserQuestion]
authors:
    - KubeRocketCI Team
---

# Video Presentation App Builder

Build or extend a small Vite + React app that the presenter runs locally and advances with the arrow
keys while recording narration. One app per video, one step per slide, reveal-by-reveal within a slide.

## Language

Reply to the user in the language they wrote to you in. Keep JSX/CSS, class names, file paths, and
on-screen slide text itself in English regardless.

## Workflow

1. **Get the scenario first.** The app's step map and reveal counts come directly from the video
   scenario (see `create-video-scenario`). If no scenario exists yet, ask for one or offer to invoke
   that skill first — don't invent a slide breakdown from scratch.
2. **Reuse the established visual system.** Read `references/design-system.md` before writing any
   component or CSS. Do not invent new colors, fonts, or animation idioms. `Reveal`, `FlowArrow`,
   `container-box` and `media-swap` are shipped there as code: copy them. The rest is described by
   shape and behavior: build it to match and reuse the same class names.
3. **Scaffold from the boilerplate.** Read `references/app-scaffold.md` for the exact files to copy
   verbatim, the step/reveal state machine, and folder layout.
4. **One React component per slide**, driven by a `step` index and, where a slide reveals multiple
   elements, a `reveal` counter.
5. **Sanity-check, don't run the dev server.** After scaffolding or editing, run `npm install` (once)
   and `npm run build` to catch errors, then `rm -rf dist` to clean up the build artifact. Never run
   `npm run dev` yourself and never leave a background process running — the presenter runs their own
   dev server so they control exactly what's on screen while recording.

When a slide diagrams a real KubeRocketCI mechanism (e.g. "how does values.yaml wire up a Git
Server"), verify it against the actual source before drawing it — prefer a targeted `curl`/`WebFetch`
of the specific doc page or raw source file over bulk-cloning a repository.

Directional feedback like "move it further" or "make it further left/right" can be ambiguous relative
to a prior fix — confirm the direction before editing.

## Metrics Logging

Append one row to `~/.claude/krci-video-metrics.csv` (create the file with a header row if it doesn't
exist: `timestamp,video,skill,event,note`) at these points only:

- Once, when the app first builds successfully end-to-end for this video: `event=build`.
- Each time the user requests a change after that first working version: `event=revision`, with a
  short `note` (e.g. `"gerrit card too dim"`).

Column values (keep these consistent so per-video counts aggregate correctly across both video skills):
`timestamp` = UTC ISO-8601 (`date -u +%Y-%m-%dT%H:%M:%SZ`); `video` = the topic slug, **derived from the
scenario filename** (e.g. `git-servers-overview`) so this skill and `create-video-scenario` write the
same key for the same video; `skill` = `create-video-presentation-app`. Quote any field that may
contain a comma (wrap `note` in double quotes and double any inner `"`).

Never interrupt the recording/iteration flow to announce a log write — log silently. If the user asks
for their stats ("show my app-building stats"), read the CSV, summarize revision counts per video, and
offer to render a bar chart via the Artifact tool (one bar per video, height = revision count).
