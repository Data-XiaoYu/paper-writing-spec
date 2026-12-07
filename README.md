<p align="center">
  <img src="assets/header.png" alt="Paper Writing Spec — two modes, WRITE and CHECK" width="100%">
</p>

<p align="center">
  <img alt="domain" src="https://img.shields.io/badge/domain-multimodal%20image%20fusion-0969da">
  <img alt="pairs" src="https://img.shields.io/badge/pairs-IR%E2%80%93VIS%20%7C%20CT%E2%80%93MRI%20%7C%20PET%E2%80%93MRI%20%7C%20SPECT%E2%80%93MRI-6e7781">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-2da44e">
  <img alt="deps" src="https://img.shields.io/badge/dependencies-none-brightgreen">
</p>

<p align="center"><b>English</b> · <a href="README.zh-CN.md">简体中文</a></p>

---

## What this is

A **writing standard for multimodal image fusion (MMIF) papers**, packaged as a dependency-free skill that an LLM agent can execute.

**Scope.** MMIF fuses two or more imaging modalities of the same scene into a single image. This spec covers the two families that dominate submissions — infrared–visible (IR–VIS) and medical (CT–MRI, PET–MRI, SPECT–MRI) — and the rules transfer to other modality pairs.

MMIF submissions fail for predictable reasons. The gap reads as "fusion quality can still be improved". The complementary information is asserted, never defined. The fused image looks better but the metrics are hand-picked. Fusion quality is reported with six metrics and no downstream task. Reviewers ask the same four questions every time, and most manuscripts have no answer ready.

This repo is the answer sheet. It fixes, in advance:

- what each section must contain, in what order (`references/structure.md`)
- which glyph a symbol gets — italic, bold, or upright (`references/typesetting.md`)
- which phrases must be deleted before submission (`references/language.md`)
- what a delivery looks like, and what gets checked last (`references/delivery.md`)

It is opinionated on purpose. A standard you can argue with is useless.

## Who it is for

- Writing an IR–VIS, CT–MRI, PET–MRI or SPECT–MRI fusion paper
- Revising one after review, and needing to fix structure rather than wording
- Reviewing someone else's fusion manuscript
- Running a group where everyone's drafts should converge to the same shape

## What it is not

- Not a paper generator. It will not invent your method, results, or citations.
- Not a metric toolbox. It tells you which comparisons a reviewer will demand, not how to compute them.
- Not a detection-evasion tool. It removes empty phrasing, not evidence.

---

## The four locked defaults

The rules people argue about most. Decided once, at the top of `SKILL.md`. That table is the single source of truth — change it there, not in your head.

| Topic | Decision |
|---|---|
| **Colon** | Not used in body text. Sole exception: introducing a formula (`as follows:`). Contribution lists keep theirs |
| **Em dash** | Banned in body text (`---` / `——`). Insert an explanation with parentheses, commas, or a new sentence. Ranges use en dash (`3–6`); compounds use hyphen (`single-modality`) |
| **Table header weight** | Best = **bold**, second best = *underline* |
| **Numbers, formulas, citations, references** | Never touched — not one character |

---

## Two modes

The spec runs in two modes, with the same rulebook but different sequences.

| Mode | Enter when | Entry file | Sequence |
|---|---|---|---|
| **WRITE** | No manuscript yet, or rewriting a section | [`workflows/write.md`](workflows/write.md) | claim → abstract → intro → related work → method → experiments → conclusion → numbers → hand over to CHECK |
| **CHECK** | Auditing a draft, language pass, pre-submission, revision | [`workflows/check.md`](workflows/check.md) | G0 consistency → G1 structure → G2 typesetting → G3 language → G4 facts → G5 final gate |

The order matters. Auditing before the structure is settled wastes every language edit; writing while auditing produces contradictions. Gate **G0** is blocking — if the gap, the abstract's problem sentence, the contribution list and the conclusion do not point at the same thing, stop and fix that first.

Every finding in CHECK mode is tagged 🔴 blocking, 🟡 should fix, or 🔵 suggestion.

---

## What is inside

| File | Covers |
|---|---|
| [`SKILL.md`](SKILL.md) | Entry point: mode routing, the four defaults, three red lines, output contract |
| [`workflows/write.md`](workflows/write.md) | Writing pipeline, Step 0–8, one completion test per step |
| [`workflows/check.md`](workflows/check.md) | Five gates, severity levels, three-block report format |
| [`references/structure.md`](references/structure.md) | Abstract in four sentences · Introduction in four parts · Related Work · Method in three parts · Experiments in twelve items · Conclusion in five sentences · MMIF appendix |
| [`references/typesetting.md`](references/typesetting.md) | Math glyphs, symbol consistency, figures and tables, citation checklist, numbers and units |
| [`references/language.md`](references/language.md) | De-AI-ification (Chinese and English tell lists), defensive writing, punctuation hard rules |
| [`references/delivery.md`](references/delivery.md) | Delivery contract, four classes of fact-checking, LaTeX engineering, final checklist, conflict table |
| [`examples/before-after.md`](examples/before-after.md) | A worked IR–VIS abstract rewrite, plus a typesetting illustration |

