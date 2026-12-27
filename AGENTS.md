# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this is

This is `three-ws` 2.1.0, a Cursor plugin. The whole three.ws 3D suite for Cursor: generate models, avatars, CAD parts, materials and scenes; retexture, remesh, segment, rig and animate them; render, inspect, print-check and export to AR or OpenUSD; and search a free asset catalog.

## Source of truth

This repository is exported from the three.ws monorepo ([nirholas/three.ws](https://github.com/nirholas/three.ws), folder `integrations/cursor/three-ws`) by `scripts/export-plugin-repo.mjs`. Make changes there, then re-export. An edit made only here is overwritten by the next export. The export writes `CHANGELOG.md`, and writes `AGENTS.md` and `SECURITY.md` when the folder has none of its own.

Every skill here is a byte-identical copy of the shared skill pack in `.agents/skills/` of the monorepo (a copy may leave out a skill's scripts). Edit the pack, then copy it in; the monorepo's tests fail on drift.

## Layout

| Path | What it is |
|---|---|
| `.cursor-plugin/` | the plugin manifest |
| `AGENTS.md` | this file |
| `CHANGELOG.md` | generated from the three.ws git history of the plugin folder |
| `LICENSE` | the license |
| `README.md` | what users read: install, tools, disclosures |
| `REVIEWING.md` | the marketplace reviewer test plan |
| `SECURITY.md` | how to report a vulnerability |
| `assets/` | logo and screenshots |
| `commands/` | slash commands |
| `evals/` | review cases: prompts that should use the plugin and near misses that must not |
| `llms.txt` | an index of this repository for AI agents |
| `mcp.json` | the MCP server configuration |
| `rules/` | rules the client attaches when their description matches the task |
| `skills/` | agent skills, one folder per skill, each with a SKILL.md |

## Validate

From the root of the monorepo:

```sh
node scripts/validate-cursor-plugin.mjs integrations/cursor/three-ws
node scripts/export-plugin-repo.mjs --src integrations/cursor/three-ws --out <dir>   # validates, then exports one reproducible commit
```

## Rules

- Bump `version` in `.cursor-plugin/plugin.json` for every release, and tag the release `v<version>`.
- The MCP server URL is the hosted three.ws studio. Never point it anywhere else, and never commit a key or token.
