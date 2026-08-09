# One module per harness, and adding a harness changes nothing else

An emitter turns a private copy of the neutral tree into one harness's folder. Adding a harness is one module and one registry line, which is the test of whether the seam is in the right place.

> **Status:** stable

## Verdict

- **Six harnesses, four modules.** `claude_code.py` emits `claude-code`, `agent_plugins.py` emits both `agent-plugins` and `codex`, `skills_tree.py` emits both `opencode` and `pi`, and `instructions.py` emits `instructions`. One module serves several harnesses when they share a package shape, which is not the same as sharing a capability.
- **Every harness declares, for every kind, either carry or cannot.** Neither is derived from the other, so a kind added later is a loud build error rather than a directory shipping where nothing reads it.
- **An emitter never sees content its harness cannot carry.** Pruning happens in the framework, before dispatch, which is what keeps every emitter free of loss logic.
- **No harness folder holds a file that harness does not read.** An unread file is outside whatever that harness validates and inside the folder's fingerprint, so it ships and the record cannot explain it.
- A registered harness whose emitter is unwritten produces a refusal that says so plainly, not a traceback that reads as a defect in the plugin.

## The patterns this instantiates

| Pattern | Verdict | One line |
|---|---|---|
| Plugin registry with a declared contract | use | `TARGETS`, `CAPABILITIES`, and one `emit` function |
| Capability matrix, exhaustive by construction | use | Every kind answered either way, checked before dispatch |
| Two statements of one fact, cross-checked | use | The registry line and the module's own `TARGETS` are read against each other |
| Strategy pattern | use | The framework owns the algorithm; the module owns one harness's file shapes |
| Emitter-local loss handling | rejected | The whole loss policy lives in the framework. An emitter decides nothing about kinds, and its own refusals are about what is inside a file |

## What an emitter is

A module beside `scripts/emitters/__init__.py` declaring two names and one function.

| Part | Does | Must not |
|---|---|---|
| `TARGETS` | Names the harnesses this module emits | Disagree with the registry. The two are read against each other and drift becomes a build failure |
| `CAPABILITIES` | One entry per target, saying what it carries and what it cannot and why | Answer for only some kinds, or answer for one kind both ways |
| `moments` | For a harness carrying hooks, the moments it has events for | Name a moment outside the six, or omit any of the four every hook-carrying harness has |
| `emit` | Writes that harness's folder, in place, in the tree it was given | Resolve, fetch, reorder, or reach outside that tree |
| The framework | Owns the registry, the loss policy, pruning, and the skill depth rule | Know what any harness's files look like |

**A `Cannot` reason is written as a statement about the harness**, lowercase and without a full stop, because it is read into a refusal as "... is declared in `<manifest>`, and `<why>`." So: "Pi has no MCP surface", never "Foundry cannot emit MCP for Pi".

## How it moves

Pruning first, then the module, then the lock file. The emitter is handed a tree that already holds only what its harness can read.

```mermaid
flowchart LR
  neutral[Neutral tree] --> copy[Private copy per harness]
  copy --> prune[Prune every kind this harness cannot carry]
  prune --> emit[Module writes the harness's shapes]
  emit --> lock[Lock file, contents measured first]
```

## What each harness carries

| Kind | claude-code | agent-plugins | codex | opencode | pi | instructions |
|---|---|---|---|---|---|---|
| skills | yes | yes | yes | yes | yes | yes |
| agents | yes | no | no | yes | no | no |
| commands | yes | no | no | no | yes | yes |
| hooks | yes | no | no | no | no | no |
| mcp | yes | yes | yes | no | no | no |
| allowed-tools | yes | no | no | no | yes | no |

**Claude Code carries every kind**, so no plugin ever needs a `degrade.claude-code` block. Every other column is a set of facts about that harness, each with a reason recorded in its `Cannot`.

## The two things an emitter decides for itself

