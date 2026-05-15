# Changelog

All notable changes to the `notaire-be` skill are documented here.
The format is loosely based on [Keep a Changelog](https://keepachangelog.com/);
this project uses date-based semantic-ish versioning.

## [1.0.0] — 2026-05-15

First public release. The skill was put through an independent audit: every finding of
a prior review was re-verified against the actual files (not accepted on trust), a
completeness sweep added missed findings, and the result was functionally tested by a
real skill invocation. Full write-up in [`docs/audit-2026-05.md`](docs/audit-2026-05.md).

### Fixed — structure & packaging

- **Reference routing / package layout.** The reference files are now correctly placed
  in a `references/` subdirectory and `SKILL.md` routes to `references/<name>.md`,
  matching the standard Claude-skill package layout (`notaire-be/SKILL.md` +
  `notaire-be/references/*`). A prior review had flagged "broken paths"; ground truth
  showed the routing was right but the files had been flattened in the working copy —
  the subdirectory is restored here.
- **Skill name / folder mismatch.** Frontmatter `name:` aligned to `notaire-be`
  (was `notary-be`); in-document heading updated to match.

### Changed — triggering & scope

- **Trigger tightened.** Removed `précompte` and `plus-value` from the trigger surface
  (annual property tax / capital-gains income tax — not notarial; caused false
  positives). Added an explicit **Belgium-only** boundary and a "**Ne pas utiliser
  quand**" exclusion (non-Belgian notary FR/LU; pure tax without a notarial act).
  Shortened the over-long one-sentence description.
- **Language scope documented.** Stated explicitly that assistance and reference
  content are **French**; added Dutch trigger keywords (notaris, registratierechten,
  schenking, erfenis, huwelijkscontract…) so Flemish-context questions still route,
  with the answer remaining in French.

### Changed — content hygiene

- **De-duplication.** The verbatim "freshness" header repeated identically across the
  six reference files was collapsed to a one-line dated stamp; the watch-list of
  pending reforms was centralised once in `SKILL.md` ("Principe de prudence").
- **Fee content consolidated.** `frais-notaire.md` is now the single canonical source
  for fee mechanics; `immobilier.md` keeps a short purchase-context summary plus a
  pointer, removing a substantive duplication that risked drift.
- Minor copy-edit in `societes-csa.md` (garbled clause on the CSA text).

### Removed

- Internal draft/audit working files (`_DRAFT_NOTES.md`, `ASSESSMENT.md`) excluded from
  the package; the audit summary is published as `docs/audit-2026-05.md` instead.

### Packaging

- Single, correct package layout (`notaire-be/SKILL.md` + `notaire-be/references/`),
  installed to `~/.claude/skills/notaire-be/` and shipped as a release zip for the
  claude.ai Capabilities upload.
