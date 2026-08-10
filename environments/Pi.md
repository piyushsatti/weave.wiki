# Pi gets loose files and one rename, and was never surveyed

Foundry emits a Pi folder, and everything on this page comes from Pi's own surface rather than from the survey behind the other pages.

> **Status:** draft · **Claims checked: never.** Pi was not covered by the 2026-08-09 survey, so nothing in that survey supports or contradicts anything here, and nothing here has been checked against a live Pi. **Written 2026-08-09**

## Verdict

- **Pi was not surveyed.** The nine-environment survey behind every other page on this list does not cover it, and says so explicitly. This page is therefore weaker evidence than its neighbours.
- **No package format, no install command, no version, no update path.** What Pi gets is a tree of loose files a person copies into a configuration directory by hand. The plugin's README has to say so rather than claim support.
- **One translation happens here and nowhere else, and it is checked against the real parser afterward.** Pi calls a user-invocable prompt unit a prompt template, so the neutral command directory is rewritten and removed, and the build refuses rather than ships quietly if the rewrite left `arguments` still readable.
- Pi is one of only two harnesses that carries `allowed-tools`, the other being Claude Code.
- Pi has no agent surface at all, and no MCP surface at all.

## What Foundry emits for it

The `pi` folder, built by the same module as [OpenCode](OpenCode), because both are trees of loose files rather than packages.

```
pi/
  skills/<name>/SKILL.md
  prompts/<name>.md
  foundry.lock.json
```

Copy the contents into `.pi/` and every file lands where Pi looks for it. **Nothing here writes a manifest**, and the version number survives only in the lock file and in the release asset name.

**The one translation:** Pi loads prompt templates from `prompts/`, and reads `argument-hint` where the neutral form writes `arguments`. So the neutral `commands/` directory is rewritten into `prompts/` and then removed, because a folder holding a directory its harness never reads ships a file the record cannot explain.

**The rename is checked against the real parser afterward.** `as_prompt_templates`, in `scripts/emitters/skills_tree.py`, calls `with_argument_hint` to rewrite each command's frontmatter line by line, then re-reads the written file with `frontmatter` itself; if `arguments` still parses there, the build refuses by name rather than shipping a prompt template Pi cannot read the hint from. That closes the same gap [Loss policy](Loss-policy) closes for a dropped `allowed-tools` field: a line edit and a real parser can disagree about a quoted key, and disagreeing silently is worse than refusing.

## What that folder carries

Skills, prompt templates, and the `allowed-tools` field inside a skill.

## What it cannot carry

| Kind | Why |
|---|---|
| agents | Pi has no agent surface. Its packages carry skills, prompt templates, themes and extensions, and an extension is a TypeScript module rather than anything Foundry can generate from a markdown agent |
| hooks | no Pi hook event vocabulary has been read from source. That is a gap in Foundry's own research, not a claim that Pi has no such surface |
| mcp | Pi has no MCP surface |

**What Foundry does about it:** a plugin naming `pi` in `targets` and holding agents, hooks or MCP servers is refused, unless the manifest pre-authorised the loss under `degrade.pi.drop`, in which case the drop is printed on every build and written into this folder's lock file. See [loss policy](Loss-policy).

## How somebody installs it

**They do not.** A person copies the folder's contents into a configuration directory. There is no install command for what Foundry emits.

## The catalog

None.

## What must be published, and where

The folder, in a release. Getting it into a configuration directory is the user's job, once, with no update path afterwards.

## How a version pins

**It does not.** No version and no update path for a copied folder.

## What happens when it cannot load something

Not established. Nothing here has been tested against a real Pi install, and no survey covered it.

## Unknowns

Almost everything a survey would answer. Whether a copied folder is noticed as changed, what happens on a name collision, whether a theme or an extension slot could ever be generated, and whether Pi's prompt template format is stable. **This page should be re-checked against Pi's own documentation before anything depends on it.**
