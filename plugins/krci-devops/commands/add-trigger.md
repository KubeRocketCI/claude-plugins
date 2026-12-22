---
description: Change a Tekton build or review trigger, or add a custom one, in the EDP-Tekton repository
argument-hint: <vcs> <trigger-type>
allowed-tools: [Bash, Skill]
---

# Task: Create or Change a Tekton Trigger

Run this command from the root of the EDP-Tekton repository (<https://github.com/epam/edp-tekton>). If `charts/pipelines-library/templates/triggers/` does not exist, tell the user and stop.

1. **Load required skills using Skill tool:**
   - krci-devops:edp-tekton-standards (pipeline and repository context)
   - krci-devops:edp-tekton-triggers (trigger architecture and patterns)

2. **Ask the user with AskUserQuestion.** Skip what `$ARGUMENTS` already answers.
   - Question 1: "Which VCS provider?"
     - Options: "GitHub" / "GitLab" / "Gerrit" / "BitBucket"
   - Question 2: "Which trigger type?"
     - Options: "Build (merged commits)" / "Review (PRs/MRs)" / "Both" / "Custom (other event or comment command)"

   Build and review triggers always use the dynamic pipeline name, because one trigger serves all codebases of the provider. Do not ask about the EventListener. The chart or codebase-operator creates one per GitServer.

3. **Check what exists** in `charts/pipelines-library/templates/triggers/<vcs>/`:
   - Build or review: the files exist. Ask the user what must change, then edit them. If the user only added a Pipeline, no trigger change is needed: tell them to set its name in `CodebaseBranch.spec.pipelines.<type>`, and stop.
   - Custom: ask for the event or comment command, the Pipeline and the GitServer name. Create new files next to the existing ones. Pipeline name:
     - PR, MR or Gerrit change event: ask whether it is dynamic (from CodebaseBranch) or fixed.
     - Comment command or other event (push, tag): fixed, without the `edp` interceptor, which stops such comments and rejects other payloads. Do not ask.

4. **Use the devops agent to make the change.** Give it the answers from steps 2 and 3, and tell it to load both skills first. The agent must:
   1. Read the triggers skill's `references/vcs-<vcs>.md` and `references/parameter-flow.md`, and the current files of the same provider.
   2. Create or edit the files:
      - `trigger-<type>.yaml`: the provider's interceptor chain, event types and filter
      - `triggerbinding-<type>.yaml`: params from `body.*` and `extensions.*`
      - `tt-<type>.yaml`: the PipelineRun template
   3. Keep each file inside `{{ if has "<vcs>" .Values.global.gitProviders }}`.
   4. Register a custom trigger with the EventListener as in the skill's Custom Triggers section.
   5. Verify with the commands in the skill's `references/operations.md`, section Verify a Chart Change.

5. **Report to the user:**
   - Files created or changed, and the result of each check
   - Webhook: codebase-operator creates it for GitHub, GitLab and BitBucket. Give the manual steps from `references/operations.md` only if the operator cannot create it. For Gerrit, give `references/vcs-gerrit.md`, section Webhook Settings
   - How to test on a cluster: the commands and troubleshooting order in `references/operations.md`

## Acceptance Criteria

- [ ] No event starts two PipelineRuns of the same type
- [ ] The interceptor chain, event types and secrets match `references/vcs-<vcs>.md`
- [ ] `edp`, if used, is `kind: NamespacedInterceptor` without `secretRef`
- [ ] Each param the TriggerTemplate declares has a binding or a default
- [ ] Each param the PipelineRun passes uses the Pipeline's name for it (`git-source-url`, `CODEBASE_NAME`)
- [ ] Build and review templates use `$(tt.params.pipelineName)`
- [ ] Build and review PipelineRuns have the labels and workspaces that the skill lists
- [ ] The chart renders and `make test-chart` passes
