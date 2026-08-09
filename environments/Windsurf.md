# Windsurf is two agents in one editor, and Foundry reaches neither

Cascade discovers files by scanning a directory. Devin plugins need a manifest Foundry does not write. Nothing Foundry emits lands here today.

> **Status:** stable · **Claims checked 2026-08-09**, while the product was being renamed to Devin Desktop

## Verdict

- **Two agents inside one editor that do not share extension surfaces.** Cascade reads a directory in the working tree. Devin plugins are installed by a command line tool from a repository.
- **Foundry emits nothing for either.** This page exists so that is a recorded fact rather than an oversight.
- Cascade has **no manifest, no catalog and no install**. Discovery is a directory scan, and nothing points at anything.
- Devin plugins **can be pinned to a commit SHA.** An earlier survey stated the opposite as "a hard finding, not a gap in my search" and it was wrong.
- Windsurf is the only environment that documents a body length cap: 12,000 characters for workflows and workspace rules, 6,000 for global rules.

## What Foundry emits for it

**Nothing.** There is no Windsurf emitter and no Devin emitter.

Reaching Cascade would mean writing files into `.windsurf/` in the user's working tree, which is closer to what the [instruction files](Instruction-files) folder does than to what a package does. Reaching Devin plugins would mean writing a `.devin-plugin/plugin.json` at a repository root, which is a seventh manifest path.

## What that folder carries

Not applicable. There is no folder.

## What it cannot carry

Everything, today.

For reference, were an emitter written: Cascade has no plugin slot for MCP servers at all, reading them from user configuration only, and whether Cascade supports subagents is undocumented.

**What Foundry does about it: nothing, because refusal follows a target and there is no Windsurf one.** Only harnesses named in `targets` are assessed. Were an emitter written, every kind it could not carry would refuse the build unless the manifest pre-authorised the loss under `degrade.windsurf.drop`, in which case the drop would be printed on every build and written into that folder's lock file. See [loss policy](Loss-policy).

## How somebody installs it

| Route | How |
|---|---|
| Cascade | Copy files into `.windsurf/`. There is no install command |
| Devin plugins | `devin plugins install <repo>`, or `<repo>#path` for a subfolder |

## The catalog

Cascade has none. Devin plugins use a meta-plugin manifest.

## What must be published, and where

Cascade: nothing. The working tree or the user's home directory, discovered by a scan.

Devin plugins: `.devin-plugin/plugin.json` at a repository root. A subfolder works through fragment syntax on the install command. An entry may point at `github`, `url` or `git-subdir`.

## How a version pins

**A commit SHA can be pinned** for Devin plugins. Cascade has nothing to pin.

Local Devin plugins are linked live to their source rather than copied, which is a different model from every other environment surveyed.

## What happens when it cannot load something

Undocumented. The pattern across every surveyed environment is to load the rest and say nothing.

## Unknowns

- Where installed plugins land on disk.
- Whether Cascade sees a plugin installed by the command line tool.
- Whether Cascade supports subagents at all.
- **What `devin plugins update` actually fetches.** One reading said the latest HEAD and the live page says the latest version. Either the page changed inside a day or the quote was a paraphrase, so the whole reproducibility conclusion for this environment is unsafe rather than known.
