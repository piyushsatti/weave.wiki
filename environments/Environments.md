# Skills travel everywhere, MCP travels widely, and the rest land in one or two places each

What every environment installs, what it can carry, and which of the six folders Foundry writes actually reaches it.

> **Status:** stable · **Claims checked 2026-08-09**, against official documentation only

## Verdict

- **Skills are the only kind that travels everywhere.** A directory holding `SKILL.md` is the one artifact every environment on this list carries. **MCP servers travel widely rather than everywhere**: three environments have no plugin slot for one, because [OpenCode](OpenCode) and [Windsurf](Windsurf)'s Cascade read MCP from the user's own configuration and [Pi](Pi) has no MCP surface at all. The kinds matrix is a partition, not a superset chain: rules, hooks, commands, subagents, language servers and themes each land in one or two environments and nowhere else.
- **Claude Code is the one environment that is not an Agent Plugins client**, and it is also the only one carrying every kind Foundry models. [Claude Code](Claude-Code) has both facts and what follows from them.
- **One line in a manifest decides whether four kinds survive.** Which line it is, and which four, is on [Copilot and VS Code](Copilot).
- **Every host's answer to something it cannot parse is to load the rest and say nothing.** A build can be green, an install can succeed, and the user receives a fraction of the plugin with no error anywhere. This is documented, conformant behaviour, not a bug.
- **One environment builds at install, and it is worse than build-at-install.** [OpenCode](OpenCode) runs an install step at every startup, not once.
- **This page is perishable.** Three of the nine environments changed format during the two days the survey took.

## The patterns this instantiates

| Pattern | Verdict | One line |
|---|---|---|
| Silent degradation on unknown input | use | Every host does it, and Agent Plugins conformance *requires* clients to ignore unsupported component types |
| A per-target capability matrix owned by the build tool | use | The only place a refusal can happen, because no host will refuse at install |
| A portable package format | partial | It covers two kinds of nine, and its largest potential client does not implement it |
| A package registry with versions and dependency resolution | absent | No environment has a dependency graph. `version` is a plain string nobody resolves |
| Signing, checksums, provenance | absent | Nothing in the landscape lets a consumer verify origin |
| Documented behaviour on a name collision | absent | Not one of the nine documents what happens when two extensions provide the same name |

## What Foundry emits, and who reads it

| Folder Foundry writes | Reaches | Page |
|---|---|---|
| `claude-code` | Claude Code, and any client reading a Claude-style catalog | [Claude Code](Claude-Code) |
| `agent-plugins` | VS Code, Cursor, GitHub Copilot, ChatGPT, Kiro | [Agent Plugins](Agent-Plugins) |
| `codex` | Codex, with its vendor manifest alongside the portable one | [Codex](Codex) |
| `opencode` | OpenCode, by hand | [OpenCode](OpenCode) |
| `pi` | Pi, by hand | [Pi](Pi) |
| `instructions` | Any repository whose agent reads `AGENTS.md`, `CLAUDE.md` or `GEMINI.md` | [Instruction files](Instruction-files) |

**Three of those are not installs.** OpenCode and Pi folders are loose files a person copies by hand. The instruction files go into a repository somebody else owns and are never updated again. Nothing in a plugin's README should describe any of the three as installable.

## How each one installs

