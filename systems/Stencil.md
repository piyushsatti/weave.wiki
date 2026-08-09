# Stencil binds twice, and the second bind is on the user's machine

The template language for the markdown a plugin ships. Decided 2026-08-09, and **not built**: nothing on this page exists in code yet.

> **Status:** decided 2026-08-09 · **Built: no** · **Targeted at 0.2.0**, ruled by Pi on 2026-08-09. Nothing on this page ships before that release, and the release is named by it

## Verdict

- **Decided and unwritten.** Every statement here describes what Stencil is meant to be. No part of it is implemented, and a build today does no content transformation of any kind on a skill body.
- A source file carries the extension before the markdown one: a skill written in Stencil is `SKILL.stencil.md`, and the file the harness reads stays `SKILL.md`.
- **It binds in two places**: build time, in the plugin's own CI, and runtime, on the machine the plugin is installed on.
- **The runtime half exists for exactly one reason.** Whether a skill belonging to a different plugin is installed is only knowable where both are installed, and a plugin's build is forbidden from looking outside its own repository.
- **Stencil's runtime half is supported on Claude Code, and support for the other five harnesses is not considered now.** It may or may not come. The runtime half runs where Foundry can express a hook, and Claude Code is the only harness Foundry has a hook vocabulary for. The other five folders ship the source file unresolved, or their author writes a waiver.
- **This narrows an invariant rather than breaking one.** "Nothing resolves on a user's machine" becomes "nothing on a user's machine fetches, and nothing assembles a folder."

## The patterns this instantiates

| Pattern | Verdict | One line |
|---|---|---|
| Staged evaluation, later stages surviving earlier ones byte-identical | adopt | Build output that still holds runtime holes is a correct build output |
| A total language, no recursion and no loops, as Dhall | adopt | Termination comes from the grammar, never from a step limit |
| Hermetic build with declared, hashed inputs, as Starlark | partial | Build time only. The runtime stage reads live state, deliberately |
| Lexically isolated inclusion, as Jinja's import rather than its include | adopt | An included skill sees what the use site binds and the ambient layers, nothing else |
| Logic-less templating, as Mustache | rejected | The conditional is the feature |
| Textual inclusion with dynamic scope, as the C preprocessor | rejected | The reason inclusion is lexical above |
| Content-addressed imports with integrity hashes | rejected | Foundry already pins by fingerprint, at a layer below this one |
| Availability-filtered inline enumeration | absent | Not expressible in version one. Only bullet form works, and the separator problem was measured |

## What Stencil is

A template language for the markdown a plugin ships, resolved in two stages that never overlap. The build stage runs in the plugin's own CI and settles everything a publisher can know. The runtime stage runs on the installed machine and settles everything only that machine can know.

| Part | Does | Must not |
|---|---|---|
| Build stage | Resolves build-time constructs and static composition inside the neutral tree, after dependency content arrives and before anything is claimed or counted | Read live machine state, read outside the tree it was given, reorder or reformat a byte no construct named, or resolve a runtime construct |
| Runtime stage | Reads the shipped source beside it, resolves against live state, writes the resolved file into the installed folder | Fetch anything, write outside the installed folder, consume the source, or leave a half-written file behind on failure |
| The neutral tree | Carries resolved content and unresolved runtime constructs at the same time | Distinguish the two. An emitter must not need to know a template from a plain file |
| Emitters | Copy, translate and delete exactly as they do now | Resolve anything. The existing emitter rule gets no exception |

## What the motivation actually is

**Not duplication.** The original specification argued from repeated content, and that was measured against the pre-split tree and did not hold: the corpus had zero duplicate files, and the build already composes content across a dependency boundary.

**Eighteen dangling cross-references.** A shipped skill states in prose which other skills use it, and names skills the installing user may not have. After the split those names belong to other repositories, so the build cannot check the claim: reaching another repository is the one thing resolution is forbidden to do. Nothing reads skill prose today, so nothing catches it now and nothing would catch it later.

**A build-time answer would be the author's guess.** At build time a plugin knows what it ships and nothing about what sits beside it after install. Only the installed machine knows both. That is the whole argument for a runtime bind, and it is the only argument for one.

