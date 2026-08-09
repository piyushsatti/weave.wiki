# One file declares a plugin, and the tree beside it supplies the content

`foundry.plugin.yaml` sits at a plugin repository's root and is the only declaration the build tool reads: what ships is the tree beside it, minus what this file excludes.

> **Status:** stable

## Verdict

- One file, at the repository root, declares identity, which Foundry applies, what it depends on, which harnesses it builds for, what it claims to hand over, and what stays behind.
- **Intent and capability are declared here; content is read off the tree.** A skill that exists but is not declared under `provides` still ships, and a `provides` entry with nothing behind it stops the build. Which harnesses are built, which losses are waived and which claims are checked come from this file and from nowhere else.
- **No harness-specific key ever goes inside a skill, an agent, or a command.** Everything per-harness lives in this file, and this file never ships.
- **`exclude` is the one field that does not do what it says.** It matches top-level entries only and cannot reach inside a directory, which is why five plugin repositories moved their own files to fit it.
- A manifest that never writes `targets` keeps producing byte-identical output, lock file included, so an existing plugin is never broken by a key it does not use.

## The patterns this instantiates

| Pattern | Verdict | One line |
|---|---|---|
| Single declarative manifest | use | One file, read once, at the repository root |
| Declared-not-discovered | partial | Content is discovered from the tree; capability and intent are declared |
| Backward-compatible default | use | An absent `targets` produces exactly the bytes produced before the key existed |
| Glob or path matching in `exclude` | absent | Top-level names only. This is the defect, not the design |

## What the manifest is

A plain YAML file naming the plugin, the oldest Foundry it works with, its dependencies, its harnesses, and its content claims. It is read by [Resolution](Resolution) and by [Build](Build), and it never appears in any shipped folder.

| Field | Does | Must not |
|---|---|---|
| `id` | Names the plugin. Lowercase letters, numbers, dots, dashes, underscores | Contain anything else. It is the `name` in the manifest of three of the six folders, the heading of the instructions folder's `AGENTS.md`, and the plugin name in every folder's `foundry.lock.json` |
| `version` | This plugin's own version, owned by this repository | Track Foundry's version, or any dependency's |
| `foundry` | The **oldest** Foundry this plugin works with | Be read as a pin. It is a floor, and the build picks the newest anybody asked for |
| `foundry_source` | Where the bootstrap stub clones that Foundry from. Optional | Be required. The default is Foundry's own repository, and `FOUNDRY_SOURCE` overrides the line |
| `requires.plugins[]` | Names another plugin by `id`, `pin`, `path`, and what to `take` | Name a moving pin. `latest`, `main`, `head` and `*` are refused |
| `targets` | Which harnesses this plugin is built for | Be empty. An empty list would build nothing, so it is a refusal rather than a default |
| `degrade.<harness>.drop` | Losses the author agreed to in advance, per harness | Name a harness that is not in `targets`. A waiver nobody reads is a misspelling that looks like a decision |
| `provides` | What this plugin hands to whoever installs it | Claim anything absent from the neutral tree. Every entry is checked there, once, before any harness prunes a kind or renames a file, so a claim can be green for a folder that ships without it |
| `exclude` | Keeps development-only material out of the shipped folder | Reach inside a directory. It matches top-level entries only |
| `description`, `author`, `homepage`, `license`, `keywords` | Copied straight into every harness manifest that has a place for them | Be invented. A key left out here is left out there |

**`author` is the one optional field worth filling in.** Claude Code's own validator warns about a plugin without one, and under `--strict` that warning is an error, so a folder built without it fails a check somebody else runs.

## How it moves

Nothing reads the whole manifest at once. Each stage takes the fields it owns.

```mermaid
flowchart LR
  m[foundry.plugin.yaml] --> r["Resolution: foundry, requires"]
  m --> b["Build: exclude, provides"]
  m --> l["Loss policy: targets, degrade"]
  m --> e["Emitters: id, version, metadata"]
  r --> lock[Lock file, written last]
  l --> lock
```

The manifest itself is in `NEVER_SHIP`, so it is absent from every folder and absent from every fingerprint. A plugin's own declaration is not something the people who install it need.

## What a dependency pin actually names

**The pin is the fingerprint of the dependency's source checkout.** It is not the `contents` value in that dependency's lock file, which fingerprints what that plugin shipped and is a different number.

There is no lookup and no registry. The way to obtain a pin is to write any placeholder and build once: the refusal reports the fingerprint that is actually on disk.

