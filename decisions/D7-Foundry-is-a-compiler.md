# Foundry is a compiler for agent plugins

What kind of thing Foundry is, stated in one industry-standard word, is settled here.

> **Status:** accepted 2026-08-10, decided by Pi · **Held as a rule.** Nothing enforces it, and the code already has the shape the word describes

## The decision

**Foundry is a compiler for agent plugins.** One source in, one finished folder out per agent harness. The sentence that always follows it: the harnesses cannot carry the same things, and what a harness cannot represent stops the build and names it, or the author declares the loss and it is printed and recorded.

The word is used literally and not as a flourish. A front end reads and validates a manifest, one intermediate tree carries the content, and one back end per target writes that harness's folder.

Every other candidate was considered and rejected, and the table below is the record of that so the question is not reopened from nothing.

## Why

**The vocabulary was already compiler vocabulary, and nobody chose it on purpose.** `scripts/emitters/` carries the name compiler back ends carry. The framework hands each one an intermediate tree. Each declares a capability set for its target. Moments become event names and `${PLUGIN_ROOT}` becomes `${CLAUDE_PLUGIN_ROOT}`, which is lowering. The architecture arrived at the shape before anybody named it, which is the strongest evidence available that the name is the right one.

**Naming it says where a change belongs.** "Build tool" is true of make, of a shell script, and of anything else, so it settles no argument. "Compiler" does: a new harness is a back end and lands in `scripts/emitters/`, loss policy is framework and never back end, and anything that resolves at emit time is in the wrong layer. The previous first sentence carried none of that.

**The one objection that looked fatal is false.** It was argued that a compiler assumes its target can express the source, and that Foundry's whole loss policy exists because these targets cannot. TypeScript disproves it: `--target es5` is a capability target, emitting to a less capable one is called downleveling, and `tsc` refuses a feature that will not go. Unequal targets are ordinary compiler work.

**What Foundry adds is not a different category, it is a third outcome.** TypeScript errors. Pandoc loses quietly and says so in its manual. Foundry refuses, or the loss is declared, printed, and recorded in the artifact. No existing word carries that, so it stays a sentence and never becomes a noun.

## Every candidate word, and what disqualifies each

| Word | The case for it | What disqualifies it |
|---|---|---|
| **Compiler** | Front end, one intermediate tree, one back end per target, lowering, capability targets. LLVM defines a back end as transforming an intermediate representation for a target and ships a "machine code emitter". Cross-browser extension tooling already describes this exact problem as compiling one codebase into browser-specific output | Nothing. The cost is an association with machine code, paid once in the following sentence |
| **Bundler** | It resolves a pinned dependency graph | **Fails the definition outright.** A module bundler combines many source files into one or more output files. Foundry merges nothing and emits a tree, deliberately |
| **Transpiler** | Source in, source out, no lowering to machine code | Defined as source-to-source between languages at a similar level. Nothing here is a language until Stencil, and a package layout is not one |
| **Converter** | Pandoc is the closest living architecture: many readers, one abstract syntax tree, many writers, and its manual states plainly that conversion is lossy because the tree is less expressive than the formats | **A converter is expected to lose quietly.** That is the exact reputation the loss policy exists to refuse |
| **Packager** | GoReleaser is a true match for what ships today: a builder per target emitting artifacts into `dist`, many targets in one configuration | Accurate now and expiring. It has no room for a template language, a second binding stage, or a runtime |
| **Toolchain** | Covers build plus runtime once Stencil lands | Says nothing. A toolchain is a set of tools, which is a category so wide it settles no argument |

**Graceful degradation is unavailable as a name for the loss policy.** The field has spent it on runtime fault tolerance, on systems that keep working while parts fail. Borrowing it would import the wrong meaning.

## Stencil makes the word fit better, not worse

The concern was that a template language binding twice, once at build and once on the installed machine, makes Foundry something other than a compiler. It does the opposite.

| What Stencil does | What that is called |
|---|---|
| Divides evaluation into phases, with notation marking which phase a construct binds in | Multi-stage programming, and the phases are stages |
| Ships build output that still holds unresolved runtime constructs | The unresolved part is the residual, and a build that emits one is a correct build |
| Puts a resolver on the installed machine, run through a hook | A runtime. Compilers shipping a runtime is the norm, not the exception |

[Stencil binds at build time and on the user's machine](D4-Stencil-binds-at-build-time-and-on-the-users-machine) already states the two stages, and its own page says a build output holding runtime holes is correct. That sentence is a definition of a residual, reached without the word.

**There is no bundle time.** Resolution and emitting are both build stage. The phrase appeared once in `TODO.md` and was a mis-borrow, now corrected.

## What it forecloses

| No longer possible | Because |
|---|---|
| Calling any part of this bundling | Nothing merges. The word is wrong by its own definition and was already used once incorrectly |
| Naming the loss policy "graceful degradation" | The field uses it for runtime fault tolerance. A borrowed word brings its meaning with it |
| Framing Stencil as something other than staged evaluation | It is multi-stage compilation with a residual, and describing it any other way loses the precision already achieved |
| Describing Foundry as a package manager, however loosely | A package manager acts on a user's machine, and nothing here resolves there. See [Foundry holds no plugins](D1-Foundry-holds-no-plugins) |
| Settling a layering argument with "it is a build tool" | That phrase is true of everything and decides nothing, which is why this page exists |

## Consequences

- **`scripts/emitters/` keeps its name, and the name is now load-bearing rather than incidental.** A new harness is a back end and lands there. Loss policy is framework and never back end, which the code already enforces by deleting a kind a harness cannot carry before `emit` runs.
- Five surfaces lead with the word: the GitHub description, `README.md`, `CLAUDE.md`, [Home](Home) and [Architecture](Architecture). The first of those was empty until this decision.
- **The loss policy stays a sentence.** It is stated immediately after the word, everywhere the word appears, because the word does not carry it.
- This page changes no code and moves no fingerprint. It names what was already built.
- `meta/Page-contract.md` counts a seventh decision page, twenty-seven shaped pages, and forty in total. Its own rule is that a mismatched sum means a page was added without a shape.

## Still open

**Nothing.** Both questions this page opened were settled the same day, and they are recorded rather than deleted so the page still shows what was genuinely unsettled when the decision was taken.

| Was open | Settled | How |
|---|---|---|
| Whether [Glossary](Glossary) defines Foundry itself, having defined every term around the thing and never the thing | 2026-08-10, Pi | It does, as the first row, before `plugin` |
| Whether **harness** belongs in a first sentence read by people who have never met the word | 2026-08-10, Pi | It stays. The glossary's first row is now the place a reader looks it up, which is the argument that was missing when the question was asked |
