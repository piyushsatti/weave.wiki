# Foundry is atomic and is never split

> **Status:** accepted 2026-08-09, decided by Pi · **Built:** yes, as a constraint on what may be proposed

## The decision

**Foundry is one repository, and it is never broken into a marketplace, a bundle, a template repository, or a package.** You take all of it or none of it. Anyone who wants to use this way of building plugins uses Foundry whole. There is no picking and choosing.

## Why

The proposal that triggered this was to split the starting shape into its own template repository, so that "Use this template" would hand somebody a clean repository without Foundry's tests and tooling in it. The reasoning was locally sound and the conclusion was wrong.

**The thing being removed is the thing that makes the rest work.** A template language for skills and markdown gives build-time and runtime configuration on agents and skills, and that feature needs the tests at the edges to show what went wrong. Splitting the source from the tooling removes exactly the surface on which the next feature is developed.

The second reason is what Foundry promises. Follow the structure, put your MCP servers here, your skill files here, your agent files there, and when your repository cuts a release it compiles to whatever platform it needs to, automatically. That promise is one thing making one guarantee. A plugin author holding three quarters of Foundry has no such guarantee, and nothing in the build can tell which quarter is missing.

## What it forecloses

| No longer possible | Because |
|---|---|
| A separate template repository | The starting shape and the tooling ship together |
| A marketplace repository separate from Foundry | Foundry holds the catalog and the tooling as one thing |
| Taking the manifest format without the build tool, or the build tool without Stencil | A plugin takes all of Foundry or none of it |
| A "Foundry lite" that skips the tests | The tests are how a change to the tool is proved, and a fork without them cannot prove one |
| Proposing a structural split as part of a plan | Splitting, merging, moving, renaming or changing a contract is named by Pi first, in his own words, never inferred |

## Consequences

- The rule about taking all of Foundry or none, which already governed plugin authors, now governs Foundry's own shape too. They are the same rule at two scales.
- **What "Use this template" should hand somebody is still open**, because this decision says the answer is not a second repository. A repository generated from the current template cannot build, since the plugin manifest sits one directory down from where the build tool looks.
- A public repository named `foundry-template` was created before this decision was made, and deleting it is outstanding work.
- Anything that would be genuinely useful on its own belongs to somebody else's repository with a pin pointing at it, not to a piece of Foundry carved off.
