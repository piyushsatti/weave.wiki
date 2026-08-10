# There are exactly two outcomes, refuse or record, and never a third

A kind a harness cannot carry stops the build, or the author already wrote that loss down and it is printed and recorded. Foundry never decides by itself.

> **Status:** stable

## Verdict

- **Two outcomes only.** Refuse, naming the kind, the harness, the manifest line and both ways forward. Or record a loss the author pre-authorised: print it, write it into that folder's lock file, and check that the removal actually happened before either one is trusted.
- **The second way forward is deliberately more work than the first.** Dropping a harness from `targets` is one line. Writing the loss down is a block. A diminished package should feel like a decision, because it is one.
- Losses come at two granularities. A **kind** is a whole surface, waived in the manifest. A **hook rule** is one guard, waived on the rule itself with `only`.
- **A waiver itself is checked before it is used.** Naming a kind the harness already carries can never produce a drop, so it is refused outright rather than silently accepted. Naming a kind the harness cannot carry but the plugin does not hold yet is not a fault: it is printed as unused and takes effect the day the plugin gains that kind.
- **Every harness is assessed before any folder is written.** Half a release is worse than none, because the folders that did appear look complete.
- **A loss that changes behaviour cannot be waived at all.** A guard that fails open is not a smaller package, it is a different one, and the emitter refuses it while looking at the content.

## The patterns this instantiates

| Pattern | Verdict | One line |
|---|---|---|
| Fail closed | use | Silence is never an outcome |
| Pre-authorised exception, recorded | use | The waiver is written before the build, printed during it, and kept in the folder |
| Plan before act | use | Every harness assessed before any folder exists |
| Waiver at the granularity of the loss | use | A surface is waived in the manifest, a single rule on the rule |
| Best-effort degradation | rejected | A package that installs and does less than it says is worse than one that refuses |
| Warning | rejected | A warning in CI is a line nobody reads |

## What the loss policy is

One function, in the framework, run once per harness before anything is emitted. No emitter contains any of it.

| Part | Does | Must not |
|---|---|---|
| The assessment | Compares what the tree declares against what the harness carries | Consult a preference. `Cannot` states a fact about the harness |
| `degrade.<harness>.drop` | Pre-authorises the loss of a whole kind on one harness | Name a harness outside `targets`, or a kind that harness already carries. Either is refused outright: a waiver nobody reads is a misspelling that looks like a decision, and a waiver on a kind the harness carries can never produce a drop no matter what the plugin later holds, so it is a false statement about the build |
| `only: [harness]` on a rule | Pre-authorises the absence of one rule from the harnesses not named | Be used to get a moment past a harness by removing hooks everywhere else |
| The refusal text | Names the kind, the harness, the manifest path, and both ways forward | Name only the problem. A refusal with no next step is a bug |
| The record | Prints every drop on every build and writes it into that folder's own lock file, filtered to what that harness's own tree still holds after pruning. A release holding more than one harness folder gets the release record beside them as well | Fall silent because the loss was agreed to months ago. It is still a loss shipping today |

**The lock file is the record that always exists, and the release record is a multi-harness artefact.** With one harness named the build writes the plugin folder itself, which is what every existing marketplace listing points at, and a drop there is printed and written into that folder's lock file with no release record anywhere. The release record exists so two folders can be compared, saying that the Pi folder at one version has no MCP server while the Claude Code folder at the same version does, and with one folder there is nothing for it to compare. A `claude-code`-only build cannot reach a drop of either grain: Claude Code's `cannot` is empty, and a rule's `only` may not name a harness outside `targets`.

## How it moves

Two grains, one shape. A whole kind is decided first, and a single hook rule only after, so a waived `hooks` never produces the same loss once per rule.

### A kind: carried, waived, or refused

```mermaid
flowchart TB
  d[A kind the tree declares] --> c{Does this harness carry it?}
  c -->|yes| ship[It ships]
  c -->|no| w{Named under degrade.drop?}
  w -->|yes| rec[Record the drop: print, lock file, release record when there is one]
  w -->|no| ref[Refuse: name both ways forward]
```

### One hook rule: the same two outcomes at a smaller grain

A hook moment outside the four every harness has in common is carried by some and not others. A plugin that wants one should not have to give up hooks everywhere else to get it.

```mermaid
flowchart TB
  r[A rule naming a moment] --> o{Does 'only' name this harness?}
  o -->|not named| drop[Recorded as a rule drop]
  o -->|named or absent| e{Has this harness an event for the moment?}
  e -->|yes| ship[The rule is translated]
  e -->|no| ref[Refuse: name the moment and the harness]
```

