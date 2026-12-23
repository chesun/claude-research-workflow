# TODO — claude-research-workflow

Last updated: 2026-12-23

Project-wide tracker per `.claude/rules/todo-tracking.md`. Details live in plans and session logs; this file tracks what is left.

## Active (doing now)

- [ ] **Voice preservation** (plan `quality_reports/plans/2026-10-29_voice-preservation.md` v2; ADR-0006, -0007, -0008). Template part done and reviewed. Private repo `chesun/voice-profile` at `~/.claude/voice` on both machines (`git pull` it on the Mac; head `ea2d629`). **State 2026-12-21 (owner-approved):** `profile.md` from 4 own unaided documents, the fourth for style and word choice only; `## Argument` with 4 habits to keep, `provisional (no finished paper)`, and 11 *model wins* targets; `slides.md` from 8 talks / 3 papers with 3 owner rules; `style-models.md` with 5 models, three with a theory section. The July 2025 draft stays out (AI-assisted throughout). The template files are synced to `behavioral`, BDD and `bdm_bic` (2026-12-21). **Acceptance checks (2026-12-23):** A2, A3, A6 and A7 pass; A4 passes at 2 of 3 (on in-build paragraphs); A5 passes at 3 of 3 and A5s at 2 of 3 by the owner's blind picks. **Pick up here:** (1) the owner says whether the build counts as done, which opens the model-routing read-out; (2) A4s, when a comparison deck arrives (another author's deck, or a deck of the owner's made with AI help); (3) test the seven owner corrections of 2026-12-23 on a paragraph from a new outline, written in the paper's own terms, with the owner as reader. **Owner corrections (2026-12-23):** the owner rewrote the with-profile draft of A5 pair 1; seven lines on word choice and phrase form entered `profile.md` as `deliberate` owner rules, each from one paragraph. Session logs `2026-12-21_status-survey.md` §6, §8, §10, §11 and `2026-10-22_orientation-and-record-backlog.md` §8–§9.

## Up Next

- [ ] **card-auditor review point (ADR-0005 item 3):** after five audited nodes, count the auditor's catches and false alarms in the session log; the owner decides whether it stays. Audited so far: 1 (`prop:nstar-interior-ac`, 2026-10-14, FAITHFUL, agreed with the owner).

## Waiting On

- [ ] **Model-routing experiment read-out** (ADR-0003/0004) — waiting on the voice-preservation build, which ADR-0003 names as the revisit point. Pilot evidence so far: verifier fable vs opus near-identical; opus slightly stricter in calibration round 1 and about twice as fast (session log 2026-10-11 §6). Revisit the `writer` exception after the voice build. Per-review severity counts and fix rounds keep accumulating in the session logs (2026-10-14: §13–§17, all reviewers on fable; no new fable-vs-opus pair).

- [ ] **BDD theory v2 pair: owner sign-off and promotion.** The BDD branch `theory-v2-edits` (review round 86 → 99/100 PASS) was merged into BDD `main` on 2026-10-29 (`00fba7d`) and pushed. Left, with the owner: read the compiled pair and promote v2 over the canonical filenames. Tracked in BDD's `TODO.md` and its handover plan `quality_reports/plans/2026-10-22_handover-theory-v2-to-jebo.md`, Workstream 1 step 5.
- [ ] **Work-repo fixes** (in a session opened in the consulting repo; prompt given 2026-10-11): guard launchers that trust the Store stub; recognising the `personal` repo class. Pushing from this machine depends on the second.
- [ ] **BDD `data/PROVENANCE.md` backfill** — IRB, fielding dates, PII status and authorized users need facts only Christina has.
- [ ] **csac2026 year-specific CLAUDE.md fields** — fill when the 2026 survey specifics are known.

## Backlog

- [ ] **Destructive guard: Windows shared-storage prefixes** — `_shared_prefixes()` lists macOS mount points only, so on this Windows machine `rm -rf` / `find -delete` inside OneDrive or Dropbox folders is not blocked (red-team, 2026-10-14). Adding `%OneDrive%`, `%OneDriveCommercial%` and `~/Dropbox` would also block routine scratch deletes inside repos that live in OneDrive; decide the scope first. ADR-0002 review.
- [ ] **Unclosed `<!--` or code fence in a card** (lean_check review M1, 2026-10-14): `blueprint_check.COMMENT_RE` needs the closing `-->`, so fields after an unclosed comment are still read, while a renderer hides them. Both checkers agree; the owner signs in a raw editor, so the impact is limited. The fix (blank an unclosed comment or fence to the end of the file) must not change node hashing, which also uses `COMMENT_RE`. ADR-0002 review. In the same change, make the "proof changed after it was logged" message name the route (down to `survived-search`, not `proved`).
- [ ] **Review gate: accept directory targets** — `review-receipt-check.py` matches `**Target:**` by exact path or unique basename only, so files inside a reviewed directory (e.g. `bin/fixtures/lean_check/lean-toolchain`) need a waiver (used once, 2026-10-12). Needs an ADR-0002 review.

