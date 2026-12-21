# Repo catch-up survey — where things stand

**Date:** 2026-12-21
**Reviewer:** main session (orientation survey)
**Target:** repository state
**Score:** n/a (orientation)
**Status:** Active
**Supersedes:** `quality_reports/reviews/archive/2026-10-22_repo-catch-up-survey.md`

**Sources read:** `TODO.md`, `quality_reports/plans/INDEX.md`, the voice-preservation plan (acceptance table), session log `2026-10-22_orientation-and-record-backlog.md` (§1–§9, through 2026-11-01), ADR-0008, `decisions/README.md` (pending decisions), the reviews index, git state of this repo, of the private voice repo, and of the two live project repos (BDD and `bdm_bic`).

## 1. State on this laptop (verified 2026-12-21)

- **The last work session was 2026-11-01, on the Mac.** This laptop was five commits behind `origin/main`.
- **Fast-forwarded today:** `main` from `d3ae728` to `7a5dab4`, and the private voice repo at `~/.claude/voice` from `e18197e` to `c1a9b73`. Both trees were clean, and both now equal their remotes.
- **`behavioral`** is at `cacb58d`, equal to `origin/behavioral`, in the worktree `~/wt/crw-behavioral`.
- **Tool suites pass after the pull:** agent lint tests 64, blueprint check 187, blueprint tools 141, Lean check 208, sync status 22. Agent lint reads PASS (41 files). The hook suites were not run today.
- **BDD:** `main` at `84b3a9a`, equal to its remote. **`bdm_bic`:** `main` at `93de622`, equal to its remote.

## 2. What happened since the 2026-10-22 survey

| When | What | Record |
|---|---|---|
| 10-28 | BDD and `bdm_bic` synced with the instruction-budget changes | log §5 |
| 10-28/29 | `verify-input` refuses a proof that points into another node's proof (141 tests, reviews 87 and 92), then synced to `behavioral`, BDD and `bdm_bic` | log §6 |
| 10-29 | Proof-rewrite route documented (`checked -> survived-search -> proved -> checked`) | log §7 |
| 10-29 | Voice preservation: plan v2 approved, template part built and reviewed, private repo created, separate slide profile | ADR-0006, ADR-0007, log §7 |
| 10-29 | BDD: `lem:band` rewritten and re-checked by two blind verifiers, and `theory-v2-edits` merged into BDD `main` | BDD `5759057`, `00fba7d` |
| 11-01 | Voice profiles rebuilt from six new sources and approved by the owner with corrections | log §8 |
| 11-01 | Argument level added to the profile, with one style model adopted on five points. `avoid_vocab` dropped | ADR-0008, log §9 |

## 3. What is open

**Active: voice preservation.** The profiles exist and the owner approved them. Three parts remain:

1. **More style models** from the owner (`/voice-profile build --model`). One model is in.
2. **Acceptance checks A2–A7, with A4s and A5s for slides.** None is recorded as run. A3 and A7 are mechanical. A4, A4s and A6 need agent trials on corpus text in a scratch directory. A5 and A5s need the owner to compare draft pairs.
3. **Downstream copy** of the ADR-0006, -0007 and -0008 template files. Checked today: `behavioral`, BDD and `bdm_bic` do not hold `.claude/skills/voice-profile/`.

**Unblocked by BDD work that this repo's tracker did not record:**

- **Copy the proof-rewrite route docs** to `behavioral`, BDD and `bdm_bic`. The BDD wait condition (the `lem:band` session committed) was met on 2026-10-29. This copy and the voice template copy can be one hand-sync pass per target.
- **Model-routing read-out** (ADR-0003). It waited on the voice build, and the profiles were built on 2026-11-01. Whether the read-out also waits for the acceptance checks is the owner's choice.

**Waiting on the owner:**

- BDD theory v2: read the compiled pair and promote v2 over the canonical filenames. The merge and push are done.
- card-auditor review point: 1 of 5 audited nodes.
- Work-repo guard fixes, BDD `data/PROVENANCE.md` facts, csac2026 fields.
- Two pending decisions in `decisions/README.md`: the scope of the Windows guard, and whether the card-auditor stays.

**Backlog:** unchanged since 2026-10-22, except that the `verify-input` item is done. The gated-code items are the unclosed-comment fix in `blueprint_check`, directory targets in the review gate, and the Windows guard scope.

## 4. Drift found in the records

1. **`TODO.md` Up Next still listed the `lem:band` rewrite as open.** BDD closed it on 2026-10-29. Corrected today.
2. **`TODO.md` Waiting On still said that the BDD merge awaited the owner.** BDD merged on 2026-10-29 (`00fba7d`). Corrected today. Only the read and the promotion remain.
3. **A stale worktree entry, `.git/worktrees/beh`, remains on this laptop.** Each `git fetch` prints "failed to delete … Permission denied". The fetch itself succeeds. The owner removes the folder by hand.
4. **An unreadable `.pytest_cache` folder sits in this repo's root** and in `bdm_bic`. Git and the session cannot read it. The owner deletes it in Explorer.
5. **The session log `2026-10-22_…` covers 2026-10-22 to 2026-11-01 in nine sections.** A new dated log starts today.

## 5. Suggested order of work

1. **One hand-sync pass** to `behavioral`, then BDD and `bdm_bic`: the voice template files and the proof-rewrite route docs. It is mechanical, it is unblocked, and it closes two tracker items.
2. **Voice acceptance checks:** A3 and A7 first, then A4, A4s and A6 as agent trials, then A5 and A5s with the owner.
3. **Model-routing read-out** and the `writer` exception, once the owner says that the voice build counts as done.
4. **Owner items in BDD:** sign off and promote theory v2, which unblocks the BDD writing rounds for §3 and §6.
5. **After voice closes,** pick the next build from the infra-survey candidate list (`/verify-claims` was the likeliest second pick), or one gated-code backlog item.