**Six moments exist. Four are universal.** `session-start`, `before-tool`, `after-tool` and `session-end` are what every harness with a hook surface has in common. `turn-end` and `before-compact` are not, and `only` exists for exactly them.

The neutral hook key is `at`, not `on`, because YAML 1.1 turns a bare `on:` into the boolean `True`, and a rule holding a key called `True` sends the author looking for a typo.

## A recorded drop has to be true, not merely printed

Refuse or record was never the whole rule. A record also has to be accurate. `strip_allowed_tools`, in `scripts/emitters/__init__.py`, used to take the field out of a skill's frontmatter by matching the key while reading the file one line at a time, while `declared_kinds`, in the same module, decided whether that same skill still carried `allowed-tools` by parsing the real YAML. A quoted key, `"allowed-tools":`, is ordinary valid YAML, and the two disagreed about it: the line edit missed it, the lock file recorded the drop, and the field still shipped.

**That is worse than a silent drop.** A silent drop is a folder missing something nobody was told about. A false record is a folder the lock file says is clean, and nobody who trusts the record ever opens the file to check.

`strip_allowed_tools` now matches the key through `frontmatter_key` in `scripts/emitters/contract.py`, and so does `with_argument_hint`, the line rewriter behind Pi's own command rename covered on [Pi](Pi). Both `strip_allowed_tools` and its Pi counterpart, `as_prompt_templates`, also re-read the edited file with the real parser, `frontmatter`, afterward, and a key it still sees stops the build by name rather than shipping a lock file that recorded a loss the folder does not actually have.

## A waiver is checked before it does anything, and has three possible fates

`degrade.<harness>.drop` is validated against what the harness carries and what the tree currently declares, not accepted on faith.

| The waiver names a kind that... | Fate |
|---|---|
| ...this harness carries anyway | **Refused.** It can never produce a drop no matter what the plugin later holds, so it is a false statement about the build rather than an early one |
| ...this harness cannot carry, and the tree does not declare yet | **Printed as unused.** Not a fault: the template's own `degrade` blocks are exactly this, written before a fresh repository has anything to drop. It takes effect the day the plugin gains that kind |
| ...this harness cannot carry, and the tree declares now | **Recorded as an ordinary drop**, printed and written into the lock file |

## A file-level loss is a third, finer grain the framework's plan cannot see

Kind-level loss is decided before any folder is written, from the manifest and the declared kinds alone. A loss the framework has no branch for exists too: `instructions.py` keeps only what its own generated index names and prunes everything else, one path at a time, decided only once its tree has actually been read. That is not knowable in advance the way a whole kind is, so it has no `degrade` waiver and no refusal: the emitter leaves what it removed in a private file inside its own tree, and `write_lock` in `scripts/build.py` reads it back into that folder's lock file, under `left_behind`, and deletes it before the folder is fingerprinted. [Instruction files](Instruction-files) covers what actually gets removed and why.

## The three refusals that are not about one kind

| Refusal | Fires when | Why it is separate |
|---|---|---|
| `NOTHING WOULD SHIP` | Every harness in `targets` drops everything the plugin declares | Each individual drop is waived and correct, and every folder in the release is still an empty wrapper |
| `NO HARNESS WOULD RUN THIS HOOK` | A rule is kept by no harness in the build | The rule is recorded against one harness and the kind against another. Read separately both look ordinary; together they are a guard that runs nowhere |
| `SKILL NESTED TOO DEEP` | A skill directory is more than one level under `skills/` | Some harnesses look one level down and some recurse, so the skill installs on part of the list and is invisible on the rest, with no error anywhere |

**Order matters.** `NOTHING WOULD SHIP` is checked before the hook refusal. A plugin holding hooks and nothing else, with every harness dropping them, is both faults at once, and the one saying the whole release would be empty is the one worth reading first.

**A waived `hooks` takes every rule with it**, and that loss is already on the record as the kind, so rules are not assessed under it. Assessing them would print the same loss once per rule in the name of a folder that has no hooks.

## Why this way, and not the other way

