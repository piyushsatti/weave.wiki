# Page contract

Every file in this wiki takes one of four fixed shapes or takes none and is free, so pages written months apart read as one document.

> **Status:** stable

This page governs *what a page must contain*. The rest of the rulebook covers the surrounding mechanics: [organization](Organization) is where a page lives, [style](Style) is how it is formatted, [writing](Writing) is how it reads. **Where any of those three disagrees with this page, this page wins.**

## Four shapes, and every file in the wiki sits in exactly one row

The wiki holds 39 markdown files. Every one of them is covered by one row below and no more than one. A file matching no row is a file whose shape nobody chose, and it is the next page to drift.

| Shape | Pages | Count | Governed by |
|---|---|---|---|
| **System page** | The six under `systems/` | 6 | The seven required sections below |
| **Environment page** | Every page under `environments/` except the overview | 11 | The eight required questions below, asked in that order |
| **Decision page** | Every `D<n>-` page under `decisions/` | 6 | The six-part decision shape below |
| **Index page** | [Architecture](Architecture), [Environments](Environments), [Decisions](Decisions) | 3 | The index shape below |
| *Free* | [Home](Home), `_Sidebar`, `_Footer`, [Glossary](Glossary), [Process](Process), and everything under `meta/` and `conventions/` | 13 | The formatting rules only |

Six plus eleven plus six plus three plus thirteen is thirty-nine. **Twenty-six of the thirty-nine carry a shape**, and the other thirteen are free. **When either sum stops matching the file count, a page was added without a shape**, and the fix is to give it one here before writing it.

### Two pages under `environments/` are not environments, and take the shape anyway

The environment shape covers every page describing **one destination for built content**, whether or not that destination is a harness and whether or not Foundry emits for it today.

| Page | What it actually documents | Why it still takes the shape |
|---|---|---|
| [Agent Plugins](Agent-Plugins) | A file format. Its own text puts installation, distribution, updates and the user interface outside the specification | It is a folder Foundry emits, and a reader compares it against the harnesses by reading down the same eight answers in the same order |
| [Instruction files](Instruction-files) | Files a person copies into somebody else's repository, which nothing installs and nothing ever updates | Same reason. Several of the eight answers are "none, and there could not be one", and that has to be visible at the same place on the page |

**The honest answer to a question is allowed to be that the thing does not exist.** Dropping the question instead is what makes two environment pages uncomparable.

## A system page answers three questions and then stops

A reader arrives asking *what is this part of Foundry, how does it actually work, and why is it built this way rather than the obvious alternative.* The page answers those three in that order and stops.

It is not a record of how a decision was reached, not a changelog, and not a task list. Decision records exist and are cited. They are never restated at length in a page body.

## Seven sections carry a system page, and they arrive in this order

The seven are a floor and not a ceiling. **A page adds sections of its own between them**, named by their conclusions, and every system page does: `What never ships, and why each entry is there` on [Build](Build), `The three rules, and what each prevents` on [Resolution](Resolution).

### 1. Verdict

Three to six plain bullets: what exists, what is broken, what is proposed. **A reader who stops here must still be able to make a decision.** The H1, its one opening sentence and the status callout sit above it, in that order and fixed by [Style](Style). Nothing else does, and the verdict is the page's first section.

### 2. The patterns this instantiates

Immediately after the verdict, so a reader can skip. The label is used verbatim.

| Pattern | Verdict | One line |
|---|---|---|

Verdict is one of **use**, **partial**, **absent**, **none (ad hoc)**, **adopt**, **rejected**. Name the pattern a mechanism instantiates: content-addressed fingerprint, staging tree, fail-closed default, capability matrix. **A well-known pattern is never explained in prose.** Name it, verdict it, move on.

### 3. What this system is

**This one is named for the system, not with these words**: `What the build is`, `What an emitter is`, `What the manifest is`. One paragraph, four sentences at most, in plain words. Then a table of the moving parts:

| Part | Does | Must not |
|---|---|---|

The **`Must not`** column is mandatory. What a part is forbidden to do is more load-bearing than what it does, and it is the column that stops the next person widening a component until it means nothing.

### 4. How it moves

At least one Mermaid diagram showing how data or control actually flows, a sequence diagram when order matters and a flowchart when shape matters. **Eight nodes maximum.** More than eight means split by layer, one diagram per layer, each with a one-line caption above it. No diagram where a table reads better.

### 5. Why this way, and not the other way

Mandatory, and the section this wiki exists to produce.

| Choice | We do | We rejected | Because |
|---|---|---|---|

One row per real fork. The `We rejected` cell names a specific alternative a competent engineer would have proposed, never a straw man. The `Because` cell gives the real reason, including when the real reason is that it was cheaper and the cost was accepted.

### 6. Assumptions

Stated so a wrong one is findable later.

| # | We assume | If this is wrong |
|---|---|---|

The `If this is wrong` cell says what breaks. Never "we would reconsider".

### 7. Where this lives in the code, then Still open

Two headings on the page, both written verbatim: `Where this lives in the code`, then `Still open`. Evidence goes only where a claim would otherwise be unfalsifiable, and it goes in a column, never buried inside a sentence.

