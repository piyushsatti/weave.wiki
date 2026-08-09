# Page contract

Every architecture page in this wiki follows one of three fixed shapes, so pages written months apart read as one document.

> **Status:** stable

This page governs *what a page must contain*. The rest of the rulebook covers the surrounding mechanics: [organization](Organization) is where a page lives, [style](Style) is how it is formatted, [writing](Writing) is how it reads.

## Three shapes, and which pages are free

| Shape | Pages | Governed by |
|---|---|---|
| **System page** | The six under `systems/`, and [Architecture](Architecture) itself | The seven required sections below |
| **Environment page** | The nine under `environments/` | The eight required questions below, asked in that order |
| **Decision page** | Every `D<n>-` page under `decisions/` | The five-part decision shape below |
| *Free* | [Home](Home), `_Sidebar`, [Glossary](Glossary), [Process](Process), and everything under `meta/` and `conventions/` | The formatting rules only |

## What a system page is for, and what it is not

A reader arrives asking *what is this part of Foundry, how does it actually work, and why is it built this way rather than the obvious alternative.* The page answers those three in that order and stops.

It is not a record of how a decision was reached, not a changelog, and not a task list. Decision records exist and are cited. They are never restated at length in a page body.

## The seven required sections of a system page, in order

### 1. Verdict

Three to six plain bullets: what exists, what is broken, what is proposed. **A reader who stops here must still be able to make a decision.** Nothing above it.

### 2. The pattern table

Immediately after the verdict, so a reader can skip.

| Pattern | Verdict | One line |
|---|---|---|

Verdict is one of **use**, **partial**, **absent**, **none (ad hoc)**, **adopt**, **rejected**. Name the pattern a mechanism instantiates: content-addressed fingerprint, staging tree, fail-closed default, capability matrix. **A well-known pattern is never explained in prose.** Name it, verdict it, move on.

### 3. What this system is

One paragraph, four sentences at most, in plain words. Then a table of the moving parts:

| Part | Does | Must not |
|---|---|---|

The **`Must not`** column is mandatory. What a part is forbidden to do is more load-bearing than what it does, and it is the column that stops the next person widening a component until it means nothing.

### 4. How it moves

At least one Mermaid diagram showing how data or control actually flows. **Eight nodes maximum.** More than eight means split by layer, one diagram per layer, each with a one-line caption above it. Sequence diagram when order matters, flowchart when shape matters. No diagram where a table reads better.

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

Only where a claim would otherwise be unfalsifiable. A column, never buried inside a sentence.

| Claim | Where |
|---|---|

**Name the module and the named thing inside it**, so `scripts/resolve.py`, `fingerprint`. A function, a class, a constant, or a section of a module docstring. **Never a line number.** A line number is wrong on the next commit and sends a reader to whatever happens to be sitting at that offset, which is worse than sending them nowhere. A name survives every edit that does not delete the thing being named, and deleting it is exactly when the page should be wrong.

Then:

| # | Open question | Who decides |
|---|---|---|

An honest page has holes. Name them. **Writing confident prose over an unresolved fork is the worst failure available to this document.**

## The eight required questions of an environment page, in order

Every page under `environments/` answers the same eight questions in the same order, so two environments can be compared by reading down the page rather than across a table.

| # | Question |
|---|---|
| 1 | What does Foundry emit for it, and is that emitter built today |
| 2 | What does that folder carry |
| 3 | What can it not carry, and what does Foundry do about that |
| 4 | How does somebody install it |
| 5 | Is there a catalog, and what declares one |
| 6 | What has to be published, and where |
| 7 | How does a version pin |
| 8 | What happens when it cannot load something |

Each page opens with a verdict block and states **the date its claims were last checked**. This ecosystem moves faster than the wiki does, and an unchecked page that reads as current is worse than no page.

## The decision page shape

Short by design. One page, five parts, no diagram unless the decision is genuinely about a flow.

| Part | Contains |
|---|---|
| **Status** | accepted, superseded by another decision, or proposed. Plus whether it is built |
| **The decision** | One sentence, in the present tense, stating what is true |
| **Why** | The forces. What made the alternative attractive, and what killed it |
| **What it forecloses** | The things that are now not allowed to happen. This is the part with teeth |
| **Consequences** | What follows, including costs accepted |

**A decision page is named by its conclusion**, so `D6-A-plugin-brings-what-it-has-unchanged`, never `D6-exclude-semantics`. **It is never cited by its bare number.** The link text carries the conclusion and the number is only an address: `[a plugin brings what it has](D6-A-plugin-brings-what-it-has-unchanged)`.

## Formatting rules, non-negotiable

| Rule | Why |
|---|---|
| Headings state their conclusion, not their topic | A reader skimming headings gets the argument |
| No paragraph over four sentences | Anything longer is a table that has not been written yet |
| Anything enumerable becomes a table | Bulleted prose hides structure |
| **No em dashes anywhere** | Use a colon, comma, period, or " · " |
| No YAML frontmatter | GitHub renders it as literal text above the page |
| Evidence lives in a column | Never inside a sentence |
| **No line numbers, anywhere** | Name the module and the named thing in it. A line number is wrong on the next commit |
| No cost, effort, or migration order | That belongs in a plan, and naming a price on an architecture page lets cost quietly edit the requirements |
| One sentence per line in the source | Diffs stay readable |

## Naming and links, because the wiki namespace is flat

GitHub addresses a wiki page by its **basename** and ignores the folder it sits in. Folders organise the source; they do not namespace anything.

- **Every basename is unique across the whole wiki.** Five files named `overview.md` are five pages contending for one address.
- **Every internal link is a bare basename**: `[Manifest](Manifest)`. Never a path, never a `.md` extension. A `.md` link resolves to raw file content instead of the rendered page.
- Link text describes its destination. Never a bare "here" or "this".

## When a diagram earns its place

**A diagram earns its place when a reader has to hold a sequence or a stack in their head.** Everything else is a table.

| Content | Draw it? |
|---|---|
| Something moves through stages | Yes. Flowchart |
| Order between parties matters | Yes. Sequence diagram |
| Layers sit on each other | Yes, one diagram per layer |
| A set of parallel facts | No. Table |
| A claim, such as a decision | No |

## Length: minimal and complete beats thorough

Detail that would only be wanted on request does not belong on the page. **If a section is not carrying one of the jobs above, delete it.** A page that has to explain a decision at length means the decision record is wrong, and the record gets fixed instead.
