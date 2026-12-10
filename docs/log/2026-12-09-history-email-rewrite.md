---
status: current
updated: 2026-12-09
purpose: Step log, 2026-12-09.
---

# 2026-12-09 · Commit history email rewrite

### 10:45 · Remove work and personal emails from public history
- **Goal:** stop the public repo from showing Tim's work email, which linked this personal GitHub account to his employer.
- **Done:**
  - Scanned 1,524 commits across Tim's 23 public repos. Only this repo had a work email (`bb18edf`). It also had one personal-email commit (`bdd2a7a`).
  - In a fresh clone: `git filter-repo --mailmap` mapping both addresses to `Tim Samson <9625746+timsamson@users.noreply.github.com>`.
  - Force-pushed all 4 branches (`main`, `docs/close-q3-no-roadmap`, `docs/fix-readme-astro-version`, `docs/runbook-pages-deploy-facts`) with `--force-with-lease` against the old tips.
  - Local checkout `~/timsamson-com` moved to the new history. An old worktree branch (`claude/timsamson-com-bootstrap-40a35d`) was removed after checking it had no unique work, then the local repo was purged (`reflog expire`, `gc --prune=now`).
  - Updated the old hashes in AGENTS.md, REQUIREMENTS, SOLUTION and BUILD-PLAN. Old → new map is in D-005. Earlier log entries and accepted D-records keep the old hashes.
  - Added "Commit identity" to the RUNBOOK.
- **Verified:**
  - The file tree of every rewritten branch matched the remote's before the push.
  - Live `main` commits show only noreply addresses, and the local repo has 0 commits with the old emails.
  - The Cloudflare Pages deploy of the new `main` (33e1095) passed, and timsamson.com returned 200.
- **Decisions:** D-005.
- **Open questions:** none. Still open outside the repo: GitHub serves the old commit `bb18edf` by direct hash until it is garbage-collected. Tim can ask GitHub Support to purge it sooner.
- **Next:** unchanged. BUILD-PLAN "Now" is still Q5.
- **Branch / PR:** `docs/log-history-email-rewrite`. The rewrite itself was a force-push to all branches with no PR.
