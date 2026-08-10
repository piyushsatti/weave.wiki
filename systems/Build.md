# The build assembles one neutral tree, then copies it once per harness

Everything harness-blind happens once. Everything harness-specific happens to a private copy, so no emitter can be reached by what another emitter did.

> **Status:** stable

## Verdict

- The build runs in a plugin repository's own CI, once per release, and writes a folder that is complete: a user downloads it and it works.
- **One neutral tree is assembled once**, checked once, and then copied once per harness. The checks that matter are cheaper and more honest when they run against one tree rather than six.
- **Nothing appears at the destination unless the build finished.** Assembly happens in a scratch directory beside the destination and is moved into place by a rename.
- **Every ambiguity is a refusal.** Two sources for the same skill, a `provides` claim with nothing behind it, a skill nested too deep: each stops the build and names both sides.
- With one harness named, or none, the folder written **is** the plugin. With two or more, the destination holds one complete folder per harness plus a release record.

## The patterns this instantiates

| Pattern | Verdict | One line |
|---|---|---|
| Staging directory with atomic rename | use | A refused build leaves nothing behind, so running it again after a fix works |
| Neutral intermediate representation | use | One tree, harness-blind, is the thing every emitter is handed a copy of |
| First writer wins, second writer refuses | use | The plugin's own content goes down first and a dependency cannot overwrite it |
| Merge or overlay semantics | rejected | A silent winner means nobody finds out which one shipped |
| Incremental build | absent | Every build is from scratch. There is no cache and no staleness question |

## What the build is

Six steps, and nothing per harness is produced before the fifth, which is the [Loss policy](Loss-policy). The sixth is [Emitters](Emitters). One check inside the fourth is the exception to the harness-blind half: the neutral hook rule check reads the names in `targets`, so that a rule reserved for a harness the plugin does not build is refused rather than left to fire nowhere.

| Part | Does | Must not |
|---|---|---|
| The staging directory | Holds the neutral tree and the work folder, beside the destination | Survive a refusal. It is removed whether the build succeeded or not |
| The neutral tree | Everything the plugin ships, plus exactly what it took from dependencies | Contain anything from `NEVER_SHIP`, or any placeholder file |
| The `exclude` filter | Checked at every level of the walk, not only at the top, so a glob can match a path at any depth it names | Skip a directory outright because one entry matches it. A later, more specific entry might still reinclude something inside, so every file is decided on its own and what is left picked clean is swept afterward |
| The collision check | Credits every content item to whoever wrote it | Let a second writer win. Two sources for one path is a refusal naming both |
| The `provides` check | Confirms every claim exists in the neutral tree | Pass a claim that is merely plausible. It checks the tree that was assembled, not the manifest, and it runs before any harness prunes or translates anything |
| The depth check | Refuses a skill more than one level under `skills/` | Warn. Some harnesses look one level down and some recurse, so the failure is invisible on half the list |
| The hook rule check | Reads `hooks/hooks.yaml` once, against the six moments and against `targets` | Wait for an emitter to look at the file. A plugin whose only target prunes hooks would never have its rules read, and a broken guard would sit there until somebody added a harness |
| The lock file | Records what actually went in, filtered to what this one folder still holds after pruning | Be read to reproduce a build. It is history, not instructions |

## How it moves

```mermaid
flowchart TB
  res[Resolve] --> own[Copy the plugin's own content]
  own --> ph[Sweep placeholders]
  ph --> dep[Copy what dependencies hand over]
  dep --> chk[Check provides, skill depth, hook rules]
  chk --> plan[Plan every harness's losses]
  plan --> per[Per harness: copy, prune, emit, lock]
  per --> mv[Rename the work folder into place]
```

## What never ships, and why each entry is there

