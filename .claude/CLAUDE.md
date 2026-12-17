# denniscalazans-plugins

A Claude Code plugin marketplace containing personal skills and agents.

## Public repository: what never goes in

This repository is public: it is a Claude Code marketplace. Everything committed here, including history, branches and pull request pages, can be read by anyone.

Never commit personal material:

- conversation records, transcripts, decisions or quotes of the maintainer;
- answers, measurements or notes from the maintainer's own reading or listening;
- names of the maintainer's employer, colleagues or family, and private links (artifacts, flows, documents);
- copies of private project instructions, playbooks or personal knowledge bases;
- working folders of an investigation (guides, handoffs, proposals, experiment logs and answers).

Research stays, written impersonally: studies checked at the source, sources, standards, and evidence maps go in `plugins/<plugin>/references/pesquisa/` or inside the skill. What the skills need goes inside the skill: rules, tests, evals, golden examples. Working records stay in private storage outside this repository.

Everything inside `plugins/<plugin>/` ships to every machine that installs the plugin. Installed copies change only when the version changes.

So removing a file that already went out in a release always cuts a new version: merge without `[skip ci]`, or bump the version by hand. Otherwise every installed copy keeps the file.

Only housekeeping that removes nothing already released (wording in tests or references, moves of unreleased files) is merged with `[skip ci]` in the merge commit title, so the Version Release workflow does not run.

## Architecture

The repo is a **marketplace** — a registry of **plugins**, each containing **skills** and/or **agents**.

```
.claude-plugin/marketplace.json   ← marketplace manifest (lists all plugins)
plugins/<name>/
  .claude-plugin/plugin.json      ← plugin manifest
  skills/<dir>/SKILL.md           ← skill (slash command: /name:dir)
  agents/<agent>.md               ← agent definition
```

**Slash command mapping:** the plugin name and skill directory name form the command.

`plugins/forge/skills/start/` → `/forge:start`.

## Development Commands

**Run all tests:**

```bash
npm test
```

**Check every plugin against the current Claude Code rules:**

```bash
npm run validate
```

It needs the `claude` command. It fails on any warning, and on a missing README or license.

**Measure a skill before and after a change:**

```bash
claude plugin eval plugins/dc --ablation none --runs 2 --no-publish --case "clear-read-*"
```

Each run is a real Claude session on your own account.

**Run versioning script tests only:**

```bash
npm run test:scripts
```

**Install a plugin locally:**

```bash
/plugin install <name>@denniscalazans-plugins
```

## Current Plugins

| Plugin | Description | Skills | Agents |
|--------|-------------|--------|--------|
| `dc` | Brain round trip: decode messy input, stress-test plans, distill insights, write clean markdown | `brief`, `grill`, `distill`, `writing`, `plain-language`, `clear-read`, `clear-listen` | `strategic-thinking-partner` |
| `forge` | Codebase support: task lifecycle, investigation, adversarial implementation pipeline | `start`, `investigate`, `implement`, `finish` | `forge-investigator`, `forge-challenger`, `forge-planner`, `forge-generator`, `forge-evaluator` |
| `integrations` | External service connectors | `figma-api`, `op` | — |
| `code-quality` | SonarQube-driven code quality workflows via MCP | `sonar-status`, `sonar-issues`, `sonar-fix`, `sonar-verify`, `sonar-triage`, `sonar-rule`, `sonar-setup`, `sonar-env` | `code-quality-agent` |
| `browser` | Unified browser automation: agent-browser exploration + Playwright recording on shared Chrome | `login`, `explore`, `run-flows` | `recorder`, `playwright-healer` |
| `cli` | Teach Claude any CLI tool and convert that knowledge into reusable, version-aware skills | `learn-a-cli`, `cli-as-skill` | — |

## Versioning

Each plugin is versioned independently.
Version source of truth: each plugin's `.claude-plugin/plugin.json`.


**Tag convention:** `<plugin>-v<version>` (e.g. `dc-v2.0.5`, `code-quality-v1.0.1`).
Old `v*` tags are kept as historical artifacts.


**Automatic patch bumps:**
- PR merged to main -> auto-bumps patch if tag exists, creates git tag `<plugin>-v<version>` + GitHub Release


**Manual major/minor bumps:**

```bash
npx tsx scripts/bump-version.ts --version 2.0.0 --plugin dc
npx tsx scripts/bump-version.ts --version 1.1.0 --plugin code-quality
npx tsx scripts/bump-version.ts --version 3.0.0   # defaults to dc
```

---

# Marketplace Contribution Guide

## Skill Placement

| Scope | Plugin | When to use |
|-------|--------|-------------|
| General-purpose | `dc` | Portable across any project: git workflow, distillation, video recording, markdown conventions |
| New plugin | `plugins/<name>/` | A distinct domain that doesn't fit `dc` (e.g. a "devops" plugin for CI/CD skills) |

When creating or migrating a skill, present the recommendation before placing it:

