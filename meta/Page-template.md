<!-- Copy this to start a page that is NOT an architecture page.

A system page, an environment page or a decision page follows meta/Page-contract.md
instead, which fixes its sections and their order. This skeleton is for the rest:
the rulebook, the conventions, and anything at the root.

Follow meta/Writing.md and meta/Style.md.

The STORY ARC — problem → approach → how → limits → open questions — is the
LOGIC of a page, NOT a list of required headings. Fold it into prose: the
opening usually carries the problem + approach; give a heading only to a part
with real content under it.

Never leave a heading with a single line beneath it — that's not a section
(make it prose or a list). A small page is mostly prose and lists with 2–3
headings, not a stack of one-line sections. Delete this comment. -->

# Page Title

Open with the problem and what this does about it — a sentence or two of prose, not a heading. A reader who stops here still knows why the page exists.

> **Status:** draft

## How it works

The mechanism, in a real paragraph, disclosed progressively. Use a bulleted list for parallel points, a numbered list for steps, and an example under anything complex. (Architecture pages: state the alternatives you rejected, and why.)

## Limits & tradeoffs

Where this doesn't work, and what it costs — plainly.

## Open questions

- Assumptions, unverified claims, unresolved decisions — nothing swallowed.
- Omit this section only if there genuinely are none.

## See also

- [Style](Style) — link with a bare basename, never a path and never with `.md`.
