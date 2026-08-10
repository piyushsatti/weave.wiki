# Foundry is six parts, and this page is the map of them

Foundry compiles one plugin repository's source into one finished folder per agent harness that plugin names, and refuses rather than guessing when it cannot.

> **Status:** stable

## Verdict

- Foundry is a compiler for agent plugins. It runs inside a plugin repository's own CI, once per release, and writes a folder per harness. It holds no plugins of its own.
- **The word was chosen against the alternatives, not reached for.** A front end validates a manifest, one intermediate tree carries the content, and one back end per target writes a folder, which is why `scripts/emitters/` carries the name compiler back ends carry. Lowering to a target that cannot hold everything is ordinary compiler work: TypeScript calls it downleveling and refuses a feature that will not go. Bundler is wrong by definition, since a bundler merges many files into few and this merges nothing. Transpiler is wrong, since nothing here is a language until Stencil. Converter fits Pandoc's shape, one tree and many writers, but converters are expected to lose quietly and this one may not.
- Six parts do that work: [Manifest](Manifest), [Resolution](Resolution), [Build](Build), [Emitters](Emitters), [Loss policy](Loss-policy), [Stencil](Stencil). Five are built. Stencil is decided and unwritten, and it is what 0.2.0 is for.
- **The rule the whole design exists to enforce: nothing on a user's machine fetches, and nothing assembles a folder.** What ships is already finished, so nothing on that machine can conflict. Rendering text already inside the installed folder is allowed and creates no conflict between two installed plugins, which is the narrowing [Stencil binds at build time and on the user's machine](D4-Stencil-binds-at-build-time-and-on-the-users-machine) accepted.
- **The second rule now holds at the tool level.** A plugin is supposed to bring what it has, unchanged, and `exclude` now takes anchored globs with negation, so a nested path is expressible. Five of the six converted repositories still hold the layout they moved to fit the old rule; putting each back is separate, tracked work, not a tool defect. See [a plugin brings what it has](D6-A-plugin-brings-what-it-has-unchanged).
- Hooks reach exactly one harness. Claude Code is the only target that carries them, so a plugin whose value is its guards has one place to ship today.

## The patterns this instantiates

| Pattern | Verdict | One line |
|---|---|---|
| Content-addressed fingerprint | use | Sorted paths plus bytes, hashed. The same method Go uses for module contents |
| Staging tree with an atomic rename | use | Assemble beside the destination, move into place only once whole. A refused build leaves nothing behind |
| Capability matrix | use | Each harness declares, per kind, carry or cannot. Neither may be derived from the other |
| Fail closed | use | Every unanswered question is a refusal naming both ways forward, never a default |
| Lock file as history | use | It records what went in. Nothing reads it to reproduce a build |
| Two-phase template binding | adopt | Stencil binds once at build time and once on the installed machine. Decided, unbuilt |
| Resolver on the user's machine | rejected | The npm and pip shape. Rejected because a conflict then happens where nobody can fix it |
| Monorepo of plugins | rejected | Each plugin is its own repository with its own version and releases |

## The six parts

| Part | Does | Must not |
|---|---|---|
| [Manifest](Manifest) | Declares what a plugin ships, which harnesses it names, and which losses its author accepts | Ship itself, or let a missing field be inferred from the file tree |
| [Resolution](Resolution) | Settles which Foundry version applies, which dependencies are in play, and the fingerprint of each | Run anywhere but where the plugin is published, pick a winner between two disagreeing pins, or read a lock file back as an input |
| [Build](Build) | Turns a source checkout into one neutral tree, then checks collisions, `provides`, skill depth and the neutral hook rules | Let any harness's limits shape the neutral tree, or leave anything at the destination when it refuses |
| [Emitters](Emitters) | Turns a private copy of the neutral tree into one harness's folder | Decide kind-level loss, resolve, fetch, reach outside the tree it was handed, or touch a fingerprint |
| [Loss policy](Loss-policy) | Sends every kind a harness cannot carry to one of two outcomes, refuse or record, and assesses every harness before a folder is written | Invent a third outcome, decide between the two itself, or leave half a release behind |
| [Stencil](Stencil) | Renders a plugin's own markdown, binding once at build time and once on the installed machine. **Decided, unbuilt** | Fetch anything, assemble a folder, or read outside the folder it was installed into |

