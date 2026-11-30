# Diagnostic Matrix — Locus 1 (Eucharist) — v0.2

**Status:** Working draft from the Thinking Layer (Claude.ai). Not chapter text. Every cell marked ⚠ must be verified against the primary text before any chapter claim rests on it.
**History:** v0.1 (2026-11-30, first draft) → v0.2 (2026-11-30, same session): CB art. XI/XIII/XV read in Czech; Pressius comparator added; Michal's decision on AC 1581 recorded; Stöckel hypothesis corrected against Daniel 2011. The file was first saved as `Diagnostic_Matrix_L1_Eucharist_v0.1.md`; Claude Code renamed it to `_v0.2` with `git mv` on 2026-11-30 and updated every reference in the repo. The content is unchanged by the rename. **Dating note (Claude Code, 2026-11-30):** "Bardejov Catechism (1556 per CLAUDE.md ⚠ edition)" in Group B below conflates two works: Stöckel's Latin *Catechesis* (MS, dated 1556) and the Slovak printed Bardejov Catechism (Gutgesell, **1581**). See `Sources/Source_Index.md` §XIII (`Stockel_Catechesis_1556`, `BardKat_1581`). **Confirmed by Michal 2026-11-30**; the Group B row has been split into the two works accordingly.
**Governs:** §4.1 under the 2026-11-30 decisions: (A) core period 1575–1636, 18th c. only marginal; (B) every locus ends with a reception test, §5 becomes a short synthesis; (C) Stöckel / Bardejov Catechism included in the intra-Lutheran register line; (D) the CB 1575 is read article by article as the irenic baseline in **all four** loci; (E) AC 1581 is classified as a Lutheran-aligned witness with Utraquist residue. Chapter language is English (decision of 2026-05-10, reconfirmed 2026-11-30).
**Builds on (does not replace):** `taxonomy/confessional_positions.csv` (L1.x), `taxonomy/term_variants.csv` (L1.x), `taxonomy/hymn_pairs.csv` (PAIR_002, PAIR_006), `Chapter/S5_Chronology_Caveat.md`, `Sources/Verification_CB1575_ArtXI_XIII_XV.md`, `Sources/Zemek_2006.md`, the AC/BA article (version "Final for HE, citation fixes").
**Pilot status:** §4.1 is the pilot. If the method works here, the template is cloned for L2–L4.

---

## 1. Why a matrix

The AC/BA article distinguished *doctrine* (what is confessed) from *register* (how sharply it is said, in which words, with which silences). The matrix turns that distinction into a test grid: markers in the columns, witnesses in the rows. Each cell records presence / absence / sharpening, with a page reference. The §4.1 argument is then read off the pattern rather than asserted.

**Lesson already learned in v0.2.** The pattern is **not a single scale.** Witnesses can be sharper on one marker and softer on another. For example, CB 1575 has "pravé tělo" (M2 +), while AC 1581 lacks it, yet the CB is silent on M1. The "register spectrum CB → AC → BA → CS" in decision B therefore has to be read marker by marker, not as one line from soft to sharp. (Michal to confirm how §5 frames this.)

---

## 2. Markers (columns)

| Code | Marker | Test question | Diagnostic for | Status |
|---|---|---|---|---|
| M1 | *manducatio impiorum* | Does the text say the unworthy **receive Christ's body and blood** (not merely "judgment")? | Lutheran vs. Reformed / Lukán Brethren; the post-1577 boundary marker proper | Strong; anchored by PAIR_006 |
| M2 | identificatory qualifiers | Are "pravé / podstatné / opravdivé" attached to *tělo a krev*? | **Revised in v0.2:** "pravé" is standard vocabulary already in CA X (1530, "wahrer Leib") and CB XV (1575). Its *absence* is the notable fact (AC 1581). It is not by itself a post-1577 polemical marker. | AC 1581 absent (Benka 2024, p. 76 of the PDF in `resources/`; cited earlier as p. 79; see `Revision_Notes.md`, HE block row 8); CB XV present |
| M3 | mode-of-reception formula | "ústy" (oral) vs. "duchovně / věrou" (spiritual); both together = both/and | Lutheran / Brethren / irenic | CB XV verified; Pressius "tělesně i duchovně" (provisional) |
| M4 | prepositional formula | "v, s a pod" / "pod spůsobou" vs. a copula ("chleb … jest pravé tělo") | Lutheran confessional register | CB XV: copula, no prepositions |
| M5 | *sub utraque* | Both kinds affirmed? | **Control marker.** Shared by all three; diagnostic only against Rome | expected positive everywhere |
| M6 | Eucharistic piety residue | elevation, adoration, sacrificial language | Utraquist residue vs. Lutheran / Brethren | ⚠ see §5, issue 3 |
| M7 | confession–communion linkage | Private confession required before communion? | Lutheran disciplinary register | BA 1585 + (Benka 2024) |
| M8 | omission | Is Eucharistic material from a Czech source absent from CS? | register by silence | open (PAIR_002 question) |