| Entry | Why |
|---|---|
| `.git`, `.github`, `.venv`, `__pycache__`, `node_modules`, `.pytest_cache`, `.DS_Store` | Development machinery, never read by a harness |
| `foundry.plugin.yaml` | A plugin's own declaration is not something the people who install it need |
| `.claude` | Without it, a plugin author's local settings file is copied into the folder strangers download |
| `.foundry` | The cache the bootstrap stub writes. It was being copied whole into every folder: 170 files and eight megabytes of Foundry's own source inside each one |
| `.gitkeep` and any dot file at the top of a content directory | A placeholder exists so git keeps an empty directory, and the folder that ships is not a git repository. Left in, it is a file no harness reads sitting inside that folder's fingerprint |

**An empty content directory is removed once its placeholder is swept**, because an empty `agents/` claims a surface the plugin does not have.

## A folder's lock file describes that folder, not the neutral tree it started from

`taken` is built once, against the single neutral tree every harness starts from, before pruning runs for any of them. Handing that same list to every target's lock file would describe the neutral tree rather than the folder the lock file ships inside: a `pi` folder built with `degrade.pi.drop: [agents]` holds no `agents/` directory at all, and an unfiltered `took` would still say it took an agent from wherever that came from.

| Step | Does |
|---|---|
| `survived_take` | Filters `taken` down to what `emitters.run` actually left standing in this one target's tree, checked path by path |
| `.foundry-left-behind.json` | A private handoff, written by an emitter into its own copy of the tree and read back once, for a file-level loss the kind-level `Loss` object has no branch for. `instructions.py` is the only emitter that writes one today: it prunes what its own generated index does not name, one path at a time, decided only once the tree has been read |

**The lock file's `left_behind` list is the same idea one grain finer than `dropped`.** `dropped` is a whole kind a harness cannot carry; `left_behind` is a file the author wrote that this folder's own generated index simply does not name. The handoff file is read and deleted the moment `write_lock` gets to it, so it never ships and never sits inside the `contents` fingerprint measured right after.

## Two directories are skipped by resolved path, not by name

`--out dist` is the command the template gives everybody, and it puts both the destination and the staging directory inside the plugin being read.

| Path | What happens if it is not skipped |
|---|---|
| The destination | The second `--out dist` copies the whole of the first run's release into the new one, and the third copies the second's copy of the first |
| The staging directory | It is created beside the destination, so `--out dist` puts it in the plugin root, and copying that root copies the staging directory into itself until the path is too long for the filesystem |

The second fails on the **first** build, not the second. Both are matched by resolved path because `dist` is a convention in a README and the flag takes anything.

## Any other release found in the source stops the build, checked twice

Matching this build's own two directories is right and is not enough. It says nothing about a release an earlier run left at a different path, and that one was ordinary content: copied into every folder and hashed into the fingerprint. Reproduced by building a plugin to `dist`, then building it somewhere else, which put six harness folders and seven lock files inside the Claude Code folder and moved five of the six `contents` values. Both tests here and the CI step beside them built to one path twice, so none of them could see it.

`find_release` in `scripts/resolve.py` refuses instead, from `fingerprint` before a byte is hashed and again from `copy_own_content` at the moment the copy happens, pruned by the same `SKIP_DIRS` so a cached release under `.foundry` is not a build error. [Resolution](Resolution) covers what this means for a pin.

| Decided | Detail |
|---|---|
| What counts as a release | A directory holding `foundry.lock.json` or `foundry.release.json`, which nothing but Foundry writes. Never a name: `--out` takes any path |
| Which one is named | The topmost. A release of six folders keeps its record at the top and a lock file in each folder, so naming a child would send an author to delete one sixth of it |
| What is exempt | This build's destination, by resolved path. The walk steps over it and keeps going, so an exempt `dist` cannot shadow a stale directory sorting after it |
| Must not | Offer `exclude` as a way out. It governs what ships and never reaches the fingerprint, so it would fix the folder and leave the pin wrong |

## The template proves too little on its own, so a second gate builds real plugins

