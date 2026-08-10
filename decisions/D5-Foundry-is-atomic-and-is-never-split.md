# Foundry is atomic and is never split

Whether any part of Foundry may be taken on its own is settled here.

> **Status:** accepted 2026-08-09, decided by Pi · **Held as a rule, not built in code.** It constrains what may be proposed, and one repository created before it still exists

## The decision

**Foundry is one repository, and it is never broken into a marketplace, a bundle, a template repository, or a package.** You take all of it or none of it, and there is no picking and choosing. A template repository was created and pushed hours before this was decided and is still undeleted, so the sentence above is what holds from now on rather than a description of today.

## Why

The proposal that triggered this was to split the starting shape into its own template repository, so that "Use this template" would hand somebody a clean repository without Foundry's tests and tooling in it. The reasoning was locally sound and the conclusion was wrong.

**The thing being removed is the thing that makes the rest work.** A template language for skills and markdown gives build-time and runtime configuration on agents and skills, and that feature needs the tests at the edges to show what went wrong. Splitting the source from the tooling removes exactly the surface on which the next feature is developed.

That argument is Pi's own, stated when he rejected the split on 2026-08-09, and it is recorded here because it is recorded nowhere else. A reader checking `CLAUDE.md` or `TODO.md` finds the conclusion and not the reasoning, so this page is the citable source for it rather than a restatement of one.

The second reason is what Foundry promises. Follow the structure, put your MCP servers here, your skill files here, your agent files there, and when your repository cuts a release it compiles to whatever platform it needs to, automatically. That promise is one thing making one guarantee. A plugin author holding three quarters of Foundry has no such guarantee, and nothing in the build can tell which quarter is missing.

## What it forecloses

| No longer possible | Because |
|---|---|
| A separate template repository | The starting shape and the tooling ship together |
| Taking the manifest format without the build tool, or the build tool without Stencil | A plugin takes all of Foundry or none of it |
| A "Foundry lite" that skips the tests | The tests are how a change to the tool is proved, and a fork without them cannot prove one |
| A structural split arriving as a step inside a plan for something else | A change to Foundry's shape gets its own decision record here, agreed before any work starts, and is never inferred from a plan |

## Consequences

- **Whether Foundry holds a catalog is a separate question, settled on [Foundry holds no plugins](D1-Foundry-holds-no-plugins) and not here.** This decision is about the build tool, the starting shape and the tests shipping as one inheritance; it says nothing about whether a catalog file travels with them, and it forecloses nothing about `.claude-plugin/marketplace.json` leaving Foundry once each plugin it names has a repository of its own.
- The rule about taking all of Foundry or none, which already governed plugin authors, now governs Foundry's own shape too. They are the same rule at two scales.
- **What "Use this template" should hand somebody is still open**, because this decision says the answer is not a second repository. A repository generated from the current template cannot build, since the plugin manifest sits one directory down from where the build tool looks.
- **The undeleted template repository named in the decision above is the one live contradiction of it.** It was created, pushed and marked as a template on 2026-08-09, hours before the split was rejected. Deleting it is outstanding work, tracked in the repository's `TODO.md`.
- Anything that would be genuinely useful on its own belongs to somebody else's repository with a pin pointing at it, not to a piece of Foundry carved off.

## Still open

This decision ruled out an answer without supplying another one, so the question it ruled on is still the question.

| # | Open question | Who decides |
|---|---|---|
| 1 | What "Use this template" should hand somebody, now that the answer is not a second repository. GitHub copies a repository root, so copying `template/` by hand is the workaround and not the answer | Pi |
