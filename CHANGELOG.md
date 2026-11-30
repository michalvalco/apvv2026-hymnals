# Changelog

All notable changes to the TEPALIT Digital Companion are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/) and
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- `taxonomy/confessional_positions.csv`, row L1.1 / UTRAQUIST / NEO
  (`reformed_ambiguity`): `source_reference` for the *Confessio Bohemica*
  1575 corrected from "Art. XIX-XX" to **"Art. XV (+ art. XIII)"**. Art. XV
  is the article on the Lord's Supper; art. XIII covers the sacraments in
  general. Read in Czech on 2026-11-30; evidence in
  `Sources/Verification_CB1575_ArtXI_XIII_XV.md`. The wrong number dated
  from the file's creation (`e7408da`, 2026-03-24).

### Changed

- `taxonomy/confessional_positions.csv`, rows L1.1, L1.3 and L1.5 /
  UTRAQUIST / OLD: marked **pending re-sourcing** in `notes`, following the
  2026-11-30 decision that the Agenda Česká 1581 is a Lutheran-aligned
  witness (neo-Utraquist provenance, Utraquist liturgical residue) and
  cannot stand as the witness for old-Utraquist positions. No row was
  deleted and no replacement source was invented. `primary_source_id`
  remains `AgCeska_1581` until a genuinely old-Utraquist witness is
  identified, and `epistemic_status` is unchanged (INTERPRETIVE).
- `taxonomy/confessional_positions.csv`, rows L1.2 and L1.3 / UTRAQUIST /
  NEO: a short note records that `AgCeska_1581` is kept as a neo-Utraquist
  witness under the same decision.
- `taxonomy/confessional_positions.csv`, row L1.1 / UTRAQUIST / OLD:
  `source_reference` reduced to its locator ("Mass rite in Benka ed.
  pp. 131-150"), as `SCHEMA.md` defines the field. The unverified claim
  "elevation and adoration rubrics preserved" was moved, verbatim, into
  `notes`, where it is flagged as unverified.
- `taxonomy/hymn_pairs.csv`, `chapter_section` (approved by Michal
  2026-11-30, following the decision that every chapter locus ends with a
  reception test): `PAIR_001_AY_PANNA` §5 → **§4.2(d)**;
  `PAIR_003_BA_CS_TARGET` §5 → **"§4(d) pool; §5"**. `PAIR_004` and
  `PAIR_005` stay §5; `PAIR_002` and `PAIR_006` (§4.1) are unchanged.

### Fixed (quotations, 2026-11-30)

- `taxonomy/hymnic_evidence.csv`, `AC1581_EUCH_DEFINITION`: `text_snippet`
  corrected. The Agenda Česká worthy-reception formula ends "…tenť
  zůstáwá v Pánu Krystu a Krystus w něm, a wěčně žiw bude" (Benka 2024,
  p. 77; AC s. 45: fol. 25r; edition text p. 143), not "…tenť gest hodný
  Host k stolu Páně", which does not occur in the source. The English
  translation is corrected accordingly, and the `notes` locator is now
  p. 76 (was pp. 78–79).
- `taxonomy/hymnic_evidence.csv`, `BA1585_EUCH_MANDUCATIO`: `text_snippet`
  aligned to Benka's transcription and pages (pp. 70, 76). `notes` no
  longer carries the quotation "formulácie ktoré explicitnejšie smerujú k
  luteránskemu manducatio impiorum", which does not occur in Benka; it
  now quotes his actual remark (p. 76). `incipit` is unchanged.
- `taxonomy/hymn_pairs.csv`, `PAIR_006_AC_BA_EUCHARIST`: Benka locators
  in both arguments corrected to pp. 76–77 / p. 76 (were p. 79 /
  pp. 78–79), checked against the edition PDF's running heads.

## [0.1.0] — 2026-05-07

First public release of the TEPALIT Digital Companion. Tagged as the citable
dataset baseline for the APVV-24-0484 (TEPALIT) grant chapter on the
Lutheranisation thesis.

### Added

#### Data layer (taxonomy/)

- **Four-layer taxonomy** released as versioned CSV files:
  1. `loci_hierarchy.csv` — 4 loci × 5 sub-loci (now 6 under Ecclesiology with
     L2.6 *Communio Sanctorum et Mariologia*); LA / SK / EN.
  2. `confessional_positions.csv` — attested positions per tradition per locus.
  3. `hymnic_evidence.csv` — tagged text fragments with epistemic classification.
  4. `hymn_pairs.csv` — analytical case-study layer (new in this release).
  - Plus `hymnic_functions.csv` (10 function types) and `term_variants.csv`
    (multilingual theological vocabulary).

