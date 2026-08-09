# A plugin brings what it has, unchanged

Who changes when the build tool and a plugin repository disagree about layout is settled here.

> **Status:** accepted 2026-08-09, decided by Pi · **Built: no. The build tool currently breaks this**

## The decision

**Adopting Foundry moves no file a plugin already owns.** A plugin author points the build at a repository and the build works with what is there. If the tool cannot express something the repository does, **the tool changes**, not the repository.

## Why

Six plugin repositories were converted onto Foundry, and five of the six had to rearrange their own layouts to fit the tool. Moving those files was not a plugin problem and it was not a conversion detail. It is the tool failing at its one job.

`exclude` keeps development-only material out of the shipped folder, and it matches top-level entries only. It cannot reach inside a directory. So a repository that keeps its tests under a nested path, or its evaluation harness beside the code it evaluates, has no way to say so, and the only remaining move is to relocate its own files.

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
| Excluding a whole top-level directory as the only way to exclude something inside it | That is the defect, not the design |
| Treating a rearranged layout as a successful adoption | It is the tool refusing to do its job, recorded as progress |
| A rule that exists because it was easy to implement | The rule follows the repositories that exist, not the code that happens to be written |

## Consequences

- **`exclude` has to learn to name a nested path**, or be replaced by something that expresses intent rather than paths. Until then this decision is a statement of what should be true, not a description of what is.
- The five repositories that moved files get their layouts put back, once the tool can express what they need.
- `scripts/` being excluded wholesale is the same fault at a different scale. It is excluded because it holds the bootstrap stub, which means a plugin whose users run a real `scripts/` command has to move it.
- **This is the decision to check a proposal against.** When the tool and the repository disagree, the answer is written down here and it is always the same one.

## Still open

This decision names what has to become true and settles nothing about the shape that makes it true.

| # | Open question | Who decides |
|---|---|---|
| 1 | Whether `exclude` learns to name a nested path, or is replaced by something that states intent rather than paths. Until one of the two happens, this page describes what should be true rather than what is | Pi |
| 2 | Where the bootstrap stub lives, once `scripts/` stops being excluded wholesale. A plugin whose users run a real `scripts/` command cannot keep it there today, and that is the same fault at a different scale | Pi |
