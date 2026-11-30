# PROMPT for Claude Code — Follow-up to PR #42 (2026-11-30, evening)

**Supersedes** the short follow-up block given in chat earlier the same evening.
**Branch:** continue on `planning/2026-11-30-scope-decisions` (PR #42). If PR #42 is already merged, branch `planning/2026-11-30-followup` from `main` and open a new PR.
**Ground rules:** the same as in `Chapter/PROMPT_ClaudeCode_MasterPlan_v0.4_2026-11-30.md`. No chapter prose. No unverified bibliographic data. Read `taxonomy/SCHEMA.md` before touching a CSV.

---

## Task 1 — HE article: fix fn. 27 and fn. 38 (CRITICAL; Michal asked you to find and fix)

**Target:** the `.docx` in `Drafts/` whose name contains "Final for HE" and "citation-fixes". **Never overwrite it.** Make a copy with the same name plus " v2" and edit only the copy.

**1a. fn. 27 and the sentence that introduces the block quote (§4 of the paper).**
- The body currently reads "FC SD VII §16 (corresponding to Epitome §7)". fn. 27 cites "Triglot ed., p. 990, §16" and gives a Latin text beginning "Veracissime non solum vere credentes et digni…".
- `Audit_Report_2026-06-28.md` (item 2) says the *manducatio indignorum* statement is standardly **SD VII §60** (≈ Triglotta pp. 983–985) and that the Latin looks like a paraphrase.
- Find the Bente–Dau *Concordia Triglotta* (1921) scan (e.g. Internet Archive or Google Books). Locate the paragraph in SD VII and transcribe the **Latin verbatim** with its page.
- Establish whether the paper's English block quote ("Not only the true believers and the worthy, but also the unworthy and unbelievers, receive the true body and blood of Christ; however, not for life and consolation, but for judgement and condemnation") translates SD VII §60 or the Epitome VII affirmative thesis. Report which, with paragraph numbers in both the Triglotta and the Kolb–Wengert numbering.
- Give a pinpoint page for the English: Kolb–Wengert 2000 if you can access it, otherwise the Triglotta English column, stated as such.
- In the v2 copy, correct the body locator and fn. 27 so that the paragraph number, page and Latin all match the edition. Change nothing else in that footnote's wording.

**1b. fn. 38.** The CB formula "duchovně i podstatně, věrou i také ústy" (art. XV) needs a pinpoint page.
- First choice: Hrejsa 1912 (text at pp. 695–717). Check Kramerius (NK ČR, NDK), the ETF UK library catalogue and Google Books for a scan.
- Second choice: the *Sněmy české* volume that prints the 1575 confession (doc. 57; psp.cz digital edition). Confirm the volume number and the printed page from the page images, not from the Wikisource export in `resources/`.
- In the same source, also find the page for the art. XIII sentence "nepřinášejí takovým odpuštění hříchův a spasení ale hrozný soud a zatracení". Michal needs it for the clarifying sentence (decision H). **Do not insert that sentence yet**; Michal decides its final wording.
- If you find a page in either edition, apply it to fn. 38 in the v2 copy. If you find none, leave fn. 38 unchanged and say so plainly. Michal will then check Hrejsa in print.

**1c. Documentation.** Write `Sources/Verification_HE_fn27_fn38.md`. Include: the edition used, page images consulted (URLs), the verbatim Latin, the paragraph numbering, the old and new footnote text, and anything you could not verify. Add a status line to the "HE article — pre-submission checks" block in `Revision_Notes.md`.

---

## Task 2 — Matrix v0.2, Group B: split the catechism row

In `Chapter/Diagnostic_Matrix_L1_Eucharist_v0.2.md`, replace the row "Stöckel, Bardejov Catechism (1556 …)" with two rows:
- (a) **Stöckel, *Catechesis*** (Latin manuscript, 1556; f. 55r).
- (b) ***Katechysmus Dr. Martina Luthera*** (Bardejov: Gutgesell, 1581; SNK 2013 edition, local copy).

For (b), read the section on the Sacrament of the Altar in the local SNK 2013 copy. Fill M1, M2 and M4 with page locators. The question to answer: does it render Luther's "der wahre Leib und Blut … unter dem Brot und Wein" as "pravé tělo a krev … pod chlebem a vínem" (or equivalent)?
- If yes, add one sentence to data issue 5: a Lutheran print of 1581 carries "pravé", so the omission in AC 1581 is specific to that compilation, not to print as a medium.
- Quote at most a short phrase. Give the page.

## Task 3 — Two look-ups that Michal needs for open decisions (report only; change no argument)

- **3a. German model of the AC 1581 Eucharistic admonition.** Does Benka 2024 (`resources/Agenda Czeska 1581 a Bystricka 1585 - monumenta_linguae_slovacae_Vol.10.pdf`; see pp. 73–79 and the commentary on the Lord's Supper rite) identify the German agenda or *Vermahnung* that the AC's admonition (the "tělo a krev" passage, p. 79) translates or adapts? If so, does that German model have "wahrer Leib"? Report Benka's words with page numbers. This decides whether the absence of "pravé" is the Czech compilers' own choice or was inherited from the model they selected.
- **3b. *Coena Dominica Bohemica* (ARBI VI, 2006).** From a table of contents, a publisher page or a library record, establish whether O. Halama's chapter "Utrakvistické agendy k večeři Páně" (pp. 133–151 ⚠) treats the Agenda česká 1581, and under what label (e.g. "utrakvistická", "novoutrakvistická", "luterská"). Quote that label if you can see it. If you cannot see the text, say so. Do not infer it from Zemek's footnote alone.

## Task 4 — `taxonomy/hymn_pairs.csv`, `chapter_section` (approved by Michal on 2026-11-30)

- PAIR_001 → `§4.2(d)`
- PAIR_003 → `§4(d) pool; §5`
- PAIR_004 → stays `§5`
- PAIR_005 → stays `§5`
- PAIR_002 and PAIR_006 → unchanged.

Add a `CHANGELOG.md` line under `[Unreleased]`. Record the approval in the Master Plan decision log.

## Task 5 — Commit and report

Commit to the branch, update the PR description, and report to Michal:
- The fn. 27 / fn. 38 results: what changed in the v2 copy, and what remains for him to check in print.
- The answers to 3a and 3b, verbatim where possible.
- The catechism finding.
- Anything you could not verify.
