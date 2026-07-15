# Git Conventions

These rules apply to every repo I own. No exceptions.

---

## Branch strategy

| Branch | Purpose | Rules |
|--------|---------|-------|
| `main` | Production-ready code | Protected. Never push directly. |
| `feat/description` | New features | Branch from main, PR back to main. |
| `fix/description` | Bug fixes | Branch from main, PR back to main. |
| `docs/description` | Documentation only | Branch from main, PR back to main. |
| `chore/description` | Maintenance, deps, config | Branch from main, PR back to main. |

---

## Commit format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
type(scope): short description

Optional body explaining why, not what.
```

**Types:** `feat` · `fix` · `docs` · `chore` · `refactor` · `test` · `ci` · `release`

**Examples:**
```
feat(auth): add JWT token validation
fix(cli): handle missing config file gracefully
docs(readme): update installation steps
chore(deps): upgrade to Node 20
```

---

## Pull requests

- Every change to `main` goes through a PR — no exceptions
- PR must have a description explaining what and why
- CI must be green before merge
- At least one review before merge (self-review when working alone)
- Use the PR template (`.github/pull_request_template.md`)
- Squash merge to keep main history clean

---

## Branch protection rules (apply to every repo)

In GitHub Settings → Branches → Add rule for `main`:
- ✅ Require a pull request before merging
- ✅ Require status checks to pass
- ✅ Do not allow bypassing the above settings

---

## Staging

- **`git add -p` always, never `git add .`.** Stage selectively and review every hunk before it goes in. Blind staging is how secrets, debug code, and unrelated changes leak into a commit.

---

## Working state & persistence

No unique work is ever one restart away from being gone.

- **Commit as soon as it compiles or the test passes.** Verified progress becomes a commit immediately; it does not sit uncommitted while you move on to the next thing.
- **Push a backup early.** Nothing unique lives only uncommitted, and nothing unique lives only local. A WIP commit with an upstream beats a `git stash` or a loose working tree — stashes and untracked trees do not survive a wiped machine; a pushed commit does. Clean up the `wip:` history with `--amend` or an interactive rebase **before** the PR.
- **Work in progress lives on a stable path, never in `/tmp`** (or any system temp dir). Temporary directories are cleaned on restart and the work is lost with no recovery.
- **One worktree per parallel worker** — never share a working directory. See [`../patterns/worktrees.md`](../patterns/worktrees.md).

---

## Versioning

Semantic versioning: `MAJOR.MINOR.PATCH`

- `PATCH` — bug fixes, no API change
- `MINOR` — new features, backward compatible
- `MAJOR` — breaking changes

Tag every release: `git tag v1.2.3`

---

## What not to do

- Never push directly to `main`
- Never force push to shared branches
- Never commit secrets, credentials, or `.env` files
- Never commit with message "fix", "update", "changes", or "wip" alone
- Never `git add .` — stage selectively with `git add -p`
- Never keep worktrees or work-in-progress in `/tmp` — it is lost on restart
- Never merge without green CI