| Claim | Where |
|---|---|

**Name the module and the named thing inside it**, so `scripts/resolve.py`, `fingerprint`: a function, a class, a constant, or a section of a module docstring. **Never a line number.** A line number is wrong on the next commit and sends a reader to whatever now sits at that offset, which is worse than sending them nowhere. A name survives every edit short of deleting the thing it names, and that deletion is exactly when the page should be wrong.

Then:

| # | Open question | Who decides |
|---|---|---|

An honest page has holes. Name them. **Writing confident prose over an unresolved fork is the worst failure available to this document.**

## Every environment page asks the same eight questions, under the same eight headings

All eleven environment pages answer the same eight questions in the same order, so two destinations can be compared by reading down the page rather than across a table. The overview, [Environments](Environments), is an index and answers none of them.

| # | Question | Heading, written verbatim |
|---|---|---|
| 1 | What does Foundry emit for it, and is that emitter built today | `What Foundry emits for it` |
| 2 | What does that folder carry | `What that folder carries` |
| 3 | What can it not carry, and what does Foundry do about that | `What it cannot carry` |
| 4 | How does somebody install it | `How somebody installs it` |
| 5 | Is there a catalog, and what declares one | `The catalog` |
| 6 | What has to be published, and where | `What must be published, and where` |
| 7 | How does a version pin | `How a version pins` |
| 8 | What happens when it cannot load something | `What happens when it cannot load something` |

`Verdict` opens the page and `Unknowns` closes it. **A page may add one section of its own after the eighth question and before `Unknowns`**, named by its conclusion, and [Agent Plugins](Agent-Plugins) does with the section settling which of two publication dates is the real one. Nothing sits between the verdict and the first question, and nothing sits between two of the eight.

Each page states **the date its claims were last checked** in its status callout. This ecosystem moves faster than the wiki does, and an unchecked page that reads as current is worse than no page.

## A decision page is six parts, and draws nothing unless the thing decided is itself a flow

Short by design. The diagram test is the one below, applied to a decision: the claim is never drawn, and a flow is.

| Part | Contains |
|---|---|
| **Status** | accepted, superseded by another decision, or proposed. Plus whether it is built. It lives in the callout under the H1, never as a section of its own |
| **The decision** | One short paragraph, three sentences at most, in the present tense, stating what is true. Not how it was reached, and not what it replaced |
| **Why** | The forces. What made the alternative attractive, and what killed it |
| **What it forecloses** | The things that are now not allowed to happen. This is the part with teeth |
| **Consequences** | What follows, including costs accepted |
| **Still open** | What this decision did not settle. The same three columns a system page uses: the number, the open question, and who decides |

### A decision that settled less than it looks like it settled has to say so

**Any decision leaving a question unresolved carries it in `Still open`.** The failure this prevents is specific and has a direction: somebody rewriting a page later reads a confident decision record, finds nothing open on it, and promotes the thing that was never settled into a settled claim. From that point the wiki is wrong and no page on it says so. A decision that names its own hole cannot be rewritten that way by accident.

**A decision with nothing open states that, rather than omitting the section.** A `Still open` reading "Nothing. This decision settles everything it touches" is a claim a reader can check and contradict. A missing section is not a claim, and it is indistinguishable from a writer who ran out of time.

**A decision not yet built keeps the label `What it forecloses` and says in the section's first line that nothing is foreclosed yet**, as [Stencil binds at build time](D4-Stencil-binds-at-build-time-and-on-the-users-machine) does. The six labels are fixed and none of them is rewritten, because a reader looking for what a decision rules out should find the same heading on all six pages. The distinction between what is foreclosed and what will be belongs in the prose under it.

**The six parts are a floor and not a ceiling.** A decision may add a section of its own between them, named by its conclusion, and two do: [Foundry holds no plugins](D1-Foundry-holds-no-plugins) adds the two routes by which Foundry reaches a repository, and [one source, one release, one folder per harness](D2-One-source-one-release-one-folder-per-harness) adds the one loss nothing can take back. What may not move is the order of the six themselves.

**A decision page is named by its conclusion**, so `D6-A-plugin-brings-what-it-has-unchanged`, never `D6-exclude-semantics`. **It is never cited by its bare number.** The link text carries the conclusion and the number is only an address: `[a plugin brings what it has](D6-A-plugin-brings-what-it-has-unchanged)`.

## The index shape, because a folder with no map is a folder nobody reads

Three pages exist to route rather than to describe: [Architecture](Architecture) over `systems/`, [Environments](Environments) over `environments/`, [Decisions](Decisions) over `decisions/`. An index is a real shape with its own rules, not a system page that came out short.

| Part | Contains |
|---|---|
| **The set, as a table** | One row per page it indexes, and a column saying what that page answers or settles. Never a bare list of links |
| **How to read the set** | What holds across every page in the set: how its pages are named, how they are cited, what the set is not |
| **Must not** | Restate what a child page says. An index routes. The moment it explains, the same claim exists twice and one copy is already stale |

