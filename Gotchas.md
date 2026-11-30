# Gotchas — APVV TEPALIT chapter project

Process lessons collected during the project. Each entry: what went wrong, why, and how to avoid it. Add new entries at the top with a date.

---

## 2026-11-30 — Search the repo's own status notes and sources before proposing a structure or a hypothesis

**What happened.** In the 2026-11-30 Thinking-Layer session, two Claude errors came from **incomplete repo context**, the same family as the 2026-05-10 entry below:

- **Version 1 of the Claude Code prompt** assumed the chapter was in Slovak and that `CHANGELOG.md` was a general project changelog. The chapter has been English since 2026-05-10 (`Project_Overview.md`, `CLAUDE.md`). `CHANGELOG.md` tracks only the Digital Companion dataset (Keep a Changelog / SemVer). Version 2 of the prompt was rewritten after a check against the repo.
- **Diagnostic Matrix v0.1** proposed a "soft Melanchthonian" hypothesis for Stöckel. That contradicts Daniel 2011, which was already in `resources/` and summarised in `Project_Overview.md` (2026-05-10 evening update). Matrix v0.2 corrected it.

Two older errors of the same kind surfaced during the Claude Code sync the same day:

- **The wrong CB article number** ("Art. XIX-XX" instead of art. XV + XIII) in `taxonomy/confessional_positions.csv`. It entered with the commit that created the taxonomy (`e7408da`, 2026-03-24). That commit carries no co-author line, but `taxonomy/README.md` credits Claude as design partner, so the error is most likely Claude-generated. It stood unchecked against the Czech text for eight months.
- **"Bardejov Catechism (1556)"** in `CLAUDE.md`, `Outline.md` and `Project_Overview.md`. It entered with the Option B pivot (`ae78f7d`, Co-Authored-By Claude, and `7ef23a9`, 2026-05-10). It conflated Stöckel's Latin *Catechesis* (MS, 1556) with the Slovak printed Bardejov Catechism (Gutgesell, 1581), although the repo already held both facts: `Drafts/Theologos_Style_Guide.md` §3.1 cites the 1556 *Catechesis* manuscript from Michal's own article, and `resources/literature-search-2026-03-24.md` names "the Bardejov Catechism (1581)". Michal confirmed the correction on 2026-11-30.

**Why this matters.** A structure or hypothesis built on a wrong premise looks finished, gets copied into instruction files, and then propagates. The 1556 date reached three planning files and a prompt in a single session. In every case the correct fact was already in the repo; it simply wasn't searched.

**How to avoid.**
1. Before proposing a structure, a hypothesis, or a date, grep the repo's own status notes (`Project_Overview.md` status updates, `Chapter/Chapter_Master_Plan.md` log, `Revision_Notes.md`) and its sources (`Sources/`, `resources/*.md`, `Drafts/` style guides) for the key terms.
2. Treat dates and article numbers in instruction files (`CLAUDE.md`, prompts) as claims to check, not as ground truth. They are often the *least* verified text in the repo, because they were written fast during pivots.
3. When a work is named by place ("Bardejov Catechism") rather than by title, confirm which work is meant, and its date, from the item or a catalogue before copying the date forward.

**Where this lesson lives.** This file (project-permanent). Decision log: `Chapter/Chapter_Master_Plan.md` v0.5.

---

## 2026-05-10 — Verify survey-agent "corrections" repo-wide before applying

**What happened.** The Tier 1 Holeton survey (research-scout agent) confidently claimed that the `Haberkern_2023` entry in `Sources/Source_Index.md` was mis-dated and should be renamed `Haberkern_2016` — citing *Patron Saint and Prophet* (Oxford UP, 2016, ISBN 9780190280734) as the actual book. The rename was applied. Then a repo-wide `Grep` for `Haberkern_2023` revealed two further references:

- `Chapter/Chapter_Master_Plan.md` lines 86–87 already distinguishes two distinct Haberkern works: `Haberkern_2016.md` (= *Patron Saint and Prophet*, OUP) AND `Haberkern_2023.md` (= R&RR 25/2–3 article on the Confessio Bohemica's "archaeology").
- `taxonomy/confessional_positions.csv` row L1.1 cites Haberkern_2023 specifically for the Confessio Bohemica's strategic ambiguity — which matches the 2023 article's subject, not the 2016 monograph (which is on Hus reception).

The survey's "correction" was a confident factual claim made on incomplete repo context. The agent had been given Source_Index.md and the four exemplar source notes, but not Chapter_Master_Plan.md or the taxonomy CSV. The rename was reverted; the entry was clarified rather than renamed.

**Why this matters.** Survey agents (research-scout, citation-auditor, any external-vs-internal reconciliation agent) only know what their prompt told them about the repo. They can produce confident factual claims that contradict repo state the agent never saw. Renames and "doesn't exist" assertions are especially dangerous — a single propagation pass can rename a real entry into a phantom or delete a working reference.

**How to avoid.**
1. Treat **renames** and **factual corrections** as separate, higher-stakes categories than ordinary new-entry triage.
2. Before applying any rename or "this is mis-dated/wrong" correction from a survey, run a repo-wide `Grep` for the identifier. Check `Chapter/`, `taxonomy/`, `Drafts/`, `website/`, and `admin/`, not just `Sources/`.
3. If existing repo references consistently match the original (uncorrected) reading, the survey is probably working with incomplete repo context. Either verify the survey's claim against an external authority (publisher catalogue, WorldCat, ISBN lookup) before applying, or keep the original identifier and flag the survey's claim for human review.
4. New-entry additions don't need this safeguard — they're purely additive. Only existing-ID modifications and non-existence assertions need it.
5. The audit pass before integrating a survey into Source_Index.md should explicitly check: (a) renames against repo state, (b) "phantom" references against actual repo state, (c) external URLs against actual resolution.

**Where this lesson lives.**
- This file (`Gotchas.md`) — project-permanent.
- `~/.claude/projects/.../memory/feedback_survey_corrections.md` — Claude's persistent memory.
