# Chapter Master Plan — TEPALIT Monograph Chapter

**Version:** v0.5 (2026-11-30 — scope decisions A–I recorded; structure synced to "reception test in every *locus*, §5 as synthesis"; chapter language corrected to English throughout)
**Last updated:** 2026-11-30
**Working language:** English, for the chapter and for this internal record (chapter language decided 2026-05-10, reconfirmed 2026-11-30). Slovak, Czech, Latin and German are retained for quoted primary sources.

> **Numbering note.** The 2026-11-30 instruction prompt called this revision "v0.4". The decision log below already carries a **v0.4** entry (2026-06-03), even though this header still read v0.3, so this revision is numbered **v0.5** to keep the log unambiguous.

---

## Overview

The chapter is one of the deliverables under APVV-24-0484 (TEPALIT, *Teologická paradigma liturgických a hymnologických prameňov v protestantskom prostredí strednej Európy*), 2025–2028. Michal Valčo is a participant on the grant (1,600 hours) and is responsible for the dogmatic-comparative dimension of the monograph; Adriana Sekelská is responsible for the musicological/hymnological reconstruction dimension; Miloš Klátik is the PI.

The chapter performs a four-*loci* comparative dogmatic study of Lutheranism, Utraquism, and the Unity of Brethren as seen through liturgical and hymnological sources. Its core period is **1575–1636**, from the *Confessio Bohemica* to the first edition of the *Cithara Sanctorum*; the eighteenth century appears only marginally (decision A, 2026-11-30). Since 2026-11-30, the reception work is distributed into the *loci*: each §4 *locus* reads the relevant *Confessio Bohemica* 1575 article as an irenic baseline and ends with a reception test (one or two hymn pairs), and §5 becomes a short synthesis of the register spectrum CB → AC → BA → CS (decisions B and D).

A preliminary publication, the AC/BA article derived from PAIR_006, develops one specific sub-finding from the chapter's source base, the AC 1581 / BA 1585 intra-codex stratification, into a focused English-language journal article. It was drafted for *Theologos* and redirected to ***Historia Ecclesiastica*** (venue renamed across the site in commit `4a2ba57`, 2026-06-28); its status is recorded under "Current state" below. The chapter now places that finding in **§4.1(c)**, the intra-Lutheran register line (a consequence of decision B; see the 2026-11-30 log entry), and is otherwise much broader in scope.

### Definition of "done" for the chapter

A submittable **English-language** chapter draft of roughly 8,000 – 12,000 words (≈ 50,000 – 70,000 characters), comprising:

- The six-section structure of the canonical root outline `../Outline.md` (decision G, 2026-11-30): Introduction → Confessional Context → Dogmatic Profiles → Comparative Analysis → Synthesis of the register spectrum → Conclusion. (`Chapter_Outline.md` in this folder is the superseded Slovak port of the v02 annotation.)
- Comprehensive coverage of all four theological *loci* in §4, each with (a) normative positions, (b) the relevant CB 1575 article as irenic baseline, (c) the intra-Lutheran register line, and (d) a reception test
- PAIR_006 in §4.1(c); §5 as the cross-*locus* synthesis
- A bibliography in the conventions of the TEPALIT monograph editorial board
- The APVV-24-0484 funding acknowledgment

---

## Five-phase plan

The chapter follows the Research Paper Protocol's five-phase structure (per the project instructions and the Claude_Protocols system).

### Phase 1 — Literature reconnaissance

**Goal:** Map the existing scholarship landscape across all four *loci* and identify which sources are verified, which are scaffolding, and which gaps remain.

**Status:** Complete (per the 2026-05-09 audit pass on the Deep Research Literature-Gap Report; see Decision log v0.2 entry).

**Done:**
- v02 master annotation produced (Slovak, in Monografia archive)
- Compass artifact ecclesiology synthesis produced (AI-generated, scaffolding)
- Six AI-generated research reports across the three thematic clusters (Eucharist, ecclesiology, hymnological transfer)
- Comparative hymnological strategy document produced
- Detailed annotated bibliography compiled
- Theologos paper drafted as a preliminary publication on PAIR_006
- Deep Research Literature-Gap Report produced and audit-corrected (`Drafts/DeepResearch_Literature_Gap_Report.md`, audit pass 2026-05-09; pre-audit backup preserved as `Drafts/DeepResearch_Literature_Gap_Report_PreAudit_Backup.md`)

**Remaining (now folded into Phase 2 immediate-priority list):**
- AI-reports verification audit — newly tractable now that the audited Literature-Gap Report serves as comparative baseline

### Phase 2 — Source documentation per *locus*

**Goal:** Produce verified `Sources/` notes for the primary sources and key secondary scholarship, organised by *locus*. Each source note contains full bibliographic data, key arguments, quotes-with-page-numbers, and Michal's annotations.

**Status:** In progress.

**Done:**
- `Sources/Benka_2024.md` — primary source for AC 1581 / BA 1585 (used in Theologos paper; will be reused for chapter §4.1)
- `Sources/Verification_PAIR_006.md` — verification dossier for the AC/BA stratification finding
- `Sources/Analysis_Eucharistic_Rite_AgCeska.md` — close reading of the AC eucharistic rite
- `Sources/Analysis_Eucharistic_ThreeColumn.md` — three-column comparative analysis (AC/BA/CS)
- `Sources/Zurek_2016.md` — Žurek on the utraquist sanctoral in 16th-c. Czech graduals (was on the v0.1 immediate-priority list; now done)
- `Sources/Chalupsky_2024.md` — Chalupský on baptism per Agenda Česká (was on the v0.1 immediate-priority list; now done)
- `Sources/GresovaSek_2023.md` — *Georgius Tranoscius Teschiniensis* (critical edition of 8 CS hymns)
- `Sources/GresovaSek_Prispevok.md` — Grešová-Sekelská 2021 *Clavibus unitis* on CS origin and content
- `Sources/GresovaSek_2019.md` — Grešová-Sekelská 2019 *Testimonia Theologica* on *de cultu sanctorum* in CS hymnody
- `Sources/Vajda_1944.md` — Vajda's standard English-language CS history
- `Sources/Csepregi_2003.md` — Csepregi on *Confessio Pentapolitana* redating and *taktische Duldung* of Slovak Lutheranism under Ferdinand I; foundational for §3 and §4.1 (was on the Phase 2 v0.2 Tier 1 priority list; now done)
- `Sources/Hrobon_2011.md` — Hroboň on the Kralice Bible as the trans-confessional Slovak-Czech Protestant Scripture; accessible English-language anchor for §4.4 and §5 (was on the Phase 2 v0.2 Tier 1 priority list; now done)
- (additional Sources files per the existing `Source_Index.md`)

**Remaining (immediate priority — refreshed 2026-05-09 against the audited Literature-Gap Report):**

