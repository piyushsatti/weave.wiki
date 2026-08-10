# Five places hold work, and each answers a different question

The wiki says why, [Decisions](Decisions) says what was settled and what it left open, issues say what and how, `TODO.md` in the repository holds what is wrong and not yet an issue, and a plan file holds the order of work.

> **Status:** stable

## Where a thing goes

| It is | It goes | Because |
|---|---|---|
| A rule, a shape, a reason something is built one way | This wiki | It outlives every issue that touched it |
| A settled fork, with what was rejected and what it left unsettled | [Decisions](Decisions) | It is cited from several pages, and restating it is how two copies drift |
| A unit of work somebody will do | A GitHub issue | It has a state, an owner, and an end |
| A known defect that is not yet a unit of work | `TODO.md` in the repository | It says what is wrong and what the fix is, never how to do it |
| The order of work for something large | A plan file, outside the repository | A plan is about cost and sequence, which is the one thing an architecture page may not carry |

**A decision is not a promise that the code does it.** [Decisions](Decisions) carries a `Built` column and a `Kind` column beside it. Five of the six describe code, and one of those five currently says no. The sixth is a rule, so there is nothing to build and nothing to check but whether anybody has broken it yet.

## What is open right now

The repository's `TODO.md` is the live list of defects. As of 2026-08-09 it holds ten items, and three of them are load-bearing on everything else:

| Open | Why it matters |
|---|---|
| Five repositories still hold layouts they moved to fit the old `exclude` | The tool half of [a plugin brings what it has](D6-A-plugin-brings-what-it-has-unchanged) is fixed. Putting each layout back is separate work, each repository's own to schedule and its own version bump to spend |
| Stencil is decided and unbuilt | [Stencil](Stencil) describes a system that does not exist |
| "Use this template" hands out the build tool | A generated repository has no manifest at its root and cannot build. [Foundry is atomic](D5-Foundry-is-atomic-and-is-never-split) says the answer is not a second repository, and the answer is not yet known |

**A defect is not the only kind of open thing, and the other kind never reaches `TODO.md`.** A question a decision deliberately left unsettled lives in that decision's own `Still open` table, all six carry one, and for several of those questions this wiki is the only place they are written down.

## Two more rulings are decided and not yet built

Neither has landed in code or in `TODO.md` yet. Both are marked here for the same reason [Stencil](Stencil) marks itself: a wiki describing an unbuilt thing as built is the failure this whole document exists to prevent.

| Decided | Today, instead |
|---|---|
| CI wakes on a pushed tag: push a disposable tag, let it prove the commit, then tag that same commit with the version being released. The reason is a real budget, not a preference, since GitHub Actions minutes are limited and a job on every commit spends them on work nobody is about to ship | `ci.yml` runs on every push to `main` and on every pull request, proving work whether or not it is about to ship |
| Foundry ships a `/feedback` skill, and every plugin inherits it, walking a person through filing an issue against the repository a fault actually belongs to | No such skill exists. A problem found in a plugin has no standard path back to Foundry today |

## Only the first number says something broke

Foundry uses ordinary three-number versions, and the number is a public promise to people who never announced themselves.

| Number | Owner | Changes when |
|---|---|---|
| First | Pi | Something that used to work no longer does. This is the only break signal there is |
| Second | Pi | A feature lands, or an adopted specification revises |
| Third | Claude | A fix ships |

**A careless second-number bump that actually breaks a consumer destroys the only break signal there is**, and it breaks strangers silently, because Foundry cannot enumerate who uses it.

## How a change reaches anybody

Foundry publishes a release. Consumers watch and upgrade when they choose. **Propagation is pull, with no push in front of it**, because Foundry cannot see its consumers and keeps no list of them.

A plugin may sit on an old Foundry version indefinitely. Foundry cannot run a plugin's tests, so only that plugin can approve its own upgrade.

## See also

- [Architecture](Architecture) for what the parts are.
- [Code style](Code-style) and [Code documentation](Code-documentation) for how the code is written.
- [Page contract](Page-contract) for how a page here is written.
