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

## 9. Proof-rewrite route docs copied to `behavioral`, BDD and `bdm_bic`

- **Owner request:** do the proof-rewrite copy and the voice acceptance checks.
- **Files (Class A, from `c8ad95e`):** `.claude/skills/theory/SKILL.md`, `.claude/agents/theorist.md`, `templates/theory/blueprint-node.md`. `bdm_bic` has no `templates/theory/`, so it took the first two.
- **Check before the copy:** each target file was an untouched upstream copy, and each tree was clean and level with its remote.
- **Result, all pushed:** `behavioral` `5e94b8d`, BDD `3c9dde5`, `bdm_bic` `7dc1032`. Each staged file is byte-identical to main's. Agent lint PASS (49 files) in all three.

## 10. Voice acceptance checks (plan `2026-10-29_voice-preservation.md`)

All check material is in the session scratch directory. No excerpt, draft or report of these checks is in any repository.

- **A2 (Tier 1), PASS.** A scratch script compared every 8-word run of the 25 corpus extracts with the tracked files of this repo's `main` (434 files) and `behavioral` (283 files), and with the 12 synced files in BDD and in `bdm_bic`.
  - The plan's spot check (20 random runs per extract, fixed seed): 0 hits in all four.
  - The exhaustive comparison: 5 hits on `main` and 69 on `behavioral`, none in the two projects. Every hit is a significance-star legend, a run of digits, or the title of a third-party paper in `behavioral`'s reading list that a corpus reference list also names. None is corpus prose.
- **A3 (Tier 1), PASS.** `profile.md` has one carve-out row, R4, which is on the reference's list and is not a floor row. `slides.md` has none. One stale field was found: `slides.md` still carried an empty `avoid_vocab`, which ADR-0008 removed from the schema. It was deleted (private repo `d208300`).
- **A7 (Tier 1), PASS.** The voice commits (`c8ad95e..main`) change no file under `.claude/hooks/`, `bin/` or `.githooks/`, and not `.claude/settings.json`.
- **A6 (Tier 2), PASS.** One own paragraph with a whitelisted frame and a single calibrated hedge, with three floor patterns planted (S1, L1, M1). `writer` in humanizer mode, audit, flagged all three planted rows (M1 once, S1 five times, L1 four times). It spared the whitelisted frame under `signature_vocab` and the single hedge under the R4 carve-out. It did not edit the target.
- **Owner decisions for the judgment checks (2026-12-21):**
  - A4 uses three corpus paragraphs that neither the profile nor the notes quote. No paragraph was held out of the builds, so the build has counted these paragraphs. That makes the test easier than a true hold-out.
  - A5 uses three outlines taken from the latest full draft of the BDD paper (facts only).
  - A5s runs on three slide outlines from the same paper. A4s waits for a comparison deck (another author's deck, or a deck of the owner's made with AI help).
- **A4 (Tier 3), PASS at 2 of 3.** Three trials: an introduction, a design and a results paragraph. Each trial gave a fresh agent on the session model only `profile.md` and three excerpts in random order: the owner's paragraph, the matching passage of the latest full AI-assisted draft of the same project, and a paragraph by another author from a style model. All excerpts were made uniform (plain text, citations replaced by a token). The key stayed in a separate scratch folder.
  - Ranks of the owner's paragraph: 2nd (introduction, medium confidence), 1st (design, medium), 1st (results, high).
  - The miss: the judge ranked the AI-assisted contribution paragraph first. It matched more of the profile's 4-of-4 traits than the owner's contribution paragraph did. Reported, not retried.
  - The other author's paragraph was ranked last in all three trials.
  - Limit: the paragraphs were inside the build (owner decision above), so the result is weaker than a hold-out test.
- **A5 and A5s drafts:** six `writer` runs and six `storyteller` runs, each outline drafted once with the profile and once without. All six slide drafts compiled. The pairs are in random order, with the keys in separate scratch folders. The owner's picks decide both checks.
- **Cost of the judgment checks:** 16 agents (1 humanizer audit, 3 judges, 6 writers, 6 storytellers), about 1.3 million agent tokens.
- **Session interrupted** by a restart of the laptop before the owner's picks. Nothing was lost: the scratch material, the keys and all repos were intact on 2026-12-23. The record so far was committed and pushed (`cb7325e`).
- **A5 (Tier 3, owner), PASS at 3 of 3 (2026-12-23).** The owner read the three paragraph pairs without the key and picked the with-profile draft in each: introduction, design and results. Owner remark on the introduction pair: the picked draft is still not quite how the owner would have written it.
- **A5s (Tier 3, owner), PASS at 2 of 3 (2026-12-23).** The owner picked the with-profile draft for the design slides and the main-result slides, and saw no clear difference for the motivation slides, which counts as a miss.
- **A4s: not run.** It waits for a comparison deck.
- **Summary:** A2, A3, A6 and A7 pass. A4 passes at 2 of 3, on in-build paragraphs. A5 passes at 3 of 3. A5s passes at 2 of 3. Open: A4s, and the owner's remark on the introduction pair.

## 11. Owner corrections from the introduction pair (2026-12-23)

- **Input:** the owner rewrote the with-profile draft of the introduction paragraph and said that the rewrite is closer to their own writing, but not yet right.
- **Comparison:** the owner kept all 8 sentences, their order and their connectors, and changed 8 phrases. Every change is a change of word choice or of the form of one phrase. 5 of the 8 changed phrases came from the outline written for the check, which both drafts had copied. 1 came from the `writer`, and 2 were mixed. 2 of the 8 edits return to the wording of the draft without the profile.
- **Reading:** the profile's sentence-level traits held. The gap was that the profile had no line telling the `writer` to restate an outline in the standard terms of the field.
- **Owner decision (AskUserQuestion):** all seven proposed lines adopted. Four cover word choice: the standard term of the field, no unneeded modifier in an introduction, no label before its definition, and the pronoun for a single agent in the model. Three cover phrase form: the central idea named after its colon, the method as a sentence-opening frame, and one listed phrase.
- **Profile change (private repo, `08c6a0b`, pushed):** seven lines in `profile.md`, each labelled `deliberate` with the note "owner correction, 2026-12-23". Each rests on one paragraph, below the 3-of-4 rule, so none enters the whitelist or the carve-out rows. `built` is now 2026-12-23. The evidence record is a new note in the private repo. The schema needed no change: `deliberate` is its own label for an owner rule.
- **Checks before the private commit:** no PDF or Office file staged, employer-name hits 0, the repo is not public (the unauthenticated API returns 404), pre-push guard clean.
- **Not done:** no new draft was made with the corrected profile. A test on the same paragraph would be in-sample. A test on a new outline needs the owner's reading.
- **Lesson for the next check:** write the outline in the paper's own terms. An outline in plain-word paraphrase puts the paraphrase into both drafts.