| Choice | We do | We rejected | Because |
|---|---|---|---|
| The default when a harness cannot carry something | Refuse | Drop it quietly and note it somewhere | Every failure in this space is otherwise silent, and the author is the only person who can fix it |
| How a loss is authorised | Written in the manifest, before the build | A command line flag, or an interactive prompt | A flag is invisible in review and a prompt does not exist in CI |
| Whether an agreed loss stays quiet | Printed on every build, forever | Print it once, when it is added | A loss agreed to months ago is still a loss shipping today, and the person watching the build is the last one who can notice |
| Rule-level waiver | On the rule, as `only` | A `degrade` line for the harness | A `degrade` line taking `hooks` away to get one moment past a harness would take every other rule with it |
| Which losses may be waived | Every kind-level loss, including the ones that gut a package | Forbid waiving the important ones | The refusal itself names the waiver, so an author who reads it and still wants the diminished folder has a way to say so |
| Which losses may not | Anything that changes behaviour rather than reducing it | Allow a waiver for a guard that fails open | That is not a smaller package. It is a different one |
| How a hand-edited field is trusted | Cross-checked against the real parser afterward, refusing on disagreement | Trust the line edit alone | A quoted key is ordinary valid YAML a line-matcher can miss, and a lock file that lies about what a folder holds is worse than the silent drop this whole policy exists to prevent |
| When harnesses are assessed | All of them, before any folder is written | Assess and emit one harness at a time | A build that cannot ship one of them would leave the others on disk looking complete |

## Assumptions

| # | We assume | If this is wrong |
|---|---|---|
| 1 | An author reads the refusal before writing the waiver that silences it | `degrade` blocks become the way to make a red build green, which is the failure the policy exists to prevent |
| 2 | Whether a loss reduces or changes behaviour is decidable from the content | The split between framework refusals and emitter refusals has no principled line, and cases land on the wrong side |
| 3 | The set of moments is stable enough for `only` to be a rare escape hatch | Every rule grows an `only` list and the neutral hook format stops being neutral |
| 4 | Printing a drop on every build keeps it visible | Build output grows until the drops are scrolled past, and the record becomes the only place they exist |

## Where this lives in the code

| Claim | Where |
|---|---|
| Exactly two outcomes, and no third | `scripts/emitters/__init__.py`, module docstring |
| A kind is refused or recorded, and never decided | `scripts/emitters/__init__.py`, `assess` |
| A waiver naming a kind the harness already carries is refused | `scripts/emitters/__init__.py`, `impossible_waiver` |
| A recorded drop is cross-checked against the real parser, and the build refuses on disagreement | `scripts/emitters/__init__.py`, `strip_allowed_tools`, sharing `frontmatter_key` in `scripts/emitters/contract.py` |
| A waiver naming a kind not yet held is printed as unused | `scripts/emitters/__init__.py`, `unused_waiver` |
| A folder's lock file is filtered to what that harness's tree still holds | `scripts/build.py`, `survived_take` |
| A file-level loss is handed to `write_lock` and recorded under `left_behind` | `scripts/build.py`, `take_left_behind`, and `scripts/emitters/instructions.py`, `record_left_behind` |
| The refusal names both ways forward, the second deliberately harder | `scripts/emitters/__init__.py`, `refusal` |
| Every harness is assessed before any folder is emitted | `scripts/emitters/__init__.py`, `plan` |
| A rule kept by no harness is refused | `scripts/emitters/__init__.py`, `check_rules_reach_a_harness` |
| That check runs after `NOTHING WOULD SHIP`, not before | `scripts/emitters/__init__.py`, `plan`, and the comment above the call |
| A waived `hooks` suppresses rule assessment | `scripts/emitters/__init__.py`, `assess` |
| One rule is refused or recorded on its own | `scripts/emitters/__init__.py`, `assess_rules` |
| Behaviour-changing losses are the emitter's to refuse | `scripts/emitters/__init__.py`, `assess` docstring, and `scripts/emitters/contract.py` module docstring |
| Every drop is printed on every build | `scripts/build.py`, `main` |
| Every drop is written into that folder's lock file | `scripts/build.py`, `write_lock` |
| The release record is written only when the build names more than one harness | `scripts/build.py`, `build`, which calls `write_release` on that condition, and the comment on `RELEASE_NAME` |
| Six moments, four of them universal | `scripts/emitters/contract.py`, `MOMENTS` and `COMMON_MOMENTS` |
| A bare `on:` key is refused by name | `scripts/emitters/contract.py`, `COERCED` |

## Still open

| # | Open question | Who decides |
|---|---|---|
| 1 | Whether a `degrade` block should expire, so a waiver written once is re-confirmed rather than inherited forever | Pi |
| 2 | Whether the release record should refuse to publish when the drops add up to an empty folder for a harness somebody is actually pointing a catalog at | Pi |
