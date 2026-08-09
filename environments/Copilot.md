# One line in the manifest decides whether four kinds survive here

Copilot and VS Code auto-detect four formats at once, and `$schema` is the switch between two of them.

> **Status:** stable · **Claims checked 2026-08-09**. The VS Code documentation tree moved during the survey

## Verdict

- **`$schema` is a capability switch, not metadata.** A root `plugin.json` carrying the canonical Agent Plugins value loads skills and MCP only. The same file without it takes the legacy Copilot path, which also carries agents, hooks and commands.
- **Four formats are auto-detected at once**, and one of the four is a Claude-style catalog. The borrowing runs from Claude Code outward, not the other way.
- A catalog is accepted at four different paths, may name another repository with `ref` and `sha`, or may be skipped for a bare git URL with no pin at all.
- Nothing builds at install. The client clones a public git repository.
- **Invalid names are skipped silently.**

## What Foundry emits for it

The `agent-plugins` folder, carrying the canonical `$schema`. **That is a decision, and it costs four kinds here.**

Foundry pins `$schema` to the 1.0.0 constant because a client hard-fails on any other value rather than falling back, which makes a specification revision a deliberate version bump rather than a silent follow. The consequence on this environment is that the legacy path, which would have carried agents, hooks and commands, is not taken.

## What that folder carries

Skills and MCP servers.

Had the schema line been omitted, the same folder would take the legacy path and carry agents, hooks and commands as well. **One line, four kinds.**

## What it cannot carry

Agents, commands, hooks and `allowed-tools`, on the path Foundry emits.

**Instruction files cannot be carried in a plugin at all here.** Copilot uses `.instructions.md` with an `applyTo` glob, and no plugin route carries it.

MCP configuration is `.mcp.json`, with a leading dot, on the legacy path. The portable path uses `mcp.json` without one.

**What Foundry does about it:** the folder that reaches here is the `agent-plugins` target, so a plugin naming it and holding agents, commands, hooks or `allowed-tools` is refused, unless the manifest pre-authorised the loss under `degrade.agent-plugins.drop`, in which case the drop is printed on every build and written into that folder's lock file. See [loss policy](Loss-policy).

## How somebody installs it

Three routes: the Extensions view, Install From Source, or `copilot plugin install`.

**Install From Source reads the repository root**, which is one of the four reasons at least one target's folder has to be the root.

## The catalog

`marketplace.json`, accepted at four different paths. Entries take `github` or `url` source objects, so a catalog here may point at another repository.

## What must be published, and where

A public git repository, cloned by the client. A subdirectory works through a `path` on the source object.

## How a version pins

`ref` and `sha` on a catalog entry. **A bare git URL install carries no pin at all.**

## What happens when it cannot load something

It skips invalid names silently and loads the rest. VS Code ignores unsupported directories the same way.

## Unknowns

- The directory and file extension for slash commands inside a plugin. The capability is listed and the path is not.
- Whether a plugin install is per profile, per user, or per machine.
- Whether two settings keys both exist or one is an old name for the other.
- Nothing at all is documented about signature verification.
