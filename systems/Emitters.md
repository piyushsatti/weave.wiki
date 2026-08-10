# One module per harness, and a new harness is named in three places that refuse it and one that does not

An emitter turns a private copy of the neutral tree into one harness's folder. Adding a harness is one module, one registry line, and one row in the CI check that states what that folder must hold. Resolution, copying and fingerprinting do not change, and that is the test of whether the seam is in the right place.

> **Status:** stable

## Verdict

- **Six harnesses, four modules.** `claude_code.py` emits `claude-code`, `agent_plugins.py` emits both `agent-plugins` and `codex`, `skills_tree.py` emits both `opencode` and `pi`, and `instructions.py` emits `instructions`. One module serves several harnesses when they share a package shape, which is not the same as sharing a capability.
- **Every harness declares, for every kind, either carry or cannot.** Neither is derived from the other, so a kind added later is a loud build error rather than a directory shipping where nothing reads it.
- **An emitter never sees content its harness cannot carry.** Pruning happens in the framework, before dispatch, which is what keeps every emitter free of loss logic.
- **A folder never holds a neutral file whose translated twin it also holds.** Once `mcp.json` becomes `.mcp.json`, or `hooks/hooks.yaml` becomes `hooks/hooks.json`, the neutral file is removed. Everything else the repository ships, ships: this is narrower than "no unread file ships" reads, and every packaged folder still carries loose files, `README.md` included, that its own harness never opens.
- **Every emitter that writes a manifest refuses to overwrite one the author already wrote.** `claude-code`, `agent-plugins`/`codex` and `instructions` each check the exact path they are about to write, before writing anything, and refuse rather than silently replacing the author's file or silently keeping it under a name the harness will not read.
- A registered harness whose emitter is unwritten produces a refusal that says so plainly, not a traceback that reads as a defect in the plugin.
- **The third place a harness is named is a CI check row, and that duplication is deliberate.** `.github/checks/harnesses.py` states what each folder holds and forbids, read from the harness's own documentation and never from the module that satisfies it.

## The patterns this instantiates

| Pattern | Verdict | One line |
|---|---|---|
| Plugin registry with a declared contract | use | `TARGETS`, `CAPABILITIES`, and one `emit` function |
| Capability matrix, exhaustive by construction | use | Every kind answered either way, checked before dispatch |
| Two statements of one fact, cross-checked | use | The registry line and the module's own `TARGETS` are read against each other |
| Strategy pattern | use | The framework owns the algorithm; the module owns one harness's file shapes |
| Emitter-local loss handling | rejected | The whole loss policy lives in the framework. An emitter decides nothing about kinds, and its own refusals are about what the tree turned out to hold |
| Independent restatement as a check | use | `.github/checks/harnesses.py` names each folder's shape again, from the harness's documentation, and imports nothing from `scripts/` |

## What an emitter is

A module beside `scripts/emitters/__init__.py` declaring two names and one function.

| Part | Does | Must not |
|---|---|---|
| `TARGETS` | Names the harnesses this module emits | Disagree with the registry. The two are read against each other and drift becomes a build failure |
| `CAPABILITIES` | One entry per target, saying what it carries and what it cannot and why | Answer for only some kinds, or answer for one kind both ways |
| `moments` | For a harness carrying hooks, the moments it has events for | Name a moment outside the six, or omit any of the four every hook-carrying harness has |
| `emit` | Writes that harness's folder, in place, in the tree it was given | Resolve, fetch, reorder, or reach outside that tree |
| The framework | Owns the registry, the loss policy, pruning, and the skill depth rule | Know what any harness's files look like |

**A `Cannot` reason is one lowercase clause with no full stop**, because it is read into a refusal as "... is declared in `<manifest>`, and `<why>`."

**The clause names whichever party the gap actually belongs to, and that is almost always the harness**: "Pi has no MCP surface", never "Foundry cannot emit MCP for Pi". The exception is a harness that does publish a surface Foundry has chosen not to emit, and there the clause has to say Foundry. OpenCode's `commands` reads "Foundry does not emit OpenCode's own command format", because OpenCode publishes one and its documentation contradicts itself about whether the body or the `template` key is the template, so emitting a file that harness might reject is worse than declaring the gap. A third form exists for a gap in Foundry's own research rather than in either party's design: OpenCode's and Pi's `hooks` each read "no [harness] hook event vocabulary has been read from source", because a harness with no `hooks` entry means only that Foundry found no surface it could map onto its own six moments, not that no such surface exists. **A refusal that says something untrue about a harness is a bug in the same way a silent drop is**, and that outranks the preference for naming the harness.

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

