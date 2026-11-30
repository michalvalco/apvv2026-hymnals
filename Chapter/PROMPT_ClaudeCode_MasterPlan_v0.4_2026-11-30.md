# PROMPT for Claude Code — Master Plan v0.4, structure sync, taxonomy fixes (2026-11-30)

**Version:** 2 (rewritten after a careful check against the repo on 2026-11-30; replaces version 1 of the same date).
**Origin:** Thinking-Layer session, Claude.ai Project "apvv2026-hymnals", 2026-11-30, with Michal present.
**Your role:** Build/Do layer. Bring the repo's planning documents, the taxonomy and the source registry into line with the decisions below.

## Ground rules (read before doing anything)

- **Do not** draft chapter prose. **Do not** change the wording of the thesis. Both are Red zone; flag instead.
- **Do not** edit the HE article `.docx`. Michal edits his own manuscripts. Record what needs changing in `Revision_Notes.md` (task 5).
- **Do not** delete files, rows or entries. Mark them superseded or pending.
- **Do not** enter any bibliographic data that you have not verified against a catalogue, repository record or the item itself (`Gotchas.md`; Master Plan v0.2 decision).
- Before you change any identifier or assert that something is wrong, run a repo-wide search for it (`Gotchas.md`, 2026-05-10 entry).
- Read `taxonomy/README.md` and `taxonomy/SCHEMA.md` before touching any taxonomy CSV.
- Items marked **"Michal's call"** are **not** decided. Record them as open; do not implement them.

---

## 1. Decisions taken by Michal on 2026-11-30 (verbatim, with translation)

The options he was choosing between are quoted in brackets where his answer refers to them.

- **A. Time scope.** "zamerajme sa najmä na (a) Jadrom by bolo obdobie 1575–1636. (18. st. len okrajovo)" → The core period is 1575–1636; the 18th century only marginally.
- **B. Structure.** "súhlasím s (b)" [option (b): "Každý locus by končil 'testom recepcie' (jeden až dva páry piesní) a §5 by sa zmenil na krátku syntézu registrovej škály CB → AC → BA → CS."] → Each §4 locus ends with a reception test (1–2 hymn pairs). §5 becomes a short synthesis of the register spectrum CB → AC → BA → CS.
- **C. Stöckel.** "Bardejovský katechizmus a Stöckel … chcem ich tam dať. Klátik nech robí svoje veci. ak sa to bude aj prekrývať, nevadí." → The Bardejov Catechism and Stöckel's *Annotationes* go into the intra-Lutheran register line. Overlap with Klátik's work is accepted.
- **D. Confessio Bohemica as an axis.** Answer "Áno, vo všetkých loci" → The CB 1575 is read article by article as the irenic baseline in **all four** loci, not only in §4.1.
- **E. AC 1581 classification.** "súhlasím" [proposal: "vnímať AC 1581 ako lutherský text s pozostatkom a staroutrakvistické pozície doložiť vlastnými utrakvistickými prameňmi"] → AC 1581 is a Lutheran-aligned witness carrying Utraquist liturgical residue. Old-Utraquist positions are to be sourced from genuinely Utraquist witnesses.
- **F. Chapter language.** Answer "Angličtina (platí 10. 5.)" → **English**, confirming the 2026-05-10 decision. Commit `bd403e4` (2026-08-08) harmonised most files, but several still say Slovak. These include `Chapter/Chapter_Master_Plan.md` (e.g. lines 5, 19, 133, 197, 233) and `Chapter/README.md` (file table, lines 14 and 16; "Relationship to the Theologos paper" section). Also check `Claude_Desktop_Project_Instructions.md`: the live Claude.ai Project instructions still say "The chapter will likely be in Slovak". Search the repo for "Slovak" and fix only the statements about the **chapter's** language. Quoted sources, Slovak abstracts and the website are not affected.
- **G. Canonical outline.** Answer "Outline.md v koreni" → the root `Outline.md` (English, v0.2, Option B) is canonical. `Chapter/Chapter_Outline.md` (the Slovak port of the v02 annotation) is to be marked superseded, **not deleted**.
- **H. CB clarifying sentence in the HE article.** "súhlasím, urobme to" → After verification (done, see §3), one clarifying sentence on CB art. XIII is to be added to the HE article. **Michal makes the edit himself**; you record it (task 5).
- **I. Pressius.** "áno, výborne. skúsme tú agendu získať a spracovať" → Acquire and process Zemek 2006 on Pressius's agenda. Done in the session (§3); you integrate it.

