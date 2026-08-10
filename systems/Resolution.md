# Resolution settles every version question once, when the plugin is published

It answers which Foundry applies, which dependencies are in play, and the exact fingerprint of each, then writes the answer down so nothing has to be worked out again.

> **Status:** stable

## Verdict

- Resolution runs inside a plugin repository, never inside Foundry, and never on the machine a plugin is installed on. **Once the folder is built, no version, pin or dependency question is left.** Stencil renders text already inside that folder, which is a different question and is covered on [Stencil](Stencil).
- Three questions get settled: which Foundry version applies, whether the generation is compatible, and whether anybody disagrees about a dependency.
- **Every disagreement is a refusal.** Two dependencies wanting different builds of a third is a real disagreement with no correct answer, so it stops and names both sides. It never picks the newer one, because nobody is watching to catch it.
- A fingerprint is the hash of sorted paths plus their bytes, truncated to twelve hex characters. A rename counts as a change; file order never does. **The path is hashed POSIX-style**, so the separator is always `/` regardless of platform, and Foundry promises nothing about building on Windows beyond that: a checkout with different line endings still hashes different bytes, because the bytes really did change.
- **Reading the manifest itself is fail-closed.** An unrecognised top-level key and a missing `version` are both refused before any other field is read, rather than the key being silently ignored or the version silently defaulting to `0.0.0`.
- **The `.foundry` cache is outside every fingerprint**, because a pin has to mean the same thing on two machines and one of them has built before.
- **A folder the build wrote is inside every fingerprint.** Nothing exempts the directory `--out` points at, so a checkout that has been built into fingerprints differently from a clean clone, and both READMEs tell an author to delete that folder or build outside the tree before reading a pin.

## The patterns this instantiates

| Pattern | Verdict | One line |
|---|---|---|
| Content-addressed identity | use | The same method Go uses for module contents |
| Minimum version selection | use | The newest version anybody asked for, never newer |
| Fail closed on conflict | use | A disagreement stops the build and names both claimants |
| Resolution at publish time | use | The answer is computed once and written into the folder |
| Automatic conflict resolution | rejected | The npm and pip shape. Rejected because the loser is silent |
| Lock file as input | rejected | Nothing reads the lock file to reproduce a build. It is history |

## What resolution is

A depth-first walk over the plugin and everything it depends on, reading each manifest once, followed by three checks that either pass or stop the build. It produces one JSON answer that [Build](Build) turns into a folder.

| Part | Does | Must not |
|---|---|---|
| The walk | Reads each manifest once, tracking the path taken | Read a manifest twice, or report a cycle as a stack overflow. It reports the actual loop |
| Reading one manifest | Refuses an unrecognised top-level key and a missing `version`, before any other field is read | Silently ignore a key, or default a missing version to `0.0.0` and ship that into every harness manifest and lock file |
| The generation check | Refuses when a plugin needs a different first version number | Attempt a workaround. A major change means something that used to work no longer does |
| Version selection | Picks the newest version anybody asked for | Pick anything newer than that, or anything newer than the running tool |
| The fingerprint | Names the exact contents of a source checkout | Exempt anything `SKIP_DIRS`, `SKIP_SUFFIXES` and `SKIP_NAMES` do not name, or hash a symlink instead of refusing it. `.foundry`, `.git`, `.github`, `.claude`, caches and the manifest itself are outside it. A folder the build wrote is not |
| The pin check | Confirms everybody agrees, and that the copy on disk is the copy expected | Pick a winner. A disagreement means somebody has to choose, deliberately |

## How it moves

```mermaid
flowchart LR
  m[Root manifest] --> walk[Walk dependencies, depth first]
  walk --> gen{Same Foundry generation?}
  gen -->|no| stop1[Refuse: name the migration]
  gen -->|yes| pick[Choose the newest version asked for]
  pick --> fp[Fingerprint every source checkout]
  fp --> pins{Everybody agrees?}
  pins -->|no| stop2[Refuse: name both claimants]
```

