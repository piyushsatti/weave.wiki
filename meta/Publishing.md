# This wiki is the artifact, and there is no build step

Pages are authored in the wiki repository itself and pushed. Nothing is generated, flattened or transformed on the way.

> **Status:** stable

## Where the pages live

`github.com/piyushsatti/foundry.wiki`, cloned like any other repository, edited like any other repository, pushed like any other repository. GitHub serves whatever is on the default branch as the Wiki tab.

There is no `wiki/` folder in the Foundry repository, no flatten script, and no publish script. **A page you can read here is a file somebody committed here.**

## The namespace is flat, and folders do not change that

GitHub addresses a wiki page by its **basename**. The folder it sits in is ignored entirely.

| Consequence | What it means for a page |
|---|---|
| Two files with the same basename contend for one address | **Every basename is unique across the whole wiki.** Folders organise the source and namespace nothing |
| A path in a link does not resolve | **Every internal link is a bare basename**: `[Manifest](Manifest)` |
| A `.md` extension resolves to raw file content | **No link carries one**, ever |

Folders are still worth having. They are how a person reading the repository sees the shape, and [organization](Organization) is the rulebook for which one a page belongs in.

## What GitHub will not do for you

| It does not | So |
|---|---|
| Strip YAML frontmatter | **No page carries any.** It renders as literal text above the title |
| Render a browsable folder tree | `_Sidebar.md` is the hand-maintained index, and it is the navigation |
| Render GitHub alert syntax | Use a blockquote with a bold lead-in instead |
| Resolve a nested path | See above |

## Publishing a change

1. Edit the pages in the clone.
2. Run the checks below.
3. Commit and push to the default branch.

| Check | How |
|---|---|
| No frontmatter | Nothing opens with a `---` line followed by `key: value` |
| No `.md` in a link, no path in a link | Search for `](` followed by anything containing `/` or ending `.md` |
| Every basename unique | List every basename, sort, look for a duplicate |
| Every link resolves | Every link target is in that list of basenames |
| Every page is really there | Read the wiki's own page listing after pushing. **A wiki page that does not exist answers 200**, so an HTTP status proves nothing |

## Why as-is, and not a build step

| Choice | We do | We rejected | Because |
|---|---|---|---|
| Where pages are authored | In the wiki repository | In the Foundry repository, mirrored by a script | The mirror script existed and its default target was the live wiki, so running it with one variable unset overwrote everything. A step that can do that is not worth what it bought |
| How a page gets its address | Its basename, chosen by the author | A generated slug from its path | A generated slug is a name nobody can predict while writing a link |
| Review | Push directly | A pull request in the Foundry repository | GitHub wikis have no pull-request mechanism, and mirroring one repository into another to get one cost more than it returned |

## See also

- [Page contract](Page-contract), which every architecture page is written against.
- [Style](Style), for the formatting mechanics.
- [Organization](Organization), for which folder a page belongs in.
