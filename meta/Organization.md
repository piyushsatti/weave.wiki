# Organization

**The folder tree IS the index.** Reading the tree tells you what exists: the domains, the features, the ideas. There is no separate "what lives where" page, the layout answers that, so the structure has to stay legible.

> **Status:** stable

This page covers *where a page lives*. The rest of the rulebook: [Page contract](Page-contract) = what a page must contain · [Style](Style) = how it is formatted · [Writing](Writing) = how it reads · [Page template](Page-template) = the copy-me skeleton.

## A domain is a top-level subject, and the folder namespaces nothing

A **subject** is any topic the wiki documents. A **domain** is a top-level subject, a folder at the root: `systems/`, `environments/`, `decisions/`. A subject can nest, so `environments` is a domain and `environments/Codex` is a subject within it. "The subject's folder" means wherever that subject lives, root-level or nested.

**The folder does not namespace the page.** GitHub addresses a page by its basename alone, so every basename is unique across the whole wiki and folders exist for the person reading the repository. See [Publishing](Publishing).

## Four rules keep the tree legible

- **Group by domain.** Mechanisms are usually *files* inside a domain (`systems/Resolution.md`) rather than top-level folders of their own. *Why:* the top level should read as a list of what Foundry is, not a pile of every sub-topic.
- **Subject-scoped.** Everything about a subject, including its decisions and tradeoffs, lives in that subject's folder. Nothing subject-specific sits at root. *Why:* you find everything about X by opening `X/`, not by hunting.
- **Grow lazily.** Start topics as `.md` files in a domain folder. Only create structure you are filling now. *Why:* empty scaffolding lies about what exists.
- **Root stays minimal.** Three domain folders (`systems/`, `environments/`, `decisions/`), the two rulebook folders (`meta/` for how to write a page, `conventions/` for how to write code), and genuinely cross-cutting pages: `Home.md`, `Architecture.md`, `Glossary.md`, `Process.md`, and the `_Sidebar.md` / `_Footer.md` furniture. Nothing else.

## Complexity is a signal to decompose

The rule behind the rules, and it recurs everywhere. When something gets too big, produce a **coarse view plus focused parts**. Never cram, and never silently drop.

| When this gets too big | Don't | Do |
|---|---|---|
| A page (2+ topics, wants an H4) | nest deeper, cram | split into a sibling `.md` |
| A domain (many pages) | one giant folder | promote a topic to its own subfolder |
| A diagram (over 8 nodes) | shrink the font | coarse view plus per-section diagrams ([Style](Style)) |
| A paragraph | convolute it | break into steps or add an example ([Writing](Writing)) |

Promote only when a topic outgrows its current home. Do not build ahead of content.

## These favor a legible tree, and they are defaults

The rules favor a legible tree. They are defaults, not laws.

- A mechanism can earn its **own top-level folder** if it is big or central enough that burying it as a file would hide it.
- A complex, interlinked system may be clearer as **one long page or a deeper subtree** than as many fragments. Splitting past the point of readability, into pages nobody stitches back together, defeats the purpose.
- **When "split" and "keep whole" both fire:** keep it whole if a reader must hold both topics in mind at once to understand either, otherwise split.
- Decompose to help the reader, not to satisfy a count.

## See also

- [Page contract](Page-contract) · [Style](Style) · [Writing](Writing) · [Page template](Page-template)