## How a build moves

One source checkout in, one folder per harness out. No step before `plan` loads a harness or asks one what it can carry.

```mermaid
flowchart LR
  src[Source checkout] --> res[Resolve: version, pins, fingerprints]
  res --> neutral[One neutral tree]
  neutral --> checks[Collisions, provides, depth, hook rules]
  checks --> plan[Plan the losses for every harness]
  plan --> emit[Emit one folder per harness]
  emit --> out[Folders plus a release record]
```

**The seam is `plan`, and it is not the boundary of `scripts/emitters/`.** `plan` is the first step that asks a harness what it can carry, because it reads every named harness's capability set before a single folder is written. Two checks run before it and live in that package anyway: the skill depth check in `scripts/emitters/__init__.py` and the neutral hook rule check in `scripts/emitters/contract.py`, both called from `build` after `check_provides`.

Neither of those breaks the seam, and the hook rule check is the interesting one. It is handed the names in `targets` so that a rule reserved for a harness the plugin does not build is refused rather than left to fire nowhere. **A name is not a capability**, and nothing before `plan` looks one up.

### Adding a harness is one module, one registry line and one row in the checks table

**Inside `scripts/` the seam holds, and a test proves it.** `AnOnlyLimitedRuleIsADropNotARefusal` in `tests/scripts/test_emitters.py` registers a synthetic harness by patching `emitters.REGISTRY` and `sys.modules` and nothing else, and that harness runs the whole way through resolution, planning, pruning, emitting, its lock file and the release record. **Outside `scripts/` it does not hold**: two more places in Foundry know the set of harnesses by hand.

| Where | What a seventh harness needs | If it is missed |
|---|---|---|
| `scripts/emitters/<harness>.py` | The module: `TARGETS`, `CAPABILITIES` and `emit` | There is nothing to emit with |
| `scripts/emitters/__init__.py`, `REGISTRY` | One line naming that module | `NO SUCH TARGET`, which lists what Foundry does emit |
| `.github/checks/harnesses.py`, `HARNESS` | One row saying which manifest the folder holds and what it must never hold | `shipped.py` refuses and names the file to edit. `conformance.py` indexes `HARNESS[target]` with no guard, so it raises `KeyError` instead |
| `tests/scripts/test_emitters.py` | Its name in `ALL_TARGETS`, in `WAIVED`, in the expected-files map and in the nested-skill matrix | Nothing. The suite stays green and the harness ships with no coverage |

**The checks row is deliberate and is not a leak in the seam.** Its own docstring says the table states what the emitters state on purpose, because a check that asked the emitters what they wrote would agree with every change including a wrong one. **A restating check may not import from `scripts/`**, and none of them does: `harnesses.py`, `shipped.py`, `defaults.py`, `conformance.py` and `discovery.py` between them import only the standard library, `pyyaml` and each other. `repos.py` is the one file under that directory that does import `build`, `resolve` and `emitters`, and it is not a restatement: it drives the real build and gets its independence from a recorded baseline instead. **The test enumerations are the real gap**, because they are the one row above whose omission nothing reports.

## How a folder reaches somebody

Nothing is fetched and no folder is assembled at install, anywhere. So whatever a catalog entry points at is already the finished folder, and the source repository is not what anyone installs.

```mermaid
flowchart LR
  repo[Plugin repository] --> ci[CI builds on release]
  ci --> pub[Published folder at a ref or a sha]
  pub --> cat[Catalog entry]
  cat --> inst[User installs: clone and read]
  inst --> harness[Harness reads the folder]
```

## What proves a build, beyond the template

