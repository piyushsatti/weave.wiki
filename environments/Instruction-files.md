# Instruction files are copied into somebody else's repository, and never updated again

The one thing Foundry emits that nobody installs. From the moment it lands, no later version of the plugin reaches it.

> **Status:** stable · **Claims checked 2026-08-09**

## Verdict

- **This is not a package and nobody installs it.** A person copies these files into a repository, and from that moment nothing installs, updates or removes them. A later version of the plugin does not reach the copy.
- **No surveyed harness lets a package carry a repository instructions file.** Claude Code's plugin reference states plainly that a `CLAUDE.md` at a plugin root is not loaded as project context, and that plugins contribute through skills, agents and hooks instead.
- Three filenames are written, because three harnesses read three different names.
- **The folder holds only what its instruction file names**, kept at directory grain for a skill and at file grain for a command. A skill's helpers survive because its whole directory does; a non-markdown helper under `commands/` does not.
- **What gets removed is recorded inside the folder itself, not only printed to the build log.** This is the one folder that lands in somebody else's repository, where nobody watching the build ever sees that log, so every path taken out also lands in this folder's own `foundry.lock.json`, under `left_behind`.
- A repository already holding a file of one of these names has a merge to do, and the file itself says why there are three.

## What Foundry emits for it

The `instructions` folder. The emitter is built, and the target is commented out in the template by default.

| File | Read by | Why it exists |
|---|---|---|
| `AGENTS.md` | Codex, Cursor, Copilot, VS Code, Zed and most others | Plain markdown. No schema, no frontmatter, no validator, so the whole value is in the filename and in what the prose says |
| `CLAUDE.md` | Claude Code, which states plainly that it does not read `AGENTS.md` | A one-line pointer. Claude Code's own documentation gives this exact fix |
| `GEMINI.md` | Gemini CLI, whose default context filename this is | Same one-line pointer. Gemini reads `AGENTS.md` only if a user opts in through a settings key, which is a user's choice and not a thing a plugin can arrange |

**Each pointer's sentence is written into the file itself**, because the person merging it into a repository that already has one of these is the person who needs to know why there are three.

**The build refuses to write this folder for a plugin holding no skill and no command**, because the instruction file would name nothing. That is why the target is commented out in a fresh repository and uncommented once there is something to name.

## What that folder carries

Skills and commands, as prose that names them.

## What it cannot carry

| Kind | Why |
|---|---|
| agents | An agent file is a system prompt for a separate agent, so always-on prose carrying it would redefine the reader rather than describe the agent |
| hooks | An instructions file is prose and runs nothing |
| mcp | An instructions file cannot start a server |
| allowed-tools | An instructions file enforces nothing |

**What Foundry does about it:** a plugin naming `instructions` in `targets` and holding any of those four is refused, unless the manifest pre-authorised the loss under `degrade.instructions.drop`, in which case the drop is printed on every build and written into this folder's lock file. That is a separate rule from the refusal above, which fires on a plugin holding no skill and no command at all. See [loss policy](Loss-policy).

## How somebody installs it

**They copy it.** There is no install route on any harness.

## The catalog

None, and there could not be one.

## What must be published, and where

The folder, in a release, so somebody can take the files out of it.

## How a version pins

**It does not, and this is the sharpest version of that problem.** The copy lands in a repository Foundry has never seen and cannot reach, and nothing records where it went.

## What happens when it cannot load something

Nothing loads. The prose is read or it is not.

## Unknowns

**Whether this target should exist at all is open.** A skill's own directory survives whole, helpers included, because `keep_only` skips an entry already in `wanted` and each skill's directory is put there. What is removed is a non-markdown helper sitting under `commands/`, since commands are named as individual markdown files. The decision is Pi's, and it is recorded on [Emitters](Emitters) and on [Architecture](Architecture) as an open question.