**Method note on M1.** "Judgment" language alone does **not** count as M1. 1 Cor 11:29 is common ground with the Reformed and the Lukán Brethren. M1 is positive only when the unworthy are said to *receive the body and blood*. This decides the CB reading: art. XIII says what the sacraments *bring* the unworthy (judgment), not what they *receive* (see `Sources/Verification_CB1575_ArtXI_XIII_XV.md` §3).

---

## 3. Witnesses (rows), core period 1575–1636

Values are filled in only where established; everything else is ⚠.

### Group A — normative documents

| Witness | M1 | M2 | M3 | M4 | M5 | Source / locator |
|---|---|---|---|---|---|---|
| CA X (1530) | ⚠ (expected: not addressed) | + ("wahrer Leib und Blut", German text) | ⚠ | "unter der Gestalt" (German text) ⚠ check edition | + (CA XXII) | BSELK; background, outside the core period |
| Confessio Pentapolitana (1549), art. VII | ⚠ | ⚠ | ⚠ | ⚠ | ⚠ | `ConfPentapol_1549`; EN / LA / SK `.docx` texts in `resources/` |
| **CB 1575, art. XV + XIII** | **silent** (art. XIII: judgment language only) | **+** "pravé tělo / pravá krev" | **both/and** "duchovně i podstatně, věrou i také ústy" | copula ("chleb … jest pravé tělo") | + (title: "pod obojí přijímajících") | **Verified 2026-11-30** from `resources/Česká_konfese_1575.pdf` (Wikisource export pp. 29–33); see the verification note. For publication cite Hrejsa 1912 or *Sněmy české*. **Citable pages, located 2026-11-30:** *Sněmy české* IV (1886), 1575 text: art. 13 p. 195; art. 15 pp. 196–197, formula on p. 197. Hrejsa 1912, 1609/10 text: art. XIII pp. 709–710; art. XV pp. 710–711, where the formula reads "duchovně **a** podstatně" (p. 711). |
| FC 1577, Ep. VII / SD VII | + explicit | + | oral | + | + | M1: Ep. VII ¶16, thesis 7 (Triglotta Latin p. 812, English p. 813); SD VII ¶60 (Latin pp. 992–994). Located 2026-11-30, see `Sources/Verification_HE_fn27_fn38.md` §1 |
| Confessio Fratrum 1535, art. X | ⚠ (expected −) | ⚠ | spiritual ⚠ | ⚠ | + | `ConfFidei_1535`; `resources/Confession-of-faith-1535-1st-ed.pdf` |

### Group B — intra-Lutheran register line (decision C) and comparators

