---
title: Droid-First Development
description: Umpire ships installable Agent Skills and llms.txt so AI coding assistants model rules cleanly from the start.
---

Most libraries document their API for humans and hope an AI assistant guesses the integration right. Umpire ships installable [Agent Skills](https://agentskills.io/) alongside the docs. Your coding assistant gets the mental model, `.umpire.json` spec, and runtime idioms before writing a line of code.

The docs are for you. The skills are for your copilot.

## Install the official skills

Install from [`umpire-tools/umpire-skills`](https://github.com/umpire-tools/umpire-skills) with the Skills CLI:

```bash
# Pick interactively across all Umpire skills
npx skills add umpire-tools/umpire-skills

# Core spec, modeling patterns, and debugging (recommended for every Umpire repo)
npx skills add umpire-tools/umpire-skills@umpire

# Add your language runtime skill
npx skills add umpire-tools/umpire-skills@umpire-ts
npx skills add umpire-tools/umpire-skills@umpire-go
npx skills add umpire-tools/umpire-skills@umpire-rust
npx skills add umpire-tools/umpire-skills@umpire-py
npx skills add umpire-tools/umpire-skills@umpire-blood
```

Pass `-g` to install globally, or copy any skill directory from `umpire-tools/umpire-skills/skills/` directly into `.agents/skills/` or `.claude/skills/`.

## Available skills

| Skill | What it teaches |
| --- | --- |
| `umpire` | Core mental model, `requires` vs `required`, `fairWhen` (foul), modeling patterns, `.umpire.json` v1.2, Composition Profile v1, and `challenge()` / `scorecard()` debugging |
| `umpire-ts` | `@umpire/core` and all TypeScript/JavaScript UI, store, validation, Drizzle, JSON, testing, and tooling adapters |
| `umpire-go` | `umpire-go` (live runtime) and `umpire-go-gen` (ahead-of-time typed codegen and Composition Profiles) |
| `umpire-rust` | `umpire-core` (`umpire` crate) live runtime evaluator and `serde_json::Map` conventions |
| `umpire-py` | `umpire-py` dataclasses, `snake_case` rules, sync/async condition providers, and JSON loading |
| `umpire-blood` | `umpire-blood` (live runtime) and `umpire-blood-gen` (typed Blood codegen and Composition Profiles) |

Pair the core `umpire` skill with your language skill. `umpire` owns the cross-language mental model and spec rules; the language skill covers SDK APIs and runtime caveats.

## What the skills prevent

Without Umpire skills loaded, an AI assistant writing integration code commonly:

1. Treats Umpire like a pass/fail validator instead of an availability engine whose output the host interprets (hide, disable, hard-fail, or warn-and-drop)
2. Assumes `requires()` makes a field `required` for write checks instead of setting `required: true` on the `FieldDef`
3. Invents new spec extensions when `conditions`, `fairWhen`, `contains`, or Composition Profile v1 already solve the case
4. Mirrors `check()` into React `useState` / `useEffect`, calls `play()` on every render, or spreads a `@umpire/signals` proxy

## Site-level context (`llms.txt`)

Umpire also publishes [`/llms.txt`](/llms.txt) following the [`llms.txt` convention](https://llmstxt.org/). This short Markdown index points site-browsing agents at the skills repo, concepts, API reference, adapters, examples, and source repositories.

## Why skills instead of bundled package rules

Earlier releases bundled `.claude/rules/` files inside each `@umpire/*` npm package alongside `AGENTS.md`. Coding agents rarely auto-discover rule files buried inside `node_modules/` or Go, Cargo, and Python caches. Cross-language `.umpire.json` modeling guidance also does not belong inside a single JS package.

Dedicated installable skills live in one repository and load reliably across Claude Code, Codex, OpenCode, Cursor, and Gemini. Progressive disclosure (`SKILL.md` plus `references/`) keeps context tight. Each `@umpire/*` package still keeps a short `AGENTS.md` for repo contributors and fallback discovery.

## For contributors

In this repository, root `AGENTS.md` is the canonical contributor instruction file. `CLAUDE.md` and `.cursor/rules/umpire.md` stay symlinked to it:

```text
AGENTS.md               ← canonical contributor source
CLAUDE.md               → symlink to AGENTS.md
.cursor/rules/umpire.md → symlink to AGENTS.md
```
