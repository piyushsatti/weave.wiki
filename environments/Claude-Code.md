# Claude Code takes everything, and runs its own format doing it

The only harness that carries every kind Foundry models, and the only one that is not an Agent Plugins client.

> **Status:** stable · **Claims checked 2026-08-09**

## Verdict

- **Claude Code carries all six kinds**, so nothing is ever pruned from this folder and no plugin ever needs a `degrade.claude-code` block.
- **It is not an Agent Plugins client.** It reads its own manifest at its own path, and its reference documentation contains zero occurrences of the phrase. The borrowing runs the other way: VS Code and Copilot can read Claude-style catalogs.
- **Carrying a kind is not the same as copying it through.** Two of the six arrive in a neutral shape Claude Code does not read, and both were shipped untranslated until that was fixed.
- **It refuses to overwrite a file the author already wrote.** `.claude-plugin/plugin.json` is checked on every build, and `hooks/hooks.json` is checked whenever a rule would actually survive translation, so a plugin repository already keeping either file gets a refusal naming the collision rather than a silent swap.
- Nothing builds at install. A clone and a read, so whatever the catalog entry points at is already the finished folder.
- A catalog entry may point at any repository, which is what lets Foundry hold a catalog while every plugin lives in its own repository.

## What Foundry emits for it

The `claude-code` folder, and the emitter is built and in use.

| Written | Holds |
|---|---|
| `.claude-plugin/plugin.json` | Name, version, and whichever descriptive fields the manifest actually set |
| `.mcp.json` | Translated from the neutral `mcp.json`. Only the server map crosses over: the portable file's `$schema` wrapper does not |
| `hooks/hooks.json` | Translated from the neutral `hooks/hooks.yaml`, into Claude Code's own event names |
| `skills/`, `agents/`, `commands/` | Copied through unchanged |

**Each neutral file is removed once translated**, because no harness folder may hold a file that harness does not read.

## What that folder carries

Every kind: skills, agents, commands, hooks, MCP servers, and the `allowed-tools` field inside a skill.

Transports need no translation. Claude Code takes `streamable-http` as an alias for its own `http`, and takes `stdio` and `sse` under those names.

## What it cannot carry

Nothing, among the kinds Foundry models. **One thing it will not do is read a `CLAUDE.md` at a plugin root as project context.** Its own plugin reference says so, and says plugins contribute through skills, agents and hooks instead. That is why repository instruction files are a separate folder rather than a file inside this one.

## How somebody installs it

`/plugin marketplace add owner/repo`, then `/plugin install name@marketplace`. **No npx, no build step.** What happens at install is a clone and a read.

## The catalog

`.claude-plugin/marketplace.json`, in a repository that declares itself a catalog. A `git-subdir` source sparsely clones one subdirectory.

An entry's `source` takes `github`, `url`, `git-subdir`, a local path, npm, or an archive, and may point at **any** repository. A `source` given as a plain string, rather than an object, is a relative path inside the catalog's own repository.

## What must be published, and where

The built folder, at a location a catalog entry can name: a git repository, an npm package, or an HTTPS archive. A subdirectory is allowed through `git-subdir`.

**The source repository is not what anyone installs.**

## How a version pins

`ref` names a branch or a tag, `sha` names a commit, and `sha` wins when both are set.

An update is version-gated rather than commit-gated, so shipping a content change requires bumping the plugin's version.

## What happens when it cannot load something

It loads what it can and reports success. `claude plugin details` on a folder whose MCP and hook files were left untranslated reported zero servers and zero hooks while the install said it worked, and the two files sat there unread. **That is the silent drop the whole loss policy exists to make impossible**, and it was worse than a refusal because nothing anywhere said it had happened.

`claude plugin validate` exists and can be run as a build gate. Under `--strict`, a missing `author` is an error rather than a warning.

## Unknowns

None outstanding for this environment. It is the one established directly from its own documentation rather than through the survey, and it is the one Foundry has actually installed from and validated against.
