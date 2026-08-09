# Code Documentation

**Comments rot and add noise, so code carries as few as possible: a comment earns its place only when the code's intent is not obvious from the code itself.** The default is self-documenting code, not explained code.

> **Status:** stable

## Over-documented code is worse than under-documented code

Every comment is a second thing to keep true, and when it drifts from the code it misleads. AI-authored code tends to over-explain, a docstring on every loop and a paragraph over every branch, which buries the few comments that matter.

## A comment earns its place only where the intent is not obvious

A comment is justified only when the code's **intent**, *what it is trying to do*, is not obvious. Not what it literally does; the reader can see that.

- A nested `map`/`filter`/`reduce` whose **purpose is clear** needs no comment.
- The same code, where *why* it is shaped that way is non-obvious, gets **one line** of intent.

```python
# no comment, the shape says it
active = [u for u in users if u.enabled]

# one line earned, the shape is non-obvious
# retry newest-first so a flapping job surfaces before stale ones
jobs = sorted(pending, key=lambda j: -j.created_at)[:MAX_RETRIES]
```

## A long comment in the flow of code is a smell, and a long docstring at the top of a thing is not

The two are different objects and the length rule only reaches one of them. **A comment sits between statements, is read at the speed of the code around it, and stays short.** A docstring sits at the top of a module or a function, is read before the code rather than during it, and is where an explanation is allowed to run.

**A 3 to 4 line comment in the body of a function is a smell.** It means one of three things:

1. It is genuinely pivotal, which is rare and fine.
2. It is badly written, so tighten it.
3. That code needs its **own wiki page**: what it does, why it exists, why nothing else works. Escalate there and link to it rather than burying a paragraph mid-function.

## Foundry documents at the boundary, and its boundaries are wide

Foundry is the worked example, and it is more documented than the paragraphs above might suggest, because all of its length sits at a boundary rather than in the flow of code.

| Where | What Foundry puts there |
|---|---|
| Module docstring | What the module does, why it exists at all, the rules it enforces and why each one, then how to operate it. `resolve` under `scripts/` ends its docstring with the command line and what each exit code means |
| Function docstring | Nearly every module-level function under `scripts/` carries one, stating intent and the failure it prevents. `drop_placeholders` in `scripts/build.py` explains why a `.gitkeep` cannot ship, not that it deletes a file |
| Comment in the flow | Rare, one line, and about *why*. `ruff.toml` uses a block of them to record which lint rules are excluded and what each exclusion protects |
| A wiki page | Anything a reader needs before reading any code. The loss rules live on [Loss policy](Loss-policy), and the emitter contract's docstring states the rule and stops |

**The rule this illustrates is not "document less", it is "document once, at the widest boundary that carries the explanation".**

## Structure documents better than prose, so fix the name before adding the comment

A code piece's **location in the tree, its name, and how it is invoked** should already convey its purpose and importance. If they do not, fix the naming or the placement first. Foundry's function names run long for exactly this reason, and [Code style](Code-style) records that choice.

## Minimalism fails on code that is not self-documenting to begin with

This assumes good naming and a legible directory structure. When structure cannot carry the meaning, a genuinely subtle algorithm or a hard-won workaround, a comment or a dedicated wiki page is the right tool rather than a code smell.

## These are defaults, so add more where the reader genuinely needs it

Add documentation for a published or external API contract, generated code, a teaching example, or a subtle internal algorithm whose intent good naming cannot carry. The test is always the reader's understanding, not the rule.

## Open questions

- Language-specific docstring conventions are not written down here. The page is language-agnostic, though Foundry's own code is all Python and the table above is the only worked example.
- The line between a docstring long enough to be a wiki page and one that belongs in the module is drawn by judgement, not by a rule. Foundry's longest module docstring runs past eighty lines and nobody has argued it should be a page.

## See also

- [Code style](Code-style), the naming and shape conventions this leans on.
- [Writing](Writing), the wiki-page equivalent, and where escalated code explanations land.
