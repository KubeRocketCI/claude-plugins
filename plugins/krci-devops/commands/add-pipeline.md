---
description: Onboard new Tekton Pipelines (Build and Review) to EDP-Tekton repository
argument-hint: <vcs> <language-or-build-tool> <framework>
allowed-tools: [Bash, Skill]
---

# Task: Onboard New Tekton Pipelines (Build & Review)

Follow this workflow to onboard the Tekton Pipelines:

1. **Load required skill using Skill tool:**
   - Load krci-devops:edp-tekton-standards skill

2. **Ask user about additional requirements using AskUserQuestion:**
   - Question: "Does your language/framework need to be enabled in values.yaml?"
     - Options: "Yes, check feature flags" / "No, already enabled" / "Not sure"
     - If YES or NOT SURE: Guide user on checking and modifying deployableResources

   Do not offer to create triggers. The chart's build and review triggers serve every pipeline named in `CodebaseBranch.spec.pipelines`.

3. **Use devops agent to onboard the pipelines:**

   Use the devops agent to onboard a build and a review Tekton Pipeline using `$ARGUMENTS`. Tell it to load krci-devops:edp-tekton-standards first; that skill contains all required conventions. Pass it the user preferences from step 2.

   **Inputs**: parse `$ARGUMENTS` as `<vcs> <language-or-build-tool> <framework>`, for example `github maven java17` or `gitlab python fastapi`. Ask the user for missing values.

   **Onboarding Workflow**:
   1. Verify the working directory is an [EDP-Tekton](https://github.com/epam/edp-tekton) clone: `./hack/onboarding-component.sh` and `./charts/pipelines-library/templates/pipelines` exist. Otherwise tell the user what is missing and stop.
   2. Derive the pipeline names:
      - Build: `{vcs}-{tool}-{framework}-app-build-default`
      - Review: `{vcs}-{tool}-{framework}-app-review`
      - Java, JavaScript, C and .NET use the build tool as `{tool}`
   3. Check that neither name renders already: `helm template charts/pipelines-library | rg 'name: {pipeline-name}$'`.
   4. Create the pipelines, as the skill's "Pipeline Onboarding" section describes:
      - Existing language or build tool: follow the nested layout of the closest existing framework. No script run.
      - New language or build tool: run the script twice, then apply every item of "Completing Script Output":
        - `./hack/onboarding-component.sh --type build --vcs {vcs} --name {build-name}`
        - `./hack/onboarding-component.sh --type review --vcs {vcs} --name {review-name}`
   5. When editing script output, follow the skill's "Modification Guidelines".
   6. Validate with the commands in "Post-Implementation Steps".
   7. Report the executed commands, the created or changed files, and the feature flag status.

   Existing frameworks also have a semver build (`<vcs>-build-edp.yaml`, name suffix `-build-semver`). Add it only if the user asks.

## Acceptance Criteria

<success_criteria>

- [ ] Both pipelines render in `helm template` under the derived names
- [ ] New language or build tool: the script ran with `--type build` and `--type review`
- [ ] Existing language or build tool: files follow the nested layout of the closest framework
- [ ] The condition references a flag that exists in `values.yaml`
- [ ] Every `taskRef`, `runAfter` and `$(params.*)` resolves
- [ ] Script output edits follow the skill's "Modification Guidelines"
- [ ] The agent reports executed commands and file paths

</success_criteria>

## Feature Flag Verification

<feature_flags>

Pipelines deploy only when their flag in `charts/pipelines-library/values.yaml` is `true`:

```yaml
pipelines:
  deployableResources:
    python:
      fastapi: true
```

The flag path follows the language, not the pipeline name: Maven and Gradle use `java.<version>`, npm uses `js.npm.<framework>`.

If the flag is `false`, set it to `true` and run `helm upgrade --install edp-tekton charts/pipelines-library`.

</feature_flags>

## Post-Implementation Steps

<post_implementation>

```sh
helm lint charts/pipelines-library
helm template charts/pipelines-library | yq
make helm-docs     # if values.yaml changed
make test-chart
```

- (Optional) Create or update PipelineRuns for testing.
- (Optional) Integrate the pipelines into your application flow or App of Apps.

</post_implementation>

## Quality Review

<quality_review>
After pipelines are created and validated, launch **4 code-reviewer agents in parallel** using the Agent tool to review the generated pipeline YAML:

- Agent 1 (subagent_type: `krci-general:code-reviewer`): "Review the recent changes for simplicity, DRY violations, and code elegance. Focus on readability and maintainability."
- Agent 2 (subagent_type: `krci-general:code-reviewer`): "Review the recent changes for bugs, logic errors, security vulnerabilities, race conditions, and functional correctness."
- Agent 3 (subagent_type: `krci-general:code-reviewer`): "Review the recent changes for project convention violations (check CLAUDE.md), architectural consistency, naming patterns, and import organization."
- Agent 4 (subagent_type: `krci-general:code-reviewer`): "Apply your Comment Hygiene and Fragile State responsibilities to the recent changes. Quote the replacement text for each comment rewrite, and name the source of truth (or argue deletion) for each fragile value."

After all 4 agents complete:

1. Consolidate findings — merge and deduplicate issues, sort by severity
2. Filter to only issues with confidence >= 80
3. Present unified review report to the user
4. Ask the user how to proceed: "Fix all issues now" / "Fix critical only" / "Proceed as-is"
5. Address issues based on user decision
</quality_review>
