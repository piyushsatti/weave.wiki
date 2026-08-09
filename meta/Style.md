# Style

**Mechanics for every page.** How content should *read* lives in [Writing](Writing); this covers *format*.

> **Status:** stable

## A page opens with an H1, one sentence, and a status callout

Nothing sits above the H1, and nothing sits between the three.

```markdown
# Page Title

One sentence saying what this page is.

> **Status:** stable
```

**No page carries YAML frontmatter.** GitHub does not strip it, so a `---` block renders as literal text above the title. [Publishing](Publishing) covers the rest of what GitHub will not do for you.

**Two files carry no callout**, and they are the only two. `_Sidebar` and `_Footer` are navigation furniture rather than pages, so there is nothing about either of them for a status to be true of. Every other file in the wiki carries one, [Home](Home) included.

Two kinds of page enrich the callout rather than replace it. An environment page appends the date its claims were last checked, `> **Status:** stable · **Claims checked 2026-08-09**`. A decision page appends whether it is built. Both are fixed by [Page contract](Page-contract).

**On a shaped page the first section sits directly under the callout, with nothing between them.** The order at the top of a system, environment, decision or index page is therefore fixed twice over: H1, one sentence, callout, then whichever section the [Page contract](Page-contract) names first for that shape. On a system, environment or index page that is `Verdict`. On a decision page it is `The decision`, and a decision page has no verdict.

### Every page uses one status vocabulary, and a decision page uses the other

The five values below cover every page in the wiki except the six under `decisions/`. Free, system, environment and index pages all draw from this set.

| Status | Meaning | Enter when |
|---|---|---|
| `draft` | being written | on creation |
| `stable` | reviewed, and its subject is settled | after a review pass |
| `parked` | deliberately deferred, may resume | work paused, intent to return |
| `shelved` | paused, no plan to resume | idea captured, not scheduled |
| `archived` | superseded, kept for history | replaced by a newer page |

A decision page uses its own vocabulary instead, fixed by [Page contract](Page-contract): `accepted`, `superseded` by the decision that replaced it, or `proposed`, plus whether it is built. The two vocabularies never mix. A decision is never `draft`, and no other page is ever `accepted`.

## A heading states its conclusion, and promises a section

**A heading promises a section, so deliver one.** Put at least a paragraph, usually several, under every *prose* heading. A prose heading with a single line beneath it, or one stacked directly under another, is over-sectioning: it fragments ideas that belong together and renders as a jagged, hard-to-read list. **The rendered page is the artifact, not the source symbols.**

- **State the conclusion, not the topic.** "The build assembles beside the destination and moves it in whole" beats "How the build works". A reader skimming the headings gets the argument rather than a table of contents.
- **The one carve-out:** the fixed section labels [Page contract](Page-contract) mandates for system, environment, decision and index pages are used verbatim, and are exempt. So are the closing labels below.
- **One H1**, and it names the page.
- **2 to 4 body headings on a short page**, not one per idea. The closing sections are page furniture: heading-labelled lists by design, and the one exception to the paragraph rule. They do not count against the budget. A free page closes with Open questions, references, See also; a shaped page closes with `Still open` or `Unknowns` instead, and the [Page contract](Page-contract) says which.
- **One line to say? It is not a section.** Fold it into prose, or make it a **list item**, a **table** row, or a **bold lead-in** (`**Term** · the one line`).
- **H3 is the floor.** Reaching for an H4 usually means the page holds two topics, so split into a sibling page ([Organization](Organization)) rather than nesting deeper. A default; see *When to break these rules*.

## Diagrams are Mermaid, and carry meaning in two channels

**Mermaid only:** plain text, diffs cleanly, GitHub renders it natively. No images-of-diagrams.

- **Shape carries meaning:** rectangle = step/state, rounded = start/end, diamond = decision. Stay consistent within a page.
- **Prefer two channels, and avoid color as the only signal.** Pair color with a label or shape, so the diagram survives greyscale and colorblind readers.
- **Color is theme-aware by default.** Prefer Mermaid's default theme; it adapts to GitHub's light and dark modes. Add custom color only when it *carries meaning*.
- **Renders well:** muted blues, teals, greys. **Avoid:** low-contrast on white *or* black (pale yellow, light grey); red plus green as the only distinction; saturated fills that wash out labels.

### Eight nodes is a maximum, so decompose rather than shrink

**Eight nodes, maximum.** Past that you are showing too much at once. Draw one **coarse diagram** of the top-level pieces, then give each piece its own section with its own focused diagram.

For example, a 13-node account of a full build becomes one coarse diagram, `source → resolve → assemble → emit → release` at 5 nodes, and then a focused diagram inside the *Emit* section that expands the `emit` node alone.

## The rest of the format rules fit in one list

- **Code:** fenced blocks always carry a language tag. Examples usually render as a fenced block; [Writing](Writing) covers *when* to add one.
- **Links:** **every internal link is a bare basename**, `[Manifest](Manifest)`. Never a path, never a `.md` extension. GitHub addresses a wiki page by its basename and ignores the folder it sits in, so a path does not resolve, and a `.md` link resolves to raw file content instead of the rendered page. Within a long page, `#anchor` links to its own headings. A link to repository source is a repository-relative path, and external URLs collect in References, never inline.
- **Callouts:** a blockquote with a bold lead-in, `> **Note** · …`, `> **Warning** · …`. Do **not** use `> [!NOTE]` GitHub-alert syntax; it does not render on the published wiki.
- **Tables:** for parallel rows sharing 2 to 4 attributes; a list for anything else. A too-wide table is a decompose signal like any other.
- **Images:** prefer Mermaid and prose; use a raster image only for what cannot be drawn, such as a UI screenshot. Every image needs alt text.
- **Line wrapping:** no hard wrap at a fixed column, and never reflow a paragraph you did not otherwise change. A source line may carry a sentence, a clause, or a whole paragraph.
- **Link text** describes its destination, never a bare "here" or "this".

## Which of these bend, and which do not

Prefer these patterns; not all of them are absolute. Optimize for the reader.

- **Headings:** if a complex, tightly interlinked topic genuinely reads better whole, with H4s, than as several thin pages, keep it whole. The H3 guidance flags *likely* over-stuffing, not every case.
- **No frontmatter and bare-basename links are not defaults.** They are consequences of how GitHub renders this wiki, and breaking one produces a broken page rather than a differently-styled one.
- **The eight-node cap has no exception.** [Page contract](Page-contract) states it as a maximum. An inherently connected system is drawn as several diagrams, one per layer, never as one denser diagram.
- Break a breakable rule on purpose, and note why if it is not obvious.

## References

- [Headings, Technical Writing Essentials (BCcampus)](https://pressbooks.bccampus.ca/technicalwriting/chapter/headings/)
- [Headings and titles, Google developer documentation style guide](https://developers.google.com/style/headings)

## See also

- [Page contract](Page-contract), which fixes what a page must contain.
- [Writing](Writing), how a page reads.
- [Organization](Organization), where a page lives.
- [Publishing](Publishing), how the wiki renders once published.