- [ ] **lean_check trusted harness** (deferred 2026-10-12, owner's middle path): build the Challenge in an owner-controlled project with its own Mathlib, so the formalizer's lakefile/manifest/folders cannot matter; cap `set_option` resource values. Revisit if the pilot or later work shows the need.

- [ ] **Destructive-action guard on Windows OneDrive** — hardening SHELVED by the owner 2026-10-11 on branch `guard-windows-shared` (`d6d84c2`) after 3 review cycles. Four merge-blockers are listed in that branch's `quality_reports/reviews/2026-10-11_guard-windows-shared-r3_*`. Until then, `main`'s guard does not path-gate deletes inside OneDrive on Windows.
- [ ] **Bulk LFS (+ selective DVC) migration** of the remaining research repos (ADR-0001: GO, forward-only, no history rewrites).
- [ ] **Citation guard**: re-propagate the 07-02 lib/test/rule changes if any consumer still uses them; review the block telemetry periodically and route false positives.
- [ ] **Housekeeping automation** and **atomic commits as default discipline** (both added 2026-07-01; design TBD).
- [ ] **derive-dont-guess / diagnostic-claim follow-ups** (plans 2026-05-28): overlay CLAUDE.md bullets; `/write` → `writer-critic`; file-granular evidence check; `diagnosis:` ledger rows from critics.
- [ ] **Quarto normalizer** for the evidence-gating Tier-1 gate (with a future Quarto + R migration).
- [ ] **`~/.claude/settings.json` drift** versus `claude-config/settings.json`.
- [ ] **`/tools data-status`**, and a pre-push block when `dvc push` is pending (revisit only if it bites).

## Done (recent)

- [x] 2026-12-23 — **Seven owner corrections added to the paper voice profile** from the owner's rewrite of one drafted introduction paragraph (A5 pair 1): four on word choice, three on phrase form; private repo `08c6a0b`, pushed. Session log `2026-12-21_status-survey.md` §11.
- [x] 2026-12-23 — **Voice acceptance checks run** (plan `2026-10-29_voice-preservation.md`): A2, A3, A6, A7 PASS; A4 PASS at 2 of 3; A5 PASS at 3 of 3; A5s PASS at 2 of 3; A4s not run (no comparison deck). 16 agents, about 1.3 million agent tokens. Session log `2026-12-21_status-survey.md` §10.
- [x] 2026-12-21 — **Proof-rewrite route docs copied to `behavioral`, BDD and `bdm_bic`** (Class A, byte-identical to main): `behavioral` `5e94b8d`, BDD `3c9dde5`, `bdm_bic` `7dc1032` (two files; it has no theory template); all pushed. Session log `2026-12-21_status-survey.md` §9.
- [x] 2026-12-21 — **Voice template files synced to `behavioral`, BDD and `bdm_bic`** (ADR-0006/7/8): `behavioral` `4f8d2e9` (12 Class A copies, `writer.md` and the review skill merged by hand, one `CLAUDE.md` row), BDD `2cd9bfe` and `bdm_bic` `264731a` (11 `.claude` files from `behavioral`, one `CLAUDE.md` row each); all pushed; agent lint PASS in all three. Session log `2026-12-21_status-survey.md` §8.
- [x] 2026-12-21 — **Voice profiles rebuilt and owner-approved** with five new sources (1 own paper for style and word choice only, 4 style models): a sentence-level trait now needs 3 of 4 papers; targets 1 and 5 sharpened; six targets added (four for a theory section, alternatives ruled out by design, a conclusion with numbered implications); private repo `dcfcdc9`, pushed. Session log `2026-12-21_status-survey.md` §6.
- [x] 2026-12-21 — **Laptop caught up and surveyed**: `main` and the private voice repo fast-forwarded to the 2026-11-01 Mac state (`7a5dab4`, `c1a9b73`); bin suites pass; survey `quality_reports/reviews/2026-12-21_repo-catch-up-survey.md`. Session log `2026-12-21_status-survey.md`.
- [x] 2026-10-29 — **BDD `lem:band` rewritten for the cross-proof rule** (recorded here 2026-12-21, from BDD's git and `TODO.md`): the "its Step 1(ii)" pointer replaced by a derivation from the statement; two blind verifiers PASS; BDD `5759057`, merged to BDD `main` as `00fba7d`.

- [x] 2026-11-01 — **Voice profiles rebuilt** with six new sources (3 unaided papers, 3 decks): `profile.md` new, `slides.md` at 8 talks / 3 papers; "Taking Stock" off the whitelist by the 5/8 rule; slide title style settled by owner rule (claim titles wherever they send a clear message; figures in the main deck, tables and math in the appendix). Session log `2026-10-22_orientation-and-record-backlog.md` §8.

- [x] 2026-11-01 — **Mac worktrees checked**: the Mac clone has no `beh` or `wt-behavioral` entries; its two worktrees (`claude-code-my-workflow-applied-micro`, `-behavioral`) are registered and not prunable, so no repair or prune was needed. `behavioral` fast-forwarded to `cacb58d`.

- [x] 2026-10-28 — **`verify-input` refuses a proof that points into another node's proof** (proof-verifier item 11): steps, cases, "proof/argument of", possessives, read through emphasis and LaTeX; statement parts and own steps allowed; linear time. Reviews r2: red-team 87, correctness 92 (round 1: 68, 88; ReDoS fixed). 141 tests; live blueprint flags only 2 refuted variants. Committed `0faab45`; synced and pushed 2026-10-29 to `behavioral` `cacb58d` (review waived: byte-identical copy), BDD `theory-v2-edits` `9685b8e` and `bdm_bic` `93de622` (docs only; no theory tooling). Session log `2026-10-22_orientation-and-record-backlog.md` §6.

