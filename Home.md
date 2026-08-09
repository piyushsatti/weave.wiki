# Foundry wiki

**Foundry is a build tool.** It runs inside a plugin repository's own CI, once per release, and turns that repository's source into one finished folder per agent harness the plugin names. It holds no plugins of its own: every plugin lives in its own repository, with its own version and its own releases.

## Start at [Architecture](Architecture)

Six pages, one per part, each answering what it is, how it moves, why it is built that way rather than the obvious alternative, and what it assumes. That page is the map. Nothing under it is written to be read in order.

## This wiki is the source of truth for architecture

Owner ruling, 2026-08-09. What Foundry is supposed to be lives here: the rules, the manifest format, how each part works and why. The repository keeps only what a person working in one file needs, and `docs/adr/` has been retired into [Decisions](Decisions).

Operating model: **wiki says why · issues say what and how · code is what is.**

The pages are written first and the code is written against them. That order is deliberate. The failures this wiki exists to prevent were all locally reasonable decisions with nothing to be measured against.

## What is where

| Layer | Pages | Use it when |
|---|---|---|
| **Spine** | [Architecture](Architecture) | You want to know what Foundry is, or which page to read next |
| **Systems** | Six pages linked from the spine | You are working on one part and need its rules and its seams |
| **Environments** | [Environments](Environments), then one page per harness | You are shipping to a harness and need to know what reaches it, how it installs, and what it cannot carry |
| **Decisions** | [Decisions](Decisions) | You need to know whether something was already settled, or what was rejected and why |
| **Vocabulary** | [Glossary](Glossary) | A word on a page is doing more work than it looks like |
| **Rulebook** | [Page contract](Page-contract) · [Organization](Organization) · [Style](Style) · [Writing](Writing) · [Publishing](Publishing) · [Page template](Page-template) | You are writing a page here |
| **Engineering** | [Code style](Code-style) · [Code documentation](Code-documentation) · [Process](Process) | You are writing code or planning work |

## Currency, stated honestly

- Foundry is at **0.1.1**. The **system pages** were written 2026-08-09 against the code at that date.
- The **environment pages** each carry the date their claims were last checked. This ecosystem moves faster than this wiki does, and two of the nine environments changed during the two-day survey the pages are drawn from.
- **Stencil is decided and unbuilt.** Every mention of it says so.
- **The plugin pages are gone.** crucible, manifold, meditate, plan-orchestrator and cartographer each live in their own repository now, and their documentation goes with them.

## The one thing to know before trusting a page

**Foundry currently breaks one of its own rules, and the pages say so rather than reading as settled.** A plugin is supposed to bring what it has unchanged, but `exclude` names only a top-level entry, so five plugin repositories were made to move their own files to fit the tool. Where a page describes something decided but not built, it is marked. A page that reads as settled throughout is lying, and that is worth reporting.