`template/` is the only build Foundry's own CI proves directly, and every content directory but `skills/` still carries nothing but a placeholder the build deletes before anything ships. `skills/` has held one real skill, `feedback`, since the `/feedback` work landed, and its `provides` entry is checked against real content for the first time. Every other check the template exercises stays trivial: `exclude` is five flat top-level names, `take` has no dependency to draw from, and `feedback` is already one level deep, so a change to any of the three can still break every plugin actually built with Foundry while the template job prints green. `.github/checks/repos.py` closes that hole: it builds real plugin repositories and compares every shipped file's bytes and every folder's `contents` fingerprint against a recorded baseline.

**It runs in two halves, and only one of them is automated.** The committed fixtures under `tests/fixtures/` run as the `repos` job in CI, and they carry the nested paths, globs, negation and precedence the template has none of. Whatever a gitignored local file names runs only where somebody has those repositories checked out. **The list of repositories and the baselines recorded from them are both gitignored**, for the same reason [Foundry holds no plugins](D1-Foundry-holds-no-plugins) gives: publishing either would be Foundry naming its own consumers. The automated half widens the day those repositories have remotes a job can clone.

**Foundry's own CI wakes on a pushed tag and on nothing else.** A disposable tag proves a commit, then the version tag goes on that same commit. Nothing validates `main`, which is the accepted cost of not spending Actions minutes on work nobody is about to ship: see [Process](Process).

## The seams that matter

| Seam | On one side | On the other | What crosses it |
|---|---|---|---|
| Resolution to build | Versions, pins, fingerprints | Files on disk | Two things: the settled answer, and the manifest, which the build reads again for itself |
| Build to emitters | The neutral tree, harness-blind | One folder per harness | A staged tree and a manifest, nothing else |
| Framework to emitter | The loss policy, pruning, skill depth | What one harness's files look like | A pruned copy of the tree. An emitter never sees a kind its harness cannot carry |
| Build time to run time | What the publisher knows | What only the installed machine knows | Stencil, and nothing else. This seam is decided and unbuilt, and it exists on Claude Code only |

**Only the resolution half of the first seam is written down.** The settled answer names the plugin, its version, the chosen Foundry, the Foundry that ran the build and every dependency with its fingerprint, and it is what each folder's lock file is built from. The manifest crosses beside it carrying `targets`, `degrade`, `exclude`, `provides` and the plugin root, and `build` reads it for itself rather than being handed the copy resolution already read. A lock file therefore records what was resolved, which harness that folder is for and what that folder dropped, and no other manifest field reaches it.

**The build-time-to-run-time seam is scoped to Claude Code, and widening it is not planned.** Stencil's run-time half runs where Foundry can express a hook, and Claude Code is the only harness Foundry has a hook vocabulary for. **Support for the other five is not considered now, and may or may not come.**

A harness with no `hooks` entry in the matrix above means Foundry found no surface it could map onto its own six moments. **It does not mean that harness has no way to run something at session start**, and none of the five has been examined for one. Any of them could turn out to have something Foundry could use under a different name, and that would be a new decision rather than a gap being filled.

## What every harness can carry

Read down a column to see one harness. Read across a row to see where a kind can go.

| Kind | claude-code | agent-plugins | codex | opencode | pi | instructions |
|---|---|---|---|---|---|---|
| skills | yes | yes | yes | yes | yes | yes |
| agents | yes | no | no | yes | no | no |
| commands | yes | no | no | no | yes | yes |
| hooks | yes | no | no | no | no | no |
| mcp | yes | yes | yes | no | no | no |
| allowed-tools | yes | no | no | no | yes | no |

**Claude Code is the only harness that carries every kind**, which is why no plugin ever needs a `degrade.claude-code` block, and why it is the harness whose limits are least tested.

## Why six parts and not one document

