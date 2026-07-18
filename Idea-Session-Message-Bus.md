# Idea: Session Message Bus

Status: SHELVED, 2026-07-18. Captured for later pickup, not scheduled.

## The idea

Tooling to pass messages between running Claude Code sessions (orchestrators, builders, meta-orchestrators, human relay). A message is injected into the receiving session's agentic lifecycle based on priority:

- High priority: interrupt the current turn, inject the message, session continues with it in hand.
- Low priority: deliver at the next natural turn boundary (next user prompt or next wakeup).
- State-change class (e.g. a shared memory file updated): a different, passive mechanism, a notification or refresh signal, not a message with content.

Owner's framing: this is a full new architecture, not a small feature. Write it up deep enough that a future session can pick it up cold.

## 1. Requirements

### Message classes

| Class | Delivery | Contains | Analogy |
|---|---|---|---|
| Interrupt | mid-turn, breaks current work | short directive or fact the receiver must act on now | pager / phone call |
| Normal | next turn boundary | routine update, request, question | email |
| Passive state-change | notification only, no payload beyond "check X" | pointer to a changed file/resource | file-watcher event |

The three classes need different transport, not just a priority tag on one queue. An interrupt that can't actually interrupt is just a normal message with a misleading label.

### Addressing

- Every session needs a stable name: not the internal session UUID (rotates on resume/fork), but a human-assigned label like `orc:chronicler::p4-frontend` (see existing multi-orchestrator naming in project memory).
- Addressing must survive a session being resumed, forked, or restarted under a new UUID. That means a name-to-UUID mapping file, not the UUID as the identity.
- Sender identity matters as much as recipient: every message is stamped with who sent it, so the receiver (and an auditing human) can judge trust.

### Delivery guarantees

- At-least-once is realistic; exactly-once is not, given the transport is files plus hooks, not a broker.
- A duplicate delivery must be safe to ignore (idempotency key per message) since retries and double-delivery are the default failure mode of a file-based queue.
- No guarantee a message is read promptly. Low-priority messages can sit for hours if the receiving session isn't touched. This must be stated up front, not discovered later.

### Ordering

- Per-sender ordering (message 2 from A always seen after message 1 from A) is achievable with a monotonic counter or timestamp per mailbox.
- Global ordering across senders is not needed and not worth building.

### Ack / read receipts

- A message should move from `inbox/` to `read/` (or get a `read_at` stamp) once the receiving session has actually consumed it, so the sender (or a human dashboard) can tell "sent" from "seen" from "acted on."
- Acting on it is a third state past "seen" and probably out of scope for v0: the receiver's own transcript is the evidence trail for that.

### Security

This is the sharp edge of the whole idea: **a message is untrusted input to the receiver.** The receiving session will read message content and may act on it agentically. Any sender (a compromised builder, a misconfigured peer, a prompt-injected upstream session) can write a mailbox file. That makes the mailbox a prompt-injection surface, no different in kind from a scraped web page or an email body.

Consequences:
- Never auto-execute instructions found in a message as if they were the owner's. A message should be presented to the receiving agent as data ("peer session X says: ...") not spliced into the system/user prompt as trusted instruction.
- A message claiming high priority is itself a claim, not a fact. Priority should be sender-declared but receiver (or the injection layer) should be able to cap or downgrade it, especially for messages from lower-trust senders.
- Every message that causes an interrupt is exactly the kind of thing that should be logged loudly (see human oversight below) because it is the highest-leverage injection point.

### Human oversight

- Pi wants visibility into session-to-session traffic, not just outcomes. A simple append-only log (`traffic.log` or similar) of every message sent, from/to/priority/timestamp, gives a human a way to skim "who talked to whom" without opening every transcript.
- This is the same posture as the existing meta-orchestrator pattern (one session reads peer transcripts read-only) but for cross-session messages specifically, since those are actionable rather than observational.

## 2. Architecture options

### (a) Mailbox file + hooks

Each session gets a mailbox directory or file (e.g. `~/.claude/mailboxes/<session-name>/inbox.jsonl`). A `UserPromptSubmit` hook checks the mailbox and, if messages are pending, prepends them to the context before the prompt is processed. This is buildable with existing primitives: hooks, plain files, a small CLI to write/read mailboxes.

Delivery is "on next touch": nothing happens until the human (or something) triggers a UserPromptSubmit on the receiving session. This satisfies the "normal" and "passive state-change" classes cleanly. It does not satisfy "interrupt" in the literal sense (breaking the current turn), because no hook fires mid-turn without a user action.

### (b) PTY / wrapper proxy for true interrupts