`template/` was the only build Foundry's own CI proved, and every content directory but `skills/` still carries nothing but a `.gitkeep` the build deletes before anything ships. `skills/` has held one real skill, `feedback`, since the `/feedback` work landed, which is now what `check_skills_are_one_level_deep` and the `provides` check actually run against. Its `exclude` is still five flat top-level names: nothing nested, nothing globbed, nothing dependent on another plugin, nothing negated, and `take` still has no dependency to draw from. A change to `exclude`, to a dependency `take`, or to skill nesting can still break every plugin actually built with Foundry while the template job prints green.

`.github/checks/repos.py` closes that hole directly: it builds the plugin repositories that actually exist and compares what came out against a recorded baseline. The baseline is per harness folder: every relative file path against a digest of that file's bytes, plus that folder's own `contents` fingerprint read out of its lock file. `--record` writes it; every other run compares against it.

**The fixtures half runs in CI as the `repos` job. The rest runs only where the repositories are.** A runner has no `repos.local`, because that file is gitignored, so a clone builds the four fixtures and nothing else. That is not a weaker check on the thing this page is about: the fixtures are where the glob, the negation and the precedence cases live, and the template has none of them.

| Source | What it proves |
|---|---|
| `tests/fixtures/` | Committed, so a clone runs a real check: nested paths sharing a name with a top-level exclude, a directory `exclude` cannot see without the deeper form, entries a negation reaches into |
| Whatever `repos.local` names | Real manifests, real dependency pins, real content nobody wrote for a test |

**Foundry still names no plugin.** `repos.local` and the baselines recorded from it are both gitignored, on purpose: a baseline lists every file a plugin ships, so committing one would publish a plugin Foundry is not supposed to know exists. A clone with no local file still runs a real check, against the committed fixtures alone.

## A symlink stops the build, checked twice, because copying does what fingerprinting cannot see

Nothing in Foundry considered a symlink until now: no `is_symlink`, no `symlinks=`, no `follow_symlinks` anywhere. `find_symlink` in `scripts/resolve.py` walks a plugin's tree by hand and refuses the first symlink it finds, honouring the same `SKIP_DIRS`, `SKIP_SUFFIXES` and `SKIP_NAMES` that fingerprinting already exempts, so a link inside `.venv` or `node_modules` is not a build error.

It runs from two places. `fingerprint`, covered on [Resolution](Resolution), calls it before hashing a checkout at all. `copy_dependency_content`, in this file, calls it again at the moment a `take` entry is actually copied, because that is the point a symlink would otherwise be silently dereferenced by `shutil.copytree` rather than copied.

**This is a refusal, not a resolution policy.** Deciding which links are safe to follow would need `fingerprint`'s hash and `shutil.copytree`'s copy to agree about resolution forever, which is the shape of the bug being fixed rather than a fix for it. No repository building against Foundry holds a symlink today, so nothing already shipping is stopped by this.

## Why this way, and not the other way

| Choice | We do | We rejected | Because |
|---|---|---|---|
| Where assembly happens | A scratch directory beside the destination | In place at the destination | A refusal happens partway through, and a half-written folder makes every later build into the same place refuse for the wrong reason |
| How a symlink is handled | Refuse the build and name the path | Follow it, or decide case by case which links are safe | Handling links safely needs the hash and the copy to agree about resolution forever. Naming the failure is this release's job; solving it is a later one |
| How many trees | One neutral tree, copied per harness | One tree assembled per harness | The checks that matter are about the plugin, not about a harness, and running them six times invites six different answers |
| Two sources for one item | Refuse, naming both | Last writer wins, or first writer wins silently | Picking one silently means nobody finds out which shipped |
| Where the depth check runs | Once, on the neutral tree, stopping the whole build | Per harness | The same package must expose the same skills everywhere. A per-harness answer would be the failure itself |
| Where a hook rule is checked | Once, on the neutral tree, before any harness folder exists, even though the check reads `targets` | Inside the emitter that writes hooks | A plugin whose only target prunes hooks would never have its hook file read, so a rule naming a moment that does not exist would go unread for months and then refuse a line written long ago |
| When `contents` is measured | Before the lock file is written | After | A lock file inside its own fingerprint changes the number it contains |
| Layout for one harness | The folder written **is** the plugin | Always nest under a harness name | Every existing marketplace listing points at that path, and the count of targets decides the layout so nothing changes for a plugin that ships to one place |

