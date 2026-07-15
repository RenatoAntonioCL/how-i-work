# how-i-work

> It's not enough that it works. It has to be scalable, observable, and built to last.

This repo documents my engineering methodology — how I think about software, the standards every project I build follows, and where I'm going as a technical professional.

It exists for three reasons:
- So anyone can understand how I work before working with me.
- So every project I start from the same foundation, not from scratch.
- So my standards live somewhere permanent, not just in my head.

---

## Contents

### Identity
- [`PROFILE.md`](./PROFILE.md) — background, what drives me, what I won't do
- [`PRINCIPLES.md`](./PRINCIPLES.md) — the rules I apply to every system I build
- [`STACK.md`](./STACK.md) — tools, gaps, and direction

### Conventions
- [`conventions/GIT.md`](./conventions/GIT.md) — branching, PRs, commit format
- [`conventions/DOCS.md`](./conventions/DOCS.md) — required files in every repo
- [`conventions/CI_CD.md`](./conventions/CI_CD.md) — pipeline standards and gates
- [`conventions/ARCHITECTURE_PATTERNS.md`](./conventions/ARCHITECTURE_PATTERNS.md) — Hexagonal, DDD, SOLID application guide

### Patterns
Empirical patterns and loops for how I run work — discovered in practice, not theory.
- [`patterns/diagnose-before-dispatch-loop.md`](./patterns/diagnose-before-dispatch-loop.md) — plan which workers to launch, in what order, before touching code
- [`patterns/multi-agent-orchestration.md`](./patterns/multi-agent-orchestration.md) — how context does and doesn't cross the subagent boundary
- [`patterns/worktrees.md`](./patterns/worktrees.md) — worktree isolation and working-state persistence (never lose uncommitted work)
- [`patterns/mapping-playbook.md`](./patterns/mapping-playbook.md) — turn an expensive diagnosis into a durable map, so future questions are a lookup

### Templates
- [`templates/CLAUDE.md`](./templates/CLAUDE.md) — base context for Claude Code (per project)
- [`templates/CLAUDE_GLOBAL.md`](./templates/CLAUDE_GLOBAL.md) — global context, source for `~/.claude/CLAUDE.md`
- [`templates/CONTEXT.md`](./templates/CONTEXT.md) — project context template
- [`templates/ARCHITECTURE.md`](./templates/ARCHITECTURE.md) — architecture doc template
- [`templates/ADR.md`](./templates/ADR.md) — architecture decision record template
- [`templates/POSTMORTEM.md`](./templates/POSTMORTEM.md) — post-mortem template
- [`templates/MASTER_PLAN.md`](./templates/MASTER_PLAN.md) — project seed document (created before code)
- [`templates/PULL_REQUEST.md`](./templates/PULL_REQUEST.md) — PR template
- [`templates/prompts/invariant-map.prompt.md`](./templates/prompts/invariant-map.prompt.md) — reusable read-only prompt that produces an invariant map

### Ecosystem
| Project | Role | Status |
|---------|------|--------|
| [GenPy](https://github.com/RenatoAntonioCL/genpy) | Core runtime — Docker project generator (Bash) | `v1.0.0-alpha` |
| [OrchFlow](https://github.com/RenatoAntonioCL/orchflow) | Agent engine — autonomous dev agency (TypeScript) | `Phase 0` |
| [simulacion-urbana](https://github.com/RenatoAntonioCL/simulacion-urbana) | Product layer — persistent urban simulation (Python) | `v0.0.1` |
| Happybiz (private) | Product layer — queue/check-in system (Python/FastAPI) | `Phase 0` |
| [Nerdes](https://github.com/RenatoAntonioCL/nerdes) | Community — builders landing page (HTML/CSS) | `Live` |

### Research
- [`research/softserve-agentic-day-2026.md`](./research/softserve-agentic-day-2026.md) — SoftServe R&D Agentic Day, Santiago

---

*Santiago, Chile · Self-taught · Building in public*