`take` lists exactly what gets copied in, and a dependency hands over `skills`, `agents`, `commands` and `hooks` and nothing else. Nothing else from that repository comes along.

**MCP servers are always the plugin's own, and are the one thing a dependency may not hand over.** The four kinds above are directories, so two of them merge by living side by side and a collision has a name to report. MCP servers are keys in one object, so merging two of them means deciding what happens when both define `github`, and there is no correct answer to that: one server's command silently replaces the other's, and the plugin whose server lost never finds out. That is the winner-picking a build is forbidden to do, so the question is removed rather than answered.

## Why this way, and not the other way

| Choice | We do | We rejected | Because |
|---|---|---|---|
| Where per-harness detail lives | In the manifest, which never ships | Harness keys inside `SKILL.md` frontmatter | A `SKILL.md` here is a plain Agent Skill and stays valid when somebody copies it out by hand |
| What `foundry:` means | The oldest version that works | An exact pin | A plugin taking all of Foundry means one number is the whole answer, and a floor lets a fix reach it without a manifest edit |
| Whether `provides` is checked | Every entry must exist in the neutral tree | Treat it as documentation | An unchecked claim is a lie in the metadata that nobody discovers until somebody installs it |
| Which tree `provides` is checked against | The neutral tree, once, before the loss plan | Each harness folder, after pruning and translation | A per-harness check would refuse a build over a loss the author already wrote down under `degrade`, and it would refuse a Claude Code folder over `hooks/hooks.yaml` becoming `hooks/hooks.json`. Every kind-level drop is printed and written into that folder's own lock file, and into the release record as well when the build wrote more than one folder, so the loss is already on the record without `provides` reporting it a second time |
| What an absent `targets` means | `claude-code`, and byte-identical output | Refuse until the key is written | Every existing plugin would have broken on the release that added the key |
| Whether a pin may move | Refused, by name | Allow `latest` with a warning | Following a moving target is how a plugin ships against something it was never built with, and a warning in CI is a line nobody reads |

## Assumptions

| # | We assume | If this is wrong |
|---|---|---|
| 1 | An author would rather be refused than have the build guess | Every refusal reads as an obstruction, and `degrade` blocks get written to make builds green |
| 2 | A plugin's own version is meaningful to whoever pins it | The version stops naming anything and the fingerprint becomes the only real identifier |
| 3 | Development-only material is identifiable at the top level of a repository | `exclude` cannot express what the author needs, which is exactly what happened |

## Where this lives in the code

| Claim | Where |
|---|---|
| One file at the repository root is the only declaration the tool reads | `scripts/resolve.py`, `MANIFEST_NAME` and `read_manifest` |
| Content is discovered from the tree, and this file only subtracts from it | `scripts/build.py`, `copy_own_content`, which writes every top-level entry that `NEVER_SHIP` and `exclude` do not remove |
| Which kinds a plugin is held to is read off the tree, not off this file | `scripts/emitters/__init__.py`, `declared_kinds`, whose answer is what `plan` refuses or waives against |
| A moving pin is refused by name | `scripts/resolve.py`, `MOVING_TARGETS`, refused in `read_manifest` |
| A `degrade` block naming an unbuilt harness is refused | `scripts/resolve.py`, `read_degrade` |
| An absent `targets` yields `claude-code` and is recorded as undeclared | `scripts/resolve.py`, `DEFAULT_TARGETS` and `read_targets` |
| `provides` is checked against the neutral tree, before pruning and before translation | `scripts/build.py`, `build`, which calls `check_provides` ahead of `emitters.plan`, and `scripts/emitters/__init__.py`, `prune`, which takes a whole kind out afterwards |
| Three of the six folders carry a manifest naming the plugin | `scripts/emitters/claude_code.py`, `emit`, and `scripts/emitters/agent_plugins.py`, `emit`, which writes a second one for `codex`. `scripts/emitters/skills_tree.py`, `emit`, writes none for `opencode` or `pi`, and `scripts/emitters/instructions.py`, `agents_file`, writes prose |
| `exclude` matches top-level entries only | `scripts/build.py`, `copy_own_content` |
| The manifest never ships | `scripts/build.py`, `NEVER_SHIP` |
| The pin is the source checkout's fingerprint, not the lock's `contents` | `template/foundry.plugin.yaml`, the commentary on `requires.plugins` |

## Still open

| # | Open question | Who decides |
|---|---|---|
| 1 | Whether `exclude` learns to name a nested path, or whether the field is replaced by something that expresses intent rather than paths | Pi |
| 2 | Whether `provides` should be derived from the tree rather than declared, now that the tree is what ships | Pi |
