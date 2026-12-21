# Session Log: 2026-12-21 — Status survey on the laptop

**Status:** IN PROGRESS

## 1. Owner request

Survey the repo, review the relevant session logs, and report the status and what to do next.

## 2. Catch-up

- **The laptop was behind.** `git fetch` showed five commits on `origin/main` from the 2026-11-01 Mac session (`d3ae728..7a5dab4`). The tree was clean, so `main` was fast-forwarded. The private voice repo at `~/.claude/voice` was fast-forwarded too (`e18197e..c1a9b73`), as the tracker's Active item asks.
- **Each fetch prints** "failed to delete '.git/worktrees/beh': Permission denied". The fetch succeeds. The stale folder is left for the owner to remove by hand.
- **Suites after the pull:** `test_agent_lint` 64, `test_blueprint_check` 187, `test_blueprint_tools` 141, `test_lean_check` 208, `test_sync_status` 22, all passed. Agent lint PASS (41 files). The hook suites were not run.

## 3. Survey

- **Read:** `TODO.md`, the plans index, the voice-preservation plan's acceptance table, the previous log §1–§9, ADR-0008, the pending decisions, and the git state of BDD and `bdm_bic` (fetched, read-only).
- **Brief:** `quality_reports/reviews/2026-12-21_repo-catch-up-survey.md`. It supersedes the 2026-10-22 survey, which moved to `reviews/archive/`. The reviews index, the previous log's link and the tracker's Done line now point at the new places.
- **Found in BDD, not recorded here:**
  - `lem:band` was rewritten on 2026-10-29 (`5759057`), by the route `checked -> survived-search -> proved -> checked`, with two blind verifiers PASS.
  - `theory-v2-edits` was merged into BDD `main` on 2026-10-29 (`00fba7d`) and pushed. The owner's read and promotion remain open in BDD's tracker.
- **Checked:** `behavioral`, BDD and `bdm_bic` hold no `.claude/skills/voice-profile/`, so the downstream copy of the voice template files is still to do.

## 4. Record changes

- `TODO.md`: the `lem:band` item moved to Done; the BDD v2 item now says that the merge is done; the proof-rewrite copy is marked unblocked; Done pruned to 10 (the four oldest entries are in the earlier logs and git).
- No independent review: status and record edits to docs (advisory class, ADR-0002), each fact taken from git or the logs.

## 5. Voice corpus: two new files, build deferred at first

- **Owner question:** which other style models are needed. Answer from the files: none is required by an acceptance check. The gaps are a paper with a theory section, an applied-micro paper, and a paper by a different author. The own corpus also has no finished paper.
- **Two files in the owner's Downloads** (read for metadata, title page and headings only; extracts in the session scratch directory; nothing copied to the voice repo):
  - an abandoned own draft, 48 pages, about 10,300 words before the references. It has a theory section and a section of preliminary results, and no conclusion. **Owner declaration, 2026-12-21:** own, no AI help, written before 2023, all sections.
  - `seeing-what-is-representative.pdf`: a style model, the working-paper version dated 2023-02-23, 78 pages, with a model section. It shares an author with the current model.
- **Stated to the owner:** the draft more than doubles the own corpus (7,892 words today) and adds theory and results sections. It is not a finished paper, so the argument habits to keep stay `provisional (no finished paper)`.
- **Owner decision, 2026-12-21:** wait. The owner will find a third paper, by a different author, and one build then takes all three files (`/voice-profile build --own <draft> --model <two papers>`).

## 6. Voice build with one own paper and four style models

