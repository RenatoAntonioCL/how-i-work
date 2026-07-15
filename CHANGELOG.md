# Changelog

All notable changes to this methodology are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/)

## [Unreleased]

### Added
- `patterns/worktrees.md` — worktree isolation and working-state persistence (stable paths, never `/tmp`, commit-early/push-backup)
- `patterns/mapping-playbook.md` — the mapping system: invariant maps, map types, `docs/maps/` layout, and when to map
- `templates/prompts/` with `invariant-map.prompt.md` — reusable read-only prompt that produces an invariant map

### Changed
- `conventions/GIT.md` — added staging discipline (`git add -p`) and working-state persistence rules
- `patterns/diagnose-before-dispatch-loop.md` — diagnosis now closes with an explicit verdict (competing models + refuting file:line evidence); linked the worktrees and mapping playbooks
- `README.md` — added a Patterns section and the prompt template to the index
- `.gitignore` — ignore the personal, non-agnostic `guardian-chain.md` working note

## [0.3.0] - 2026-06-07

### Added
- `audit.yml` — compliance checker: required files, CI/CD config, commit format
- `update-propagator.yml` — propagates standard changes to target repos via PRs
- `CONTEXT.md`, `ARCHITECTURE.md`, `CHANGELOG.md` — required docs now present in this repo
- `VERSION` — standards version file (this repo)
- `conventions/VERSIONING.md` — documents the two-level versioning strategy
- `HOW_I_WORK_VERSION` field in `templates/CONTEXT.md` — propagated to all target repos

## [0.2.0] - 2026-06-03

### Added
- `apply-methodology.sh` — script to apply standards to any existing repo
- Project `CLAUDE.md` — Claude Code context specific to how-i-work

### Changed
- CLAUDE.md reframed as a living methodology document (not aspirational)

## [0.1.0] - 2026-06-03

### Added
- Initial methodology: `PROFILE.md`, `PRINCIPLES.md`, `STACK.md`
- Conventions: `GIT.md`, `DOCS.md`, `CI_CD.md`
- Templates: CLAUDE.md, CLAUDE_GLOBAL.md, CONTEXT.md, ARCHITECTURE.md, ADR.md, POSTMORTEM.md, PULL_REQUEST.md
- Research notes: SoftServe Agentic Day 2026