A passing run returns the settled answer: the plugin, its version, the chosen Foundry, which Foundry actually ran the build, and every dependency with its own fingerprint.

## The three rules, and what each prevents

| Rule | What it does | What it prevents |
|---|---|---|
| A plugin declares the **oldest** Foundry it works with | The answer is the newest version anybody actually asked for, never newer | A build quietly landing on a version nobody requested |
| A major version bump is the only signal something breaks | The build stops and names which migration document to read | A silent breakage discovered by whoever installs the folder |
| A pin names one exact build, forever | Two different pins for the same dependency stop the build | Following a moving target, and shipping against something the plugin was never built with |

**The migration document is named oldest generation first.** Naming it in the order the two numbers happened to appear would, whenever the plugin is ahead of the tool, point at a document that will never be written, and a refusal with no next step is a bug.

## `fingerprint` cannot see a symlink safely, so it refuses instead of hashing one

`rglob("*")` combined with `is_file()`, the walk `fingerprint` used before this, gets a symlink wrong two different ways. It never descends into a symlinked directory, so nothing beneath one was ever hashed, and `is_file()` reports true for a symlinked file, so that file's current bytes get hashed under the link's own name as though it were an ordinary one.

`find_symlink` walks the same tree by hand instead, asking `is_symlink()` directly rather than what kind of thing sits on the other end, and `fingerprint` calls it before it hashes a single byte. Any symlink under the root, outside `SKIP_DIRS`, `SKIP_SUFFIXES` and `SKIP_NAMES`, stops it. [Build](Build) covers where this same check runs a second time, at the moment a dependency's content is actually copied.

**The guarantee this protects is what a pin means.** A symlinked directory was invisible to the hash while `shutil.copytree` dereferences and copies it whole, so a pin could stay byte-identical while what a copy of that same root actually copies moves underneath it.

## A build's output left in a checkout stops the fingerprint, and the `.foundry` cache does not

Two things a build leaves inside a checkout look alike and are treated differently, and neither is hashed. Foundry writes `.foundry` at a name it chose, so it skips that name forever. It does not choose where `--out` points, so it cannot skip an output directory by name. It can recognise one: `foundry.lock.json` and `foundry.release.json` are written by nothing else, so a directory holding either is a release this tool wrote, whatever it is called.

| What a build leaves behind | What `fingerprint` does | Because |
|---|---|---|
| `.foundry`, the cache the bootstrap stub writes | Skips it, silently | It appears on a repository's first build and never leaves, so counting it would mean no repository that had ever been built could be pinned against |
| A directory holding a lock file or a release record | **Refuses, and names the path** | It is a release, not source. Hashed in, the same checkout pins differently once it has been built. Copied in, a whole previous release lands inside the folder people install |
| The destination of the build currently running | Skips it, by resolved path | The build knows that path, so nothing is being guessed. This is what keeps `--out dist` working when it is run twice |

**So a pin is still read from a checkout that has not been built into, and that is now enforced rather than asked for.** The two ways out are unchanged: delete that folder, or point `--out` outside the tree. `exclude` is not a third, and the refusal says so, because `exclude` governs what ships and never reaches the fingerprint, so it would leave the pin wrong while looking like a fix.

The silent version of this was worse than the refusal it replaced. `fingerprint` answered with a different number and said nothing, and `copy_own_content` skipped only the destination of the build in front of it, so a release left at one path while the next build went to another was ordinary content: reproduced as a `claude-code/` folder holding seven lock files, with `shipped.py` passing it.

## Why this way, and not the other way

