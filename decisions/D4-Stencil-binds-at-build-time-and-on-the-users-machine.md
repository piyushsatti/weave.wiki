# Stencil binds at build time and on the user's machine

> **Status:** accepted 2026-08-09, decided by Pi · **Built: no.** Nothing described here exists in code · Amends [Foundry holds no plugins](D1-Foundry-holds-no-plugins) by narrowing one invariant, and supersedes none of it

## The decision

Foundry gains a template language for the markdown a plugin ships. It is called **Stencil**, and a source file carries the extension before the markdown one: `SKILL.stencil.md`. The rendered file the harness reads stays `SKILL.md`.

It binds in two places: **build time**, in the plugin's own CI, and **runtime**, on the machine the plugin is installed on. The runtime half runs as two hooks the plugin itself ships.

## Why

**The motivation is eighteen dangling cross-references, not duplication.** The original argument was that the corpus repeated enough content to justify a language. Measured against the pre-split tree it did not hold: zero duplicate files, and the build already composed content across a dependency boundary.

What did hold is a different fault. A shipped skill states in prose which other skills use it, and names skills the installing user may not have. After the split those names belong to other repositories, and reaching another repository is the one thing resolution is forbidden to do. Nothing reads skill prose, so nothing catches it now and nothing would catch it later.

**A build-time answer would be the author's guess.** At build time a plugin knows what it ships and nothing about what sits beside it after install. Only the installed machine knows both. That is the whole argument for a runtime bind, and it is the only argument for one.

Two hooks are needed rather than one, and that is a fact about the harness rather than a preference. The skill listing is built from frontmatter before any tool runs, so a hole in a description is only reachable at session start. Arguments arrive in the tool input, so there is no earlier moment at which they exist.

## What it forecloses

| No longer possible | Because |
|---|---|
| The build reading the machine it runs on, so CI and a laptop produce different folders | The capability set the build stage may read is a declared input, never live state |
| A shipped folder whose bytes depend on when it was built | A build-time-only template resolves byte-identically across runs and machines |
| An availability check that is really the author's guess about someone else's install | The check reads what is actually installed, across plugin boundaries |
| A hole that renders empty and ships as a sentence with a word missing | An unresolvable hole stops the run and names the file, the hole, and the layer it looked in |
| A resolver that cannot be re-run after the environment changes, or after failing halfway | The source is never consumed |
| A skill that documents this language being mangled by it | Fenced code, inline code spans and an escaped opening brace are never resolved |
| An installed plugin reaching the network, or writing into another plugin's folder | Nothing the resolver does fetches anything or writes outside the installed folder |

## Consequences

- **One invariant is narrowed, not broken.** "Nothing resolves on a user's machine" becomes "nothing on a user's machine fetches, and nothing assembles a folder." The property that sentence exists to protect, that two installed plugins cannot conflict, survives untouched.
- **Nothing in the hook vocabulary changes.** Both moments, the optional matcher, and running a script from inside the installed folder are all already expressible.
- The installed folder changes after install. The lock file records the bytes that shipped, so it stays true about what shipped and stops describing what is on disk. Any future check comparing the two would be wrong, and this is the reason.
- Two of six harnesses cannot run the runtime stage. Agent Plugins 1.0.0 defines no hook component and OpenCode has no declarative hooks, so those folders ship the source unresolved or take a waiver.
- A resolver that fails at session start must fail loudly and leave the source in place. A silently half-resolved skill is the same class of failure as a silent drop.
- The full shape, its guarantees, its costs and what is still open is on [Stencil](Stencil).