Wrap the Claude Code TUI in a pty proxy (a small process that owns the real terminal, spawns `claude` as a child, and can inject synthetic keystrokes/input into the child's stdin on external trigger). This is the only path to an actual mid-turn interrupt, since the harness itself has no interrupt API.

Feasibility, honestly assessed:
- Technically doable: pty wrapping is a known pattern (`script`, `tmux send-keys`, `expect`, a small Python/Node pty library). tmux specifically already gives "send-keys to a running pane" for free, no custom proxy needed, if sessions run inside tmux panes.
- But "inject into stdin" is not the same as "safely interrupt an in-flight agentic turn." Claude Code's turn loop is not designed to accept async input mid-generation; the safest realistic version is: inject at the next input-read point the TUI naturally pauses at (which is close to normal delivery, just faster-poll), not a true preemption of an LLM call in flight.
- Risk: this is exactly the undefined/unsafe territory the owner already flagged for `claude -r <id> -p` against a live session. A pty proxy that races the human's own keystrokes is a real hazard (garbled input, lost human input, corrupted transcript) unless the proxy has exclusive ownership of the pane, which most orchestrator setups don't guarantee (human often has the pane open too).
- Bottom line: buildable as a prototype behind tmux, but genuinely unsafe as the default plumbing until there's a harness-level interrupt primitive. Treat as "worth a spike," not "worth committing to."

### (c) Daemon / bus with poll-based sessions

A small local daemon (or just a shared SQLite file) holds all mailboxes. Sessions run a background task (a long-lived Bash `run_in_background` command, or a Monitor-style watcher) that polls the daemon and, when a high-priority message lands, does... what? Without a harness interrupt primitive, "detects a message" and "interrupts the current turn" are still two different problems. The daemon solves fan-out, ordering, and a single audit point better than N separate mailbox files, but it does not, by itself, solve the interrupt problem: that's still gated on (b) or on a hook firing.

Where the daemon genuinely helps: it is the natural home for the audit log (2.4) and for many-to-many addressing (a session subscribing to more than one peer) without every session needing to poll every other session's mailbox file.

### Tradeoffs

| Option | Solves interrupt? | Solves normal/passive? | Build cost | New failure surface |
|---|---|---|---|---|
| (a) Mailbox + hooks | No (touch-gated only) | Yes | Low, mostly existing primitives | Injection via mailbox content; stale priority if unread a long time |
| (b) PTY / tmux proxy | Partially, and unsafely | Yes (as a side effect) | Medium-high, new proxy process per session | Keystroke races with human, transcript corruption, "undefined behavior" territory the owner already flagged |
| (c) Daemon / bus | No (same gate as a) | Yes, and better at fan-out/audit | Medium, new always-on process | Single point of failure/loss if daemon dies mid-message; still needs (a) or (b) for actual delivery into a session |

Practical read: (a) and (c) are complementary, not competing. (a) is the delivery leg into a session, (c) is the storage/fan-out/audit backbone behind multiple mailboxes. (b) is a separate, riskier bet on the interrupt problem specifically and should be evaluated on its own, later, not folded into v0.

## 3. Limitations and failure modes

| Failure mode | Which option(s) | Mitigation |
|---|---|---|
| Lost message (file overwritten by concurrent write) | a, c | Append-only JSONL per mailbox, never overwrite; one writer per file via atomic rename |
| Double delivery | a, c | Idempotency key per message; receiver hook dedupes against a seen-ids set |
| Injection attack (message content steers receiver off-task) | all | Treat message body as quoted data, never as instruction; log every high-priority delivery for human review; consider a trust tier per sender |
| Stale priority (a message marked high-priority sits unread for hours because receiving session wasn't touched) | a, c | Surface an "unread high-priority" indicator somewhere the human already looks (progress-tracker, status line); this is a real gap in (a)/(c), not fully solvable without (b) or a harness change |
| Keystroke race / transcript corruption | b | Exclusive pane ownership only; never run alongside a human actively typing in the same pane |
| Daemon down | c | Fall back to plain files if daemon unreachable; daemon should be a cache/index over files, not the sole store |
| Sender spoofing (any process can write a mailbox file) | all | Mailbox directories should be per-sender-writable, per-receiver-readable at the filesystem level where the OS allows it; at minimum, stamp and log sender identity so spoofing is visible even if not prevented |

## 4. What exists today vs what must be built

Exists already, reusable as-is:
- `UserPromptSubmit` hook mechanism (context injection point for delivery).
- Multi-orchestrator naming convention (`orc:<repo>::<epic>`) as a starting point for session addressing.
- Read-only peer-transcript observation (meta-orchestrator pattern already in practice) as the audit/oversight model to extend, not replace.
- tmux `send-keys`, if sessions already run inside tmux panes, as free lower-bound infrastructure for option (b) without writing a custom pty wrapper.

Must be built:
- A mailbox file format and a tiny read/write CLI (or MCP tool) around it.
- The `UserPromptSubmit` hook that checks the mailbox and injects pending messages as quoted, attributed data.
- A name-to-session-UUID mapping that survives resume/fork.
- An append-only cross-session traffic log for human oversight.
- (Later, separate spike) a pty/tmux proxy prototype for option (b), scoped and risk-tested before any real use.

### Smallest useful v0

Mailbox file + hook, nothing else:
1. `~/.claude/mailboxes/<name>/inbox.jsonl`, append-only, one JSON object per line: `{id, from, to, priority, body, sent_at}`.
2. A `UserPromptSubmit` hook that reads unread lines from the receiver's mailbox, marks them read (moves a `read_at` cursor file), and prepends them to context as clearly-labeled, quoted peer messages, e.g. `[message from orc:chronicler::p4 at 14:02, priority: normal]: ...`.
3. A one-line CLI (`mailbox send <to> <priority> <text>`) any session can call to write a message.
4. A shared `traffic.log` any of these writes append to, for the human to skim.

This covers "normal" and "passive state-change" fully. It does not cover true interrupts; that gap should be stated as a known limitation of v0, not hidden.

## 5. Open questions for the owner

- Is a genuine mid-turn interrupt actually required, or does "delivered at next touch, but the human is nudged to touch it soon" cover the real use case? This changes whether (b) is worth pursuing at all.
- What is the trust model between sessions: are all sessions in a fleet equally trusted (same owner, same repo), or should some sessions (e.g. a builder spun up from an untrusted ticket description) be lower-trust senders whose messages get extra scrutiny before injection?
- Where should the traffic log surface: a new file the human tails, or folded into the existing progress-tracker MCP surface?
- Does session naming need to be global (`orc:chronicler::p4`) or per-machine, given the multi-orchestrator topology already spans multiple ports/decades?
- Is v0 (mailbox + hook, touch-gated delivery only) worth building now, or does it wait until a concrete fleet workflow needs it (avoid building ahead of a real trigger)?