```
Skill placement: I recommend [plugin] because [reason].
```

Ask before placing the skill if the placement is ambiguous.

## When to Create a New Plugin

Create a new plugin (instead of adding to `dc`) when ALL three criteria are met:

1. **Domain boundary** -- the skills serve a distinct domain not covered by existing plugins
2. **No keyword overlap** -- the skills' trigger keywords don't overlap with existing plugin skills
3. **Multiple future skills** -- you can envision at least 2-3 skills living in this domain

## Directory Structure

```
plugins/<plugin-name>/
  .claude-plugin/
    plugin.json            # Plugin manifest (name, description, version, keywords)
  skills/
    <skill-dir>/
      SKILL.md             # Skill definition (frontmatter + body)
      references/          # Optional: reference files the skill reads
      scripts/             # Optional: executable scripts bundled with the skill
  agents/
    <agent-name>.md        # Agent definition (frontmatter + system prompt)
```

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Plugin directory | lowercase, short noun | `dc`, `ak`, `devops` |
| Skill directory | lowercase-kebab, short slug | `reset/`, `record/`, `ds-sync-keys/` |
| Skill file | `SKILL.md` (always) | `skills/reset/SKILL.md` |
| Agent file | `<agent-name>.md` | `agents/strategic-thinking-partner.md` |
| Reference files | descriptive filename | `references/recording-template.ts` |
| Script files | descriptive filename | `scripts/collect.ts` |

## Slash Command Mapping

The **directory name** becomes the slash command suffix.

`/plugin-name:directory-name` -- e.g. `plugins/forge/skills/start/` becomes `/forge:start`.

Choose directory names that are short and memorable.

## Skill Frontmatter

```yaml
---
name: <short-name>
description: >
  Use when [triggering conditions].
  Also use when [secondary triggers].
  Triggers: "keyword1", "keyword2", "keyword3".
---
```

Field rules:

- **name** is the same as the directory name, because `name` sets the last part of the command
- **description** stays under 1024 characters, the limit of the Agent Skills standard. Claude Code cuts the listing at 1536
- The description is in the context of every session, so keep it short and put the main use first
- Two skills never share a trigger phrase, because Claude then picks one at random
- **description** starts with "Use when..." -- triggering conditions only, not workflow summary
- Third person, technology-agnostic language
- Include symptom keywords for discoverability
- Optional: `allowed-tools`, `argument-hint`
- A file at the plugin root is `${CLAUDE_PLUGIN_ROOT}/references/x.md`. A file of the skill is `references/x.md`
- Keep `SKILL.md` under 500 lines, and the essential rules in its first 5,000 tokens. After Claude Code summarizes a long conversation, only that part of the skill comes back

## Agent Frontmatter

```yaml
---
name: <agent-name>
description: <CSO description with examples>
tools: <comma-separated tool list>
model: <opus|sonnet|haiku>
color: <pink|blue|green|orange|purple>
---
```

## Description Rules (CSO Format)

- Start with "Use when..." or "Use this agent when..."
- Describe **triggering conditions**, not workflow steps
- Include concrete keyword triggers
- Keep the description of an agent under about 600 characters, and put the `<example>` blocks in the body. The description is in the context of every session, and the body loads only when the agent runs
- An agent cannot use `AskUserQuestion`. List `Agent` in `tools` when it starts another agent. A `tools` list also removes the MCP tools, so use `disallowedTools` when the agent needs them
- No workflow summaries in the description -- that belongs in the body

## Skill Body Structure

1. **Title** -- `# Skill Name`
2. **Overview** -- 1-2 sentences explaining what the skill does
3. **Process** -- Step-by-step instructions Claude follows when the skill is invoked
4. **Examples** -- Concrete examples where relevant
5. **Common Mistakes** -- Table of don't/do pairs (optional but recommended)

## Adding a New Plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json`:

```json
{
  "name": "<name>",
  "description": "<one-line description>",
  "version": "1.0.0",
  "author": { "name": "Dennis Calazans" },
  "homepage": "https://github.com/denniscalazans/denniscalazans-plugins/tree/main/plugins/<name>",
  "repository": "https://github.com/denniscalazans/denniscalazans-plugins",
  "license": "MIT",
  "keywords": ["keyword1", "keyword2"]
}
```

2. Register in `.claude-plugin/marketplace.json` by adding an entry to the `plugins` array:

```json
{
  "name": "<name>",
  "description": "<one-line description>",
  "source": "./plugins/<name>",
  "category": "productivity"
}
```

3. Create skills under `plugins/<name>/skills/<skill-dir>/SKILL.md`.

4. Write `plugins/<name>/README.md`: what it is for, the commands with an example, what it needs, and what its hooks do.

5. Run `npm test` and `npm run validate`.

6. Commit and install:

```bash
git add -A && git commit -m "Add <name> plugin with <skill> skill"
/plugin install <name>@denniscalazans-plugins
```
