---
description: Guided workflow for planning KubeRocketCI feature implementation across multiple repositories
argument-hint: [feature-description]
allowed-tools: [Bash, WebSearch, WebFetch, Skill, Task, AskUserQuestion]
---

Plan a feature implementation for the KubeRocketCI platform using a structured 6-phase workflow.

At every **CHECKPOINT**, use AskUserQuestion, STOP, and wait for the user's answer. Do not spawn implementation agents until the user approves the plan. This workflow produces a plan; the user decides whether it gets built.

## Feature to Plan

Feature: $ARGUMENTS

## Phase 1: Discovery

1. Load the krci-architecture skill using the Skill tool
2. Create task list with all 6 phases
3. If feature unclear, ask user for: what problem they're solving, who will use it, key requirements, any constraints
4. **CHECKPOINT**: Summarize the feature and confirm the understanding is correct

## Phase 2: Research & Codebase Exploration

1. Resolve the prerequisites per the krci-architecture skill's "Mandatory Prerequisites", including its stops. Then read `sources/CLAUDE.md` for the component map, determine which repos are relevant, and clone missing ones with `./bootstrap.sh <name>`.
2. **CHECKPOINT**: Confirm the selected repositories are the right scope
3. Launch 2-3 agents **in parallel** using the Agent tool. Each agent should explore a different aspect of the codebase relevant to the feature: the portal (component architecture, tRPC API, UI patterns), the CI pipelines (pipeline/task patterns, Helm chart structure, naming), the operators (CRDs, reconciliation, API types), or external research with WebSearch. Ask each agent to include a list of 5-10 key files to read.
4. Once agents return, read all key files identified by agents
5. **CHECKPOINT**: Present the findings — similar features (with file:line references), existing patterns, integration points, research findings — and ask if anything needs further investigation

## Phase 3: Component Identification

1. Determine which repositories need changes and what kind (new components vs modifications)
2. For each affected repository, identify specific components, integration points, and dependencies
3. Map data flow between components: API contracts, state management, event flows

## Phase 4: Architecture Design

1. Identify 2-3 viable implementation approaches, each with: description, pros/cons, complexity (low/medium/high), risks, KRCI architecture alignment
2. **CHECKPOINT**: Present a brief summary of each approach, trade-offs comparison, **your recommendation with reasoning**, concrete implementation differences. The user selects the approach
3. Based on selected approach, create detailed phased implementation plan
4. Identify critical considerations: security (DevSecOps), performance, backward compatibility, testing
5. If a risky assumption can be proven by running it, offer empirical validation on the try-kuberocketci testbed (see the krci-architecture skill's "Empirical Validation on the Testbed") before locking the plan
6. **CHECKPOINT**: Present the complete plan for user approval

## Phase 5: Agent Delegation (Optional)

1. **CHECKPOINT**: Ask user whether to delegate to agents and start implementation, save the plan for later, or revise the plan
2. **If implement now**: Launch appropriate agents **in parallel** via Agent tool. Provide each agent with clear context from the architecture design: what to implement, which files to modify/create, the similar code to follow (file:line), integration points with other components.
   - **general-purpose**, reading `krci-portal/CLAUDE.md` first: portal
   - **krci-devops**: Tekton pipelines, tasks, triggers, Helm charts
   - **krci-godev**: Kubernetes operators, CRDs, controllers, Go code

   Once agents return, consolidate results and verify integration points between components
3. **If save plan**: Present the complete plan in a shareable format
4. **If revise**: Return to the appropriate phase based on feedback

## Phase 6: Summary

1. Mark all tasks complete
2. Summarize: what was planned/built, key decisions made, files modified, suggested next steps