## Assumptions

| # | We assume | If this is wrong |
|---|---|---|
| 1 | A whole rebuild is cheap enough that no cache is worth the staleness question | Builds become slow enough that people skip them, and the folder drifts from the source |
| 2 | The filesystem rename is atomic on every platform CI runs on | A concurrent reader can see a half-moved folder, and the guarantee that nothing appears unless the build finished is gone |
| 3 | A plugin's content fits in a scratch copy per harness | Disk use scales with the number of targets, and a six-target build copies the tree six times |
| 4 | Content taken from a dependency deserves exactly the same checks as content the plugin wrote | A dependency becomes a way to smuggle past a rule the plugin itself is held to |

## Where this lives in the code

| Claim | Where |
|---|---|
| The folder is complete, and nothing resolves where it is installed | `scripts/build.py`, module docstring |
| Assembly happens in a scratch directory and is renamed into place | `scripts/build.py`, `build` |
| A destination not built by this tool is never overwritten | `scripts/build.py`, `built_by_this_tool`, checked in `build` |
| Two sources for one path is a refusal | `scripts/build.py`, `copy_dependency_content` |
| A symlink in a plugin's own content or in a dependency's taken content stops the build, checked at fingerprint time and again at copy time | `scripts/resolve.py`, `find_symlink`, called from `fingerprint` and, in `scripts/build.py`, from `copy_dependency_content` |
| `provides` is checked against the neutral tree, before any harness prunes or translates | `scripts/build.py`, `check_provides`, called from `build` ahead of `emitters.plan` |
| Placeholders are swept and an emptied directory removed | `scripts/build.py`, `drop_placeholders` |
| `exclude` is a glob checked at every level of the walk, anchored to the top level unless it carries a slash | `scripts/build.py`, `Excludes`, `_compile_pattern` and `skipping` |
| An `exclude` entry matching nothing is printed, not refused | `scripts/build.py`, `unused_exclude` |
| `contents` is measured before the lock file is written | `scripts/build.py`, `write_lock` |
| A lock file's `took` is filtered to what this folder still holds after pruning | `scripts/build.py`, `survived_take` |
| A file-level loss an emitter leaves behind is read back into the lock file and then deleted | `scripts/build.py`, `take_left_behind`, and `LEFT_BEHIND_NAME` |
| One harness means the folder is the plugin; more means one folder each | `scripts/build.py`, `build`, and `write_release` for the record beside them |
| Which two directories are skipped by resolved path, and why | `scripts/build.py`, `copy_own_content` |
| The skill depth check runs once, on the neutral tree | `scripts/emitters/__init__.py`, `check_skills_are_one_level_deep` |
| The hook rule check runs on the neutral tree and reads `targets` | `scripts/emitters/contract.py`, `check_rules` and `check_rule`, called from `scripts/build.py`, `build`, after `check_provides` |
| Real plugin repositories are built and compared against a recorded baseline | `.github/checks/repos.py`, `describe` and `compare` |
| The list of repositories to build, and the baselines recorded from it, are gitignored | `.github/checks/repos.py`, `LOCAL_LIST` and `LOCAL_BASELINES`, argued in the module docstring |

## Still open

| # | Open question | Who decides |
|---|---|---|
| 1 | Whether the build should refuse a plugin whose source layout it had to reshape, rather than reshaping it | Pi |
| 2 | Closed. A committed `dist/` no longer moves the plugin's fingerprint quietly: it stops the build and names itself, so the question of whether it belongs in the repository answers itself the first time anyone builds | Decided |