## Where each construct binds, and why it cannot bind elsewhere

| Construct | Binds | Known by | Cannot bind elsewhere because |
|---|---|---|---|
| `{{build.*}}` | build | the publisher | Nothing about it changes after publish |
| `{{use skill.x k=v}}` | build | the publisher | Composition of shipped content is settled when the folder is written |
| `{{env.*}}` | runtime | the installing user | The publisher cannot know one user's organisation, paths or conventions |
| `has(plugin\|skill\|mcp.<id>)` | runtime | the installed machine | Only the machine holding both plugins can see both |
| `{{arg.*}}` | runtime, per invocation | the caller | Arguments do not exist until the call is made |

## How it moves

The source file is never consumed, so the resolver is idempotent and a changed environment re-resolves correctly on the next session.

```mermaid
flowchart LR
  src["SKILL.stencil.md, shipped"] --> hook[Hook resolves]
  live[Live capabilities] --> hook
  env[User environment] --> hook
  args[Invocation arguments] --> hook
  hook --> out["SKILL.md, written beside it"]
```

## Two hooks, because two surfaces read skill text at two moments

One hook is not enough, and the reason is a fact about the harness rather than a preference.

| Hook | Resolves | Why that moment and no other |
|---|---|---|
| `at: session-start` | `{{env.*}}`, `has()` | The skill listing is built from each `SKILL.md` frontmatter description before any tool runs. A hole in a description is only reachable here |
| `at: before-tool`, `match: Skill` | `{{arg.*}}`, and `has()` again | Arguments arrive in the tool input. There is no earlier moment at which they exist |

Both are already expressible. `at` takes `session-start` and `before-tool` today, a rule already carries an optional `match` that is passed through as the harness's matcher, and a rule's `run` is executed from inside the installed folder. **Nothing in the hook vocabulary changes.**

**Both hooks run on Claude Code, and the other five harnesses are out of scope for now.**

Claude Code is the only harness with a `hooks` entry in Foundry's capability matrix. That entry records what Foundry can currently express, which is its own six-moment vocabulary, and nothing more. **A harness having no entry means Foundry found no surface it could map onto those six moments. It does not mean that harness has no way to run something at session start**, and none of the five has been investigated for one.

So support for the other five is **not considered now and may or may not come.** Until it does, those folders ship the source file unresolved, or their author writes a waiver.

## What it has to guarantee

| # | Requirement | Because |
|---|---|---|
| 1 | A template using only build-time constructs resolves fully at build time, byte-identically across runs and machines | Every fingerprint is measured on shipped bytes, and a fingerprint that moves for nobody breaks every pin written against it |
| 2 | A runtime construct survives the build stage byte-identical | Otherwise the build guesses at a value only the installed machine holds, which is the fault this exists to fix |
| 3 | The capability set the build stage may read is a declared input, never live state | A build that read the machine it ran on would produce a different folder in CI than on a laptop, with no record of why |
| 4 | `has()` at runtime reads what is actually installed, across plugin boundaries | The dangling references are cross-plugin by construction, and no other stage can see across that boundary |
| 5 | An unresolvable hole stops the run and names the file, the hole, and the layer it looked in | A refusal with no next step is a bug, and a silently empty hole is a silent drop wearing different clothes |
| 6 | The source is never consumed, and resolving twice from it gives the same answer for the same inputs | A resolver that eats its input cannot re-resolve when the environment changes, or be re-run after failing halfway |
| 7 | Fenced code, inline code spans, and an escaped opening brace are never resolved | A skill that documents this language has to be able to show it |
| 8 | The build stage touches only the bytes a construct names | The three content transformations that exist today all avoid re-dumping YAML for this reason |
| 9 | A harness that cannot run the runtime stage is named at build time, not discovered at install | The no-silent-drop rule, applied to a new kind of loss |
| 10 | Nothing the resolver does fetches anything, or writes outside the installed folder | This is what survives of the narrowed invariant, and it is the part carrying the conflict-free property |

