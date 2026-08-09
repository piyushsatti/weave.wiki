# One source, one release, one folder per harness

> **Status:** accepted 2026-08-09, decided by Pi · **Built:** yes · Extends [Foundry holds no plugins](D1-Foundry-holds-no-plugins), which decided what Foundry is. This decides what it emits

## The decision

Foundry emits one folder per harness named under `targets`, from one source, in one build. It adopts **Agent Plugins 1.0.0** for the package shape and **Agent Skills** for the skill file, rather than inventing a neutral form. A plugin that names no harness builds exactly what it built before this decision, byte for byte, in the same path.

## Why

The standard covers less than its name suggests, and that is what decides the architecture.

Agent Plugins 1.0.0 standardises exactly two component types: skills and MCP servers. Its own text says commands, hooks, agents, rules and LSP servers "remain too client-specific for a stable portable contract and are outside the v1 format." So agents, commands and hooks are Foundry's own invention, and this says so plainly rather than implying a standard exists.

Its published compatible-client list names Codex, Cursor, GitHub Copilot, VS Code, Kiro and ChatGPT. **Claude Code is not on it**, and reads its own manifest at its own path.

Two facts follow, and they are the whole architecture:

1. There is exactly one artifact that reaches every harness surveyed: a directory holding a `SKILL.md`.
2. **No single folder can serve every harness**, because the portable package and the GitHub Copilot package both claim a root `plugin.json` under different schemas, distinguished only by their `$schema` value.

## What it forecloses

| No longer possible | Because |
|---|---|
| One universal output folder | Two package shapes claim the same root filename with incompatible schemas |
| Cross-compiling a hook into each harness's event vocabulary | Five vocabularies of 31, about 20, 11, 11 and 8 events, with a four-moment intersection. A hook that silently does not fire is a false security claim |
| One repository per harness, or one branch per harness | A pin is the fingerprint of a source checkout and there is one source checkout. Branches are moving targets, already refused |
| `AGENTS.md` as the neutral form | No schema, no frontmatter, no validator, and it cannot ship inside an installable package on any surveyed harness |
| A harness-specific key inside a skill, an agent or a command | Everything per-harness lives in the manifest, which never ships, so a `SKILL.md` survives being copied out by hand |
| A per-harness override block at the kind level | Two harnesses in one `targets` line carrying visibly different surfaces is opacity a reader cannot see through |
| A grouping directory under `skills/` | Agent Plugins and Gemini CLI read one level; Claude Code, Pi and OpenCode recurse. It would ship intact on part of the list and hide every skill under it on the rest |
| A build deciding on its own to drop something | A declared kind a harness cannot represent stops the build, or the loss was pre-authorised and is recorded. There is no third outcome |

## Consequences

- **The build tool splits in two.** An assemble half that knows about no harness, and an emit half that knows about exactly one. Adding a harness is one module and one registry line.
- **The `$schema` value is pinned to the 1.0.0 constant.** A client hard-fails on any other version rather than falling back, so a specification revision is a Foundry second-number bump, not a silent follow.
- The Claude Code emitter started as an extraction whose output was byte for byte what came before it. Every shipped fingerprint was measured on those bytes, and one changed byte invalidates every pin written against one, silently, on a machine Foundry cannot see.
- That folder has moved twice since, both before 0.1.0: once when the neutral MCP and hook files started being translated into the ones Claude Code actually reads, and once when placeholder dot files stopped shipping. Both were fixing silent drops.
- A hook rule's `run` is a path to a file inside the plugin, never a shell line, so the build can check at build time that the hook has something to run.
- Several folders sit inside one release under one version number. One tag, one resolution answer, each folder independently installable.
