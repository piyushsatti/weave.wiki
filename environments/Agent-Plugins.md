# Agent Plugins is a file format, not an environment

It standardises two component types and defers installation, distribution, updates and user interface to whoever implements it.

> **Status:** stable · **Claims checked 2026-08-09**, thirteen days after 1.0.0 reached the specification's `main` branch on 2026-07-27

## Verdict

- **It is not an environment.** It has no install route, no catalog and no scope. Its own text places installation, distribution, enablement, updates and the user interface outside the specification.
- **It standardises exactly two component types**: skills and MCP servers. Its own text says commands, hooks, agents, rules and LSP servers "remain too client-specific for a stable portable contract and are outside the v1 format."
- Its compatible-client roster is VS Code, Cursor, GitHub Copilot, ChatGPT, Codex and Kiro. **Claude Code is absent, and Anthropic is not on the committee.**
- **`$schema` is a capability switch.** The same root `plugin.json` loads skills and MCP only in VS Code when it carries the canonical value, and takes the legacy Copilot path carrying agents, hooks and commands when it does not.
- **Conformance requires clients to ignore unsupported component types.** Silent partial loading is the specification's instruction, not an implementation flaw.

## What Foundry emits for it

The `agent-plugins` folder, and the emitter is built and in use.

| Written | Holds |
|---|---|
| `plugin.json` at the package root | The manifest, with `$schema` pinned to the 1.0.0 constant |
| `mcp.json` at the package root | The MCP servers, at the path the specification names |
| `skills/` | Copied through unchanged |

**The manifest sits at the package root.** Every other harness Foundry emits for hides its manifest in a dot directory, so this is the easy thing to get wrong, and a manifest one level off is a plugin no client finds at all.

## What that folder carries

Skills and MCP servers. That is the whole of version 1.

## What it cannot carry

| Kind | Why |
|---|---|
| agents | Version 1.0.0 defines no agent component |
| commands | Version 1.0.0 defines no command component |
| hooks | Version 1.0.0 defines no hook component |
| allowed-tools | No client of the portable package reads it |

A plugin holding any of those, targeting this folder, is refused unless the manifest pre-authorised the loss under `degrade.agent-plugins.drop`, in which case the drop is printed on every build and written into this folder's lock file. See [loss policy](Loss-policy).

## How somebody installs it

**Through whichever client reads it.** There is no install route in the specification. See [Cursor](Cursor), [Copilot and VS Code](Copilot), [Kiro](Kiro) and [Codex](Codex) for the four routes that exist.

## The catalog

None. Catalogs belong to the clients, and every one of them uses a different file at a different path.

## What must be published, and where

Whatever the target client requires. [Kiro](Kiro), [Cursor](Cursor)'s bare git URL route and VS Code's Install From Source each read only a repository root, so at least one target's folder has to be the repository root and the rest go in subdirectories.

## How a version pins

Not addressed by the specification. Each client decides, and one of them, [Kiro](Kiro), documents no pin at all. [Cursor](Cursor)'s pinning is an open unknown in the survey, so no count of unpinnable clients is stated here.

## What happens when it cannot load something

**It loads the rest and says nothing, by design.** Conformance requires a client to ignore component types it does not support. Combined with `$schema` being a capability switch, the same folder can carry four kinds that reach one client and vanish in another, with no error at either end.

## 1.0.0 was published on 2026-07-27, and the two places inside Foundry that said otherwise are gone

Two sources inside this project disagreed with the specification about when it was published, and both lost. The specification repository's own history settles it. Neither wrong date survives today, and the row for each says how it went.

| Source | Date it gives | Verdict |
|---|---|---|
| The specification repository's history | 2026-07-27 | **Settled.** The commit "Publish Agent Plugins Specification 1.0.0" was authored 2026-07-24 on a branch and merged to `main` on 2026-07-27. The repository carries zero tags and zero releases, so reaching `main` is the only publication event there is, and `main` is what every client fetches |
| The survey behind these pages | 2026-07-27, given as "thirteen days old" on 2026-08-09 | **Correct.** Thirteen days before 2026-08-09 is 2026-07-27 |
| `scripts/emitters/agent_plugins.py`, module docstring | gave 2026-08-06, now corrected | **Was wrong, and is fixed.** 2026-08-06 is the repository's most recent push as of the survey, a merge describing Agent Plugins as an open standard. It is the last time the specification repository changed, not the day 1.0.0 was published. The docstring now gives 2026-07-27 |
| The retired decision record behind [one source, one release, one folder per harness](D2-One-source-one-release-one-folder-per-harness) | gave 2026-08-06, now deleted | **Was wrong, and carried the same error.** It is being deleted, and the wiki page that replaced it carries no publication date at all. The record also dated Google's core-maintainer announcement to 2026-08-06 and cited `MAINTAINERS.md` for it: that file lists five maintainers from Amazon, Cursor, Microsoft, OpenAI and Vercel, does not name Google, and has not changed since 2026-07-27 |

Neither wrong date changes anything Foundry emits: the pinned `$schema` constant is a version, not a date.

## Unknowns

- Whether the specification's client roster is meaningful. It is a hand-edited array that already lags Google's own announcement that support ships in two of its products.
- The specification has zero git tags and zero releases. What a 1.1 does to a folder built against the pinned 1.0.0 constant is undefined, and a client hard-fails on an unexpected schema value rather than falling back.
- A linter is deferred to future work, so there is no oracle a build can shell out to.
- No secrets field exists, and one is deferred.