| Witness | M1 | M2 | M3 | M7 | Notes |
|---|---|---|---|---|---|
| Stöckel, *Catechesis … pro iuventute Bartphensi composita* (Latin MS, 1556; `Stockel_Catechesis_1556`) | ⚠ | ⚠ | ⚠ | ⚠ | see H1 (corrected). *This row read "Stöckel, Bardejov Catechism (1556 per CLAUDE.md ⚠ edition)" until 2026-11-30. It was split in two when Michal confirmed that the 1556 date belongs to the Latin* Catechesis *and that the Bardejov Catechism is the 1581 print (row below).* |
| Stöckel, *Annotationes* on Melanchthon's *Loci* (Basel: Oporinus, 1561; `Stockel_Annotationes_1561`) | ⚠ | ⚠ | ⚠ | — | Daniel 2011 (in `resources/`) cites the *Annotationes* on the Eucharist, pp. 33–35 (per Project_Overview 2026-05-10) ⚠ read |
| Bardejov Catechism, *Katechysmus Dr. Martina Luthera* (Slovak print, Bardejov: Gutgesell, 1581; `BardKat_1581`) | **silent** (worthiness = faith in "Za wás"; the unbeliever is "nehodný a ne ſpůſobný"; nothing on what the unworthy receive; BK p. 38, ll. 16–28) | **+** "prawé Tielo a prawa Krew" (BK p. 36, l. 17) | ⚠ (not a both/and formula; the benefit lies in the words "Za wás", BK pp. 37–38) | ⚠ (confession is a separate chapter placed before the Supper, per Valčo 2013, pp. 146–147, n. 42; whether it is *required* before communion is not yet read) | **M4:** "pod ſpůſobu Chléb a Wijna" (BK p. 36, ll. 19–20), Luther's "unter dem Brot und Wein". Read 2026-11-30 from the facsimile pages of the SNK 2013 edition (local final print mock-up). BK page:line locators as used by the edition; Valčo 2013 (same vol., p. 154) quotes BK 36:14–21. Same year as AC 1581, inside the core period. |
| AC 1581 (printed, Czech) | silent | **absent** (even the standard "pravé" of CA X / CB XV) | faith in the verba (Benka 2024, p. 77; edition text p. 143, AC s. 45: fol. 25r) | ⚠ | **Classification decided by Michal 2026-11-30:** Lutheran-aligned witness carrying Utraquist liturgical residue (see §5, issue 3) |
| BA 1585 (manuscript, Slovak) | **explicit** | direct identification "Tělo a Krew Syna Božijho"; also "**prawe** Tielo … prawa krew Syna Božijho" ("pod spuosobom chleba prawe Tielo a pod spuosobem wijna prawa krew", rkp. s. 35: fol. 135v, quoted in Benka 2024, p. 76 of the PDF in `resources/`; added 2026-11-30) | ⚠ | + | Benka 2024, pp. 76–77 (PDF in `resources/`; earlier cited as pp. 78–79, print pagination to be checked); PAIR_006 VERIFIED in substance, quotation and locators under re-check (2026-11-30) |
| **Comparator:** Pressius, *Agenda při večeři Páně*, Uherský Brod 1581–1586 (MS "AUF XIV, f. 512a–524b") | **+** "zlým i dobrým pravé tělo" (Zemek s. 171); again in his 1584 confession: "zlým i dobrým, jeho pravé přirozené tělo" (s. 180) | + "pravé (přirozené) tělo" | both/and: "tělesně i duchovně" (s. 175) | ⚠ | Via Zemek 2006 (`Sources/Zemek_2006.md`); PDF in `resources/`. **Verified from the text layer 2026-11-30**; visual check pending. Moravian neo-Utraquist deanery; Brethren opposition. Also a **hymn-based Eucharistic confession** (1584; hymns from Kunvaldský's kancionál, s. 181). |

### Group C — reception (hymnody)

| Witness | Status |
|---|---|
| CS 1636, Eucharistic rubric | ⚠ all markers; awaits Sekelská's intervention list + Vajda 1944, pp. 74–84 attribution table |
| Czech source layers (Brethren: Roh 1541, Šamotulský 1561, Ivančický 1564; Utraquist: Kolínský 1517; Lutheran: Závorka 1602) | per pair; apply `S5_Chronology_Caveat.md` vector discipline |
| PAIR_002 (*Chléb náš nebeský* → *Pane náš nebeský*) | CONJECTURED / UNVERIFIED; do not use as evidence |

---

## 4. Reception test (end of §4.1, per decision B)

Selection criteria for 1–2 hymn pairs:
1. The Czech source is identifiable (HTB / Vajda 1944 / Sekelská) and its textual layer is datable (not only the print date of the edition Tranovský used; see `S5_Chronology_Caveat.md`).
2. The hymn carries Eucharistic content.
3. The CS version differs on M1–M4, **or** the source hymn is demonstrably absent from CS (M8).

If no qualifying Brethren pair exists, the test is run on a Utraquist or regional-Lutheran pair, and the Brethren case is stated as exclusion (M8), not as adaptation.

---

## 5. Data issues (status at v0.2)

1. **CB and *manducatio impiorum*: RESOLVED.** Art. XIII uses judgment language ("nepřinášejí takovým odpuštění hříchův a spasení ale hrozný soud a zatracení", export p. 31) but does not say what the unworthy receive. The HE article's "silent on MI" stands. **Recommended:** add one clarifying sentence to the HE article (Michal decides; draft wording in the session reply of 2026-11-30).
2. **CB article numbering: RESOLVED.** Art. XV = Lord's Supper, art. XIII = sacraments in general. The HE article's fn. 38 is correct. `confessional_positions.csv` row L1.1 UTRAQUIST NEO ("Art. XIX–XX") is wrong; correct it to "art. XV (+ art. XIII)".
3. **AC 1581 classification: DECIDED by Michal (2026-11-30).** AC 1581 is a Lutheran-aligned witness carrying Utraquist liturgical residue. The **old**-Utraquist positions in `confessional_positions.csv` (L1.1 OLD, L1.3 OLD, L1.5 OLD) must be re-sourced from genuinely old-Utraquist witnesses. The **neo**-Utraquist rows (L1.2 NEO, L1.3 NEO) may keep `AgCeska_1581`. Halama's chapter in *Coena Dominica Bohemica* (2006) reportedly lists the Agenda česká (1581) among agendas of Utraquist provenance (per Zemek 2006, s. 166, fn. 5 ⚠ verify in Halama). That is compatible with a neo-Utraquist, Lutheranising reading. Michal to confirm the wording, and whether the HE article should acknowledge the Czech classification. Candidate old-Utraquist witnesses: the other agendas treated in O. Halama, "Utrakvistické agendy k večeři Páně", *Coena Dominica Bohemica* (ARBI VI, 2006), s. 133–151 ⚠ verify (Zemek, s. 166, fn. 5, mentions e.g. the Habrovanská agenda, c. 1530, and the Kutná Hora agenda of Václav Štefan Teplický); the printed Utraquist confession of 1513 ⚠. Until then the affected rows are marked as pending, not deleted. Also verify the csv's claim that AC 1581 preserves elevation and adoration rubrics (Benka ed., pp. 131–150). If true, it is M6 residue evidence for the AC row.
4. **FC locator in the HE article: OPEN, and already flagged as CRITICAL on 2026-06-28.** The body text and fn. 27 say "FC SD VII §16 (corresponding to Epitome §7)" and cite Triglot p. 990, §16. `Audit_Report_2026-06-28.md` (item 2, Critical action 2) already found that the *manducatio indignorum* statement is standardly SD VII §60 (≈ Triglotta pp. 983–985), not §16. It also found that the printed Latin reads as a paraphrase, not a transcription. **The "Final for HE (citation fixes)" version still carries §16 / p. 990.** The same applies to audit item 3 (no pinpoint page for the CB quote in fn. 38). Both must be checked against the printed editions before submission. **Update 2026-11-30 (Claude Code):** both are fixed as tracked changes in a v2 copy of the article, pending Michal's acceptance.
- The article's English is Ep. VII ¶16 (thesis 7; Triglotta pp. 812/813), not SD VII §16; the Latin is replaced by the verbatim Ep. VII ¶16 text.
- The CB quote is pinpointed to *Sněmy české* IV, p. 197 (1575 text, "duchovně i podstatně"); Hrejsa p. 711 prints the 1609/10 "duchovně a podstatně".
- See `Sources/Verification_HE_fn27_fn38.md`. Consequence for the matrix: the FC row's M1 locator is Ep. VII ¶16 (p. 812) and SD VII ¶60 (pp. 992–994), not SD VII §16.
5. **M2 claim in the HE article: NEW, OPEN (Michal's call).** The article presents the absence of "pravý / substanciálny" in AC 1581 as moderation, set against post-1577 polemical discourse. But "pravé tělo" is already in CB XV (1575) and in CA X (1530, German). Suggested reformulation: AC 1581 omits even the standard "pravé" of CA X and CB XV, and the post-1577 diagnostic proper is M1. See `Sources/Verification_CB1575_ArtXI_XIII_XV.md` §5. **Added 2026-11-30 (Claude Code):** a Lutheran print of the same year, the Bardejov Catechism of 1581, has "prawé Tielo a prawa Krew" (BK p. 36, l. 17), so the omission in AC 1581 is specific to that compilation, not to print as a medium. The BA 1585 manuscript also has "prawe Tielo … prawa krew" (Benka 2024, p. 76). Benka does not identify the German model of the AC's admonition (see `Sources/Verification_HE_fn27_fn38.md` §4), so whether the omission was inherited from that model remains open.

---

## 6. Hypotheses and open questions

- **H1 (corrected in v0.2).** v0.1 suggested that Stöckel might represent a moderate Melanchthonian register before the Formula. **This conflicts with Daniel 2011** (in `resources/`), which, per the 2026-05-10 status note, argues that the Wittenberg–Bardejov filiation was theologically secured against Sacramentarian and Helvetic alternatives, and that it rejects the older reading of Stöckel as a "soft Melanchthonian". The steelmanned alternative, now the working hypothesis: **register follows setting and medium, not date.** On that view: Stöckel is already anti-Sacramentarian (1550s–1561) → AC 1581 is moderate (a broad-use Czech print) → BA 1585 is sharp (a local manuscript), and Pressius 1581–86 is sharp too (a contested Moravian setting). If this holds, it refines the HE article's print-versus-manuscript point into a chapter-level thesis. This is a **Red-zone substantive claim: Michal to judge after reading Daniel 2011, pp. 33–35, and the Stöckel texts.**
- **Q1.** Was the CB known or received in Upper Hungary? Until there is evidence, the CB is a measure of the Czech-side register, not a document received in Upper Hungary. **Partial evidence (2026-11-30):** Pressius's church order for the Uherský Brod deanery (1583, art. XXXII) names the CB 1575 as part of its doctrinal basis (Zemek 2006, s. 181–182). So the CB was received as a norm in a Moravian deanery near the Hungarian border, though not yet shown for Upper Hungary.
- **Q2.** When and where was the FC received in Upper Hungary? Pressius shows that M1 was articulated in a Czech-language, Philippist-leaning milieu in the same years. M1 is therefore not exclusively a marker of FC reception. ⚠ Do not assert dates without a source.
- **Q3.** Pressius: the M1 reading is **confirmed** (s. 171, 180). Still open: Zemek's "Lutheran or Philippist" label (s. 182) next to explicit MI and the *Harmonia Confessionum* reference. Philippists are usually associated with reticence on MI. Also open: which hymns make up the 1584 hymn confession (s. 181), and whether any reached CS 1636. That would give a ready-made candidate for the §4.1(d) reception test.
- **Q4.** PAIR_002: exclusion or adaptation? Resolution path as in `taxonomy/hymn_pairs.csv`.

**Cross-locus finding (for L2).** CB art. XI names a **third mark of the church**: obedience to the gospel and the law of Christ, including brotherly admonition and excommunication ("kázeň církevní"; export p. 25). This goes beyond CA VII and is Brethren-congenial. It is a ready-made candidate marker for the L2 matrix.

---

## 7. Prerequisites (sources)

- Just/Rothkegel 2012 (CB critical edition): cornerstone. Interim: Hrejsa 1912 or *Sněmy české* for citable pagination. The Wikisource export in `resources/` is good for reading, not for citation.
- Confessio Fratrum 1535, art. X: the PDF in `resources/` (EN) + the Czech original.
- Stöckel: Daniel 2011, pp. 33–35, first; then the Bardejov Catechism and *Annotationes* editions (per `resources/Local_Inventory.md`, Stöckel coverage is extensive).
- *Coena Dominica Bohemica* (ARBI VI, 2006): the Halama (Utraquist) and Just (Brethren) agenda chapters, for issue 3 and for Group A / B comparators.
- Zemek 2006 PDF: a full reading (Pressius).
- CS 1636 (REAL-R / Zlatý fond SME); Vajda 1944, pp. 74–84; Mladějovská 2008.
- Sekelská's list of Tranovský's interventions (email drafted 2026-11-30; Michal sends).

---

## 8. Placement in §4.1 (decision B)

Chapter language per the 2026-05-10 decision (Project_Overview) is **English**. Target length per the Master Plan: ~12,000–15,000 characters per locus (≈ 2,000–2,500 words).

- **(a) Normative positions** (~15%): CA X / FC VII; Confessio Fratrum 1535; Utraquist practice from Utraquist witnesses (issue 3). Kept short; the profiles live in §3.
- **(b) CB 1575 as the irenic baseline** (~25%): art. XV + XIII. Refutation of the "Calvinist" reading in its strongest defensible form: the CB is not Calvinist (it has "pravé tělo", "podstatně", "ústy"), but it is deliberately compatible with a Brethren / Reformed reading ("duchovně", "věrou", "pečeti", silence on M1).
- **(c) Intra-Lutheran register line** (~35%): Stöckel → AC 1581 → BA 1585 (PAIR_006), with Pressius as a Moravian comparator.
- **(d) Reception test** (~25%): 1–2 CS Eucharistic hymns against their sources, or documented omission (M8).

---

*Next step: Michal reviews v0.2. Claude Code then fills the ⚠ cells from the primary texts in the repo and records each value with its page locator. The template is then cloned for L2–L4.*
