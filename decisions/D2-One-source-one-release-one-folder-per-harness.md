# One source, one release, one folder per harness

What one build emits, and which published standards it adopts rather than reinvents, is settled here.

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
| A credential published in a release asset | A value inside `env` is always a `${VAR}` placeholder, never the value itself |
| A build failing in a stranger's CI because Foundry grew a dependency | The build imports nothing beyond pyyaml. No JSON Schema library is installed anywhere in the repository, and the one check that reads a published schema is a CI check under `.github/checks/`, never anything under `scripts/` |

## Consequences

- **The build tool splits in two.** An assemble half, and an emit half that knows about exactly one harness. The assemble half asks no harness what it can carry, though it does read the names in `targets` once, to refuse a hook rule reserved for a harness the plugin does not build. Adding a harness is one module, one registry line, and one row in the checks table, as [Emitters](Emitters) sets out.
- **The `$schema` value is pinned to the 1.0.0 constant.** A client hard-fails on any other version rather than falling back, so a specification revision is a Foundry second-number bump, not a silent follow.
- The Claude Code emitter started as an extraction whose output was byte for byte what came before it. Every shipped fingerprint was measured on those bytes, and one changed byte invalidates every pin written against one, silently, on a machine Foundry cannot see.
- That folder has moved twice since, both before 0.1.0: once when the neutral MCP and hook files started being translated into the ones Claude Code actually reads, and once when placeholder dot files stopped shipping. Both were fixing silent drops.
- A hook rule's `run` is a path to a file inside the plugin, never a shell line, so the build can check at build time that the hook has something to run.
- **The schema check lives in Foundry's own CI and never in `scripts/`.** It is `conformance` under `.github/checks/`, and it fetches the published Agent Plugins 1.0.0 schema at run time rather than vendoring a copy, because a vendored copy keeps agreeing with itself while the published one moves, and a failed fetch fails the job because red means the manifest is unproven. `scripts/` is barred because the build runs in strangers' CI and may import nothing a plugin author did not install, and the rule suite under `tests/` is not the place either: no JSON Schema library is installed anywhere in the repository, and nothing under `tests/` reads a schema or reaches the network. So that one file hand-implements the keywords the fetched schema uses and stops the job on a keyword it does not implement, and the emitters hand-code the constraints they have to satisfy anyway to emit valid output.
- Several folders sit inside one release under one version number. One tag, one resolution answer, each folder independently installable.

## A secret inside `env` is the one loss nothing can take back

A value inside `env` is always a `${VAR}` placeholder, and the build never writes the credential itself beside the name.
**A credential published in a release asset cannot be recalled.** Every other loss on this page is undone by rebuilding, but a release asset is downloaded, mirrored and cached by strangers Foundry cannot enumerate, so a secret that ships is a secret rotated rather than a secret retrieved.
Nothing in the build checks this. It is a rule the plugin author holds, and it is written here because it is written nowhere else.

## Still open

Seven questions were open when this was accepted, and all seven still are. Four are the same shape: a harness whose behaviour was read from its documentation and never from its loader.

| # | Open question | Who decides |
|---|---|---|
| 1 | Which per-harness event each neutral hook moment maps to. Closed for Claude Code, where every moment maps to exactly one event, and open for every other harness. Hooks ship on Claude Code alone until the others are read | Pi |
| 2 | Whether OpenCode's own command format can be emitted. Its documentation calls the `template` frontmatter key required on one line and says the body becomes the template on the next | Pi |
| 3 | Every capability declared by the `skills_tree` and `instructions` emitters was read from documentation, not from loader source. Foundry's own rule is that code beats prose, and expect the OpenCode command answer to move once the source is read | Pi |
| 4 | Whether the loose-file layout emitted for the Pi harness is what that harness actually reads. It is not installed on the machine that built this and publishes no manifest schema | Pi |
| 5 | Whether a release should carry an asset name per folder. `write_release` in `build` names the target, the fingerprint and the drops, and a zip name is CI's to make | Pi |
| 6 | Whether a harness override block belongs in the manifest. [Six hook moments](D3-Six-hook-moments-and-a-waiver-on-the-rule) admitted one at the grain of a single rule and left the kind-level question exactly where it was: a harness needing a field the neutral form lacks is still a refusal | Pi |
| 7 | Whether Foundry publishes a list of harnesses anywhere public. A list of harnesses is not a list of consumers, but the distinction has to be written down before somebody reads the target table as an endorsement | Pi |
