# Gemini CLI carries the most kinds and accepts the fewest layouts

Eight kinds in one bundle, and a manifest that has to sit at the absolute root of a repository.

> **Status:** stable · **Claims checked 2026-08-09**

## Verdict

- **Gemini carries eight kinds**: skills, commands, hooks, subagents, themes, policies, MCP and context. More than any other environment surveyed.
- **Foundry reaches it with a pointer file, not a plugin.** Nothing Foundry emits is a Gemini extension, so the only thing that lands today is a `GEMINI.md` inside the `instructions` folder.
- **A git install reads the absolute root of a repository.** There is no path flag. A release archive is the escape hatch, and an archive can be built from any subdirectory.
- **The git tag is the authoritative version.** Gemini queries the release tag for update detection and ignores the manifest version while displaying it.
- Its secrets model is the strictest in the landscape: the shell environment is denied by default and every variable has to be declared.

## What Foundry emits for it

**No Gemini extension.** There is no `gemini-extension.json` emitter, and adding one is not a small job: its manifest carries the MCP configuration inside itself rather than in a separate file, and its path placeholders are unreadable to every other environment.

What reaches Gemini today is one file in the `instructions` folder: a `GEMINI.md` holding a one-line import pointing at `AGENTS.md`. Gemini reads `GEMINI.md` by default and reads `AGENTS.md` only if a user opts in through a settings key, which is a user's choice and not something a plugin can arrange.

## What that folder carries

Prose. A repository instruction file is not a package, and nothing installs it, updates it, or removes it.

## What it cannot carry

Everything else. **Gemini's own bundle format carries the most kinds of any environment surveyed, and Foundry emits none of them.**

Its placeholders are the reason a shared MCP file is hard: Gemini requires its own path token and a separator token, where the portable package expands two different ones and only in specific fields.

**What Foundry does about it: nothing, because refusal follows a target and there is no Gemini one.** Only harnesses named in `targets` are assessed. Were a `gemini-extension.json` emitter written, every kind it could not carry would refuse the build unless the manifest pre-authorised the loss under `degrade.gemini.drop`, in which case the drop would be printed on every build and written into that folder's lock file. See [loss policy](Loss-policy).

## How somebody installs it

`gemini extensions install <git URL or path>`, with an optional `--ref`.

## The catalog

A hosted index. The explore user interface is off by default.

The catalog indexes repositories, so an entry cannot point somewhere else inside one.

## What must be published, and where

The **absolute root** of a repository must hold `gemini-extension.json`. There is no path flag for a git install.

Alternatively, a release archive whose root holds the manifest, named according to a mandated grammar covering platform, architecture, name and extension. **One repository can therefore ship several root-shaped artifacts without needing several repositories**, which is the only reason a root-only environment does not force a repository split.

## How a version pins

`--ref` names a branch, a tag or a commit.

For update detection, **the git tag wins**. Write the same value into every emitted manifest so nothing displayed differs from what the update logic used.

## What happens when it cannot load something

Undocumented in either direction. Gemini ships a validate command, which makes it one of the few environments with an oracle a build could shell out to, but what that command actually checks is not documented.

## Unknowns

- Which manifest fields are actually required. No schema ships.
- What the validate command checks.
- Whether anything executes at install. **No affirmative statement exists in either direction**, so the "nothing builds at install" claim for Gemini is inferred from copy semantics and never stated.
- The schema of the hosted registry, which was observed from the live artifact and specified nowhere.
