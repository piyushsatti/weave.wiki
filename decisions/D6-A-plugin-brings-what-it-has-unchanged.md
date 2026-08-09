# A plugin brings what it has, unchanged

> **Status:** accepted 2026-08-09, decided by Pi · **Built: no. The build tool currently breaks this**

## The decision

**Adopting Foundry moves no file a plugin already owns.** A plugin author points the build at a repository and the build works with what is there. If the tool cannot express something the repository does, **the tool changes**, not the repository.

## Why

Five plugin repositories were converted onto Foundry, and five of them had their layouts rearranged to fit the tool. That was not a plugin problem and it was not a conversion detail. It is the tool failing at its one job.

`exclude` keeps development-only material out of the shipped folder, and it matches top-level entries only. It cannot reach inside a directory. So a repository that keeps its tests under a nested path, or its evaluation harness beside the code it evaluates, has no way to say so, and the only remaining move is to relocate its own files.

| Repository | What it moved | Why |
|---|---|---|
| manifold | 28 test modules, plus evaluations | `exclude` could not name them where they were |
| crucible, review-library, meditate | Evaluations | Same |
| plan-orchestrator | A user-facing CLI, out of `scripts/` and into `bin/` | `scripts/` is excluded wholesale, because it holds the bootstrap stub |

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
