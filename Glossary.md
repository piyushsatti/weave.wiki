# Glossary

The words that carry more weight than they look like they do. Everything here is used on more than one page.

**The first row is the thing itself**, which this glossary defined every term around and never defined. A name says nothing about what a thing is, and "Foundry" says less than most.

> **Status:** stable

## The things

| Word | What it is |
|---|---|
| **Foundry** | A compiler for agent plugins. One source in, one finished folder out per harness. A front end validates the **manifest**, one **neutral tree** carries the content, one **emitter** per **target** writes a folder. It runs once, in the plugin's own CI, and never on a user's machine. What a harness cannot carry stops the build or is a recorded **drop**. See [Foundry is a compiler](D7-Foundry-is-a-compiler) for why that word and not another |
| **plugin** | One repository, with its own version and its own releases, holding skills, agents, commands, hooks and MCP servers. Foundry holds none of them |
| **manifest** | `foundry.plugin.yaml` at a plugin repository's root. The only file the build reads to decide what to ship. It never ships itself |
| **harness** | An agent tool that reads a plugin, or the portable shape several of them read. Foundry knows six by name: `claude-code`, `agent-plugins`, `codex`, `opencode`, `pi`, `instructions`. Only `claude-code` carries every kind |
| **target** | One of those six, named under `targets` in the manifest. One target, one folder |
| **kind** | One of the six things a plugin may hold: skills, agents, commands, hooks, MCP servers, and the `allowed-tools` field inside a skill |
| **content kind** | The four kinds that are directories: skills, agents, commands, hooks. The only four a dependency may hand over |
| **neutral tree** | The staged copy of everything the plugin ships, assembled once, before any harness has been considered |
| **emitter** | One module that turns a private copy of the neutral tree into one harness's folder |
| **capability** | What one harness carries and what it cannot, declared per kind, exhaustively. Neither half is derived from the other |
| **moment** | One of the six points a hook rule may name: `session-start`, `before-tool`, `after-tool`, `turn-end`, `before-compact`, `session-end` |
| **rule** | One line in the neutral hook file: one guard, naming one moment and one script |
| **fingerprint** | Sorted file paths plus their bytes, hashed, truncated to twelve hex characters |
| **pin** | The fingerprint of a dependency's **source checkout**. Not the `contents` value in its lock file, which is a different tree and a different number |
| **lock file** | `foundry.lock.json` inside a shipped folder. A record of what went in. **History, never an input to a later build** |
| **release record** | `foundry.release.json` beside several folders. The one place a person can see that one harness's folder at a version is missing something another's is not |
| **catalog** | The file a repository publishes to declare which plugins it offers. Every harness that has one uses a different filename at a different path |
| **Stencil** | The template language for the markdown a plugin ships. Decided, and not built. Its runtime half is scoped to Claude Code, and the other five harnesses are out of scope for now |

## The actions, and what each produces

| Word | Action | Produces |
|---|---|---|
| **resolving** | Settling which Foundry applies, which dependencies are in play, and the fingerprint of each | One settled answer, written down |
| **staging** | Copying the plugin's own content and what its dependencies hand over into one tree | The **neutral tree** |
| **pruning** | Removing every kind a harness cannot represent, before that harness's emitter runs | A tree holding only what that harness reads |
| **emitting** | Writing one harness's manifest and file shapes into a private copy of the tree | One installable **folder** |
| **binding** | Resolving a Stencil construct, at build time or on the installed machine | A rendered file beside its source |

## The two words that get confused

**A drop is not a refusal.** A refusal stops the build. A drop is a loss the author already wrote down, which is then printed on every build and recorded inside the folder that has it. There is no third outcome, and Foundry never chooses between them: see [Loss policy](Loss-policy).

**A pin is not a version.** A version is a claim an author makes. A pin is a fingerprint, and it is a fact about bytes.

## See also

- [Architecture](Architecture) for what the six parts are.
- [Environments](Environments) for what each harness carries.
- [Decisions](Decisions) for which of these words describe built code and which describe a settled intention.
