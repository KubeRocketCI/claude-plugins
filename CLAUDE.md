# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a Claude Code plugin marketplace (`kuberocketci-plugins`) containing AI agents for KubeRocketCI platform development. Content is markdown with YAML frontmatter, except mods (TypeScript hooks modules with their own tests) and skill scripts (bash, Python, Node). There is no build system.

## Linting and tests

```bash
# Markdown linting (uses .markdownlint.yaml config)
markdownlint '**/*.md'

# Mods: static check of manifest + hooks module, then the plugin's *.test.ts files
claude plugin validate plugins/<name>
claude plugin test plugins/<name>
```

Several rules are intentionally disabled in `.markdownlint.yaml` - do not re-enable them.

## Architecture

The repo is a **marketplace** (`.claude-plugin/marketplace.json`) containing independent plugins under `plugins/`. They split into **dev** plugins (write/review code or config, assume a real codebase), **agnostic** plugins (planning, analysis, testing, writing artifacts — any project), and a **meta** plugin (ecosystem guide).

| Plugin | Components | Kind | Domain |
|--------|-----------|------|--------|
| **krci-help** | agent + command + skill | meta | Ecosystem guide + SDLC framework knowledge |
| **krci-triage** | commands + skill + mod | dev | Jira-driven bug triage: testbed setup, workspace bootstrap, reproduce-fix-verify on a real cluster |
| **krci-architect** | agent + commands + skill | dev | Cross-repo architecture planning |
| **krci-devops** | agent + commands + skills | dev | Tekton pipeline/task/trigger automation, GitLab CI components |
| **krci-godev** | agent + command + skill | dev | Go operator and CRD development |
| **krci-general** | agent + commands | dev (utility) | General utilities (code review, commit message generation) |
| **krci-docs** | agent + skills | dev | KRCI-specific: doc/presentation review, overview video production |
| **krci-release** | skills + references | dev | KRCI release engineering: release map, release branches and release runs, dev-version bumps, edp-tekton dependency alignment, edp-install and add-on pins, RELEASES.md, upgrade guide, docs versioning |
| **krci-ba** | agent + skills | agnostic | Business analysis: requirements, processes, journeys, business rules |
| **krci-product** | agents + skills | agnostic | Product/project lifecycle + go-to-market |
| **krci-qa** | agents + skills + references | agnostic | Manual and automated quality assurance |

## Plugin Component Conventions

Each plugin lives at `plugins/<name>/` and must have `.claude-plugin/plugin.json`.

**Agents** (`agents/*.md`): Frontmatter defines `name`, `description`, `tools`, `model`, `color`. Body is the system prompt.

**Commands** (`commands/*.md`): Frontmatter defines `description`, `argument-hint`, `allowed-tools`. Body contains workflow instructions written FOR Claude (not for the user). Use `$ARGUMENTS` to reference user input. Keep `allowed-tools` minimal.

**Skills** (`skills/<name>/SKILL.md`): Frontmatter defines `name`, `description` (house pattern: see Key Patterns). Body contains lean knowledge. Use `references/` subdirectory for detailed content and `examples/` for code samples.

**Mods** (`hooks/hooks.json` → `modules`, `hooks/register.ts`): TypeScript event handlers that run inside Claude Code (v2.1.287+). Switches and values come from `userConfig` in `plugin.json`, read as `register(on, options)`. `$.state` values are declared in `types/index.d.ts`, named by `types` in `plugin.json`. `$` may only be passed to functions declared at the top level of the module; `claude plugin validate` rejects anything else. Tests live in `tests/*.test.ts`. Default a mod that blocks or rewrites Claude's actions to off, and say in the README and the relevant command or skill how to turn it on.

**Scripts** (`skills/<name>/scripts/`): Standalone bash, Python or Node utilities bundled with the skill that uses them. Reference from `SKILL.md` relative to the skill directory (`scripts/release-map.sh`).

**References** (`references/*.md`): Shared knowledge files that are not auto-discovered components. Used either inside a skill (`skills/<name>/references/`) or at the plugin root when several components consume them (e.g. `krci-release/references/release-sources.md` is read by the `release-train`, `release-docs` and `write-release-notes` skills). Reference plugin-root files from commands, agents and skills via `${CLAUDE_PLUGIN_ROOT}/references/`.

Small, purely procedural skills may be self-contained (no `references/` subdirectory); larger skills should keep a lean SKILL.md and push depth into `references/`.

## Hand-maintained inventories (keep in sync)

Several surfaces describe the marketplace contents by hand and **must be updated together** whenever a plugin's agents/commands/skills/mods change, or a plugin is added/removed:

1. `.claude-plugin/marketplace.json` — registered plugins (name, source, description, keywords)
2. `plugins/krci-help/commands/help.md` — the terse `/krci-help:help` map (human-facing)
3. `plugins/krci-help/skills/krci-sdlc-framework/references/plugin-mapping.md` — the detailed inventory (agent/command/skill handles)
4. this file (`CLAUDE.md`) — the architecture table above (coarse-grained: update only when a plugin is added/removed or gains/loses a whole component type — not on every individual skill or command)
5. `README.md` — plugin count badge, install command, plugin table; `plugins/<name>/README.md` — that plugin's own components

## Key Patterns

- Commands collect missing input and decisions via `AskUserQuestion`; multi-phase commands stop at explicit user checkpoints. Single-pass commands run without asking
- krci-architect follows a **consultative pattern**: present options, never auto-decide, stop at checkpoints
- Agent descriptions state the categories of intent the agent handles, plus, where another agent overlaps, which one to use instead. No `<example>`/`<commentary>` dialogue blocks — they ride in every request and generalize worse than the intent statement
- Skills use progressive disclosure: lean SKILL.md pointing to detailed `references/` files
- Agents use `model: inherit` — except `krci-general`'s `code-reviewer`, which deliberately pins `model: sonnet` so reviews run on a consistent, cost-appropriate model. Don't switch it to `inherit` without reason.
- Skill descriptions follow the house pattern: third person, opening with "This skill should be used when…", the categories of work the skill covers plus the API symbols and identifiers a user would actually type (`EventListener`, `TriggerBinding`, `golangci-lint`), and a closing "for X, defer to Y" negative scope. Do not list near-synonymous phrasings of the same request — descriptions ride in every request, and a phrase list generalizes worse than the intent statement
- Keep `CLAUDE.md` free of dynamic data (plugin versions, exact component counts) — that lives in `plugin.json` and the filesystem; mirroring it here only invites drift
- Changing any of a plugin's files requires a `version` bump in that plugin's `.claude-plugin/plugin.json` — CI (`check-plugin-version.yml`) enforces that the version *increases* per changed plugin (it does not mandate a specific level). Pick the level per semver: PATCH = fixes/typos, MINOR = new commands/skills/agents or behavior changes, MAJOR = breaking interface/structure changes
- All plugins use Apache-2.0 license, author "KubeRocketCI Team"

## Plugin Cache

Plugins install from the marketplace source (GitHub `KubeRocketCI/claude-plugins`) into `~/.claude/plugins/cache/kuberocketci-plugins/`. Uncommitted and unpushed edits do not reach the cache.

- Test local edits: `claude --plugin-dir plugins/<name>` (this session only; `--plugin-dir plugins` loads all).
- After a push: `claude plugin marketplace update kuberocketci-plugins`, then `claude plugin update <name>@kuberocketci-plugins`, then restart Claude Code.