- **The owner added three more papers by other authors** to Downloads, so the build ran (`/voice-profile build`, from its SKILL.md; the skill is not in this session's loaded list).
- **Sources** (copies and `pdftotext -layout` extracts in the private repo's `sources/`): own `stereotypes-draft-pre2023`; style models `esponda-oprea-yuksel-2023`, `frechette-vespa-yuksel-2026`, `bohren-et-al-2025`, `andries-et-al-2026`. Author names for two models came from the PDFs' first-page text, where the layout extract had dropped them.
- **Author overlap among the five models:** three pairs share one author each. Two of the new papers share no author with the earlier models.
- **Notes:** six fresh subagents on `opus` (the project's worker routing, ADR-0003): one per new document, and one for the own-corpus argument note, rewritten for four documents. Each read the main text only, up to the reference list. About 843k agent tokens, about 3.5 minutes of wall-clock.
- **Rhythm** (scratch script, never committed): four papers, 646 sentences, 17,656 words; median 24 words, middle half 17 to 34; 0.01 em-dashes per 100 words. Control: the first three papers re-measure at 304 sentences and 8,153 words against 292 and 7,892 on 2026-11-01, with the same median and middle half, so the difference is one of counting method. The new draft alone: 342 sentences, median 24, middle half 17 to 34, no em-dashes.
- **Phrase counts** (scratch script, counts only): each trait of the 2026-11-01 profile re-counted in all four papers.
- **Synthesis, written as drafts in the private repo's working tree and not committed:**
  - `profile.md`: 4 papers, a sentence-level trait now needs 3 of 4. One whitelist phrase stays at 4/4, and the other half of the old entry falls to 2/4 and leaves the whitelist. The R4 carve-out's evidence rises from 2/3 to 4/4. The argument habits to keep stay `provisional (no finished paper)`. The five *model wins* targets are unchanged.
  - **Owner instruction, 2026-12-21:** the old draft counts for writing style and word choice only, and its structure carries no weight. Applied: the profile's `## Argument` section and the own-corpus argument note returned to the three-document text approved on 2026-11-01, and the draft's corpus entry and the profile's opening state the limit. The draft still feeds the six sentence-level sections.
  - `style-models.md`: 5 models, one `## Argument: <id>` each (7 or 8 rules), and merged Openings, Transitions and Paragraph structure sections with the models that show each pattern.
- **Owner decisions, 2026-12-21 (step 6 of the build):**
  - **The five targets:** keep all. Target 1 now asks for the main finding in the abstract and by the second paragraph of the introduction. Target 5 now asks for an introduction of at most about a fifth of the main text.
  - **Six targets adopted from the models:** the mechanism in words with one worked example before notation; a short theory section straight after the introduction, with proofs in an appendix; numbered predictions, each tied to a treatment; a result for every prediction, citing it by number; alternatives ruled out by a design feature, in one paragraph ending in a verdict; a conclusion with numbered implications. The four theory targets apply only to a paper with a theory section.
  - **Not adopted:** the literature review after the results.
  - **Whitelist:** the wider paper-level signpost frame, at 3 of 4 papers, beside the section-level frame at 4 of 4.
- **Result:** `profile.md` has 2 whitelist entries, 1 carve-out row (R4), 4 argument habits to keep and 11 *model wins* targets. `style-models.md` has 5 models. Committed and pushed in the private repo (`dcfcdc9`); its remote does not answer an unauthenticated request, so it is not public. Checks before the commit: no original paper staged, and no employer name in the staged diff.
- **No independent review:** the profiles are the owner's own record, approved by the owner. The template files did not change.

## 7. Next steps (proposed, awaiting the owner)

1. Copy the proof-rewrite route docs to `behavioral`, BDD and `bdm_bic` (three files; `bdm_bic` takes two).
2. Voice acceptance checks A2–A7, with A4s and A5s.
3. Model-routing read-out, once the owner says that the voice build counts as done.
4. `git pull` in `~/.claude/voice` on the Mac.

## 8. Voice template files synced to `behavioral`, BDD and `bdm_bic`

- **Owner request:** sync the voice template files to the other repos. The proof-rewrite route docs were not part of the request and stay in Up Next.
- **Change set:** `git diff c8ad95e main`, the five voice commits (`a32c2fe` to `8e6a7a0`). It holds 9 Class A files under `.claude/`, 2 Class B files (`.claude/agents/writer.md`, `.claude/skills/review/SKILL.md`), `CHANGELOG.md`, two `docs/` pages, `CLAUDE.md` and the ADRs. The ADRs are Class D and were not copied.
- **Check before the copy:** in all three targets, each Class A file held main's version from before the voice commits, or did not exist. BDD and `bdm_bic` held `behavioral`'s version of the two Class B files. So no target had a local change to keep.
- **`behavioral` (`4f8d2e9`, pushed):**
  - Class A: main's version of the 9 `.claude` files, the two `docs/` pages and `CHANGELOG.md`. After staging, none differs from main.
  - Class B: three-way merge from `c8ad95e`. `writer.md` merged cleanly. The review skill had one conflict, in the comprehensive review list: the overlay's `designer-critic` line is kept, and the `writer-critic` line takes the voice wording.
  - `CLAUDE.md` (Class D, cherry-pick): the `/voice-profile` row in the skills table, without ADR numbers, since a project numbers its own ADRs.
- **BDD (`2cd9bfe`, on `main`, pushed) and `bdm_bic` (`264731a`, on `main`, pushed):** the 11 `.claude` files from `behavioral` `4f8d2e9`, byte-identical after staging, and the same `CLAUDE.md` row. Both trees were clean and level with their remotes before the change. `CHANGELOG.md` and `docs/` were left alone, as in the earlier project syncs, which covered `.claude/` only.
- **Checks:** agent lint PASS (49 files) in all three. No pointer to a `.claude` file in a changed file fails to resolve. No employer name in any staged diff. Always-loaded project instructions: `behavioral` 90.7k characters, BDD 94.4k, `bdm_bic` 89.5k. The hook suites were not run, since no hook changed.
- **No independent review:** file copies of content reviewed on main, two small merges and one table row (docs, advisory class, ADR-0002).
