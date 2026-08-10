# OpenCode is the one environment that builds on the user's machine

It runs an install step at every startup, not once, and there is no package format for Foundry to target.

> **Status:** stable · **Claims checked 2026-08-09**

## Verdict

- **The one environment that breaks the invariant that nothing on a user's machine fetches and nothing assembles a folder.** It runs `bun install` for npm plugins and dependency-carrying local plugins **at every startup**, not once, so that machine fetches on every session instead of reading a folder that was already finished. The invariant is stated on [Architecture](Architecture).
- **No package format, no install command for what Foundry emits, no version, no update path.** What OpenCode gets is a tree of loose files a person copies into a configuration directory by hand.
- The plugin's README has to say so rather than claim support. **This is not an install.**
- It reads MCP servers from the user's own configuration file, whose shape is not the shape the neutral MCP file uses. No file a shipped folder can carry reaches it.
- Its only real remote install is npm, which makes it the one environment where a git repository is not the transport.

## What Foundry emits for it

The `opencode` folder, and the emitter is built.

It is the neutral tree with the unreadable kinds already removed, because the neutral directory names are the names OpenCode reads.

```
opencode/
  skills/<name>/SKILL.md
  agents/<name>.md
  foundry.lock.json
```

Copy the contents into `.opencode/` and every file lands where OpenCode looks for it. **Nothing here writes a manifest**, and the version number survives only in the lock file and in the release asset name.

## What that folder carries

Skills and agents.

## What it cannot carry

| Kind | Why |
|---|---|
| commands | Foundry does not emit OpenCode's own command format |
| hooks | no OpenCode hook event vocabulary has been read from source. That is a gap in Foundry's own research, not a claim that OpenCode has no such surface |
| mcp | OpenCode reads MCP servers from an `mcp` block inside the user's own `opencode.json`, whose shape is not the one the neutral file uses. No shipped folder can write it |
| allowed-tools | OpenCode does not read it |

**What Foundry does about it:** a plugin naming `opencode` in `targets` and holding any of those four is refused, unless the manifest pre-authorised the loss under `degrade.opencode.drop`, in which case the drop is printed on every build and written into this folder's lock file, which here is the only place the loss is recorded at all. See [loss policy](Loss-policy).

## How somebody installs it

`opencode plugin <npm module>` for an npm package, or a person copies files into `.opencode/` by hand. **The second is what Foundry's folder is for.**

## The catalog

None. What exists is a hand-written table in the documentation.

## What must be published, and where

An npm package, or a directory somebody copies. Foundry publishes the folder; getting it into a configuration directory is the user's job, once, with no update path afterwards.

## How a version pins

**It does not.** There is no version and no update path for a copied folder. `engines.opencode` exists in source and in no documentation.

## What happens when it cannot load something

It loads what it can. And separately, **it runs an install step at every startup**, so a plugin carrying dependencies makes every session slower and every session network-dependent.

## Unknowns

- Whether a copied folder is ever noticed as changed, or whether the configuration directory is read once.
- What `engines.opencode` does, given it appears in source only.
