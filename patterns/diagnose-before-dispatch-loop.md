# Diagnose-Before-Dispatch Loop

A planning loop that decides **which** workers to launch and **in what order**, before touching a single line of code. It sits one level above the tactical playbooks: the `pullfrog-worker-playbook` and the two-workers pattern are pieces this loop invokes, not replaces.

Discovered empirically on 2026-07-13 during a multi-repo, read-only diagnosis and dispatch-planning session.

---

## When it applies

When you start a work session with simultaneous load spread across several repos/tasks and no full clarity on the real state. Typical symptom: "I have N things open, I'm not sure what's done, what's missing, and what each one depends on, and I need to make progress today without stepping on what's blocked."

It does **not** apply to a single, clear task — there you go straight to execution.

---

## The loop

Maps onto `sense → evaluate → correct → compose`, applied to orchestrating work instead of to code.

### 1. Sense without assuming

- Explicitly: **assume nothing**, not even your own memory of the previous session.
- Dispatch **read-only** multi-agents to pull raw state from the source of truth (gh: PRs by user, assigned issues, board, milestones, roles).
- Each agent in its **own worktree/clone** (see the two-workers pattern). Prefer server-side `gh pr diff` / `gh issue view` with no checkout; if a branch tree is actually needed, use a worktree with a unique path that is removed on completion.
- **Artifact of this phase:** fresh data, not impressions.

### 2. Evaluate against prior context, flagging conflicts

- Do not swallow the whole output. Cross it against what you brought in and split into three buckets:
  - **Matches** — consistent with what you already knew.
  - **New** — was not on the radar.
  - **Not buying it yet** — contradicts prior context, or is an agent assertion with no backing.
- Conflicts are **marked as flags**, not resolved by eye. Each flag is a concrete question that a later pass must close against raw data.
- Identity/attribution rule: if an agent claims who did what, validate against the real team roster before attributing work or sending messages.

### 3. Correct the resolution before execution

- A second pass of agents, still **read-only**: no longer "investigate everything" but "**resolve these specific flags** and give me even-shaped cards."
- One card per task with fixed fields: real status · what is done (evidence: commits, files, lines) · what exactly is missing · difficulty (XS–XL) · dependencies/blocks (whose?) · trap/risk · verification required.
- **The diagnosis produces an explicit verdict — not impressions.** When more than one hypothesis fits, state the **competing models** side by side and cite the **file:line evidence that refutes** each one you discard. A verdict with a discarded model and no refuting evidence is a guess wearing a verdict's clothes.
- The diagnosis closes **before** touching a line of code. Being clear is the deliverable of this phase. A good diagnosis leaves a durable artifact — a map turns the next investigation of the same question into a **lookup** (see [`mapping-playbook.md`](mapping-playbook.md)); a costly diagnosis with no artifact is paid for twice.

### 4. Compose within constraints

- Only with everything mapped do you decide parallelism.
- **The multitask axis is dictated by the constraint, not by convenience.** If a rule forbids the obvious parallel (e.g. "one mobile PR at a time"), parallelism is found on another axis (e.g. cross-repo, where no single file is touched twice).
- When choosing what runs in a semi-autonomous lane vs. what you watch yourself: **low blast radius** items (a new feature that at worst doesn't land) go to the background worker; **high blast radius** items (core endpoint, prod downtime) you do yourself, not in the background.
- What is legitimately blocked is **not forced**. Instead, a zero-cost move: a short status to whoever unblocks it (honoring "proactive updates") turns stalls into workable items.

---

## Invariants (cut across all phases)

- Read-only before read-write.
- One worktree/clone per worker — never share a working dir.
- Verification in Xcode/CI/simulator before merging. Nothing merges without you confirming it.
- Pullfrog is **advisory**, not a merge gate.
- `git add -p` always, never `git add .`.
- Conventional Commits in English.
- No AI mention in repo artifacts (commits, PRs, comments).
- Messages per persona (correct language and tone per interlocutor).

---

## Loop output

On close you have: (1) state clarity — what exists, how it stands, what is missing, what it depends on — per task; (2) a set of parallel workers that don't step on each other, each with its constraint respected; (3) a list of blocks with the message that clears each one. Only from there does the execution prompt come out.

---

## Relationship to other playbooks

- **pullfrog-worker-playbook** — how a worker classifies findings (one-off vs. 3+ pattern) and when it authorizes a push. Invoked inside phase 4 when a worker runs Pullfrog. *(Pending — not yet written as its own doc. Pullfrog currently appears only as an issue source in `guardian-chain.md`; the worker-classification behavior is undocumented.)*
- **[worktrees pattern](worktrees.md)** — working-dir isolation and working-state persistence. Invoked in phases 1 and 4 whenever there is more than one worker. Complements the subagent-boundary notes in [`multi-agent-orchestration.md`](multi-agent-orchestration.md) (context propagation) with the isolation and persistence rules those subagents run under.
- This loop is the one that **decides to launch them**; they are how each behaves once launched.
