# Every settled question, and whether the code has caught up

Six decisions. Each page is named by its conclusion, so a link reads as a sentence and the number is only an address.

> **Status:** stable

## The record

| Decision | Settles | Accepted | Built |
|---|---|---|---|
| [Foundry holds no plugins](D1-Foundry-holds-no-plugins) | What Foundry is, and where plugins live | 2026-08-09 | yes |
| [One source, one release, one folder per harness](D2-One-source-one-release-one-folder-per-harness) | What Foundry emits, and which standards it adopts | 2026-08-09 | yes |
| [Six hook moments, and a waiver that lives on the rule](D3-Six-hook-moments-and-a-waiver-on-the-rule) | The neutral hook vocabulary, and where a hook waiver goes | 2026-08-09 | yes, and `only` cannot take effect yet |
| [Stencil binds at build time and on the user's machine](D4-Stencil-binds-at-build-time-and-on-the-users-machine) | The template language, and the narrowing of one invariant | 2026-08-09 | **no** |
| [Foundry is atomic and is never split](D5-Foundry-is-atomic-and-is-never-split) | Whether any part of Foundry may be taken on its own | 2026-08-09 | yes |
| [A plugin brings what it has, unchanged](D6-A-plugin-brings-what-it-has-unchanged) | Who adapts when the tool and the repository disagree | 2026-08-09 | **no, and the tool currently breaks it** |

## Superseded

**Materialized plugin bundles**, accepted 2026-07-12, is history and has no page. It chose a single repository with an internal shared `library/`, gitignored build output published to one `release` branch, and a Rule-of-Three promotion gate. [Foundry holds no plugins](D1-Foundry-holds-no-plugins) replaced the monorepo, the shared library and the single release branch. Two of its choices survive inside the current design: copied content rather than symlinks, and the version living in one place only.

## How to read this set

- **A decision is cited, never restated.** If a page has to explain a decision at length, the decision record is wrong and gets fixed instead.
- **A decision is not a promise that the code does it.** The `Built` column above is the honest answer, and two of the six say no.
- **Never cite one by its bare number.** The link text carries the conclusion.
