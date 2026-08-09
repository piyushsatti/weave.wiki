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
| The collision check | Credits every content item to whoever wrote it | Let a second writer win. Two sources for one path is a refusal naming both |
| The `provides` check | Confirms every claim exists in the neutral tree | Pass a claim that is merely plausible. It checks the tree that was assembled, not the manifest, and it runs before any harness prunes or translates anything |
| The depth check | Refuses a skill more than one level under `skills/` | Warn. Some harnesses look one level down and some recurse, so the failure is invisible on half the list |
| The hook rule check | Reads `hooks/hooks.yaml` once, against the six moments and against `targets` | Wait for an emitter to look at the file. A plugin whose only target prunes hooks would never have its rules read, and a broken guard would sit there until somebody added a harness |
| The lock file | Records what actually went in, per harness | Be read to reproduce a build. It is history, not instructions |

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

## Two directories are skipped by resolved path, not by name

`--out dist` is the command the template gives everybody, and it puts both the destination and the staging directory inside the plugin being read.

| Path | What happens if it is not skipped |
|---|---|
| The destination | The second `--out dist` copies the whole of the first run's release into the new one, and the third copies the second's copy of the first |
| The staging directory | It is created beside the destination, so `--out dist` puts it in the plugin root, and copying that root copies the staging directory into itself until the path is too long for the filesystem |

The second fails on the **first** build, not the second. Both are matched by resolved path because `dist` is a convention in a README and the flag takes anything.

## Why this way, and not the other way

| Choice | We do | We rejected | Because |
|---|---|---|---|
| Where assembly happens | A scratch directory beside the destination | In place at the destination | A refusal happens partway through, and a half-written folder makes every later build into the same place refuse for the wrong reason |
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
| `provides` is checked against the neutral tree, before any harness prunes or translates | `scripts/build.py`, `check_provides`, called from `build` ahead of `emitters.plan` |
| Placeholders are swept and an emptied directory removed | `scripts/build.py`, `drop_placeholders` |
| `contents` is measured before the lock file is written | `scripts/build.py`, `write_lock` |
| One harness means the folder is the plugin; more means one folder each | `scripts/build.py`, `build`, and `write_release` for the record beside them |
| Which two directories are skipped by resolved path, and why | `scripts/build.py`, `copy_own_content` |
| The skill depth check runs once, on the neutral tree | `scripts/emitters/__init__.py`, `check_skills_are_one_level_deep` |
| The hook rule check runs on the neutral tree and reads `targets` | `scripts/emitters/contract.py`, `check_rules` and `check_rule`, called from `scripts/build.py`, `build`, after `check_provides` |

## Still open

| # | Open question | Who decides |
|---|---|---|
| 1 | Whether the build should refuse a plugin whose source layout it had to reshape, rather than reshaping it | Pi |
| 2 | Whether `dist/` belongs in the repository at all. Committing it moves the plugin's own fingerprint, so anything pinning it sees a different number | Pi |
