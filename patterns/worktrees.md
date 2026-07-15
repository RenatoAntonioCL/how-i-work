# Worktrees & Working-State Persistence

Isolation and persistence for parallel work. One worker never shares a working directory with another, and no unique work is ever one restart away from being gone.

Distilled from execution invariants learned the hard way: a machine restart wiped uncommitted work left in a temporary directory.

---

## One worktree per parallel worker

- Every parallel worker gets **its own worktree or clone**. Never point two workers at the same working directory — concurrent edits, staging, and checkouts collide silently.
- Prefer server-side reads with no checkout at all (`gh pr diff`, `gh issue view`) when a worker only needs to read. Spin up a worktree only when a branch tree is genuinely needed.
- Give each worktree a **unique, stable path** and remove it on completion. A leftover worktree is state that will drift from reality.

```
# one worker, one isolated tree, stable path
git worktree add ~/work/how-i-work--feat-x feat/x
# ... work, commit, push ...
git worktree remove ~/work/how-i-work--feat-x
```

---

## Stable paths only — never `/tmp`

- Worktrees and any work-in-progress live on a **stable path**, never in the system's temporary directories (`/tmp`, `$TMPDIR`, and friends).
- Temporary directories are cleaned on restart. Uncommitted work left there is lost with no recovery — the tree is simply gone.
- If you need a scratch location, make it a real directory you chose (e.g. `~/work/`), not one the OS is free to delete under you.

---

## Persist early, persist often

The rule that makes a lost restart a non-event:

- **Commit as soon as it compiles or the test passes.** Verified progress becomes a commit immediately — it does not sit uncommitted while you move on.
- **Push a backup early.** Nothing unique lives only uncommitted, and nothing unique lives only local. A WIP commit with an upstream beats a `git stash` or a loose working tree every time — stashes and untracked trees do not survive a wiped machine; a pushed commit does.
- The upgrade path from a rough `wip:` commit is `git commit --amend` or an interactive cleanup **before** the PR — not leaving the work unsaved until it is "clean enough" to commit.

See [`../conventions/GIT.md`](../conventions/GIT.md) for the commit-discipline rules these persistence invariants build on, and [`diagnose-before-dispatch-loop.md`](diagnose-before-dispatch-loop.md) for the loop that decides when more than one worker is launched.