| Environment | How you install | Catalog | Builds at install | May the entry point elsewhere |
|---|---|---|---|---|
| [Claude Code](Claude-Code) | `/plugin marketplace add`, then `/plugin install` | `.claude-plugin/marketplace.json` | No | Yes: github, url, git-subdir, local, npm, archive |
| [Codex](Codex) | `codex plugin marketplace add`, then `codex plugin add` | `.agents/plugins/marketplace.json`, mandatory | No. Copies into a versioned cache, no lifecycle scripts | Yes: local, url, git-subdir, npm, with ref or sha |
| [Cursor](Cursor) | Customize panel, a git URL, or a local plugins directory | `.cursor-plugin/marketplace.json` at repo root, plus a hosted store | No | No. Every documented source is an in-repo relative path |
| [Copilot and VS Code](Copilot) | Extensions view, Install From Source, or `copilot plugin install` | `marketplace.json` at four accepted paths | No | Yes: github or url source objects, with ref and sha |
| [Kiro](Kiro) | Powers panel: a GitHub URL, a local folder, or the registry | Hosted. No catalog file format documented | No | No documented route |
| [Gemini CLI](Gemini) | `gemini extensions install <git URL or path>`, optional `--ref` | Hosted index, explore UI off by default | Not stated in either direction | Not applicable. The catalog indexes repositories |
| [OpenCode](OpenCode) | `opencode plugin <npm module>`, or copy files in | None. A hand-written documentation table | **Yes**, at every startup | Not applicable |
| [Windsurf](Windsurf) | Copy files into `.windsurf/`, or `devin plugins install` | A meta-plugin manifest, for the Devin route only | No | Yes for the Devin route: github, url, git-subdir |
| [Pi](Pi) | Copy files in | None | No | Not applicable |

## All eleven pages read the same way, and every one of them sits on a table above

Coverage is the test: no page in this folder is reachable only from the sidebar. What holds across all eleven:

| Rule | Detail |
|---|---|
| Every page answers the same eight questions in the same order | Compare two environments by reading down one page and then down the other, never by reconstructing a column from six tables. The order is fixed by the [page contract](Page-contract) |
| Every page states the date its claims were checked | This ecosystem moved format three times inside the two days the survey took. A claim on these pages with no check date is a defect, not a detail |
| An honest answer is allowed to be that the thing does not exist | Several of the eight answers on [Agent Plugins](Agent-Plugins) and [Instruction files](Instruction-files) are "none, and there could not be one". Dropping the question instead is what makes two pages uncomparable |
| A page is cited by the environment's name, as a bare basename | `[Kiro](Kiro)`. The wiki namespace is flat, so a path or a `.md` extension is a broken link |
| Two of the eleven are not harnesses | [Agent Plugins](Agent-Plugins) is a file format with no install route, and [Instruction files](Instruction-files) are copied into a repository somebody else owns. Both take the shape anyway, because both are destinations for built content |

**This is a list of destinations, not a list of anyone using them.** A page here says a folder can be written and read, and nothing about who has adopted it. Foundry keeps no list of consumers.

## What is genuinely common, and nothing more is safe to assume

| Common fact | Holds in |
|---|---|
| A skill is a directory holding `SKILL.md` with YAML frontmatter carrying `name` and `description` | All nine |
| The skill directory name equals the frontmatter name | Stated by four, contradicted nowhere |
| Component names are lowercase kebab-case, and the name is the namespace | All |
| Installing from a local folder is possible | All, including the two with no install command |
| A git repository is the remote transport | All except OpenCode, whose only real install is npm |
| The committed tree is the artifact. The source is never compiled | All except OpenCode |
| MCP servers are a JSON object keyed by server name | Every environment that carries MCP at all |
| `version` is a plain string, and no environment resolves anything from it | All. None has a dependency graph |

## Where they diverge past reconciling

| Divergence | One side | The other |
|---|---|---|
| Manifest path | Root `plugin.json` for Agent Plugins, Kiro, Copilot legacy | Five other dot-directories and one bare filename. Six locations, no overlap |
| Manifest schema | Agent Plugins requires a fixed `$schema` constant and permits ten top-level keys | Cursor's schema is also closed and has no `$schema` property at all. Codex and Cursor both need pointer fields the portable schema forbids |
| MCP configuration file | `mcp.json` at the plugin root for Agent Plugins, Cursor, Kiro | `.mcp.json` with a dot for Codex and Copilot legacy. Inside the manifest for Gemini. User config only, with no plugin slot, for OpenCode and Windsurf Cascade. No MCP surface at all for Pi |
| Path placeholders in MCP config | Agent Plugins expands two tokens, and only in args, env values and cwd | Gemini requires a different token plus a separator token. Cursor requires declared variables and says its syntax is not shell substitution. Mutually unreadable |
| Kinds a bundle may carry | Gemini carries eight | Agent Plugins carries two. Kiro three, Codex three |
| Rebuild side effects | Codex records hook trust against a content hash, so any rebuild touching a hook re-arms the review gate and the hook stops firing | No other environment ties trust to content |

