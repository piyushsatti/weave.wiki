# Cursor reads the portable package, through its own catalog at its own path

Foundry already emits what Cursor installs. What Cursor does not accept is a catalog entry pointing outside its own repository.

> **Status:** stable · **Claims checked 2026-08-09**. Cursor's plugin system was five months old

## Verdict

- **Cursor is on the Agent Plugins compatible-client roster**, so the folder Foundry already emits is what it installs.
- **Every documented catalog source is an in-repo relative path.** Unlike Claude Code, Codex and Copilot, a Cursor catalog entry cannot point at another repository.
- Cursor's own manifest schema is closed and has **no `$schema` property at all**, so it is not the portable schema wearing a different name.
- Nothing builds at install.
- **Whether an install can be pinned is undocumented.** Reproducibility here is an open question, not an answered one.

## What Foundry emits for it

The `agent-plugins` folder. There is no separate Cursor emitter and there does not need to be one.

Cursor's own plugin format exists alongside the portable one, at a different path. Foundry does not emit it, and a plugin needing Cursor-specific pointer fields the portable schema forbids has no route today.

## What that folder carries

Skills and MCP servers, the same two the portable package standardises.

MCP configuration lives at `mcp.json` at the plugin root, which is the path Cursor reads.

## What it cannot carry

Everything outside the portable package: agents, commands, hooks, and `allowed-tools`. Cursor's own portable-format documentation drops rules, agents, commands, hooks and variables.

**Cursor's rules are a separate problem.** It requires `.mdc` files with frontmatter and ignores plain `.md` in its rules directory, and it cannot carry `AGENTS.md` in a plugin at all.

**Its path placeholders are mutually unreadable with everyone else's.** Cursor requires declared `variables` and states plainly that its substitution syntax is not shell substitution.

**What Foundry does about it:** the folder that reaches here is the `agent-plugins` target, so a plugin naming it and holding agents, commands, hooks or `allowed-tools` is refused, unless the manifest pre-authorised the loss under `degrade.agent-plugins.drop`, in which case the drop is printed on every build and written into that folder's lock file. See [loss policy](Loss-policy).

## How somebody installs it

Three routes: the Customize panel, a bare git URL, or a local plugins directory under the user's home.

## The catalog

`.cursor-plugin/marketplace.json` at the repository root, plus a hosted store.

A catalog is needed only for a repository holding more than one plugin. **Every documented `source` is a relative path inside the catalog's own repository**, so the catalog and the plugin share a home whether that suits the layout or not.

## What must be published, and where

A public git repository with a README, a logo, and a unique name. Cursor requires public plugins to be open source.

The catalog and the plugin live in the same repository. A subdirectory works for a catalog entry and does not work for a bare git URL, which reads the root.

## How a version pins

**Undocumented.** A git ref flag arrived in July, and where a marketplace-installed plugin lands on disk is not documented either. `minClientVersions` exists in the schema and on no documentation page.

Cursor reviews every update manually, with no stated turnaround, so update propagation latency is unbounded and outside the publisher's control.

## What happens when it cannot load something

Undocumented for the plugin path specifically. The pattern across every surveyed environment is to load the rest and say nothing, and nothing about Cursor contradicts it.

## Unknowns

- Where a marketplace-installed plugin lands on disk.
- Whether an install can be pinned at all.
- The semantics of `minClientVersions`.
- Whether the marketplace `owner` object is required. The documentation and the schema disagree.
- Whether a tree carrying both Cursor's own manifest and the portable one loads. **An earlier survey claimed this made Cursor two separate targets. That was overstated**: the two manifests sit at different paths, so no single file has to satisfy both, and what a tree carrying both does is genuinely undocumented rather than known to be broken.
