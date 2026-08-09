# Writing

**A page tells a simple story: what problem exists, how it is solved, how the solution works, and where it does not.** A reader should finish knowing not just *what* we built but *why*, and should be able to stop at any depth with a coherent picture.

> **Status:** stable

## The arc every page follows

1. **The problem, the why.** Open with the problem or question this page answers. A reader who stops here still knows why the page exists.
2. **The approach.** What we do about it, in a sentence or two.
3. **How it works.** The mechanism, disclosed progressively: simplest framing first, detail layered after.
4. **Where it does not work.** Limits, tradeoffs, failure modes, stated plainly. A solution with no stated cost is under-explained.

The arc is the *logic*, not a required heading list. Sectioning scales with size: a small page folds the arc into a few sentences, a big one gives each step its own heading. Either way the order holds. **Why before how, how before caveats.**

## Page types carry extra obligations

- **System, environment, decision and index pages** follow [Page contract](Page-contract), which fixes their sections and their order. The obligation the arc adds to them: **state the alternatives you rejected, and why.** The *why-not* is as load-bearing as the *why*. Make it count:
  - *Thin (avoid):* "We use SQLite, not Postgres."
  - *Load-bearing (prefer):* "We use SQLite, not Postgres or a hosted DB, because each idea is a single-user, single-file project, one small DB you can copy, diff, and delete. Postgres adds a server dependency for zero multi-user benefit."
  - The test: could the reader reconstruct why the rejected option was tempting *and* what killed it? If not, it is decoration.
- **Reference, catalog, glossary** pages favour definitions and tables over narrative; the arc compresses to a line.
- **Field notes** run problem observed → mechanism → fix.

Documenting *code* is a separate discipline, covered by [Code documentation](Code-documentation).

## Lead with a sentence that stands alone, layer the mechanics under it

Reveal detail in layers. Lead each section with a sentence that stands alone, then add the mechanics below it:

- *Front-loaded (avoid):* "The build creates a staging directory beside the destination, assembles one neutral tree inside it, copies that tree once per named harness, runs each harness's emitter over its own copy, writes a lock file beside each one, and renames the result onto the destination."
- *Layered (prefer):* "The build writes one finished folder per harness, or nothing at all. **How:** it assembles everything in a staging directory beside the destination, then renames the finished tree into place in a single step, so a build that refuses partway leaves no half-written folder behind."

A reader who stops at the first sentence still knows what the build does.

## Nothing is silently swallowed

**Surface what you are unsure of.** If a claim is an assumption, an inference, or unverified, say so, either inline (*assumed, not confirmed*) or in an **Open questions** section.

The failure this prevents: murky content that reads as settled, so nobody asks "are we sure this is true?" until it breaks. Flag it now and it gets resolved later. Silence hides the very things that need review.

## Short sentences and a concrete example beat another abstraction

- **No convoluted paragraphs.** Short sentences. Walk the reader through, do not dump on them.
- **Complex point, example under it.** A concrete example showing what is done and why beats another abstract sentence. This whole page is the rule in practice.
- **Procedures become numbered steps.** If the reader must *do* or *follow* something, break it into step 1, 2, 3 in text. A step diagram is fine too, but numbered text is often clearer.

## Plain words first, and the vocabulary collected in one place

Where a human will read it, use **as little jargon as possible**, plain words first. Technical precision rarely requires technical vocabulary.

When a term is unavoidable, do not gloss it inline term-by-term. Collect the vocabulary once: a **Terms** pointer in the closing section, linking to the [Glossary](Glossary). One place for the curious reader, a clean body for everyone else.

## A page stands on its own, and a ticket link is never the substance

**A doc stands on its own.** Explain the what and the why in the page itself; a reader should never need an external ticket to understand it.

Load-bearing references to issues or tickets *outside the repository's scope*, or a page written as a changelog of ticket #123, are a **smell**. The repository should be a complete document in itself. Same-repository issue links are fine as *supplementary pointers*, never as the substance.

## A free page closes with three sections, and a shaped page closes with one

Free pages, meaning everything under `meta/` and `conventions/` plus [Home](Home), [Glossary](Glossary) and [Process](Process), close with these, in order. They are heading-labelled lists, the deliberate exception to [Style](Style)'s "paragraph under every heading", and they do not count against its heading budget.

- **Open questions:** assumptions, unverified claims, unresolved decisions. Omit if there genuinely are none.
- **Appendix, references:** supporting detail, external links, and any **Terms** pointer. Omit if none.
- **See also:** related pages. Omit if none.

A genuinely tiny page folds even these into its prose.

**A system, environment, decision or index page closes on the label its shape fixes, and never on this trio.** [Page contract](Page-contract) owns which one: `Still open` on a system, decision or index page, `Unknowns` on an environment page. Those sections do the same job the trio does, since the whole point of both is that nothing unresolved is swallowed. None of the four carries a `See also`.

## Short is a result of clarity, not the target

Short is a *result* of clarity, not the goal. Cut filler, hedging, and repetition, but do not cut the why, the limits, or a flagged uncertainty to save space. If a page is long because it genuinely covers a lot, that is usually a signal to **split it** ([Organization](Organization)), though not always; see below.

## These are defaults, so break one deliberately

These are defaults, not laws. The goal is a page the reader can follow, so break a rule when following it would hurt that, **deliberately, not lazily**.

- A **pure reference or index** page, a glossary or a catalog, legitimately skips the arc. It is definitions and tables.
- A tiny page collapses the whole arc into a sentence.
- Do not split a page just to hit a length target: a genuinely interlinked, complex topic can be one long page. **A topic shattered into fragments nobody reads is worse than a long page someone does.**

## See also

- [Page contract](Page-contract), what a page must contain.
- [Style](Style), format mechanics.
- [Organization](Organization), where a page lives.
- [Page template](Page-template), the copy-me skeleton.