**Every page in the folder appears in one of the index's tables.** A page its own index does not name is a page nobody finds, since the sidebar is not a contract and search is not navigation. Coverage is the test, not tidiness: [Environments](Environments) spreads its eleven across two tables, one for the folders Foundry emits and one for how each environment installs, and that is conforming.

**An index may carry system-page sections on top of its table, and [Architecture](Architecture) does.** It is the spine of the whole wiki as well as the map of `systems/`, so it carries the seven sections and the six-part table together. [Decisions](Decisions) is the other extreme: a table, a note on what was superseded, four rules for reading the set, and nothing else. Both conform, because the index shape sets a floor and not a ceiling.

## Which label closes a page depends on its shape

| Shape | Closes with | Carries a `See also` |
|---|---|---|
| System page | `Still open` | No |
| Environment page | `Unknowns` | No |
| Decision page | `Still open` | No |
| Index page | `Still open` where it carries one, as [Architecture](Architecture) and [Environments](Environments) do. [Decisions](Decisions) closes on its rules instead | No |
| Free page | `Open questions`, then references or an appendix, then `See also`, each omitted when there are none | Yes |

The free-page trio is fixed by [Writing](Writing) and reaches free pages only. **A shaped page never carries it.** Its closing label is the one section a reader knows to look for, and a second list of related pages under a different name is one more place for a stale link to hide.

## These formatting rules do not bend

| Rule | Why |
|---|---|
| Headings state their conclusion, not their topic, **except the fixed labels listed below** | A reader skimming headings gets the argument, and still finds the same section in the same words on every page |
| No paragraph over four sentences | Anything longer is a table that has not been written yet |
| Anything enumerable becomes a table | Bulleted prose hides structure |
| **No em dashes anywhere** | Use a colon, comma, period, or " · " |
| Evidence lives in a column under `Where this lives in the code`, never inside a sentence, and **never as a line number** | Name the module and the named thing in it. A line number is wrong on the next commit and sends a reader to whatever now sits at that offset |
| No YAML frontmatter | GitHub renders it as literal text above the page |
| No cost, effort, or migration order | That belongs in a plan, and naming a price on an architecture page lets cost quietly edit the requirements |
| No hard wrap at a fixed column, and **never reflow a paragraph you did not otherwise change** | A rewrap hides the one edit that mattered inside a wall of moved words. A source line may hold a sentence, a clause or a whole paragraph, and this wiki holds all three |

### The fixed labels are used verbatim, and the heading rule does not reach them

The heading rule governs every heading a writer chooses. **It does not govern the section labels this contract mandates**, because those labels are how a reader lands on the same section across twenty-six shaped pages without reading any of them. Write them exactly as written here, with no conclusion attached, and this page is where the spelling is settled.

| Shape | Labels used verbatim |
|---|---|
| System page | `Verdict`, `The patterns this instantiates`, `How it moves`\*, `Why this way, and not the other way`\*, `Assumptions`, `Where this lives in the code`, `Still open`. The third section is named for the system instead: `What the build is`, `What an emitter is` |
| Environment page | `Verdict`, the eight question headings above in their order, then `Unknowns` |
| Decision page | `The decision`, `Why`, `What it forecloses`, `Consequences`, `Still open` |
| Index page | Whichever of the system-page labels it carries, spelled the same way |

**The two starred labels are a default rather than a requirement.** A page carrying one of each uses them verbatim, and every system page does. A page departing from either states its own conclusion in the heading instead, and one page departs from both: [Architecture](Architecture) splits `How it moves` into `How a build moves` and `How a folder reaches somebody`, because two headings reading `How it moves` tell a reader nothing about which one to read, and it renames `Why this way, and not the other way` to `Why six parts and not one document`, because the spine's answer is about the shape of the wiki rather than about a mechanism. The section's number and its job never change, only the words above it.

**Every other heading states its conclusion, on this page too.** `Two directories are skipped by resolved path, not by name` is a heading. `Skipped directories` is not.

## Naming and links, because the wiki namespace is flat

GitHub addresses a wiki page by its **basename** and ignores the folder it sits in. Folders organise the source; they do not namespace anything.

- **Every basename is unique across the whole wiki.** Five files named `overview.md` are five pages contending for one address.
- **Every internal link is a bare basename**: `[Manifest](Manifest)`. Never a path, never a `.md` extension. A `.md` link resolves to raw file content instead of the rendered page.
- Link text describes its destination. Never a bare "here" or "this".

## A diagram earns its place when a reader has to hold a sequence or a stack in their head

Everything else is a table. **This is the wiki's only diagram rule**, and the decision shape above defers to its last two rows.

| Content | Draw it? |
|---|---|
| Something moves through stages | Yes. Flowchart |
| Order between parties matters | Yes. Sequence diagram |
| Layers sit on each other | Yes, one diagram per layer |
| A set of parallel facts | No. Table |
| A claim, and most decisions are claims | No |
| A decision whose subject is itself a flow | Yes, and that is the only diagram a decision page carries |

## Length: minimal and complete beats thorough

Detail that would only be wanted on request does not belong on the page. **If a section is not carrying one of the jobs above, delete it.** A page that has to explain a decision at length means the decision record is wrong, and the record gets fixed instead.