- **Five seed hymn-pair dossiers + one research-target manifest**, all with three-axis trust classification:
  - `PAIR_001_AY_PANNA` — FACTUAL/DOCUMENTED. Tranovský's documented Marian
    de-Catholicising per Grešová-Sekelská 2021, p. 9. Anchor case.
  - `PAIR_002_PANE_NAS` — INTERPRETIVE/CONJECTURED. Working hypothesis flagged
    as research-target placeholder.
  - `PAIR_003_BA_CS_TARGET` — DEFERRED. Manifest for 34 remaining hymns of
    Vajda 1944's BA→CS list.
  - `PAIR_004_OTCE_NEBESKY` — FACTUAL/DOCUMENTED/**VERIFIED**. Liturgical
    continuity from Bystrická agenda 1585 to CS 1636 per Grešová-Sekelská
    2023, pp. XV–XVI. **Second VERIFIED pair in the dataset** (after
    PAIR_006) — the CS-side text is among the 8 hymns Grešová-Sekelská
    2023 transcribes diplomatically (pp. 1–17), and the BA side is
    covered by Benka 2024. Verification trail: `Sources/Verification_PAIR_004.md`.
  - `PAIR_005_NEYSWETEGSIJ` — FACTUAL/DOCUMENTED. Introit continuity per
    Grešová-Sekelská 2023, pp. XV–XVI; Grešová-Sekelská 2021, p. 6;
    Vajda 1944, pp. 16–21 (BA→CS list).
  - `PAIR_006_AC_BA_EUCHARIST` — FACTUAL/DOCUMENTED/**VERIFIED**. Intra-
    codex Eucharistic stratification: Agenda Česká 1581 (printed, moderate
    register: 'body and blood' without 'true'/'substantial' qualifiers) →
    Bystrická agenda 1585 (manuscript supplement, hard Lutheran *manducatio
    impiorum*: unworthy reception 'unto eternal damnation'). Both bound in
    the same Bratislava Lyceal Library exemplar. Documented with verbatim
    citations in Benka 2024 (pp. 78–79). Strongest §4.1 anchor to date.
    **First VERIFIED pair in the dataset** — verification trail in
    `Sources/Verification_PAIR_006.md`; underlying source notes
    (`Sources/Benka_2024.md`) carry the completed verification checklist
    against the original PDF.

- **New transfer-direction enum**: `LUTHERAN_REGIONAL_CONTINUITY` for
  intra-tradition Hungarian-Lutheran → Slovak-Lutheran continuity (the BA→CS
  channel; complements the cross-confessional Lutheranisation channels).

- **`AgBratska_1585`** added as a separate source register entry
  (previously collapsed under `AgCeska_1581`).

- **`KancKolinsky_1517`** added as a source register entry (previously
  referenced by the dossier but missing from the index).

#### Companion website

- `/hymn-pairs/` — bilingual case-study dossier with three-axis trust badges,
  source ↔ receptor strips, citation chains, real interactive filter bar
  (epistemic / evidentiary / verification / transfer direction), per-pair
  "How to cite this pair" snippet (APA + BibTeX + permalink), JSON-LD
  Dataset structured data, and visible "text pending direct collation"
  indicators on placeholder evidence rows.

- `/sources/` — anchored register for every source ID referenced by the
  data layer; curated bilingual descriptions for the most-used sources;
  links out to the full `Source_Index.md` on GitHub.

- `/synoptikon/` — parallel text viewer with six confessional-comparison
  pairs (Eucharist, Ecclesiology, Soteriology, Scripture & Tradition).

- `/network/` — D3.js intertextual network graph.

- `/timeline/` — interactive chronology of confessional documents,
  hymnals, and liturgical orders (1420–1683).

- `/taxonomy/` — auto-generated landing pages per locus and sub-locus,
  with confessional-position cards and epistemic-status indicators.

#### Engineering

- Build-time validator (`getHymnPairs`) enforces cross-file integrity:
  locus codes must exist in `loci_hierarchy.csv`; evidence text_ids
  must exist in `hymnic_evidence.csv`. Build fails loudly on typos.

- Open Graph + Twitter card meta tags on every page; Dublin Core hints
  (`DC.publisher`, `DC.rights`, `citation_publisher`); canonical URL.

- `CITATION.cff` at repo root — GitHub now displays "Cite this repository"
  with full preferred-citation block, references entry for Grešová-Sekelská
  2021, CC-BY-4.0 licence, and APVV-24-0484 grant identifier.

- `.zenodo.json` — rich Zenodo deposit metadata for automatic archival
  on each tagged release (once Zenodo↔GitHub integration is enabled).

### Documentation

- `taxonomy/SCHEMA.md` — full field definitions and validation rules for
  all five CSV files including the new `hymn_pairs.csv`.
- `taxonomy/README.md` — four-layer architecture description.
- `CLAUDE.md` — project identity, deliverable, methodology, conventions.
- `CHANGELOG.md` — this file.

### Methodology

- **Three-axis trust framework** distinguishes:
  - `epistemic_status` — what kind of claim is this? (FACTUAL / INTERPRETIVE / DEFERRED)
  - `evidentiary_strength` — how strong is the textual evidence? (DOCUMENTED / INFERRED / CONJECTURED)
  - `verification_status` — has the project personally collated primary witnesses?
    (VERIFIED / SECONDARY_ONLY / PRIMARY_PENDING / UNVERIFIED)

- Pairs flagged `CONJECTURED` or `UNVERIFIED` carry a research-target banner;
  never displayed as established fact.

### Acknowledgments

This work was supported by the Slovak Research and Development Agency
under the Contract no. APVV-24-0484.