| Choice | We do | We rejected | Because |
|---|---|---|---|
| Where the map lives | One spine page linking six system pages | One long architecture page | Six parts have six different readers. Somebody adding a harness reads one page, not a chapter of a document they must skim |
| What a page covers | One part, its rules, and its seams | One page per source file | A page tracking a file is a changelog. The manifest page outlives whichever module happens to parse it |
| Where decisions live | Separate pages, cited by conclusion | Decision text inline in the system pages | A decision is cited from several places. Restating it is how two copies drift |
| Where environment facts live | One page per environment, same eight questions in the same order | A single comparison table | Somebody shipping to Cursor needs one page, not a column reconstructed from six tables |
| Where the code lives | Foundry is one repository, taken whole | A marketplace, a bundle, a template repository, a package | See [Foundry is atomic and is never split](D5-Foundry-is-atomic-and-is-never-split) |

## Assumptions

| # | We assume | If this is wrong |
|---|---|---|
| 1 | No harness fetches anything or assembles a folder at install time | The published folder stops being the product, and half of Foundry's reason to exist goes with it |
| 2 | A plugin's source layout is the author's business, not the tool's | Every plugin repository has to be rearranged whenever a harness changes, which is the failure this design was meant to prevent |
| 3 | A harness's capability set changes slowly enough that a hand-written matrix stays true | A folder ships holding something the harness silently ignores, and the lock file cannot show it |
| 4 | Two dependencies disagreeing about a third is rare | Refusing rather than picking a winner becomes an obstacle instead of a guard |
| 5 | A publisher can hold a version steady long enough for a pin to mean something | Pins point at moving content and the whole fingerprint scheme records nothing useful |

## Where this lives in the code

| Claim | Where |
|---|---|
| Resolution happens where a plugin is published, never on a user's machine | `scripts/resolve.py`, stated in the module docstring as the reason the module exists |
| A pin naming a moving target is refused | `scripts/resolve.py`, `MOVING_TARGETS`, refused in `read_manifest` |
| A fingerprint covers sorted paths plus bytes | `scripts/resolve.py`, `fingerprint` |
| `exclude` is a glob checked at every level of the walk, anchored to the top level unless it carries a slash | `scripts/build.py`, `Excludes` and `_compile_pattern` |
| Nothing appears at the destination unless the build finished | `scripts/build.py`, `build`, which stages beside the destination and renames into place |
| The build reads the manifest itself, beside the resolution answer | `scripts/build.py`, `build`, which calls `resolve` and then `read_manifest` |
| `plan` is the first step that names a harness | `scripts/emitters/__init__.py`, `plan`, which asks `capability` about every target |
| Adding a harness inside `scripts/` is one module and one registry line | `scripts/emitters/__init__.py`, `REGISTRY`, and the synthetic harness in `tests/scripts/test_emitters.py`, `AnOnlyLimitedRuleIsADropNotARefusal` |
| A harness Foundry emits also needs a row in the checks table | `.github/checks/harnesses.py`, `HARNESS`, and the refusal in `row` |
| Claude Code carries every kind | `scripts/emitters/claude_code.py`, `CAPABILITIES` |
| Six hook moments exist, four of them universal | `scripts/emitters/contract.py`, `MOMENTS` and `COMMON_MOMENTS` |

## Still open

| # | Open question | Who decides |
|---|---|---|
| 1 | Where a plugin publishes its built folder, permanently. A branch, a tag, or a release. Whatever is chosen is what every catalog entry points at forever | Pi |
| 2 | The order of work to move `.claude-plugin/marketplace.json` off Foundry, blocked on the five repositories it names each having their own. Whether Foundry holds a catalog at all is no longer open: it does not. See [Foundry holds no plugins](D1-Foundry-holds-no-plugins) | Pi |
| 3 | Whether `instructions` stays a target. It keeps the three instruction files, each named skill's directory whole and every markdown file under `commands/`, and deletes everything else, including a helper sitting beside a command | Pi |
| 4 | Whether the build tool survives as it is, or is rewritten against these rules. It passes its tests and built six real plugins | Pi |
