# Three places hold work, and each answers a different question

The wiki says why, issues say what and how, and `TODO.md` in the repository holds what is wrong and not yet an issue.

> **Status:** stable

## Where a thing goes

| It is | It goes | Because |
|---|---|---|
| A rule, a shape, a reason something is built one way | This wiki | It outlives every issue that touched it |
| A settled fork, with what was rejected | [Decisions](Decisions) | It is cited from several pages, and restating it is how two copies drift |
| A unit of work somebody will do | A GitHub issue | It has a state, an owner, and an end |
| A known defect that is not yet a unit of work | `TODO.md` in the repository | It says what is wrong and what the fix is, never how to do it |
| The order of work for something large | A plan file, outside the repository | A plan is about cost and sequence, which is the one thing an architecture page may not carry |

**A decision is not a promise that the code does it.** [Decisions](Decisions) carries a `Built` column, and two of six currently say no.

## What is open right now

The repository's `TODO.md` is the live list. As of 2026-08-09 it holds seven items, and three of them are load-bearing on everything else:

| Open | Why it matters |
|---|---|
| `exclude` cannot name a nested path | It broke [a plugin brings what it has](D6-A-plugin-brings-what-it-has-unchanged) for five repositories |
| Stencil is decided and unbuilt | [Stencil](Stencil) describes a system that does not exist |
| "Use this template" hands out the build tool | A generated repository has no manifest at its root and cannot build. [Foundry is atomic](D5-Foundry-is-atomic-and-is-never-split) says the answer is not a second repository, and the answer is not yet known |

## Versions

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