## Where a built folder has to live

Because almost nothing builds at install, **the published thing is the finished folder and the source repository is not what anyone installs.**

| Constraint | Detail |
|---|---|
| At least one target's folder must be the repository root | Gemini, Kiro, Cursor's git-URL route and VS Code's Install From Source all read the root. Everything else accepts a subdirectory |
| Release archives are the escape hatch for root-only environments | Gemini accepts an archive whose root holds the manifest, with a mandated asset filename grammar, so one repository can ship several root-shaped artifacts |
| A catalog is a second artifact, and mandatory for one environment | Codex cannot install without one. Three others need one only for pinning |
| The catalog carries fields the plugin does not | Installation and authentication policy for Codex, an owner object for Cursor, the pin for everyone who supports pinning. None belongs in a neutral plugin tree |
| The git tag is the authoritative version, not the manifest | Gemini queries the release tag for update detection and ignores the manifest version while displaying it |
| One environment documents no pin at all, and at least one more is undocumented | No official page exposes a pin for [Kiro](Kiro), whose update is a manual per-user check, so nothing published there delivers reproducibility. [Cursor](Cursor)'s pinning is an open unknown in the survey, not a documented negative. The survey's own row claims two unpinnable environments and then names only Kiro, so that count is not repeated here |

## Why this way, and not the other way

| Choice | We do | We rejected | Because |
|---|---|---|---|
| One page per environment | Same eight questions, same order, every page | One comparison table | Somebody shipping to Cursor needs one page, not a column reconstructed from six tables |
| Where refusal happens | At build time, from a matrix Foundry owns | At install time, from the host | Every surveyed host silently degrades. Refusal at install does not exist as an option |
| How many package shapes | Two, at minimum | One universal folder | The portable package and the Copilot legacy package both claim a root `plugin.json` under incompatible schemas |
| Whether to state unknowns | Kept, on the page, as unknowns | Smoothed into confident prose | The survey's own corrections section exists because one inferred negative was provably wrong |
| Which environments get a page | The nine surveyed, plus Pi and the instruction files that Foundry emits | Only the ones Foundry emits today | Two of the six emitted folders were undocumented, and four environments are reached by a folder that already exists |

## Assumptions

| # | We assume | If this is wrong |
|---|---|---|
| 1 | A hand-written capability matrix can keep pace with this ecosystem | A folder ships holding something the host silently ignores, which is the exact failure this whole design exists to prevent |
| 2 | Official documentation describes what the client actually does | Several claims here are undocumented behaviour observed once, and the survey says which |
| 3 | Six months is a safe re-check interval | Three environments changed format inside two days |
| 4 | Skills stay the one kind every environment carries, and MCP servers stay the next widest | The one artifact that reaches every environment stops being one, and no neutral form exists at all |

## Where this came from

The survey behind these pages is `research/res.harnesses--extension_distribution--20260809.md` at the project level, outside the repository. Ten agents, official documentation only, forbidden to answer from memory and required to return unknown rather than guess. Its completeness pass caught a wrong finding about pinning, an overstated constraint about Cursor, and a five-environment blind spot including Google's own agentic IDE.

**Quotation marks in that survey do not mean verbatim.** Only material pulled from raw file hosting is safe to quote: Gemini CLI, the Agent Plugins specification, and OpenCode.

## Still open

| # | Open question | Who decides |
|---|---|---|
| 1 | Which of the unsurveyed environments to target. Google Antigravity was the largest miss, and Continue is the only one in the landscape with a real versioned registry and a composition operator | Pi |
| 2 | Whether Foundry ships a catalog naming Pi's plugins, or ships the ability to declare one and holds none | Pi |
| 3 | Which target's folder is the repository root, given four environments read only the root | Pi |
| 4 | Whether a release archive route is worth building for the root-only environments | Pi |
| 5 | Nothing in the landscape lets a consumer verify origin. Whether Foundry does anything about that | Pi |
