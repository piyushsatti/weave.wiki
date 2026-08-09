# Foundry wiki

**Foundry is a build tool.** It runs inside a plugin repository's own CI, once per release, and turns that repository's source into one finished folder per agent harness the plugin names.

> **Status:** stable

Foundry holds no plugins of its own: every plugin lives in its own repository, with its own version and its own releases.

## Start at [Architecture](Architecture)

Six pages, one per part, each answering what it is, how it moves, why it is built that way rather than the obvious alternative, what it assumes, and what it leaves open. That page is the map. Nothing under it is written to be read in order.

## This wiki is the source of truth for architecture

Owner ruling, 2026-08-09. What Foundry is supposed to be lives here: the rules, the manifest format, how each part works and why. The repository keeps only what a person working in one file needs. **A settled decision is written and read in [Decisions](Decisions), never in the repository**, which is where the architecture decision records used to live.

Operating model: **wiki says why · issues say what and how · code is what is.**

The pages are written first and the code is written against them. That order is deliberate. The failures this wiki exists to prevent were all locally reasonable decisions with nothing to be measured against.

## What is where

| Layer | Pages | Use it when |
|---|---|---|
| **Spine** | [Architecture](Architecture) | You want to know what Foundry is, or which page to read next |
| **Systems** | Six pages linked from the spine | You are working on one part and need its rules and its seams |
| **Environments** | [Environments](Environments), then one page per harness | You are shipping to a harness and need to know what reaches it, how it installs, and what it cannot carry |
| **Decisions** | [Decisions](Decisions) | You need to know whether something was already settled, what was rejected and why, or what a decision deliberately left open |
| **Vocabulary** | [Glossary](Glossary) | A word on a page is doing more work than it looks like |
| **Rulebook** | [Page contract](Page-contract) · [Organization](Organization) · [Style](Style) · [Writing](Writing) · [Publishing](Publishing) · [Page template](Page-template) | You are writing a page here |
| **Engineering** | [Code style](Code-style) · [Code documentation](Code-documentation) · [Process](Process) | You are writing code or planning work |

## Currency, stated honestly

- Foundry is at **0.1.1**. The **system pages** were written 2026-08-09 against the code at that date.
- The **environment pages** each carry the date their claims were last checked. This ecosystem moves faster than this wiki does, and three of the nine environments changed during the two-day survey the pages are drawn from: Codex, Kiro and Windsurf.
- **Stencil is decided and unbuilt, and it is what 0.2.0 is for.** Every mention of it says so. Its runtime half is scoped to Claude Code, the only harness Foundry has a hook vocabulary for, and support for the other five is out of scope for now.
- **A decision is not a promise that the code does it.** Of the six, three are built, two describe code that does not exist yet, and one is a rule that holds only while people follow it. [Decisions](Decisions) says which is which.
- **The plugin pages are gone.** review-library, crucible, plan-orchestrator, devtools, meditate and manifold were each converted into a repository of their own, and their documentation goes with them. None of the six has a remote yet, so those pages have nowhere to be read until one exists. cartographer was not converted: it is parked, has no repository at all, and its pages went with the rest.

## The one thing to know before trusting a page

**Foundry currently breaks one of its own rules, and the pages say so rather than reading as settled.** A plugin is supposed to bring what it has unchanged, but `exclude` names only a top-level entry, so five plugin repositories were made to move their own files to fit the tool.

Every page here names its own holes. Where something is decided but not built it is marked, every system page and every decision page ends in a `Still open` table, and for several of those questions this wiki is the only place they are written down. **A page that reads as settled throughout is lying, and that is worth reporting.**