Everything about **kinds** is the framework's. An emitter raises its own refusal only for things that depend on what is inside a file:

| Emitter decides | Example |
|---|---|
| A transport its harness rejects | An MCP server declared in a form that harness cannot start |
| A matcher or a guard whose meaning would change | A blocking hook a harness can only express as advisory |

The rule behind the split: **a loss that reduces a package can be waived, and a loss that changes behaviour cannot.** A guard that fails open is not a smaller package, it is a different one.

## Why this way, and not the other way

| Choice | We do | We rejected | Because |
|---|---|---|---|
| Where the seam sits | After the tree is complete, before any lock file is written | Per-harness assembly from the source | Adding a harness would then touch resolution, copying and checks, and the seam would not be a seam |
| How a capability is declared | Both `carries` and `cannot`, exhaustively | Derive `cannot` from everything not in `carries` | A kind added later would be silently carried by every harness nobody re-read |
| Where pruning happens | Once, in the framework | In each emitter | It is identical for every harness. What differs is the list of kinds, which the emitter already declared |
| Registry and `TARGETS` | Both exist, and are cross-checked | One source of truth | The registry maps names to modules and a module states what it claims. Reading them against each other turns drift into a build failure rather than a harness that is listed and never emitted |
| An unwritten emitter | A refusal naming Foundry as the cause | A `NotImplementedError` traceback | A traceback reads as a crash in the plugin's own build and names no next step |
| One module, several harnesses | Allowed when the package shape is shared | One module per harness, always | Codex reads the Agent Plugins package. Sharing a shape is not sharing a capability, so each still declares its own |

## Assumptions

| # | We assume | If this is wrong |
|---|---|---|
| 1 | A hand-written capability matrix stays true as harnesses change | A folder ships holding something the harness silently ignores, and no fingerprint or lock file can show it |
| 2 | Six kinds cover what any harness needs to be told about | A new kind means touching every emitter, and the exhaustiveness check turns that into six build failures at once, which is the intended behaviour |
| 3 | A harness's file shapes are stable enough to encode in a module | Emitters need versioning against harness releases, which nothing here provides |
| 4 | Emitting to a harness nobody uses costs nothing but the module | Dead targets accumulate and the matrix stops being read as a set of facts |

## Where this lives in the code

| Claim | Where |
|---|---|
| The registry maps a harness to the module that emits it | `scripts/emitters/__init__.py`, `REGISTRY` |
| Registry and `TARGETS` are read against each other | `scripts/emitters/__init__.py`, `load` |
| A capability answering for only some kinds is refused | `scripts/emitters/__init__.py`, `capability`, using `Capability.missing` and `Capability.doubled` |
| A hook-carrying harness must express the four common moments | `scripts/emitters/__init__.py`, `check_moments` |
| Pruning happens before the module runs | `scripts/emitters/__init__.py`, `run` |
| No harness folder may hold a file that harness does not read | `scripts/emitters/__init__.py`, `prune` |
| An unwritten emitter refuses rather than raising | `scripts/emitters/__init__.py`, `run`, the `FOUNDRY CANNOT BUILD` refusal |
| What an emitter may and may not do | `scripts/emitters/contract.py`, module docstring |
| The shape every emitter declares | `scripts/emitters/contract.py`, `Capability` and `Cannot` |
| Claude Code carries every kind | `scripts/emitters/claude_code.py`, `CAPABILITIES` |
| Agent Plugins 1.0.0 defines no agent, command or hook component | `scripts/emitters/agent_plugins.py`, `CAPABILITIES` |

## Still open

| # | Open question | Who decides |
|---|---|---|
| 1 | Whether `instructions` stays a target. It keeps only what `AGENTS.md` names and removes the helpers those skills call | Pi |
| 2 | Whether a harness's capability should be discovered from that harness's own schema rather than hand-written here | Pi |
| 3 | Whether an emitter should be versioned against the harness release it targets | Pi |
