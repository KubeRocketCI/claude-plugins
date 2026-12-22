# Scenario Format Reference

## Full Template

```
Recording markers (for voice + React screen recording):
  >>>>>>>>>>>>>>>>>>>>>>>>>STOP  — end of this audio segment; pause before the next part
  →                            — press Right Arrow (next main step, or next element on the same slide)

On the "<Slide Name>" slide (step N), press → K× to reveal <what each press reveals>.
[... one line per slide that has reveal steps ...]

React app step map (<app-folder-name>, steps 0–M):
  0   black screen (open app here; → fades to title slide in edit)
  1   Welcome title slide
  2   <Slide 2 name>                   ← → K×: <element 1>, <element 2>, ...
  3   <Slide 3 name>                   ← <one-line description if no reveal steps>
  ...
  M   Hands-On transition → portal demo

---

Greetings! In this video, we will discuss <Topic> in KubeRocketCI.

This video is part of the updated KubeRocketCI <version> series that reflects the new UI, current
terminology, and updated platform workflows.

We will get familiar with <one-sentence agenda>.

>>>>>>>>>>>>>>>>>>>>>>>>>STOP

          [Open React app — step 0, black screen; → to title slide; fade in edit or live]

          [Hold on step 1 title slide during intro if needed]

→

<Theory segment 1 narration, aligned with the slide's reveal count>

>>>>>>>>>>>>>>>>>>>>>>>>>STOP

[... repeat one STOP-delimited segment per theory slide ...]

          [Step M — switch to KubeRocketCI portal]

Hands-on segment map (portal + terminal + browser recording; no React arrows):
  1  <first hands-on action>
  2  <second hands-on action>
  ...

>>>>>>>>>>>>>>>>>>>>>>>>>STOP

<Hands-on narration interleaved with bracketed stage directions like:>

          [Navigate to Configuration → Git Servers → Add Git Server]

>>>>>>>>>>>>>>>>>>>>>>>>>STOP

[... repeat per hands-on beat ...]

That wraps up our look at <Topic>. We covered <brief recap>.

Thank you for watching. If you have questions, visit our documentation or reach out to the team.

In the next videos, we'll go deeper into <teaser>.

Have a great day.
```

## Reveal-Step / Voiceover Alignment

The step map's `→ K×` count for a slide must match how many distinct beats the voiceover narrates on
that slide. If the voiceover says three things but the step map only reveals one, either add reveal
steps to the app or add more `→` markers with matching narration. Example:

```
→

Once that access exists, everything else follows. Review and Build pipelines pull the source code to
analyze and compile it.

→

Code scanners like SonarQube and Dependency-Track need the same access before they can scan anything.
```
