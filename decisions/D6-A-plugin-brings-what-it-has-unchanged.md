# A plugin brings what it has, unchanged

Who changes when the build tool and a plugin repository disagree about layout is settled here.

> **Status:** accepted 2026-08-09, decided by Pi · **Built: yes.** `exclude` now takes anchored globs with negation. Five of the six converted repositories still hold the layout they moved to fit the old rule; reverting each is separate, tracked work

## The decision

**Adopting Foundry moves no file a plugin already owns.** A plugin author points the build at a repository and the build works with what is there. If the tool cannot express something the repository does, **the tool changes**, not the repository.

## Why

Six plugin repositories were converted onto Foundry, and five of the six had to rearrange their own layouts to fit the tool. Moving those files was not a plugin problem and it was not a conversion detail. It was the tool failing at its one job.

`exclude` kept development-only material out of the shipped folder, and matched top-level entries only. It could not reach inside a directory. So a repository that kept its tests under a nested path, or its evaluation harness beside the code it evaluates, had no way to say so, and the only remaining move was to relocate its own files.

| Repository | What it moved | Why |
|---|---|---|
| manifold | 28 test modules out of `packages/manifold/tests/`, and one skill's evaluations out of `skills/manifold/evals/` | `exclude` could not name either one where it was |
| crucible | One skill's evaluations, out of `skills/consult/evals/` | Same |
| review-library | Two skills' evaluations, out of `skills/hats/evals/` and `skills/red-vs-blue/evals/` | Same |
| meditate | One skill's tests, out of `skills/apply/tests/` | Same |
| plan-orchestrator | A user-facing CLI, out of `scripts/` and into `bin/` | `scripts/` is excluded wholesale, because it holds the bootstrap stub |

devtools is the sixth converted repository and the only one that fit as it stood, which is what makes the other five a fact about the tool rather than a fact about them.

The promise Foundry makes is that following its structure gets a build to every platform. **The promise is not that the repository is reshaped until the tool is comfortable.** A tool that rearranges its input has moved its own cost onto every user, once per repository, forever.

## What it forecloses

| No longer possible | Because |
|---|---|
| A conversion that asks a repository to move a file | The tool changes instead |
| A conversion that can only exclude a whole top-level directory to keep out something inside it | `exclude` now reaches any depth a pattern names, so nothing forces that trade any more |
| Treating a rearranged layout as a successful adoption | It is the tool refusing to do its job, recorded as progress |
| A rule that exists because it was easy to implement | The rule follows the repositories that exist, not the code that happens to be written |

## Consequences

- **`exclude` learned to name a nested path.** It takes globs, matched against the relative path, with `.gitignore`-style negation and one deliberate divergence: a pattern with no slash still reaches the top level only, so nothing already shipped moves until an author writes the deeper form on purpose. [Manifest](Manifest) has the full grammar.
- The five repositories that moved files can now put their layouts back. None has yet: each reversal moves that repository's own fingerprint and takes a version bump it owns, tracked in the repository's own `TODO.md` rather than here.
- `scripts/` being excluded wholesale is now expressible more narrowly, as `scripts/*` with `!scripts/progress` naming the one file to keep, because gitignore semantics cannot re-include a path whose parent directory is itself excluded. Whether the bootstrap stub should live somewhere that never needed the wholesale exclusion in the first place is a separate, still-open question.
- **This is the decision to check a proposal against.** When the tool and the repository disagree, the answer is written down here and it is always the same one.

## Still open

This decision named what had to become true. The tool now expresses it; whether every repository has caught up is a separate, tracked question.

| # | Open question | Who decides |
|---|---|---|
| 1 | Where the bootstrap stub should live, now that `scripts/*` with a negated exception can keep it there without excluding the rest of `scripts/` wholesale. The narrower exclusion is expressible; whether it is still the right place is not settled | Pi |
