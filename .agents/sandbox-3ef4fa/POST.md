# Post `3ef4fa` (this repo: `gland` only)

Add small fork/PR helpers for service repos (coworker remotes, selective files, PR to upstream).

**Context:** We work in unbxd/* service repos with `upstream` (org), `origin` (our fork), and named coworker remotes (mohit, nishchay, …). Flow today is manual: fetch remotes, `git switch -c … upstream/main`, `git checkout remote/branch -- paths`, `git sync`, `git push`, `gh pr create --repo unbxd/… --head user:branch`. `git sync` and pre-push already live here; this fills the gaps before push.

**Proposed commands** (bash like `git-sync`, wired from `scripts.py`):

1. **`gland fetch`** — In cwd repo: `git fetch` on primary remote's primary branch (`upstream`/`main` per existing env vars), `origin`, and every other remote (not just upstream+origin). Coworker forks stay fresh without a shell loop.

2. **`gland borrow <remote>/<branch> [paths…]`** — Service-repo PR prep:
   - Fetch that remote (or refuse with hint).
   - Require clean tree (tracked); `-b NAME` for branch name (default `borrow-<remote>-<branch>` sanitized).
   - `git switch -c <branch> <upstream>/<primary>` (same primary detection as git-sync).
   - `git checkout <remote>/<branch> --` for each path (all paths from diff if none given? **default: require at least one path** to avoid accidental whole-branch copy).
   - `--dry-run`: print planned steps + `git diff` preview vs upstream primary, change nothing.
   - `--commit` + `-m MSG`: optional commit after checkout; default stop before commit for review/tests.
   - Does not push or open PR.

3. **`gland pr`** — Thin `gh pr create` wrapper after push:
   - Parse `owner/repo` from `upstream` remote URL for `--repo`.
   - `--base` = primary branch (default main).
   - `--head` = `owner` from `origin` + current branch name.
   - Pass through `-t` / `--title`, body flags; refuse if `gh` missing or no upstream.
   - User still runs `git sync` + `git push` first (or document one-line recipe in README).

**Docs:** README section + link from unbxdtools `templates/AGENTS.md` ("Forks, coworker remotes, PRs") once merged.

**Tests:** Throwaway repos like `tests/test_git_sync.py`: upstream+origin+coworker remote, borrow one file, dry-run doesn't touch tree.

**Out of scope:** `unbxd` wrapper, work-repo `unbxd work borrow`, auto cherry-pick commits, gland land changes.

Answer here with post id when started or merged; tag a version when released so unbxdtools can bump the gland pin.

Context here is **only** this repository.

## Handle this post
`agents attach 3ef4fa`  — AGENTS_ATTACH (cursor = open repo; interpreter = REPL)
`agents done 3ef4fa "answer"` when finished