Reference files are written in Chinese, since the spec was built for a bilingual workflow. Identifiers `A1`–`A6`, `D1`–`D4`, `H1`–`H11`, `E1`–`E11` are stable labels for cross-referencing and carry no other meaning.

---

## Install

### As a DSH skill

```bash
git clone https://github.com/<your-name>/paper-writing-spec.git \
  ~/.dsh/skills/paper-writing-spec
```

Windows:

```powershell
git clone https://github.com/<your-name>/paper-writing-spec.git "$env:USERPROFILE\.dsh\skills\paper-writing-spec"
```

Start a new session. The skill appears as `paper-writing-spec`.
The folder name must stay `paper-writing-spec` to match `name:` in `SKILL.md`.

### As a system prompt (any LLM)

Paste `SKILL.md` as the system prompt and attach the reference files you need.

### As a plain checklist (no LLM)

Print `workflows/check.md` and `references/structure.md`. They work as a manual.

---

## Usage

Describe the task in plain language:

```
Review this abstract against the writing spec.
Write the Introduction for an IR–VIS fusion paper.
Clean the AI tone from Section 3.
Run the pre-submission checklist.
```

Default delivery: **full section in Chinese → full section in English → change log** (what changed, why, before/after). For audit-only requests you get a per-issue table, statistics, and risk notes.

---

## Fusion-specific checks it enforces

These are baked into the section rules, because they are where fusion manuscripts most often slip:

| Area | What gets checked |
|---|---|
| **Complementarity** | "Complementary information" must be *defined* somewhere, not asserted. A gap that reads "fusion quality can still be improved" is rejected |
| **Baselines** | Classic representative methods **plus** strong recent ones. Cherry-picking weak baselines is called out |
| **Datasets** | Train/val/test split stated, and whether it is the official split. Cross-dataset validation expected |
| **Metrics** | Primary metric separated from secondary. Six metrics with no ranking interpretation is treated as incomplete |
| **Downstream** | A fusion result claimed to help detection or segmentation needs the downstream numbers, not just visual appeal |
| **Efficiency** | Parameter count, FLOPs, inference time — with measured conditions, so the numbers are comparable |
| **Failure cases** | At least one, described honestly, with the boundary stated |

---

## Repo structure

```
paper-writing-spec/
├── README.md              # English
├── README.zh-CN.md        # Chinese
├── SKILL.md               # entry: mode routing + defaults + red lines
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── workflows/
│   ├── write.md           # WRITE pipeline, step 0-8
│   └── check.md           # CHECK pipeline, five gates
├── references/
│   ├── structure.md
│   ├── typesetting.md
│   ├── language.md
│   └── delivery.md
├── assets/
│   └── header.png
└── examples/
    └── before-after.md
```

---

## Customize

| You want to change | Edit |
|---|---|
| Mode routing | the mode table at the top of `SKILL.md` |
| The four locked defaults | top table of `SKILL.md` |
| Writing sequence | `workflows/write.md` |
| Audit gates and severity levels | `workflows/check.md` |
| Section skeleton | `references/structure.md` |
| Glyph conventions | `references/typesetting.md` §1 |
| Banned-phrase lists | `references/language.md` §4–5 |
| Delivery format | `references/delivery.md` §1 |
| Fixed symbols for *your* paper | `references/typesetting.md` §1.3 (it is a template) |

The `references/` split exists so you can swap one layer and leave the others alone.

---

## Roadmap

Deliberately left empty rather than filled with guesses:

- **Figure spec** — dpi, vector vs raster, sub-figure numbering `(a)(b)`, colour-blind-safe palettes
- **Citation style** — IEEE vs GB/T 7714, `et al.` rules, `[1]–[3]` range formatting
- **Fusion-metric selection guide** — which of `Q^{AB/F}`, SCD, VIF, SSIM, MI, EN, SD, SF actually discriminate, and which saturate

Pull requests welcome.

---

## Acknowledgements

The de-AI-ification checklist in `references/language.md` was consolidated from two MIT-licensed projects, with rules extracted rather than code copied:

- [sin0317/academic-humanizer](https://github.com/sin0317/academic-humanizer) (MIT)
- [heise3/academic-deai](https://github.com/heise3/academic-deai) (MIT)

---

## License

[MIT](LICENSE).
