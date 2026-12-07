# Changelog

All notable changes to this spec are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning follows [SemVer](https://semver.org/).

## [0.1.0] — 2026-12-07

### Added
- `SKILL.md` with mode routing (WRITE vs CHECK), the four locked-in defaults (colon, em dash, table header weight, immovable numbers), and three red lines.
- `workflows/write.md` — writing pipeline, Step 0–8, one completion test per step.
- `workflows/check.md` — five gates (G0 consistency → G5 final), severity levels (blocking / should fix / suggestion), three-block report format.
- `references/structure.md` — abstract in four sentences, introduction in four parts (funnel, gap vs. challenge), related work (group → summarise → critique → bridge), method in three parts (overview + five questions per module + novelty), experiments in twelve items plus six questions, conclusion in five sentences.
- `references/typesetting.md` — glyph conventions (italic for quantities, bold for arrays, upright for names), symbol consistency, figure and table rules, citation checklist, numbers and units.
- `references/language.md` — de-AI-ification with Chinese (H1–H11) and English (E1–E11) tell lists, defensive writing (D1–D4) with a single decision rule, punctuation hard rules.
- `references/delivery.md` — delivery contract, four classes of fact-checking, LaTeX engineering notes, final checklist, conflict-resolution table.
- `examples/before-after.md` — worked abstract example.
- `references/structure.md` appendix — six fusion-specific constraints (define complementarity, testable gap, two related-work tracks, per-task datasets, primary/secondary metrics plus a downstream task, three rules for qualitative figures).
- `assets/header.png` — README hero image.

### Changed
- `references/workflow.md` renamed to `references/delivery.md` to avoid collision with the new `workflows/` directory.

### Decisions recorded
- Body text uses no colon except to introduce a formula.
- Em dash is banned in body text.
- Table headers: bold for best, underline for second best.
- Numbers, formulas, citations and references are never modified.

### Known gaps
- Figure spec (dpi, vector/raster, sub-figures, colour-blind palettes).
- Citation style (IEEE vs GB/T 7714, `et al.` rules, range formatting).
- Fusion-metric selection guide (which of `Q^{AB/F}`, SCD, VIF, SSIM, MI, EN, SD, SF actually discriminate, and which have saturated).
