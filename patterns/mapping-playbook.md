# Mapping Playbook

How to turn an expensive diagnosis into a durable artifact that answers a whole class of future questions with a lookup instead of a fresh investigation.

A diagnosis is expensive to produce and cheap to store. If a costly investigation leaves no artifact behind, it is thrown away — the next person (including future you) pays the full cost again. A map is that artifact.

---

## What a map is

A map states a fact about the system in a form you can **look up** instead of re-derive. The highest-value kind is the **invariant map**.

### Invariant map

An invariant map:

1. **States one rule** the system must hold. ("Every server-side query filters by tenant." "Every state-changing mutation checks authorization, not just authentication.")
2. **Enumerates every site** that must satisfy it — a **complete sweep**, not just the obvious ones. The sweep is the work; a map that lists only the sites you already remembered is not a map.
3. **Marks each site** `holds` / `violates` / `n-a`, each with **file:line evidence**.

The payoff: **a violation in the table is a bug.** The map converts "is this rule respected everywhere?" from an open investigation into a lookup. Finding the next bug of that class becomes reading a row, not re-auditing the codebase.

---

## Types of map

| Type | States | Answers |
|------|--------|---------|
| **Invariant** | A rule + every site that must hold it | "Where is this rule violated?" |
| **Flow / golden-path** | The intended path through a feature, end to end | "Where does the real flow diverge from the intended one?" |
| **Seams** | Where your code ends and another system/person/team begins | "Whose side is this? What's the contract at the boundary?" |
| **Mechanisms** | The shared, load-bearing functions everything routes through | "What breaks if I change this? What already depends on it?" |
| **Domain** | The entities and their relationships | "What is the real model, independent of the database layout?" |
| **Hotspots** | Files by churn (from `git log`) | "Where does change concentrate? Where is the risk?" |

Pick the type by the question you keep re-asking. If you cannot name the question, you do not need the map yet.

---

## Where maps live

- **Versioned, in `docs/maps/`.** A map is a committed artifact, not a chat message.
- **Stamped `verified @ <commit>`.** A map is only true as of the commit it was checked against. The stamp is what lets a reader trust it — or know it is stale.
- **Indexed symptom → map.** A `docs/maps/README.md` (or index section) routes a symptom to the map that answers it: "seeing cross-tenant reads? → `invariant-tenant-scoping.md`". Without the index, maps are write-only.

### Fast-changing areas: persist the prompt, not the map

For areas that change quickly, a stamped map goes stale faster than it earns its keep. There, the durable artifact is the **prompt that regenerates the map**, not the map itself — run it on demand against the current commit.

The reusable, read-only prompt for invariant maps lives in [`../templates/prompts/invariant-map.prompt.md`](../templates/prompts/invariant-map.prompt.md).

---

## When to map

- **In service of an active problem** — a bug you are chasing, a feature you are building, a decision you must make. The map earns its cost by answering a question you have *right now*.
- **Never as a speculative sweep.** Mapping the whole codebase "to be thorough" is scope-creep wearing the costume of rigor. It feels productive and is not the critical path.
- One map, one active question. If you cannot point at the problem the map serves, stop — you are doing comfortable adjacent work, not the work.

---

## Relationship to other playbooks

- [`diagnose-before-dispatch-loop.md`](diagnose-before-dispatch-loop.md) — a map is one of the durable artifacts a diagnosis phase produces. "A good map turns future investigation into a lookup" is the loop's compose step made concrete.
- [`../templates/prompts/invariant-map.prompt.md`](../templates/prompts/invariant-map.prompt.md) — the executable prompt that produces an invariant map following this playbook.
