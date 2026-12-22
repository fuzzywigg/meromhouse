# Merge order — open draft PRs (updated 2026-12-22)

Snapshot of live draft branches after `main` absorbed **#30** and **#31**.
This guide is advisory only. It does **not** merge, close, retarget, or mark any PR ready for review.

Current `main`: `5cc7631` (`docs: quality audit snapshot 2026-10-07`).

## What already landed

| PR | Status |
|----|--------|
| #30 | Merged. Squash-landed the #25–#29 dashboard, health, cache, and Playwright work. |
| #31 | Merged. Added `docs/audits/2026-10-07.md`. |
| #24 | Closed earlier as superseded by #25. |
| #18 | Actions bump later landed on `main` independently of this draft stack. |

## Remaining draft topology

```
main
 ├─ #25  docs/a11y pause          (content already on main via #30)
 ├─ #26  health/github-stats      (content already on main via #30)
 ├─ #27  Playwright dashboard     (content already on main via #30)
 │    └─ #29  reduced-motion/noscript (content already on main via #30)
 ├─ #28  cache honesty            (content already on main via #30)
 ├─ #32  hub-link underline + refresh landmark
 │    └─ #33  P2 image/meta/cache/poll scheduling
 │         └─ #34  visual regression e2e
 ├─ #35  technical QA gates
 ├─ #36  security headers
 ├─ #37  Lighthouse perf pass
 ├─ #38  integration of #30–#36 side work
 │    └─ #39  fold #37
 │         ├─ #40  link/deps CI
 │         │    └─ #42  a11y audit fixes
 │         ├─ #43  fold #40 #41 #42
 │         │    └─ #44  HTML validate + report-only SEO
 │         │         └─ #45  viewport smoke + report-only security headers
 │         ├─ #46  fold #44 onto #43   (duplicate integration spine)
 │         └─ #47  fold #45 onto #46   (duplicate integration spine)
 ├─ #41  this merge-order guide (docs only)
 ├─ #48  collapse #28–#47
 │    └─ #49  report-only axe + a11y polish
 │         └─ #50  report-only Lighthouse verify
 ├─ #51  fold #49 #50 onto #48
 │    └─ #52  Playwright Docker visual baselines
 ├─ #53  fold #52 onto #51
 └─ #54  blocking SEO metadata pass
```

## Duplicates

These drafts overlap. Keep them open; do not treat the later integration PRs as new product work.

| Duplicate / fold | Contained in |
|------------------|--------------|
| #25, #26, #27, #28, #29 | Already on `main` via #30; also replayed inside #38+ |
| #32 | Unique a11y delta also present in #33, #34, #38+ |
| #33 | Unique P2 delta also present in #34 and #38+ |
| #34 | Visual suite also present in #38+ |
| #35, #36 | Folded into #38+ |
| #37 | Folded into #39+ (not into #38 alone) |
| #38 | Ancestor of #39–#47; also collapsed into #48+ |
| #39–#47 | Collapsed into #48+ |
| #43+#44 | Duplicated by #46 |
| #43+#44+#45 | Duplicated by #47 |
| #48+#49+#50 | Folded into #51 |
| #51+#52 | Folded into #53 |
| #41 | Docs-only; later tips rewrote `docs/MERGE-ORDER.md` independently |

## CI notes

- GitHub Actions `validate` originally ran only for PRs targeting `main`. Later tips (#51+) run `validate` for any PR base.
- #38 `validate` failed on 2026-10-07 during local wrangler smoke. The same smoke currently returns 200 for `/`, `/api/health`, `/og-image.jpg`, and `/api/github-stats`.
- #48 and #51 `validate` failed on host-Chromium visual snapshots. #52 introduced Docker-matched Playwright baselines; #53 and #54 were green on that path before the `main` merge.

## Suggested review order if a human later lands work

1. Treat #25–#29 as already landed unless a leftover unique diff appears after the `main` merge.
2. Review unique leaf work: #32 → #33 → #34, plus side PRs #35, #36, #37.
3. Prefer one integration tip rather than merging every intermediate fold. Current latest tips are **#53** (green visual CI) and **#54** (blocking SEO on #53).
4. Keep every remaining PR in draft until a human decides what to land.

## After landing

Confirm production smoke on `meromhouse.org`: `/`, `/api/health`, `/og-image.jpg`. This guide does not deploy.