*Tier 1 — accessible without acquisition / ILL; can be drafted as proper Tier-2 source notes in upcoming sessions:*
- ~~`Sources/Crews_2018.md`~~ — **RECLASSIFIED to Tier 2 on 2026-05-09**: JSTOR returns blank for scraping, ResearchGate returns 403, Project MUSE and the Penn State Scholarly Publishing Collective give only the abstract. Pull via Comenius University library JSTOR proxy or ILL. C. Daniel Crews, "Luke of Prague: Theologian of the Unity," *JMH* 18/1 (2018), pp. 1–46. Foundational for §4.3 (Brethren scriptural authority) and §4.1 (Lukáš's spiritual-presence Eucharistic position).
- `Sources/Ruscin_2019.md` — Peter Ruščin, "Nové nápevy levočských vydaní Cithary Sanctorum v 17. storočí," *Musicologica Slovaca* 10(36)/1 (2019), pp. 46–81. Open access at sav.sk; complements Grešová-Sekelská on Levoča editions.
- ✅ `Sources/Csepregi_2003.md` — **DONE 2026-05-09**. Csepregi, "Konfessionsbildung und Einheitsbestrebungen…", *ARG* 94 (2003), pp. 243–275. Foundational for §3 (Pentapolitana redating) and §4.1 (Upper-Hungarian Lutheran Eucharistic articles). academia.edu mirror.
- `Sources/Csepregi_2004.md` — Csepregi, "A Confessio Pentapolitana újabb datálási kísérletei," *Lelkipásztor* 79 (2004), pp. 300–303. Hungarian-language vector of the same dating debate. REAL repository.
- ✅ `Sources/Hrobon_2011.md` — **DONE 2026-05-09**. Hroboň, "The Kralice Bible: Czech-mate to the KJV," *Word & World* 31/3 (2011). Open access. The accessible English-language anchor for §4.1 Kralice argument.
- `Sources/Puff_2018.md` — Helmut Puff, "Belief in the Reformation Era," *CEH* 51/1 (2018), pp. 46–52. Cambridge Core; orienting essay for §2 confessionalisation framing.
- ~~`Sources/Hrejsa_1912.md`~~ — **RECLASSIFIED to Tier 2 on 2026-05-09**: monograph not digitised in NDK ČR, Archive.org, or Google Books. Page-specific quotes traceable through David 1999, Halama, and the recent ETF UK Praha *Česká konfese 550 let* conference proceedings — but original-text reading requires print copy from Comenius University library or ILL through ETF UK Praha. *Česká konfesse, její vznik, podstata a dějiny* (Praha 1912). Foundational for §4.1 CB-1575 refutation.
- `Sources/David_1999.md` — Z. V. David, "Utraquists, Lutherans, and the Bohemian Confession of 1575," *Church History* 68/2 (1999), pp. 294–337. Foundational for §4.1 and §3 utraquist profile. JSTOR.

*Tier 2 — requires acquisition, ILL, or collegial coordination; track as a parallel acquisitions queue:*
- `Sources/Just_Rothkegel_2012.md` — Mühling/Opitz volume (€150+, ILL preferred). **The cornerstone item for §4.1 CB-1575 refutation.**
- `Sources/Haberkern_2016.md` — *Patron Saint and Prophet* (OUP). Bridges §4.2 (utraquist self-understanding via Hus commemoration) and §4.4 (Hus as authority).
- `Sources/Haberkern_2023.md` — R&RR 25/2–3 (2023). T&F paywall; the recent anglophone irenic statement; needed for §4.1 + §5.
- `Sources/Augustinova_2011.md` — *Cithara sanctorum bibliografia* (SNK Martin). Foundational for §6 / §5 reception narrative.
- `Sources/Leaver_2024.md` — *A New Song We Now Begin* (Fortress 2024). The methodological parallel for §7-style framing.
- `Sources/Csepregi_2009.md` — Csepregi, "Die Confessio Pentapolitana," Acta Collegii Evangelici Prešoviensis 10 (2009). Prešov university press; ILL.
- `Sources/GresovaSekelska_2016.md` — Grešová-Sekelská, *Slovenská hudba* 42/3 (2016), pp. 261–274. **Best obtained collegially from Adriana directly; she is a TEPALIT collaborator.**
- `Sources/Soucek_1933.md` — J. B. Souček, *Theologie výkladů kralické šestidílky* (Praha: Královská česká společnost nauk, 1933). **§4.4 prerequisite (added 2026-05-09).** The 1933 monograph that analyses the KB's marginal notes and concludes the Brethren were "more Calvinist than Lutheran in their theology." Surfaced from `Hrobon_2011.md` fn. 18. Required before any chapter claim about KB-and-Brethren-Reformed-theology can be made — exactly the kind of reception-history claim the chapter must scrutinise rather than absorb. Acquisition: check Kramerius NDK ČR / Národní knihovna Praha / ETF UK Praha library.

*Tier 3 — Phase 1 carry-over, newly tractable:*
- `Drafts/Reports_Verification_Audit.md` — verification audit of the six AI-generated research reports against the audited Literature-Gap Report as comparative baseline.

**Remaining (medium-term, by *locus*):**
- *Locus* 1 (sviatosti): Lukáš Pražský, Jakoubek ze Stříbra, Confessio Fratrum 1535
- *Locus* 2 (ekleziológia): Hus *De ecclesia*, Acta Unitatis Fratrum, Bazilejské kompaktáta
- *Locus* 3 (soteriológia): early- vs. late-Brethren writings, Augustana Apology
- *Locus* 4 (Písmo a tradícia): patristic reception in Slovak Lutheran sources

### Phase 3 — *Locus*-by-*locus* comparative drafting

**Goal:** Draft §§3 and 4 of the chapter, working *locus* by *locus*. Under decision B (2026-11-30), every §4 *locus* follows the same four-part template:
- **(a) Normative positions.** Brief; the full profiles live in §3.
- **(b) The CB 1575 as irenic baseline (decision D).** The relevant *Confessio Bohemica* article, read article by article, in all four *loci*.
- **(c) The intra-Lutheran register line (decision C).** Stöckel and the Bardejov Catechism, then the AC 1581 / BA 1585 stratification, with comparators where they exist (e.g. Pressius for §4.1).
- **(d) Reception test (decision B).** One or two hymn pairs, or a documented omission.

**Status:** Pilot prepared, drafting not started. `Diagnostic_Matrix_L1_Eucharist_v0.2.md` (Thinking Layer, 2026-11-30) is the §4.1 pilot: markers M1–M8, witnesses grouped by (a)–(c), and selection criteria for the (d) test. If the method holds in §4.1, the matrix template is cloned for L2–L4.

**Sequence:** §4.1 (Eucharist) → §4.2 (Ecclesiology) → §4.3 (Soteriology and Ethics) → §4.4 (Scripture and Tradition). The Eucharist goes first because its source base is the most developed: PAIR_006, Benka 2024, the HE article, the CB verification note and Zemek 2006. Ecclesiology is second, because CB art. XI's third mark of the church is already a ready-made L2 marker. Soteriology and Scripture/Tradition come last, because their source bases are the least developed.

**PAIR_006 placement (consequence of decision B; Claude's implementation note, not a separate decision by Michal).** PAIR_006 anchors §4.1(c), and `../taxonomy/hymn_pairs.csv` already assigns it §4.1. This supersedes the v0.1 decision "PAIR_006 enters as a sub-component of §5".

**Output per *locus*:** ~12,000 – 15,000 characters (≈ 2,000 – 2,500 words) per *locus* in the chapter draft, including its reception test. Indicative proportions from the matrix (§8): (a) ~15%, (b) ~25%, (c) ~35%, (d) ~25%.

### Phase 4 — Synthesis of the register spectrum (§5)

**Goal:** Draft §5 as a **short synthesis** across the four *loci*: the register spectrum CB 1575 → AC 1581 → BA 1585 → CS 1636 (decision B).

**How this relates to Option B (May 2026).** In May, Option B *elevated* §5 to an "argumentative pillar" carrying three reception cases. Decision B (2026-11-30) keeps the directional-reception approach unchanged and changes only *where* the reception work sits. It is now distributed into each *locus* as (c) and (d), so §5 shrinks to the synthesis that reads those results together.

**Status:** Not yet started. Depends on the four (d) reception tests.

**Components (Claude's proposal, 2026-11-30; not decided by Michal):**
- The register synthesis: what the four *loci* jointly show about the CB → AC → BA → CS line
- Tranovský's editorial method (per Grešová-Sekelská 2021, 2023), as the mechanism behind the CS end of the line
- A brief 17th–18th-century outlook (this follows from decision A: the 18th century appears only marginally)
- The `S5_Chronology_Caveat.md` framing principle stays available. It governs any Brethren → CS pair, now wherever such a pair appears in a (d) test.

**Open question (Michal's call): the spectrum is multi-dimensional.** The CB 1575 has "pravé tělo" (sharper than AC 1581 on that marker) yet is silent on *manducatio impiorum*. "CB → AC → BA → CS" is therefore not a single line from soft to sharp; it has to be read marker by marker (matrix §1). How §5 frames this is undecided.

### Phase 5 — Revision and finalisation

**Goal:** Revise the integrated chapter draft for argument flow, voice consistency, terminology consistency, citation completeness, and editorial requirements of the TEPALIT monograph.

**Status:** Not yet started.

**Components:**
- Integration pass (read all sections together)
- Terminological consistency pass (English academic register, with Slovak/Czech/Latin/German terms kept for quoted sources; coordinate with Klátik / Hanus on monograph-wide terminology decisions)
- Whole-manuscript prose polish per `Claude_Protocols/Prose_Polish_Protocol.md` (P1–P6) before conversion for submission
- Citation completeness pass
- Bibliography assembly (per TEPALIT monograph editorial conventions, TBD)
- Internal review (Klátik, Sekelská, Hanus)
- Final revisions
- Submission to monograph editor

---

## Source-base inventory

The chapter operates on a three-tier source-base discipline derived from the project instructions and the Citation Discipline directive.

### Tier 1 — Primary sources (evidentiary base)

These are the documents the chapter cites for textual evidence. They include:

- *Confessio Augustana* 1530 (Latin/German critical editions; Kolb–Wengert 2000; Bente–Dau 1921 Triglot)
- Formula of Concord 1577 (same)
- Confessio Bohemica 1575 (per Hrejsa 1912 and per the 1609 Kramerius reprint)
- Štyri pražské artikuly 1420 (in standard Czech editions)
- Bazilejské kompaktáta 1436 (in standard Czech edition)
- Confessio Fratrum 1535 (German Wittenberg 1538 edition + Czech original)
- Hus, *De ecclesia* 1413 (Czech-Latin standard editions)
- Lukáš Pražský writings (Czech standard editions)
- Petr Chelčický, *Síť viery* (Citarny.cz Czech transcription + standard scholarly editions)
- Jan Blahoslav, *Musica* 1558/1569 (Kramerius MZK)
- Luther, *Formula Missae* 1523 + *Deutsche Messe* 1526 (WA 12 + WA 19)
- AC 1581 + BA 1585 (Benka 2024 critical edition + 229 PNG scans of AC 1581 in Monografia archive)
- Brethren kancionáls — Šamotulský 1561 (Kramerius NK ČR), Ivančický 1564 (Kramerius MZK), where digitised
- Cithara Sanctorum 1636 first edition (REAL-R, Budapest)
- Selected hymn texts from HTB (Hymnorum Thesaurus Bohemicus, clavmon.cz)

### Tier 2 — Verified peer-reviewed scholarship

These are recorded in `../Sources/` with full bibliographic data, key arguments, quotes-with-page-numbers, and Michal's annotations. They include the works listed in the Theologos bibliography plus the additional sources that the chapter requires (Žurek, Chalupský, David, Hrejsa, Mladějovská, Kowalská, Csepregi, etc.).

### Tier 3 — Scaffolding only

These provide structural orientation but are not citable. They include:

- The compass artifact ecclesiology synthesis (`compass_artifact_markdown.md`)
- The six AI-generated research reports (Claude/Gemini/ChatGPT versions of Eucharist, ecclesiology, hymnological transfer themes)
- The Perplexity Agenda Česká 1581 detailed research report
- The comparative hymnological strategy and links document

**Discipline rule:** Every claim used in the chapter draft must be traceable to a Tier 1 or Tier 2 source. Tier 3 documents may be consulted for orientation; their claims may be useful as starting hypotheses; but a Tier 3 claim does not enter the draft until it has been verified against a Tier 1 or Tier 2 source.

**Documented Tier-3 errors to refute in the chapter:**
- The compass artifact and the comparative hymnological strategy doc both characterise *Confessio Bohemica* 1575 as adopting "a Calvinist interpretation of the Eucharist". This is the older anglophone reading propagated through, e.g., older editions of *Encyclopaedia Britannica*; it does not survive a careful reading of the Czech text. The CB's *duchovně i podstatně, věrou i také ústy* formula is deliberate both/and irenicism, not Calvinism. The chapter §4.1 will refute this characterisation as one of its substantive contributions. (The Theologos paper §6 already gestures toward this refutation; the chapter develops it fully.)

---

## Dependencies and external coordination

### Sekelská — musicological/hymnological reconstruction

Adriana Sekelská is responsible for the musicological/hymnological reconstruction dimension of TEPALIT, including the critical edition work on the *Cithara Sanctorum*. The chapter's per-*locus* reception tests and its §5 synthesis draw on her published findings (Grešová-Sekelská 2021, 2023). The chapter will not duplicate her source-attribution and editorial-method work; it will cite her findings and ask the dogmatic question that her musicological work makes possible.

**Coordination point:** Before the first reception test (§4.1(d)) is drafted, check with Sekelská whether any new findings from her ongoing work (post-2023) should be incorporated. A Slovak email requesting her 2016 *Slovenská hudba* article and a list of Tranovský's textual interventions was drafted on 2026-11-30 (outside the repo) for Michal to send.

### Klátik — PI and systematic-theology lead

Miloš Klátik leads the project and the monograph. The chapter coordinates with the broader monograph in:
- Terminological consistency (the chapter is in English; Slovak/Czech technical terms and their rendering to be coordinated across the volume)
- Citation conventions for the published volume (TBD by editorial board)
- Chapter scope and length (TBD)

**Coordination point:** Before Phase 4 begins, confirm the chapter's target length and editorial conventions with Klátik.

### Hanus — team member

Radoslav Hanus is a team member with ongoing contributions to the broader project (including the parallel Jakub Glatz Jubileum paper for ZKG). Internal-review pass in Phase 5 includes Hanus.

### Debnár — IT / database infrastructure

Ivan Debnár handles IT/database infrastructure for TEPALIT. The chapter's reference to PAIR_006 (recorded in the *TEPALIT Digital Companion* dataset) depends on Debnár's infrastructure being operational.

---

## Workspace conventions

These conventions are inherited from the Theologos paper workflow and adapted for the chapter context.

### File-writing discipline

- Files are written directly to the Windows working directory (`C:\Users\valco\OneDrive\Documents\GitHub\apvv2026-hymnals\Chapter\...`), never to the internal Linux container.
- Incremental file building uses `Desktop Commander:write_file` with `mode='append'`. Never `Filesystem:write_file` for incremental work, since it silently overwrites.
- Targeted edits use `Desktop Commander:edit_block`.
- Each chunk in append-mode writes is kept to ~25–30 lines for performance.

### Citation discipline

- Page numbers for all direct quotes — no exceptions.
- Primary sources in their original languages where possible (Czech, Slovak, Latin, German); translations in square brackets immediately following.
- AI-generated research reports require full primary-source verification before any claim from them enters the chapter draft (see Tier 3 above).
- All citations to AI-generated reports in working-document footnotes are explicitly marked as "Tier 3 / unverified" until verified.

### Voice and style

- Chapter language: **English** (decided 2026-05-10; reconfirmed 2026-11-30, decision F). Slovak, Czech, Latin and German are retained for quoted primary sources, with translations.
- Match Michal's distinctive style as documented in the Claude_Protocols Quality Standards.
- Avoid the AI-cliché vocabulary documented in the user preferences.
- Match the TEPALIT monograph's editorial conventions (specific conventions TBD by the editorial board).

### Audit and verification

- Each major drafting milestone (per *locus* in §4; whole §5; integrated draft) gets a dedicated audit document in `Drafts/` (e.g., `Audit_Locus1_Eucharistia.md`).
- Audits identify substantive issues, minor inconsistencies, and stylistic items, with priority labels (HIGH / MEDIUM / LOW / AWARENESS).
- Audit fixes are tracked and applied in dedicated revision passes.

### Versioning

- Chapter drafts are versioned: `Chapter_Draft_v0.1_[scope].md`, `Chapter_Draft_v0.2_[scope].md`, etc.
- The integrated draft, when complete, becomes `Chapter_Draft_v1.0_Full.md`.
- Bibliography is maintained as a separate file: `Chapter_Bibliography.md`.
- Major revisions create new version numbers; small fixes are folded into the same version.

---

## Current state and immediate next steps

*Rewritten 2026-11-30 from the repository itself: `git log --since=2026-05-09`, `../Project_Overview.md`, `../Audit_Report_2026-06-28.md` and `../taxonomy/hymn_pairs.csv`. The v0.3 text of this section (2026-05-09) is in git history.*

**Current phase status:** Phase 2 (source documentation) continues. A Phase 3 pilot for §4.1 is prepared (`Diagnostic_Matrix_L1_Eucharist_v0.2.md`). **No chapter prose has been drafted.** The preliminary AC/BA article is in pre-submission state for *Historia Ecclesiastica*.

### What has happened since v0.3 (2026-05-09)

| Date | What | Where |
|---|---|---|
| 2026-05-09 | Phase 2 source notes begun: `Csepregi_2003`, `Hrobon_2011`, `Ruscin_2019`, `Crews_2018` | `../Sources/` |
| 2026-05-10 | **Option B pivot** (directional reception); local resource inventory (~206 items); four Tier-1 scholar surveys integrated into the Source Index (§VIII); David corpus integrated (`David_Corpus`, `Matousek_1931`, `Hruby_1939`); chapter language **English**; website paused (PRs #36, #37) | `../Project_Overview.md` 2026-05-10; `../resources/Local_Inventory.md` |
| 2026-05-11 | Late-Utraquist source hunt (Source Index §IX.B); six local PDFs added (§X), incl. `Daniel_2011_Melanchton`; "Final for HE" version of the AC/BA article added to `../Drafts/` | `../Sources/Source_Hunt_LateUtraquist_2026-05-11.md` |
| 2026-06-03/06 | `JHalama_2003` (partial); `S5_Chronology_Caveat.md`; Hrejsa 1912 elevated to co-cornerstone | decision log v0.4 below |
| 2026-06-09/10 | Halama 2003 appendix transcribed in full: *Náprava, čili Napomenutí* (1584), ed. pp. 227–283, plus introductory study, bibliography and English summary | `../resources/Naprava_text_uplny_transkript.md` and companions |
| 2026-06-28 | **Citation audit of the HE article**: 4 critical, 5 moderate, 8 minor issues, no fabrication; Source Index page-range fixes; Register Shift page (PR #38); venue renamed to *Historia Ecclesiastica* site-wide (`4a2ba57`) | `../Audit_Report_2026-06-28.md` |
| 2026-08-01 – 08-24 | `Shkurlyateva_2025` (PR #39); prose-polish gate added to both instruction files; Claude Desktop instructions harmonised to English (`bd403e4`); Source Index §XII: `Kovacs_2025_BiblikusCseh`, `Kovacs_2025_Zavorka`, `Soltes_2025`, and the Kovács 2022/2024 catalogue and edition identified (PRs #40, #41) | `../Sources/Source_Index.md` §XI–XII |
| 2026-11-30 | Thinking-Layer session with Michal: **decisions A–I**; `Diagnostic_Matrix_L1_Eucharist_v0.2.md`; `../Sources/Verification_CB1575_ArtXI_XIII_XV.md`; `../Sources/Zemek_2006.md` (Pressius). Claude Code then synced the planning documents, taxonomy and source registry (this revision) | decision log v0.5 below |

### State of the evidence base

- **Hymn-pair dossiers** (`../taxonomy/hymn_pairs.csv`, 6 rows). Two are VERIFIED: PAIR_004 (BA → CS continuity) and PAIR_006 (AC → BA Eucharistic stratification, §4.1). PAIR_005 is PRIMARY_PENDING; PAIR_001 (Utraquist Marian → CS) is SECONDARY_ONLY; PAIR_002 (the only Brethren Eucharistic pair) is CONJECTURED/UNVERIFIED; PAIR_003 is a DEFERRED manifest of 34 BA → CS hymns. **There is not yet a verified pair for any of the four (d) reception tests.** PAIR_006 is a register-line witness for §4.1(c), not a hymn pair.
- **CB 1575:** art. XI, XIII and XV read in Czech and verified (2026-11-30), from a non-citable Wikisource export. Citable pagination (Hrejsa 1912 or *Sněmy české*) is still needed.
- **Taxonomy:** the CB article number in `confessional_positions.csv` has been corrected, and the three old-Utraquist Eucharist rows resting on AC 1581 are marked pending re-sourcing (decision E). See `../CHANGELOG.md` [Unreleased].

### HE article (preliminary publication from PAIR_006)

- **Venue:** redirected from *Theologos* to *Historia Ecclesiastica* (commit `4a2ba57`, 2026-06-28).
- **Latest version:** "Valco - Agenda ceska a bystricka - Final for HE (citation fixes)". A copy named `Final for HE (citation-fixes).docx` is tracked in `../Drafts/` (added in `8458a77` as the audit's corrected copy); Michal's working copy may be newer.
- **Submission status: to confirm with Michal.** Not guessed here.
- **Open before submission** (details in `../Revision_Notes.md`, "HE article — pre-submission checks (2026-11-30)"):
  - Two CRITICAL footnote fixes are still unapplied in the tracked copy: fn. 27 still reads "Triglot ed., p. 990, §16"; fn. 38 gives only the range "pp. 695 – 717", with no pinpoint page.
  - The CB art. XIII clarifying sentence (decision H; Michal edits the `.docx`).
  - Three of Michal's calls: the M2 / "pravý" argument, the AC 1581 classification wording, and a Pressius footnote.

### Immediate priorities (next 2–3 sessions)

1. **Michal reviews** the matrix v0.2 and the open items in the 2026-11-30 log entry (spectrum framing, M2 / "pravý", AC classification wording, Pressius footnote, H1 on Stöckel).
2. **HE pre-submission pass** (Michal edits the `.docx`): fn. 27, fn. 38, the CB art. XIII sentence; then confirm the submission status.
3. **§4.1 pilot data:**
   - Fill the matrix's ⚠ cells from the primary texts already in `../resources/`: Confessio Fratrum 1535 art. X, the Pentapolitana art. VII texts, CA X.
   - Read Daniel 2011, pp. 33–35, for H1.
   - Read the Eucharist sections of Stöckel's *Annotationes* (1561) and *Catechesis* (1556), and of the Bardejov Catechism (1581); see the dating note in the v0.5 log.
4. **§4.1(d) candidates:**
   - Vajda 1944, pp. 74–84 (attribution table).
   - Sekelská's list of Tranovský's interventions (email drafted; Michal sends).
   - The hymns in Pressius's 1584 hymn confession (Zemek 2006, s. 181).
5. **Coordinate with Klátik** on target length and editorial conventions, and with Sekelská as above.

### Pending items (carried as open)

- **Sekelská email** — drafted 2026-11-30 outside the repo; Michal sends.
- **Acquire *Coena Dominica Bohemica*** (ARBI 6, Praha: UK ETF, 2006; catalogue-verified, see the Source Index §XIII). The Halama (Utraquist agendas) and Just (Brethren agendas) chapters serve issue 3 of the matrix and the re-sourcing of the old-Utraquist taxonomy rows.
- **Read Daniel 2011, pp. 33–35**, for matrix H1 (Stöckel's register). H1 is a Red-zone substantive claim: Michal judges.
- **Identify the hymns of the Pressius hymn confession** (Zemek 2006, s. 181; MS f. 547a–550b), and check whether any reached CS 1636.
- **Citable CB 1575 pagination:** Hrejsa 1912 (pp. 695–717) or *Sněmy české*. This serves the HE fn. 38 and the chapter.
- Still carried from v0.3:
  - Tier-1 notes not yet written: `Puff_2018`, `Csepregi_2004`, `David_1999`. The David_1999 apparatus is partly covered in `David_Corpus`.
  - Tier-2 acquisitions: Just/Rothkegel 2012, Haberkern 2016/2023, Augustínová 2011, Souček 1933.
  - The AI-reports verification audit.

**Medium-term priorities:**

6. Draft §4.1 once the pilot data are in. Then clone the matrix to L2 (CB art. XI's third mark of the church is the first candidate marker), L3 and L4.
7. Re-source the old-Utraquist positions in the taxonomy from genuinely Utraquist witnesses (decision E).

**Longer-term priorities:**

8. Phases 3, 4, 5 per the schedule above. Ordering and pacing TBD by Michal's other commitments (Algorithmic Psyche series, CePOZiR proceedings, Glatz Jubileum, teaching platforms, mentoring program, Skopje conference paper).

---

## Decision log

Significant decisions about the chapter's scope, approach, or conventions get logged here as they happen.

**v0.1 (workspace creation):**
- Decision: Use a single alphabetical bibliography per the Theologos paper's convention, until/unless Klátik specifies a split-list convention for the TEPALIT monograph.
- Decision: Treat the six AI-generated reports as Tier-3 scaffolding only; conduct a verification audit before any of their claims enter the chapter draft.
- Decision: PAIR_006 enters the chapter as a sub-component of §5, not as a stand-alone section. The Theologos paper handles the focused PAIR_006 argument; the chapter's §5 nests it within the broader *Cithara Sanctorum* reception narrative.
- Decision: The Confessio Bohemica 1575 refutation (against the Calvinist-Eucharistic mis-reading) becomes one of the chapter's substantive contributions, primarily located in §4.1.

**v0.2 (2026-05-09 — audit pass on Deep Research Literature-Gap Report):**
- Event: Phase 1 closed with the production and audit of the Deep Research Literature-Gap Report (`Drafts/DeepResearch_Literature_Gap_Report.md`). Audit identified roughly 20% bibliographic-error rate in the original AI-generated reconnaissance — including two outright author misattributions in the prioritisation top-10 (Crews wrongly cited as Atwood for "Luke of Prague"; Ruščin 2019 wrongly cited as Grešová-Sekelská) and one wrong ISBN (Just/Rothkegel 2012). All errors corrected in place; pre-audit version preserved as `Drafts/DeepResearch_Literature_Gap_Report_PreAudit_Backup.md`. Substantive scholarly findings (CB irenic consensus, Slovak hymnological cluster, Hungarian Csepregi corpus, Saxon hymnological confessionalisation cluster) hold up.
- Decision: Methodological discipline tightened. No citation surfaced by AI-generated reconnaissance enters `Sources/*.md` without an independent verification step against the publisher catalogue, journal index, DOI, or repository entry. The verification step belongs in the source-notes pipeline; reconnaissance reports are Phase 1 orientation material only.
- Decision: Phase 2 immediate-priority list refreshed against the audited Report. Two of the four v0.1 immediate-priority items (Žurek and Chalupský) are already done; David_1999 and Hrejsa_1912 carry forward; eight new items from the audited Report's top-10 are added, split between Tier 1 (immediately accessible) and Tier 2 (acquisition / ILL / collegial coordination required).
- Decision: The CB-1575 Calvinist mis-reading refutation is now strongly supported. The audit confirmed that no peer-reviewed post-2010 anglophone or German-language venue defends the older Calvinist characterisation; its persistence is a phenomenon of tertiary reference works (Britannica, encyclopedia.com, derivative AI synthesis), not of current scholarship. The chapter §4.1 refutation can therefore be framed as one of *reference-work persistence versus scholarly consensus*, not as an ongoing scholarly disagreement — a stronger and more defensible framing.

**v0.3 (2026-05-09 — Phase 2 source-note creation kick-off):**
- Event: First two Tier-1 source notes from the v0.2 priority list documented to the Žurek/Benka quality bar — `Sources/Csepregi_2003.md` (33-pp. *ARG* article on Pentapolitana redating, fully accessed via academia.edu mirror) and `Sources/Hrobon_2011.md` (8-pp. *Word & World* article on the Kralice Bible, open-access via Luther Seminary). Both notes follow the established structure (citation, multi-paragraph summary, key arguments with page numbers, notable quotes with page numbers, *locus*-by-*locus* relevance, cross-references, verification status, notes).
- Event: Six new entries added to `Sources/Source_Index.md` Section V — four surfaced from `Csepregi_2003.md` cross-references (`Suda_2001`, `Kohnle_2001`, `Solyom_1999`, `Schwarz_2000`), two from `Hrobon_2011.md` (`Kyas_1997`, `Rice_2006`).
- Decision: Phase 2 access-discipline tightened. Online accessibility was tested before drafting each source note; items that returned blank or paywalled (Crews 2018 on JSTOR/ResearchGate/Project MUSE; Hrejsa 1912 not in NDK ČR / Archive.org / Google Books) were not drafted as metadata stubs but reclassified to Tier 2, on the principle that a "proper Tier-2 source note" requires the source to have been actually read in-session — not pieced together from secondary citation. The Tier 1 list now reflects this discipline: Crews_2018 and Hrejsa_1912 require institutional access (Comenius JSTOR proxy and ETF UK Praha library / Comenius print or ILL respectively).
- Decision: Souček 1933 (*Theologie výkladů kralické šestidílky*) added to the Tier 2 acquisitions queue as a §4.4 prerequisite. Surfaced from `Hrobon_2011.md` fn. 18, where its conclusion that the Brethren KB notes are "more Calvinist than Lutheran in their theology" is reported flatly and without scrutiny. The chapter cannot accept Souček's reading uncritically — it is structurally identical to the CB-1575 Calvinist mis-reading the chapter is committed to refuting, and may itself be a reception-history artefact that needs independent verification against the original KB notes. The acquisition is a §4.4 prerequisite in the same sense that Just/Rothkegel 2012 is a §4.1 cornerstone prerequisite.
- Pending Michal-side decisions (carried over from session opening, still open): (a) Tier-2 acquisitions strategy across Just/Rothkegel 2012, the two Haberkerns, Augustínová 2011, Leaver 2024 — recommended split is ILL for Just/Rothkegel and Haberkern 2023, purchase for Haberkern 2016 and Leaver 2024, collegial via SNK Martin for Augustínová; (b) Slovak email to Adriana Sekelská requesting her 2016 *Slovenská hudba* article — Claude-drafted version available on confirmation.

---

**v0.4 (2026-06-03 — Halama Ch. 5 documented; §5 caveat created and audit-corrected; Hrejsa elevated; path/ID housekeeping):**
- Event: `Sources/JHalama_2003.md` documented (PARTIAL — Ch. 5 intro pp. 154–158 + concluding "Celková charakteristika" pp. 189–192 only; chapter body and rest of monograph not read). `Sources/Source_Index.md` row bumped 📋 → 📝 (partial) with scope note. Disambiguation (Jindřich ≠ Ota Halama) preserved.
- Event: `Chapter/S5_Chronology_Caveat.md` created, then **audit-corrected the same day** against `GresovaSek_Prispevok` and `taxonomy/hymn_pairs.csv`. Three first-draft errors fixed: (i) the Utraquist **Kolínský 1517** had been mis-filed as a Brethren source — it is CS's largest *melodic* source (p. 6) but Utraquist, so it belongs under the David-corpus framing, not this caveat; (ii) melodic vs textual provenance now distinguished — CS's largest single *textual* source is the **Lutheran Závorkov 1602** (p. 7), so the Brethren textual contribution (Roh 1541, 3rd) is a minority strand; (iii) the Eucharistic application was overstated — PAIR_002 is `CONJECTURED`/`UNVERIFIED`, and Grešová-Sekelská (2021, pp. 8–9) suggests Tranovský *excluded* Brethren Eucharistic content, so the caveat currently has no verified Brethren→CS pair to stand on.
- Decision: §5 chronology caveat adopted as a **framing principle**. The genuinely Brethren sources feeding CS — Kancionál Jana Roha (`KancRoh_1541`, 1541), Šamotulský 1561, Ivančický 1564 — predate the Brethren Calvinisation Halama dates to c. 1600–1607 (`JHalama_2003` pp. 154–155, 190). The transfer boundary is therefore Lutheran ↔ older-Lukán Brethren, relocatable onto Luke's modes-of-being grammar (`Crews_2018` pp. 22–23). Illustration awaits the PAIR_002 resolution (Vajda 1944 pp. 74–84 + Mladějovská 2008 + CS-vs-Ivančický collation).
- Decision: **Hrejsa 1912 elevated** to a §4.1 + §2 co-cornerstone in the Tier-2 acquisitions queue (alongside Just/Rothkegel 2012). It already gates §4.1 drafting (CB-1575 refutation) and is now independently required for the §2 doctrinal-dispute narrative on which Halama leans (Hrejsa cited at `JHalama_2003` pp. 377, 393ff, 401: Mladá Boleslav 1598 / Žeravice 1604 disputes + CB reception). Acquisition route unchanged: Comenius print or ILL via ETF UK Praha.
- Flag (chapter framing): `GresovaSek_Prispevok` pp. 6–7 shows CS's adopted material is predominantly **Lutheran/German** (Závorkov 1602 + German translations the largest single group); the Brethren textual contribution is real but minority. The thesis's "Brethren kancionál → CS" emphasis must be calibrated to scale in §5. Also p. 9 (via Mocko): two "Calvinist errors" slipped Tranovský's Lutheran filter into CS — a §4.1/§5 footnote candidate.
- Housekeeping — short-ID inconsistency (Michal's call): the 1912 *Česká konfesse* carries **two** short IDs — `Hrejsa_CeskaKonf` (Source_Index L97) and `Hrejsa_1912` (this plan + the two new notes). Distinct from the genuine `Hrejsa_LutKalv_1934` (the 1934 ČČH study). **RESOLVED 2026-06-03 (Michal's decision):** standardised on `Hrejsa_1912`; the former `Hrejsa_CeskaKonf` retired and propagated across `Source_Index.md` (defining entry + both cross-references) and `Sources/Hruby_1939.md`. The 1934 study is untouched.
- Housekeeping — paths corrected: Windows user is `Michal Valco`; repo at `C:\Users\Michal Valco\Documents\OneDrive\Documents\GitHub\apvv2026-hymnals\` (note the nested `Documents\OneDrive\Documents`). `CLAUDE.md` grant-admin path prefix fixed and the canonical repo path recorded there. The earlier on-record prefix `C:\Users\valco\OneDrive\Documents\...` was wrong on both username and nesting.

---

**v0.5 (2026-11-30 — scope decisions A–I; Thinking-Layer session in the Claude.ai Project, with Michal present; synced into the repo by Claude Code on branch `planning/2026-11-30-scope-decisions`):**

*Decisions taken by Michal on 2026-11-30, quoted verbatim with translation. The options he was choosing between are quoted in square brackets where his answer refers to them.*

- **A. Time scope.** "zamerajme sa najmä na (a) Jadrom by bolo obdobie 1575–1636. (18. st. len okrajovo)" → The core period is **1575–1636**; the 18th century appears only marginally. The contractual title (16.–18. storočie) stays.
- **B. Structure.** "súhlasím s (b)" [option (b): "Každý locus by končil 'testom recepcie' (jeden až dva páry piesní) a §5 by sa zmenil na krátku syntézu registrovej škály CB → AC → BA → CS."] → Each §4 *locus* ends with a **reception test** (one or two hymn pairs). §5 becomes a **short synthesis** of the register spectrum CB → AC → BA → CS.
- **C. Stöckel.** "Bardejovský katechizmus a Stöckel … chcem ich tam dať. Klátik nech robí svoje veci. ak sa to bude aj prekrývať, nevadí." → The **Bardejov Catechism and Stöckel's *Annotationes*** go into the intra-Lutheran register line. Overlap with Klátik's work is accepted.
- **D. Confessio Bohemica as an axis.** "Áno, vo všetkých loci" → The CB 1575 is read article by article as the **irenic baseline in all four *loci***, not only in §4.1.
- **E. AC 1581 classification.** "súhlasím" [proposal: "vnímať AC 1581 ako lutherský text s pozostatkom a staroutrakvistické pozície doložiť vlastnými utrakvistickými prameňmi"] → AC 1581 is a **Lutheran-aligned witness carrying Utraquist liturgical residue**. Old-Utraquist positions are to be sourced from genuinely Utraquist witnesses.
- **F. Chapter language.** "Angličtina (platí 10. 5.)" → **English**, confirming the 2026-05-10 decision.
- **G. Canonical outline.** "Outline.md v koreni" → The root `../Outline.md` (English, Option B) is **canonical**. `Chapter_Outline.md` (the Slovak port of the v02 annotation) is marked superseded, not deleted.
- **H. CB clarifying sentence in the HE article.** "súhlasím, urobme to" → After verification, one clarifying sentence on CB art. XIII is to be added to the HE article. **Michal makes the edit himself**; the draft wording is recorded in `../Revision_Notes.md`.
- **I. Pressius.** "áno, výborne. skúsme tú agendu získať a spracovať" → Acquire and process Zemek 2006 on Pressius's agenda. Done in the session: `../Sources/Zemek_2006.md`.

*Implementation notes: Claude's proposals and consequences, **not** Michal's decisions.*

- **PAIR_006 placement (consequence of B).** PAIR_006 anchors §4.1(c), the intra-Lutheran line; `hymn_pairs.csv` already assigns it §4.1. This **supersedes the v0.1 decision** "PAIR_006 enters as a sub-component of §5".
- **Option B (May) vs. decision B (today).** In May, Option B *elevated* §5 to an "argumentative pillar". Decision B keeps the directional-reception approach. It *distributes* the reception work into each *locus*, so §5 shrinks to a synthesis. The approach stays; only the placement changes.
- **§5 content (proposal).** The register synthesis; Tranovský's editorial method (per Grešová-Sekelská); a brief 17th–18th-century outlook (follows from A).
- **Register spectrum is multi-dimensional (open: Michal's call).** The CB 1575 has "pravé tělo" (sharper than AC 1581 on that marker) yet is silent on *manducatio impiorum*. "CB → AC → BA → CS" is therefore not a single soft-to-sharp line.
- **Length.** The targets are unchanged: chapter ≈ 8,000–12,000 words; ~12,000–15,000 characters per *locus*.

*Outputs of the Thinking-Layer session (integrated, not redone):*

- `Diagnostic_Matrix_L1_Eucharist_v0.2.md`, renamed from `…_v0.1.md` by Claude Code; its content was already v0.2.
- `../Sources/Verification_CB1575_ArtXI_XIII_XV.md`. Its key results:
  - The Lord's Supper article is art. XV; art. XIII covers the sacraments in general.
  - Art. XIII has judgment language but is silent on *manducatio impiorum*.
  - Art. XV has "pravé tělo".
  - Art. XI names a third mark of the church, a candidate marker for the L2 pilot.
- `../Sources/Zemek_2006.md`. Pressius (Uherský Brod, 1581–86) affirms *manducatio impiorum* explicitly (s. 171, 180); his 1583 church order names the CB 1575 as a doctrinal norm (s. 181–182).
- A Slovak email to Adriana Sekelská, drafted outside the repo; Michal sends.

*Build-layer findings and choices (Claude Code, 2026-11-30). Each is flagged for Michal's review.*

- **Yellow: version number.** This revision is v0.5, not v0.4; see the numbering note in the header.
- **Bardejov Catechism dating corrected from 1556 to 1581.** Raised as a Yellow item; **confirmed by Michal on 2026-11-30** ("Yes, correct"). The matrix's Group B row was then split into the two works.
  - *The two works.* The repo's "Bardejov Catechism (1556)" (Option B text, 2026-05-10) conflated two works:
    - **Stöckel's Latin *Catechesis D. Leonarti Stöckelii pro iuventute Bartphensi composita***, a manuscript dated "Anno 1556, 10. calend. Junii". The colophon was read on f. 55r of Michal's local scans. Michal's own Stöckel article cites it as Debrecen, Tiszántúli Református Egyházkerületi és Kollégiumi Levéltár, R 620/7 (see `../Drafts/Theologos_Style_Guide.md` §3.1).
    - **The Slovak printed *Bardejov Catechism***, i.e. *Katechysmus Dr. Martina Luthera*, printed by Dávid Gutgesell in Bardejov in **1581**. Evidence: the imprint page of the SNK facsimile edition (Martin, 2013; ISBN 978-80-8149-019-4; Michal's local final print mock-up) and a library catalogue record. Ďurovič's "Ako Bardejovský katechizmus modifikoval Luthera" concerns this print.
  - *What changed.* Where the repo said "Bardejov Catechism (1556)", the root outline, `../CLAUDE.md`, the Claude Desktop instructions and this plan now name both works with their own dates.
  - *Consequence.* The 1581 print falls inside the core period (A), the same year as AC 1581. Decision C names the catechism and Stöckel separately, so it is unaffected.
- **Taxonomy (task 6).** `confessional_positions.csv` L1.1 UTRAQUIST NEO: "Art. XIX-XX" → "Art. XV (+ art. XIII)". The rows L1.1, L1.3 and L1.5 UTRAQUIST OLD are marked pending re-sourcing (decision E); nothing was deleted or invented. The wrong article number entered in `e7408da` (2026-03-24), the commit that created the taxonomy; see `../Gotchas.md`.
- **Source Index (task 7).**
  - Added: `Zemek_2006`, `CoenaDomBoh_2006`, `Stockel_Annotationes_1561`, `Stockel_Catechesis_1556`, `BardKat_1581`.
  - Not added, because it could not be verified against a catalogue: Zemek 2003 (*SCetH* 33).
  - The *Coena Dominica Bohemica* chapter page ranges are citation-attested only and carry ⚠.
- **Red, left for Michal:** the M2 / "pravý" reformulation in the HE article; whether the HE article acknowledges Halama's Utraquist-provenance classification of the AC 1581; the optional Pressius comparator footnote; matrix H1 (Stöckel's register); the §5 framing of the multi-dimensional spectrum. No thesis wording and no chapter prose were changed.

**v0.5 addendum (2026-11-30, evening — follow-up to PR #42, branch `planning/2026-11-30-followup`):**

*Approved by Michal on 2026-11-30, as specified in `Chapter/PROMPT_ClaudeCode_FollowUp_PR42_2026-11-30.md`:*
- **`hymn_pairs.csv` `chapter_section`:** PAIR_001 → §4.2(d); PAIR_003 → "§4(d) pool; §5"; PAIR_004 and PAIR_005 stay §5; PAIR_002 and PAIR_006 unchanged. Applied; see `../CHANGELOG.md` [Unreleased].

*Findings (Claude Code; Michal to review):*
- **HE fn. 27 and fn. 38: fixed in a v2 copy as tracked changes.** File: `Drafts/…Final for HE (citation-fixes) v2.docx`; the original is untouched. Evidence is in `Sources/Verification_HE_fn27_fn38.md`.
  - fn. 27: the English quote is **Ep. VII ¶16 (thesis 7)**, Triglotta Latin p. 812 / English p. 813, with SD VII ¶60 as cross-reference. The "Veracissime…" Latin was not verbatim from the edition and is replaced.
  - fn. 38: the article's "duchovně **i** podstatně" is the 1575 text in *Sněmy české* IV (1886), p. 197. Hrejsa 1912 (now located in MZK Kramerius) prints the 1609/10 text "duchovně **a** podstatně" at p. 711.
  - Decision H: the CB art. XIII clarifying sentence is **inserted in the v2 copy as a tracked change** (approved by Michal 2026-11-30), citing *Sněmy české* IV, p. 195, and Hrejsa p. 710 in a new fn. 39. The former fn. 39–41 become 40–42.
- **Bardejov Catechism (1581) on the Supper.** Read from the facsimile pages of the SNK 2013 edition. BK p. 36, ll. 17–21: "Geſt prawé Tielo a prawa Krew Pána naſſeho Gežijſſe Kryſta / nám Křeſtiánům k Gedenij a ku Pitij / pod ſpůſobu Chléb a Wijna / od ſamého Kryſta Pána vſtanowéna". This is Luther's "der wahre Leib und Blut … unter dem Brot und Wein", **with "prawé"**.
  - Worthiness (BK p. 38, ll. 16–28) is faith in "Za wás". It is silent on what the unworthy receive (M1 silent), as in Luther's Small Catechism.
  - Consequence (matrix data issue 5): the omission of "pravé" in AC 1581 is specific to that compilation, not to print as a medium.
- **German model of the AC admonition (Task 3a).** Benka names the AC's models only in general: the preface (fol. A3r) cites the Wittenberg, Brandenburg and Württemberg agendas, with Wittenberg as the base (Benka 2024, pp. 15–16 of the PDF). He does **not** identify the German source of the Lord's Supper admonition (edition pp. 142–143; AC s. 43–45: fol. 24–25). So it stays open whether the absence of "pravé" was inherited from that model or chosen by the compilers.
- ***Coena Dominica Bohemica* contents (Task 3b).** Verified from the scanned table of contents: Just, "Bratrské agendy k večeři Páně", from p. 39; Halama, "Utrakvistické agendy k večeři Páně", from p. 133, the last item in the volume. The label Halama gives the AC 1581 could **not** be seen; it needs the book.
- **HE article: two further critical items found while checking Benka** (`../Revision_Notes.md` rows 7–8):
  - The AC worthy-reception formula is misquoted in the article: "tenť gest hodný Host k stolu Páně" instead of "tent' zůstáwá w Pánu Krystu a Krystus w něm / a wěčně žiw bude".
  - Benka is cited at pp. 78–79 where the PDF in `resources/` has pp. 76–77.
  - Neither is changed in the v2 copy; both are Michal's call. The same two issues ran through `Sources/Benka_2024.md`, `Sources/Verification_PAIR_006.md` and the PAIR_006 data rows. **Those were corrected on 2026-11-30 at Michal's request**, with the Benka PDF as the authority: the quotation and the pages 76–77. A second non-existent Benka quotation ("formulácie ktoré explicitnejšie…") was replaced too. With Michal's approval, the article's v2 copy now has the corrected quotation, translation and Benka pages as tracked changes (body; fn. 20, 21, 25, 26), and the website's Register Shift page is corrected.

---

*This master plan is a living document. Update as the chapter progresses through phases and as decisions accumulate.*