## 2. Implementation notes: Claude's proposals, NOT Michal's decisions

Implement these where the task asks you to, but label them in the documents as proposals or consequences, never as decisions.

- **PAIR_006 placement.** Under B, PAIR_006 anchors §4.1(c), the intra-Lutheran line; `taxonomy/hymn_pairs.csv` already assigns it §4.1. This supersedes the Master Plan v0.1 decision "PAIR_006 enters as a sub-component of §5". Record it as a consequence of B.
- **Option B (May) vs. decision B (today).** In May, Option B *elevated* §5 to an "argumentative pillar" (CLAUDE.md). Today's B keeps the directional-reception approach but *distributes* the reception work into each locus, so §5 shrinks to a synthesis. Word this carefully in CLAUDE.md and the Master Plan: the approach stays, and only the placement changes.
- **§5 content (proposal).** The register synthesis; Tranovský's editorial method (per Grešová-Sekelská); a brief 17th–18th-century outlook (follows from A).
- **Register spectrum is multi-dimensional (open: Michal's call).** The CB 1575 has "pravé tělo" (sharper than AC 1581 on that marker) yet is silent on *manducatio impiorum*. "CB → AC → BA → CS" is therefore not a single soft-to-sharp line. Record this as an open question for §5.
- **Length.** Keep the Master Plan's targets (chapter ≈ 8,000–12,000 words; ~12,000–15,000 characters per locus).

## 3. Already done in the Thinking-Layer session (do not redo; integrate)

New or changed files, currently **untracked** in the working tree on `main`:
- `Chapter/Diagnostic_Matrix_L1_Eucharist_v0.2.md` (saved as `…_v0.1.md`; renamed by Claude Code per task 8, 2026-11-30). Its **content is v0.2**. Contents: the L1 pilot matrix (markers M1–M8, witnesses, data issues 1–5, hypotheses, prerequisites, §4.1 placement).
- `Sources/Verification_CB1575_ArtXI_XIII_XV.md`. CB art. XI, XIII and XV were read in Czech from `resources/Česká_konfese_1575.pdf` (a Wikisource export of the *Sněmy české* text; its pagination is **not** citable).
- `Sources/Zemek_2006.md`. Status 📖 (key passages verified from the text layer; parts of the PDF still unread).
- `resources/Petr Zemek - Agenda pri veceri Pane a eucharisticke nazory Pavla Pressia 2006.pdf`, downloaded with Michal's approval. Per CLAUDE.md, `resources/` is git-ignored, so do not try to commit it.
- This prompt file.
- Outside the repo: a Slovak email to Adriana Sekelská, drafted for Michal to send. It requests her 2016 *Slovenská hudba* article and a list of Tranovský's textual interventions.

Key verified results you rely on:
- The CB Lord's Supper article is **art. XV**; art. XIII covers the sacraments in general. `confessional_positions.csv` currently says "Art. XIX–XX", which is wrong.
- CB art. XIII speaks of judgment for unworthy *use* but does not say what the unworthy *receive*. So the CB is silent on *manducatio impiorum*, and the HE article's claim stands.
- CB art. XV has "pravé tělo / pravá krev". This bears on the HE article's argument about the qualifier "pravý" (see the verification note, §5).
- Pressius's agenda (Uherský Brod, 1581–86) affirms *manducatio impiorum* explicitly ("zlým i dobrým pravé tělo", Zemek s. 171; again s. 180). His 1583 church order names the CB 1575 as a doctrinal norm (s. 181–182).

---

## 4. Tasks

0. **Read first:** `CLAUDE.md`, `Gotchas.md`, `Project_Overview.md`, `Outline.md` (root, canonical), `Chapter/Chapter_Master_Plan.md`, `Chapter/Chapter_Outline.md`, `Chapter/README.md`, `Chapter/S5_Chronology_Caveat.md`, the three new files from §3, `Revision_Notes.md`, `Audit_Report_2026-06-28.md`, `taxonomy/README.md`, `taxonomy/SCHEMA.md`, `taxonomy/confessional_positions.csv`, `taxonomy/hymn_pairs.csv`. Run `git log --since=2026-05-09` (Master Plan v0.3 dates from 2026-05-09, and much has happened since, e.g. PRs #38–#41 and `bd403e4`).
1. **Branch.** Work on a new branch `planning/2026-11-30-scope-decisions` and finish with a PR to `main`. This matches recent practice (PRs #38–#41).
2. **`Chapter/Chapter_Master_Plan.md` → v0.4:**
   - (a) Add a decision-log entry for 2026-11-30 recording A–I as in §1 (verbatim plus translation). Add the §2 notes, clearly labelled as proposals.
   - (b) Correct the chapter-language statements (F).
   - (c) Rewrite "Current state and immediate next steps" from the actual repo state, using the git log, `Project_Overview.md`, the June audit and `hymn_pairs.csv`.
   - (d) Update the Phase 3 and Phase 4 descriptions per B and the PAIR_006 note.
   - (e) Record the HE article's status. The paper was redirected to *Historia Ecclesiastica* (commit `4a2ba57`, 2026-06-28). Michal's latest version is "Valco - Agenda ceska a bystricka - Final for HE (citation fixes)" (outside the repo). Do not guess its submission status; mark it "to confirm with Michal".
   - (f) Add pending items: the Sekelská email; acquisition of *Coena Dominica Bohemica* (ARBI VI, 2006); a reading of Daniel 2011, pp. 33–35, for matrix H1; the Pressius hymn confession (Zemek s. 181).
3. **Outlines (G):**
   - In the root `Outline.md`, restructure the §4.x template into (a) normative positions, (b) the relevant CB 1575 article as irenic baseline (D), (c) the intra-Lutheran register line with Stöckel / Bardejov (C), (d) reception test (B).
   - Shrink §5 per B. Revise §1.1 so that the scope matches A: it currently frames the chapter as running from the consolidation of the Confessio Augustana (1530) to the late phase of Slovak Lutheran orthodoxy in the eighteenth century. The contractual title (16.–18. storočie) stays.
   - Keep the source mapping. Move content, never delete it, and list the moved items in the PR description.
   - At the top of `Chapter/Chapter_Outline.md`, add a short banner: superseded by `../Outline.md` (decision G, 2026-11-30), retained as the Slovak port of the v02 annotation. Change nothing else in it.
4. **`CLAUDE.md`, `Chapter/README.md`, `Claude_Desktop_Project_Instructions.md`:**
   - Sync the structure and approach sections with A–E and the §2 note on Option B.
   - In CLAUDE.md "Key Primary Sources", Agenda Česká is listed under **Utraquist**. Per E, re-label it as a Lutheran-aligned (neo-Utraquist-provenance) agenda carrying Utraquist residue. Also add the CB 1575's role as cross-locus axis (D).
   - Fix the chapter language (F).
   - Michal must paste the updated Project instructions into the Claude.ai Project himself; remind him of that in your report.
5. **`Revision_Notes.md`:** under the Issues Log, add a block "HE article — pre-submission checks (2026-11-30)" in the existing table format, with these rows:
   - (1) **CB art. XIII clarifying sentence.** Decided (H); Michal edits the `.docx`. Draft wording: *"Article XIII does warn that, for those who use the sacraments against Christ's institution, the sacraments bring 'not forgiveness of sins and salvation but dreadful judgement and damnation' (nepřinášejí takovým odpuštění hříchův a spasení ale hrozný soud a zatracení). It would be false, however, to read this as manducatio impiorum: the article speaks of what the sacrament brings the unworthy, not of what they receive, and on that question, the very one the Formula of Concord made decisive, the Confession keeps its silence."* The Czech quotation needs a citable page (Hrejsa 1912 or *Sněmy české*).
   - (2) **fn. 27, FC locator.** CRITICAL. It was flagged in `Audit_Report_2026-06-28.md` (item 2: SD VII §60, ≈ Triglotta pp. 983–985, not §16 / p. 990; the Latin possibly a paraphrase) and is **still unapplied** in the "Final for HE" version.
   - (3) **fn. 38, pinpoint page for the CB quote.** Also flagged in the June audit (item 3) and still unapplied.
   - (4) **M2 / "pravý" argument.** Michal's call; see the verification note §5.
   - (5) **Classification of AC 1581.** Halama (*Coena Dominica Bohemica*, 2006) reportedly lists it among Utraquist-provenance agendas (per Zemek 2006, s. 166, fn. 5). Whether to acknowledge this is Michal's call.
   - (6) **Pressius as an optional comparator footnote.** Michal's call.
   - Also mark the Standing Issue "Language of final chapter" as resolved: English (2026-05-10; reconfirmed 2026-11-30).
6. **Taxonomy.** Read `taxonomy/README.md` and `SCHEMA.md` first, and respect the column semantics.
   - (a) `confessional_positions.csv`, row L1.1 UTRAQUIST NEO: change `source_reference` "Art. XIX-XX" to "Art. XV (+ art. XIII)". Evidence: `Sources/Verification_CB1575_ArtXI_XIII_XV.md`. Before the change, run a repo-wide search for "XIX-XX" and "XIX–XX".
   - (b) Rows that use `AgCeska_1581` as the witness for **OLD**-Utraquist positions (L1.1 OLD, L1.3 OLD, L1.5 OLD; check whether there are others): per E, do **not** delete or invent replacements. Mark them as pending re-sourcing in whatever way SCHEMA allows (e.g. the `notes` or `epistemic_status` field), citing the 2026-11-30 decision. The NEO rows that cite `AgCeska_1581` may stay, with a short note.
   - (c) Add a `CHANGELOG.md` entry under an `[Unreleased]` heading **only** for these taxonomy changes. The CHANGELOG tracks the Digital Companion dataset (Keep a Changelog / SemVer), not planning documents.
   - (d) Do **not** add new L2 rows for the CB art. XI "third mark of the church" finding. It stays in the matrix as a candidate for the L2 pilot.
7. **`Sources/Source_Index.md`.** Follow the file's existing section structure and status glyphs.
   - Add `Zemek_2006` (📖). Its bibliographic data was verified against the OTIK record, and the page range 165–183 against the PDF.
   - Update the existing CB 1575 entry (search for `ConfBohem_1575`) with a pointer to the verification note and to `resources/Česká_konfese_1575.pdf` as a reading text, not a citable one.
   - Add as 📋, **only after verifying against a catalogue**: *Coena Dominica Bohemica* (ARBI VI, Praha 2006) with the Halama chapter (s. 133–151) and the Just chapter (s. 39–131), and ZEMEK, P., "Konfese moravských (novo)utrakvistů z roku 1566", *SCetH* 33 (2003), č. 69–70. Both are currently known only from citations.
   - Check `resources/Local_Inventory.md` for Stöckel's Bardejov Catechism and *Annotationes* editions. Add entries only where the data is verified.
8. **Matrix file name.** *(Done 2026-11-30: now `Chapter/Diagnostic_Matrix_L1_Eucharist_v0.2.md`.)* Rename `Chapter/Diagnostic_Matrix_L1_Eucharist_v0.1.md` to `…_v0.2.md` with `git mv`. Update every reference: this prompt, both new `Sources/` notes and the matrix header. Search the repo first.
9. **Records:**
   - (a) `Project_Overview.md`: add a "Status Update — 2026-11-30" in the format of the existing updates. Include the decisions A–I, the outputs of §3 and the next priorities. The repo has no separate session log; this file serves as one.
   - (b) `Gotchas.md`: add a dated entry at the top in the existing format (What happened / Why / How to avoid). Two Claude errors in this session came from **incomplete repo context**, the same family as the 2026-05-10 entry:
     - Version 1 of this prompt assumed the chapter was in Slovak and that `CHANGELOG.md` was a general changelog.
     - Matrix v0.1 proposed a "soft Melanchthonian" Stöckel hypothesis that contradicts Daniel 2011, which was already in `resources/` and summarised in `Project_Overview.md`.
     - Lesson: before proposing a structure or a hypothesis, search the repo's own status notes and sources.
   - (c) Also check with `git log -S "XIX-XX"` who introduced the wrong CB article number in the csv. If it was a Claude-generated change, add one line to the same Gotchas entry.

---

## 5. Report back to Michal

- The files changed and the PR link.
- Every item in §1 and §2, with how it was handled.
- The taxonomy rows changed or marked pending.
- Source_Index entries added, and which ones you could **not** verify (not added).
- Every Yellow decision you made (with your reasoning) and every Red item you left for him.
- A reminder: (i) paste the updated Claude.ai Project instructions; (ii) the two **critical** HE footnote fixes (fn. 27, fn. 38) are still open in his `.docx`.
