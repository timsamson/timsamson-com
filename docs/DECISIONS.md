---
status: current
updated: 2026-12-09
purpose: Decisions. Accepted records are never edited.
---

# Decisions

Backfilled from history; "Why" is inferred and marked as such.

### D-001 · Astro static site on Cloudflare Pages
- **Status:** accepted · 2026-10 (inferred from bdd2a7a)
- **Decision:** Personal site is an Astro static build on Cloudflare Pages, migrated from Wix.
- **Why:** inferred from bdd2a7a ("Initial Astro site migrated from Wix"); alternatives not recorded.
- **Affects:** whole repo

### D-002 · Posts as Markdown in a schema-checked content collection
- **Status:** accepted · 2026-10 (inferred from `src/content.config.ts`)
- **Decision:** Posts are `.md` files validated by Zod at build.
- **Why:** inferred from README ("a missing or mistyped field fails the build rather than shipping a broken card").
- **Affects:** `src/content/blog/`, `src/content.config.ts`

### D-003 · Host the Chief of Staff privacy policy at /privacy
- **Status:** accepted · 2026-11-01
- **Decision:** `timsamson.com/privacy` is the policy URL for the Google OAuth consent screen.
- **Why:** from f4f8115 ("Google's consent screen links to timsamson.com/privacy ... agent-platform D-067").
- **Affects:** `src/pages/privacy.astro`

### D-004 · No roadmap for the site
- **Status:** accepted · 2026-11-06
- **Decision:** nothing is planned; the site stays as built until Tim asks for new work.
- **Why:** Tim answered Q3 with "nothing planned". Alternatives offered and not chosen: new posts, design refresh, RSS and SEO.
- **Affects:** docs/BUILD-PLAN.md (Later), docs/SOLUTION.md

### D-005 · Rewrite history to remove non-noreply commit emails
- **Status:** accepted · 2026-12-09
- **Decision:** rewrite every branch with `git filter-repo --mailmap` so all commits use `9625746+timsamson@users.noreply.github.com`, then force-push. Future commits use only the noreply address.
- **Why:** the repo is public. Commit `bb18edf` (README rewrite) showed Tim's work email, which tied this personal account to his employer, and commit `bdd2a7a` showed a personal email. Tim chose the rewrite over leaving them. File contents did not change.
- **Affects:** all commit hashes. Old → new: `bdd2a7a` → `e0c2d26`, `bb18edf` → `13ddfad`, `f4f8115` → `2da7e72`. Records above that cite old hashes (D-001, D-003) keep them; use this map. Current docs updated to the new hashes.

