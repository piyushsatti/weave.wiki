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

## A disposable tag proves the commit that then gets the version

`ci.yml` no longer wakes on a push or a pull request. It is callable only, and two workflows call it: `gate.yml` on a tag named `gate-*`, and `release.yml` on a tag named `v*`, which first checks the tag against `VERSION`.

| Step | What happens |
|---|---|
| 1 | Push a disposable tag at the commit being considered |
| 2 | The gate runs everything CI proves |
| 3 | It passes, and the version tag goes on **the same commit**. That is the release |

**The version tag has to name the commit the disposable tag named.** If anything lands in between, the release was never the thing that was proved and the gate is decoration. A disposable tag is never reused either, because moving a pushed tag is a force update.

**What this costs, stated rather than buried: nothing validates `main` any more.** A red commit can sit on the default branch until somebody tags. That was accepted deliberately, because Actions minutes are a real budget and a job on every commit spends them on work nobody is about to ship. The counterweight is running the whole set locally before pushing.

## Every plugin inherits a `/feedback` skill

`template/skills/feedback/SKILL.md` walks a person through filing a GitHub issue against the repository in front of them, saying what went wrong and what is going right.

**Who owns the problem is decided by whoever picks the issue up, not by whoever files it.** A fault that is that plugin's own is fixed there. A fault that is Foundry showing through it is fixed there if a workaround exists and filed upstream against Foundry as well.

It ships through the template because Foundry's build has no channel that injects its own content into a plugin's folder, and giving it one would break both [Foundry holds no plugins](D1-Foundry-holds-no-plugins) and [a plugin brings what it has](D6-A-plugin-brings-what-it-has-unchanged). A new repository gets it free. A repository that already exists copies it in once, which makes it the third file copied by hand.

**It replaces rigorous verification that the restored plugin layouts are correct.** Those go back, and a layout that is still wrong surfaces as an issue rather than as a red build.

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