| Choice | We do | We rejected | Because |
|---|---|---|---|
| When resolution happens | Once, in the publisher's CI | On the user's machine, at install | A conflict on a user's machine happens where nobody can fix it and the author never hears about it |
| Version selection | Newest anybody asked for | Newest available | Landing on a release nobody requested is how a build changes behaviour without a commit |
| Two pins disagreeing | Refuse, and name both claimants | Pick the newer one | Nobody is watching a build that succeeded. The choice would be made by a tool and reviewed by nobody |
| What identifies a dependency | The fingerprint of its source checkout | Its version string | A version is a claim an author makes. A fingerprint is a fact about bytes |
| Whether `.foundry` counts | Excluded from every fingerprint | Include everything in the checkout | The same source would otherwise fingerprint differently depending on whether it had ever been built, and on which Foundry versions it happened to have cached |
| Whether a build's output counts | Refused wherever it is found, and recognised by the files only Foundry writes | Exempt a conventional output name such as `dist` | Exempting by name is still rejected, for the reason it always was: it would guess, and a guessed exemption silently drops a directory somebody else's repository keeps for something entirely different. Recognising a release by `foundry.lock.json` is not a guess, and refusing is not exempting. The directory stays inside the fingerprint's reach; the build stops instead of hashing it |
| How the path is hashed | `as_posix()`, always `/` | The platform's own separator | macOS and Linux already produce identical bytes either way, so nothing published moves. A platform-native separator would only diverge on Windows, where Foundry makes no build promise to begin with |
| What the lock file is for | History, read by people | An input that reproduces a build | A lock file that is read becomes a second source of truth, and it drifts from the manifest |

## Assumptions

| # | We assume | If this is wrong |
|---|---|---|
| 1 | A dependency's source checkout is available at build time, at a path the manifest names | Resolution cannot fingerprint it and the build stops. There is no fetch step to fall back on |
| 2 | Twelve hex characters is enough to make a collision uninteresting | Two different dependency builds pin identically and the check passes on a false match |
| 3 | Semantic versioning holds for Foundry itself: only the first number breaks things | A minor release breaks a plugin, and the generation check passes it through |
| 4 | Disagreements are rare enough that refusing is a guard rather than an obstacle | Authors start editing pins to make builds green, which is the failure the refusal exists to prevent |

## Where this lives in the code

Everything on this page is `scripts/resolve.py`.

| Claim | Where |
|---|---|
| Resolution runs in the plugin repository, not in Foundry | Module docstring, first paragraph |
| Nothing is resolved on a user's machine | Module docstring, second paragraph |
| Newest asked for, never newer | `choose_foundry` |
| A newer requirement than the running tool is refused | `choose_foundry`, the `FOUNDRY TOO OLD` refusal |
| A generation mismatch names the migration document, oldest first | `check_foundry_major` |
| Two pins for one dependency stop the build, and nothing is picked automatically | `check_pins`, the `DEPENDENCIES DISAGREE` refusal |
| The fingerprint is sorted paths plus bytes | `fingerprint` |
| A symlink stops `fingerprint` before anything is hashed | `find_symlink`, called from `fingerprint` |
| The path is hashed POSIX-style, and nothing is promised about Windows beyond that | `fingerprint`, the `as_posix()` call and its docstring |
| An unrecognised top-level key is refused before any field is read | `check_unknown_keys`, called first inside `read_manifest` |
| A missing `version` is refused | `read_manifest` |
| `.foundry` is outside every fingerprint, and why | `SKIP_DIRS`, and the commentary above it |
| A release left in a checkout stops `fingerprint` before anything is hashed | `find_release`, called from `fingerprint`, and `built_by_this_tool` which decides what a release is |
| Nothing exempts a folder the build wrote by its name | `SKIP_DIRS`, `SKIP_SUFFIXES` and `SKIP_NAMES`, which name no output directory between them |
| Resolution is told this build's own destination and nothing else | `resolve`, whose `exempt` argument reaches the plugin being built and never a dependency |
| A cycle is reported as the actual loop | `collect`, the `DEPENDENCY LOOP` refusal |

## Still open

| # | Open question | Who decides |
|---|---|---|
| 1 | Whether a dependency should ever be fetched rather than required to be on disk already | Pi |
| 2 | Whether twelve hex characters stays the fingerprint length once more than a handful of plugins exist | Pi |
| 3 | Whether the build should refuse an `--out` pointing inside the plugin at all. Leaving the folder there is no longer silent, so this is now a question about whether the documented `--out dist` should exist rather than about correctness | Pi |