## What it costs

| Cost | Detail |
|---|---|
| The installed folder changes after install | The lock file records the bytes that shipped, and the resolved file is written after. The lock file is already history rather than instructions, so it stays true about what shipped and stops describing what is on disk |
| Five of six harnesses are out of scope for the runtime half | Claude Code is the only harness Foundry has a hook vocabulary for, so those five folders ship the source unresolved or their author writes a waiver. Whether any of them has a usable surface is unknown and unexamined |
| Two sessions can race | Both resolve the same skill and write the same file. Harmless while only `{{env.*}}` and `has()` are in play, since both produce the same bytes. It becomes real the moment a per-call argument is baked into a shared file |
| A skill body is transformed for the first time | Every content copy today is byte for byte, and no skill body is modified anywhere |

## Why this way, and not the other way

| Choice | We do | We rejected | Because |
|---|---|---|---|
| Where the availability check happens | On the installed machine | At build time, from a declared list | A build-time answer is the author's guess about somebody else's install |
| How the runtime stage runs | Two hooks the plugin itself ships | A Foundry runtime installed alongside | Nothing on a user's machine may be Foundry. A plugin shipping its own hooks keeps that true |
| What happens to the source file | Shipped, and never consumed | Replaced by the rendered file | A resolver that eats its input cannot re-resolve after the environment changes, or be re-run after failing halfway |
| Where the extension sits | `SKILL.stencil.md`, before the markdown extension | `SKILL.md.stencil` | Every editor, linter and diff still treats the source as the markdown it is |
| What an unresolvable hole does | Stops the run and names the layer it looked in | Renders empty | A hole that renders empty ships as a sentence with a word missing, and that is a silent drop |
| Whether the build may read live state | Never. Declared inputs only | Read the machine, it is convenient | CI and a laptop would produce different folders with no record of why |
| What the invariant becomes | Nothing fetches, and nothing assembles a folder | Keep "nothing resolves", and forbid the feature | The property that sentence exists to protect, that two installed plugins cannot conflict, survives untouched |

## Assumptions

| # | We assume | If this is wrong |
|---|---|---|
| 1 | Rendering text already inside the folder cannot make two plugins conflict | The narrowing is unsound and the whole runtime half has to go |
| 2 | A hook failing at session start is visible enough to be fixed | A half-resolved skill ships silently, which is the failure class this repository rejects everywhere else |
| 3 | The dangling cross-references are worth a language | A linter that checks prose against the manifest would have solved it for a fraction of the surface area |
| 4 | Five harnesses shipping unresolved source is acceptable while their support is out of scope | Stencil is a Claude Code feature wearing a neutral name, and the neutral tree carries a construct five of six folders do not resolve |

## Where this lives in the code

**Nowhere yet.** The decision is [Stencil binds at build time and on the user's machine](D4-Stencil-binds-at-build-time-and-on-the-users-machine). The plan for building it is `docs/plans/stencil.md` in the repository. When it lands, the build stage attaches in `scripts/build.py`, after `copy_dependency_content` so composition can reach an item taken from a dependency, and before `check_provides`, `declared_kinds` and `plan` so a claim is checked and a conditionally absent item is counted against resolved content.

## Still open

| # | Open question | Who decides |
|---|---|---|
| 1 | Whether per-invocation arguments ship in version one at all, given they are the only construct that makes the concurrent-session race real | Pi |
| 2 | Whether the five harnesses with no `hooks` entry today get an automatic `degrade`, or a refusal the author has to answer | Pi |
| 3 | Whether a skill that never uses a runtime construct should still be renamed to the source extension | Pi |
| 4 | What a template may do to frontmatter as opposed to a body. The skill listing reads frontmatter before any hook has run at build time, but after the session-start hook at runtime, and those two facts are not reconciled | Pi |
| 5 | Whether `has()` may test a capability declared in the environment rather than one actually installed | Pi |
| 6 | Whether the runtime stage may write anywhere other than beside the source file. It cannot be decided until question 1 is answered, because where a resolved file may land depends on whether two sessions can be writing one | Pi |
