# Agent Plugins is a file format, not an environment

It standardises two component types and defers installation, distribution, updates and user interface to whoever implements it.

> **Status:** stable · **Claims checked 2026-08-09**, when the specification was thirteen days old

## Verdict

- **It is not an environment.** It has no install route, no catalog and no scope. Its own text places installation, distribution, enablement, updates and the user interface outside the specification.
- **It standardises exactly two component types**: skills and MCP servers. Its own text says commands, hooks, agents, rules and LSP servers "remain too client-specific for a stable portable contract and are outside the v1 format."
- Its compatible-client roster is VS Code, Cursor, GitHub Copilot, ChatGPT and Codex, and Kiro. **Claude Code is absent, and Anthropic is not on the committee.**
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

A plugin holding any of those, targeting this folder, is refused unless the manifest already wrote the loss down.

## How somebody installs it

**Through whichever client reads it.** There is no install route in the specification. See [Cursor](Cursor), [Copilot and VS Code](Copilot), [Kiro](Kiro) and [Codex](Codex) for the four routes that exist.

## The catalog

None. Catalogs belong to the clients, and every one of them uses a different file at a different path.

## What must be published, and where

Whatever the target client requires. Two of them read only a repository root, so at least one target's folder has to be the repository root and the rest go in subdirectories.

## How a version pins

Not addressed by the specification. Each client decides, and two of them cannot pin at all.

## What happens when it cannot load something

**It loads the rest and says nothing, by design.** Conformance requires a client to ignore component types it does not support. Combined with `$schema` being a capability switch, the same folder can carry four kinds that reach one client and vanish in another, with no error at either end.

## Unknowns

- Whether the specification's client roster is meaningful. It is a hand-edited array that already lags Google's own announcement that support ships in two of its products.
- The specification has zero git tags and zero releases. What a 1.1 does to a folder built against the pinned 1.0.0 constant is undefined, and a client hard-fails on an unexpected schema value rather than falling back.
- A linter is deferred to future work, so there is no oracle a build can shell out to.
- No secrets field exists, and one is deferred.