## An emitter decides everything that is not a kind

Everything about **kinds** is the framework's, and that is the whole of the split. An emitter raises its own refusal for the rest, which is everything that cannot be settled until the tree has been read:

| Emitter decides | Example |
|---|---|
| A transport its harness rejects | An MCP server declared in a form that harness cannot start |
| A matcher or a guard whose meaning would change | A blocking hook a harness can only express as advisory |
| Whether a thing on disk is a shape its harness loads | A loose `skills/<name>.md`, which Pi discovers and OpenCode never opens |
| Whether a path it is about to write is already taken | The plugin's own root `plugin.json`, or its own `prompts/` where Pi's commands have to go |
| Whether what the folder would carry adds up to anything | An `AGENTS.md` that would name no skill and no command |

A kind is decided from the manifest and the capability before any file is opened, so the framework settles it once for every harness. **Not one of the rows above is knowable that early**, which is why each belongs to the module looking at the tree.

Waivability is a separate line and it is drawn elsewhere: **a loss that reduces a package can be waived, and a loss that changes behaviour cannot.** A guard that fails open is not a smaller package, it is a different one.

## Overwriting a file the author wrote is the build picking a winner, so every manifest-writing emitter refuses instead

Every top-level file ships unless `exclude` names it, so a plugin repository that already keeps its own `.claude-plugin/plugin.json`, or its own root `plugin.json`, or its own `AGENTS.md`, has already copied that file into the neutral tree before any emitter runs. Writing over it silently swaps what the author wrote for a generated file; keeping it silently ships a folder where the file the harness actually reads is not the one the author wrote. Both are the build picking a winner, so each emitter refuses instead, naming the collision and pointing at `exclude` or dropping the harness from `targets` as the two ways out.

