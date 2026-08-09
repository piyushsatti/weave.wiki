# Six hook moments, and a waiver that lives on the rule

The moments a hook may name, and the one place a per-harness waiver is allowed to sit, are settled here.

> **Status:** accepted 2026-08-09, decided by Pi · **Built:** yes, though `only` cannot take effect in any build running today · Extends [One source, one release, one folder per harness](D2-One-source-one-release-one-folder-per-harness)

## The decision

The neutral hook vocabulary is six moments, in this order: `session-start`, `before-tool`, `after-tool`, `turn-end`, `before-compact`, `session-end`. The first three and the last are the floor, and a harness that carries hooks while omitting one of them is a Foundry defect rather than a plugin problem. A hook rule may carry `only: [<harness>, ...]`, naming which harnesses carry that one rule, and `timeout: <seconds>`.

## Why

**A kind is a surface. A rule is one line. Only one of those gets an override.**

The previous decision refused a per-harness override block in the manifest outright, and that refusal still stands for a kind. Overriding a kind per harness would let two harnesses named in the same `targets` line carry visibly different packages under one manifest, so a reader could no longer tell what a plugin ships by reading its own declaration once.

A rule is one guard, naming one moment and one script. Naming which harnesses carry it hides no package shape, because the rest of the hook surface and every other kind is unaffected. It answers a narrower question: not "what does this harness's package look like", but "does this one guard run here".

The obvious alternative was to reuse the kind-level waiver. It fails for one reason: that key is all-or-nothing on a kind. **A plugin wanting one rule to run only on Claude Code, while every other rule keeps running everywhere, cannot say that with a kind-level key without giving up hooks everywhere else to get it.** The waiver has to live where the loss is.

## What it forecloses

| No longer possible | Because |
|---|---|
| Reusing the kind-level waiver to drop a single rule | It would need a second, incompatible meaning for the same key, or take every other rule on that harness down with it |
| A per-harness override at the kind level | The earlier refusal stands and nothing here reopens it |
| A hook-carrying harness that quietly omits one of the four common moments | The framework refuses it, calling it a Foundry defect |
| A harness that carries no hooks but names a moment anyway | Same refusal, same reason |
| A broken hook file going unnoticed because the only target prunes hooks | Rule validation runs once against the neutral tree, before any folder is written |

## Consequences

- **`only` cannot take effect in any build running today.** Claude Code is the only harness in the registry that carries hooks at all, so there is no second hook-carrying harness for a rule to be absent from. The key exists so the file format and the lock file record are settled before a second one arrives, and so the loss policy is written once rather than under pressure. That is the whole justification, and it is not sold as more than that.
- A rule names its moment with `at`, never `on`. YAML 1.1 resolves a bare `on` to the boolean true in every YAML 1.1 reader, so `on: session-start` arrives keyed `true` and names no moment. It was written as `on` and went unnoticed for as long as nothing read a rule.
- Rule validation moved out of the Claude Code emitter and into the shared contract, so it is one check run once rather than a per-harness accident.
- A rule kept by no harness in a build is refused outright. Each half of that is recorded separately and reads as ordinary, and what they add up to is a guard that runs nowhere.
- **The lock file gains a `rules` list beside `dropped`, written only when it is non-empty**, so a plugin using none of this produces exactly the bytes it produced before the key existed. The lock file ships inside the folder and sits inside that folder's own fingerprint, so a key that always appeared would move that number for nobody.

## Still open

All three turn on the same absent fact: there is one hook-carrying harness, and nothing here commits Foundry to a second.

| # | Open question | Who decides |
|---|---|---|
| 1 | Whether a second hook-carrying harness is ever registered. This decision settles the format for when one arrives and promises nothing about one arriving | Pi |
| 2 | Whether a per-harness override at the kind level is ever revisited. Untouched here, and the earlier refusal of one still stands | Pi |
| 3 | Whether `timeout` needs a per-harness ceiling once a second hook-carrying harness exists. Today the value passes straight into the Claude Code hook entry, with no upper bound checked against any client's own limit | Pi |
