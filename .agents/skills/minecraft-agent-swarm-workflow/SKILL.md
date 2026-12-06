---
name: minecraft-agent-swarm-workflow
description: Develop, test, lint, and benchmark the minecraft-agent-swarm multi-agent TypeScript and Python repository (fork of JesseRWeigel/minecraft-agent-swarm). Use when editing swarm bot logic, safety filters, Voyager or generated skills, Mission Control dashboard, Ollama adapters, or Python benchmark runner tests under tools/benchmark/.
---

# Minecraft Agent Swarm Workflow

Develop and maintain `Kizuno18/minecraft-agent-swarm` (fork of `JesseRWeigel/minecraft-agent-swarm`), a 5-bot local-LLM Minecraft swarm built on TypeScript, Mineflayer, Ollama, and a reproducible Python benchmark harness.

## Repository Layout and Remotes

- Default branch: `main` (upstream `JesseRWeigel/minecraft-agent-swarm`).
- Runtime requirements: Node `>=22.13.0 <23` (`package.json` engines), TypeScript 5.7, `tsx`, `tsup`, and optional Python for `neural_server.py` and `tools/benchmark/`.
- Core TypeScript code: `src/` (bot brain, coordination, `src/safety/filter.ts`, `src/skills/` including sandboxed generated skills, dashboard/streaming).
- Skill libraries: `skills/voyager/` and `skills/generated/`, plus helper scripts in `scripts/`.
- Experimental evaluation track: `tools/benchmark/runner.py`, `tools/benchmark/test_runner.py`, fixtures, and qualification docs under `docs/research/` and `docs/benchmark-pilot.md`.

## Core Commands

Install dependencies:

```bash
npm ci
```

Run TypeScript typechecking, linting, formatting checks, and tests:

```bash
npm run typecheck
npm run lint
npm run format:check
npm test
```

Run the generated-skill sandbox qualification suite:

```bash
npm run test:sandbox
```

Build the ESM bundle and copy the generated worker:

```bash
npm run build
```

Run Python benchmark runner unit tests when editing `tools/benchmark/`:

```bash
python3 -m unittest discover -s tools/benchmark -p "test_*.py"
```

## Development Conventions

1. Branch off `main` using `feat/<topic>` or `fix/<topic>` and never push directly to `main`.
2. Preserve the core gameplay principle: bots earn progress in-game without item handouts, teleport rescues, or scripted shortcuts that bypass agent decisions.
3. Keep safety filtering thorough and deterministic; for example, `fix/filter-redact-all-matches` updated `src/safety/filter.ts` so `filterContent` redacts every blocked pattern occurrence rather than only the first match, backed by unit tests in `src/safety/filter.test.ts`.
4. Pair every bug fix in `src/` with a co-located `*.test.ts` test and every benchmark change in `tools/benchmark/` with a `test_*.py` test.
5. Separate experimental benchmark infrastructure claims from model-learning claims when updating `docs/research/` or `docs/benchmark-pilot.md`.
6. Never commit `.env`, `logs/`, or local `unsloth_compiled_cache/` artifacts.

## Pre-PR Verification

Before pushing a branch or opening an upstream PR:

- Run `npm run typecheck && npm run lint && npm run format:check && npm test`.
- Run Python benchmark tests if any file under `tools/benchmark/` changed.
- Verify `git status` shows no untracked logs or environment files.
