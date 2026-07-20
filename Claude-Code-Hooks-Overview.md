# Hooks

**foundry ships a set of hooks that attach to the Claude Code lifecycle to guard, augment, and observe a session.** This page maps them by *class* onto the [lifecycle](Claude-Code-Lifecycle) — one document per class, so a reader sees what fires where and why.

> **Status:** draft — most `home/hooks` are authored but currently unwired (see roadmap, Issue #3). The classes below are the organizing plan.

## Classes of hooks

One page per class. Each says: purpose · how it works · why this choice, not another.

| Class | Fires at | Purpose |
|---|---|---|
| **[Guard hooks](Claude-Code-Hooks-Guard-Hooks)** | PreToolUse | block dangerous actions — RCE, secret reads, escapes — before they run (16 hooks) |
| **[Session hooks](Claude-Code-Hooks-Session-Hooks)** | SessionStart | inject durable memory, scope, and pending work into a fresh session (5) |
| **[Quality hooks](Claude-Code-Hooks-Quality-Hooks)** | PreToolUse + PostToolUse | commit hygiene, compose validation, authored-file tagging |
| **[Logging hooks](Claude-Code-Hooks-Logging-Hooks)** | Pre/PostToolUse + Stop | append a redacted audit trail |
| **[Compaction hooks](Claude-Code-Hooks-Compaction-Hooks)** | PreCompact / PostCompact | preserve memory across compaction (none wired yet; `memory-durability` is the intended one) |

## Why a class, not a hook, per page

Hooks in a class share a lifecycle attachment point and a rationale; documenting the class keeps the *why* in one place. A single load-bearing hook (e.g. the pipe-RCE guard) can graduate to its own page when it outgrows its class section — lazy growth.

## Status of the estate

The `home/hooks` set (~33 scripts) is authored but not yet wired into `settings.json`. Wiring, per-hook verdicts, and a test methodology are tracked as Issue #3; the per-class pages here fill in as that work lands.

A handful of files are **helpers, not event hooks**: `stats.sh` (the shared `deny_hook`/sandbox library), `patterns.sh` (install-path regex), `lib/memkey.sh` (memory-index functions), `stats-report.sh` (a manual CLI), and `auto-open-html.json` (a paste-ready config snippet).

## See also

- [Lifecycle](Claude-Code-Lifecycle) — where each class attaches.
- [Guardrails](Claude-Code-Guardrails-Overview) — the guard-hook posture.
