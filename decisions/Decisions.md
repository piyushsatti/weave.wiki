# Every settled question, and whether the code has caught up

Seven decisions. Each page is named by its conclusion, so a link reads as a sentence and the number is only an address.

> **Status:** stable

## The record

| Decision | Settles | Accepted | Kind | Built |
|---|---|---|---|---|
| [Foundry holds no plugins](D1-Foundry-holds-no-plugins) | What Foundry is, and where plugins live | 2026-08-09 | code | yes |
| [One source, one release, one folder per harness](D2-One-source-one-release-one-folder-per-harness) | What Foundry emits, and which standards it adopts | 2026-08-09 | code | yes |
| [Six hook moments, and a waiver that lives on the rule](D3-Six-hook-moments-and-a-waiver-on-the-rule) | The neutral hook vocabulary, and where a hook waiver goes | 2026-08-09 | code | yes, though `only` cannot fire until a second hook-carrying harness exists |
| [Stencil binds at build time and on the user's machine](D4-Stencil-binds-at-build-time-and-on-the-users-machine) | The template language, and the narrowing of one invariant | 2026-08-09 | code | **no, and targeted at 0.2.0.** Nothing it describes exists |
| [Foundry is atomic and is never split](D5-Foundry-is-atomic-and-is-never-split) | Whether any part of Foundry may be taken on its own | 2026-08-09 | rule | **not a code claim.** Nothing enforces it, and one repository created before it is still undeleted |
| [A plugin brings what it has, unchanged](D6-A-plugin-brings-what-it-has-unchanged) | Who adapts when the tool and the repository disagree | 2026-08-09 | code | **yes.** Five of the six converted repositories still hold the layout they moved to fit the old rule |
| [Foundry is a compiler](D7-Foundry-is-a-compiler) | What kind of thing Foundry is, in one industry-standard word | 2026-08-10 | rule | **not a code claim, and the code already has the shape.** `scripts/emitters/` is the back end layer, and the framework removes a kind a harness cannot carry before any back end runs |

`Kind` says what an answer under `Built` is allowed to mean. **`code`** means the build tool either does this or does not, and anyone can check by running it. **`rule`** means there is nothing to build: it holds only while people follow it, and the evidence is whether anything has broken it yet.

## Superseded

**Materialized plugin bundles**, accepted 2026-07-12, is history and has no page. It chose a single repository with an internal shared `library/`, gitignored build output published to one `release` branch, and a Rule-of-Three promotion gate. [Foundry holds no plugins](D1-Foundry-holds-no-plugins) replaced the monorepo, the shared library and the single release branch.
Two of its choices survive inside the current design: copied content rather than symlinks, and the version living in one place only, because a second copy of a version key silently masks a bump.
So does one of its properties: rolling back a bad ship is repointing the release ref at the last good commit, and installs are pull-based, so they recover on the next update rather than needing anybody to be told.

## How to read this set

- **A decision is cited, never restated.** If a page has to explain a decision at length, the decision record is wrong and gets fixed instead.
- **A decision is not a promise that the code does it.** Five of the six describe code, and one of those five says no. The sixth describes no code at all, which is why `Kind` exists.
- **The questions a decision left behind are part of the decision.** All six pages end in a `Still open` table, and for several of those questions this wiki is now the only place they are written down.
- **Never cite one by its bare number.** The link text carries the conclusion.
