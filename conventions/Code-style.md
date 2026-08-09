# Code Style

**Consistent naming and shape inside a file make code scannable, and the specific choices are opinionated and language-bound, so this is a baseline each repo tailors rather than a global mandate.** Consistency within a repo matters more than any single rule.

> **Status:** stable

## A small central baseline beats one global standard

Inconsistent style inside a file, mixed naming and no signal for which functions are public, makes code hard to scan and reason about. But one fixed global standard fights language idioms and team taste, so a rigid central rulebook would be wrong as often as right. Keep a **small central baseline** instead: each repo adopts it, tailors it to its language and norms, then applies it consistently. The win is consistency *within* a repo, not agreement across all of them.

## The baseline is four defaults

| Convention | Default |
|---|---|
| Constants | `UPPER_SNAKE_CASE`, declared at the top of the module |
| Public-interface functions | validate parameters at the boundary, and refuse there rather than deeper in |
| Privacy | the module is the boundary. A leading `_` is a language idiom to adopt or skip, not a rule here |
| Naming | one scheme per file, and a name conveys purpose (see [Code documentation](Code-documentation)) |

Names doing their job *is* documentation: structure and naming carry intent so comments do not have to.

## Foundry's own Python is the worked example

| Choice | What Foundry does | Where |
|---|---|---|
| Constants | `UPPER_SNAKE_CASE` at the top of the module, every one of them | `NEVER_SHIP` in `scripts/build.py`, `MOVING_TARGETS` in `scripts/resolve.py` |
| Privacy | no function under `scripts/` carries a leading underscore. The module is the boundary, and the emitter package shares its helpers through one named module | `contract` under `scripts/emitters/` |
| Leading underscore | used only on a parameter a callback must accept and does not read | `ignored` in `scripts/build.py` |
| Function names | long and literal, stating the whole check rather than abbreviating it | `check_every_skill_is_a_directory_holding_a_skill_file` in `scripts/emitters/skills_tree.py` |
| Boundary validation | a `check_` function raises, and a `refuse` helper next to it builds the message the user reads | `refuse` and `check_name` in `scripts/emitters/agent_plugins.py` |

## The lint gate is pinned, so it means the same thing on every machine

`ruff.toml` at the repository root sets `line-length = 110` and `select = ["E4", "E7", "E9", "F"]`. Without it ruff falls back to whatever its current default rule set is, and a gate that moves under you is not a gate. Both commands run over the same four paths before any Python is committed:

```bash
uvx ruff check scripts tests .github/checks template
uvx ruff format scripts tests .github/checks template
```

Two rules are left out on purpose, and `ruff.toml` records why in its own comments. `I`, import sorting, would reorder a test import block whose order is a runtime fact rather than a style choice. `RUF100`, unused `noqa`, would delete `# noqa: E402` directives that are true under every other tool.

## Follow the language's idiom wherever it conflicts

Python privates use `_`, Go signals visibility by capitalization; Python constants are `UPPER_SNAKE`, Go uses `MixedCaps`. Consistency within a repo beats the central default every time. On adopting the tooling in a repo, **tailor these to the language and record that repo's choices** in its `CLAUDE.md` or a `CONTRIBUTING` file. The central baseline is a skeleton.

## Open questions

- No per-language tables yet (Python, JS, and so on). Add them as repos formalize their choices.
- Nothing on this page is enforced by a linter. Ruff's four selected rule groups catch errors and undefined names, not naming or shape, so every convention here is held by review alone.

## See also

- [Code documentation](Code-documentation), when code earns a comment.