| Emitter | Checks before writing |
|---|---|
| `claude_code.py` | `.claude-plugin/plugin.json`, always. `hooks/hooks.json`, only when a rule would actually survive translation for `claude-code` |
| `agent_plugins.py` | Root `plugin.json` for `agent-plugins`; both the root manifest and `.codex-plugin/plugin.json` for `codex` |
| `instructions.py` | `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, any of the three |

`skills_tree.py` writes no manifest for `opencode` or `pi`, so it has nothing to guard here; its own refusals are about shapes on disk, covered above.

## Why this way, and not the other way

| Choice | We do | We rejected | Because |
|---|---|---|---|
| Where the seam sits | After the tree is complete, before any lock file is written | Per-harness assembly from the source | Adding a harness would then touch resolution and copying. Today it touches neither: one module, one registry line, and one check row |
| Whether the CI check reads the emitters | A hand-written row per harness in `.github/checks/harnesses.py` | Deriving each folder's expected shape from `CAPABILITIES` | A check that asked the emitters what they write would agree with every change, including a wrong one. No restating check imports anything from `scripts/`, and a target with no row stops CI rather than being skipped. `repos.py` does import it, and is the exception that shows the rule: it drives the real build rather than restating it, and takes its independence from a recorded baseline |
| How a capability is declared | Both `carries` and `cannot`, exhaustively | Derive `cannot` from everything not in `carries` | A kind added later would be silently carried by every harness nobody re-read |
| Where pruning happens | Once, in the framework | In each emitter | It is identical for every harness. What differs is the list of kinds, which the emitter already declared |
| Registry and `TARGETS` | Both exist, and are cross-checked | One source of truth | The registry maps names to modules and a module states what it claims. Reading them against each other turns drift into a build failure rather than a harness that is listed and never emitted |
| An unwritten emitter | A refusal naming Foundry as the cause | A `NotImplementedError` traceback | A traceback reads as a crash in the plugin's own build and names no next step |
| One module, several harnesses | Allowed when the package shape is shared | One module per harness, always | Codex reads the Agent Plugins package. Sharing a shape is not sharing a capability, so each still declares its own |

## Assumptions

| # | We assume | If this is wrong |
|---|---|---|
| 1 | A hand-written capability matrix stays true as harnesses change | A folder ships holding something the harness silently ignores, and no fingerprint or lock file can show it |
| 2 | Six kinds cover what any harness needs to be told about | A new kind means touching all four modules, and every capability left unanswered becomes a refusal calling itself a Foundry defect. One build stops on the first harness in `targets` whose module was not updated and names that one, so the gaps surface one build at a time, and a harness the plugin did not name is never asked. Foundry's own suite is where the whole set goes red together |
| 3 | A harness's file shapes are stable enough to encode in a module | Emitters need versioning against harness releases, which nothing here provides |
| 4 | Emitting to a harness nobody uses costs nothing but the module | Dead targets accumulate and the matrix stops being read as a set of facts |

## Where this lives in the code

| Claim | Where |
|---|---|
| The registry maps a harness to the module that emits it | `scripts/emitters/__init__.py`, `REGISTRY` |
| Registry and `TARGETS` are read against each other | `scripts/emitters/__init__.py`, `load` |
| A capability answering for only some kinds is refused | `scripts/emitters/__init__.py`, `capability`, using `Capability.missing` and `Capability.doubled` |
| One build stops on the first named harness whose capability is short | `scripts/emitters/__init__.py`, `plan`, which asks `assess` per target, and `capability`, which raises on the first unanswered kind |
| A hook-carrying harness must express the four common moments | `scripts/emitters/__init__.py`, `check_moments` |
| Pruning happens before the module runs | `scripts/emitters/__init__.py`, `run` |
| No harness folder may hold a kind that harness cannot carry | `scripts/emitters/__init__.py`, `prune` |
| A neutral file is removed once its translated twin is written; everything else the repository ships, ships | `scripts/emitters/claude_code.py`, `translate_mcp` and `translate_hooks`, each calling `remove` on the neutral file as the last step |
| Every manifest-writing emitter refuses to overwrite a file the author already wrote | `scripts/emitters/claude_code.py`, `scripts/emitters/agent_plugins.py`, and `scripts/emitters/instructions.py`, each their own `refuse_to_overwrite_theirs` |
| An unwritten emitter refuses rather than raising | `scripts/emitters/__init__.py`, `run`, the `FOUNDRY CANNOT BUILD` refusal |
| What an emitter may and may not do | `scripts/emitters/contract.py`, module docstring |
| The shape every emitter declares | `scripts/emitters/contract.py`, `Capability` and `Cannot` |
| Claude Code carries every kind | `scripts/emitters/claude_code.py`, `CAPABILITIES` |
| Agent Plugins 1.0.0 defines no agent, command or hook component | `scripts/emitters/agent_plugins.py`, `CAPABILITIES` |
| The one `Cannot` reason that names Foundry, and why it is the true one | `scripts/emitters/skills_tree.py`, `CAPABILITIES` for `opencode`, argued in the module docstring |
| An emitter refuses a shape on disk, an occupied path, and an index that came out empty | `scripts/emitters/skills_tree.py`, `check_every_skill_is_a_directory_holding_a_skill_file` and `check_prompts_is_free`, and `scripts/emitters/instructions.py`, `refuse_to_name_nothing` |
| The three places a harness is named that refuse it when it is missing | `scripts/emitters/__init__.py`, `REGISTRY`, the module's own `TARGETS`, and `.github/checks/harnesses.py`, `HARNESS` |
| The fourth place, which reports nothing when it is missing | `tests/scripts/test_emitters.py`, `ALL_TARGETS` and the expected-files map beside it, both written out by hand. A seventh harness added without touching them ships untested and no check says so. [Architecture](Architecture) calls this the real gap |
| The check restates the emitters on purpose and imports nothing from them | `.github/checks/harnesses.py`, module docstring |
| A target with no check row stops CI rather than being passed over | `.github/checks/harnesses.py`, `row` |
| Resolution does not change when a harness is added | `scripts/resolve.py`, `DEFAULT_TARGETS`, which names `claude-code` and is what a manifest with no `targets` gets |

## Still open

| # | Open question | Who decides |
|---|---|---|
| 1 | Whether `instructions` stays a target. It keeps every file beside a `SKILL.md`, so skill helpers survive, and removes the non-markdown helpers sitting under `commands/` | Pi |
| 2 | Whether a harness's capability should be discovered from that harness's own schema rather than hand-written here | Pi |
| 3 | Whether an emitter should be versioned against the harness release it targets | Pi |
