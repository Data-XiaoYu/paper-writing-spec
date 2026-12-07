---
name: paper-writing-spec
description: Apply a fixed, opinionated academic paper writing standard for multimodal image fusion (MMIF) papers. Two modes - WRITE (draft a section from scratch) and CHECK (audit an existing manuscript through five gates) - covering section structure, math typesetting, de-AI-ification, defensive writing, figure layout, and a delivery workflow. Use whenever drafting, revising, or auditing an MMIF paper (infrared-visible or medical CT/PET/SPECT-MRI).
whenToUse: 当用户要写论文、改论文、整节重写、检查论文某一段、做语言体检、去 AI 味、排版公式图表、返修或投稿前终检时。先判断"写作"还是"检查"，再走对应流程。
---

# Paper Writing Spec

A fixed set of writing decisions for multimodal image fusion (MMIF) papers. Not advice — a contract. Do not re-litigate the defaults; execute them.

## Start here: which mode?

| The task | Go to |
|---|---|
| Drafting from scratch, rewriting a section, building a skeleton | [`workflows/write.md`](workflows/write.md) |
| Auditing an existing draft, language pass, pre-submission check, revision | [`workflows/check.md`](workflows/check.md) |
| Not sure | Manuscript exists → **CHECK**. No manuscript → **WRITE** |

The two modes share the same rulebook but run different sequences. Do not mix them: writing while auditing produces contradictions, and auditing before the structure is settled wastes every language edit.

```
WRITE:  定 claim → 摘要 → 引言 → 相关工作 → 方法 → 实验 → 结论 → 数字回填 → 转 CHECK
CHECK:  G0 一致性 → G1 结构 → G2 排版 → G3 语言 → G4 事实 → G5 终检
```

## Scope

- English manuscripts (AAAI / Elsevier style) and Chinese manuscripts (journal submission)
- Multimodal image fusion (MMIF): infrared–visible and medical CT/PET/SPECT–MRI; rules otherwise field-agnostic
- Install and repository notes: see `README.md`

## The four locked-in defaults

Decided once. If your venue disagrees, edit this table — **it is the single source of truth**.

| Topic | Decision | Note |
|---|---|---|
| **Colon** | No colon in body text | Sole exception: introducing a formula (`as follows:`). Contribution lists keep theirs |
| **Em dash** | Banned in body text (`---` / `——`) | Use parentheses, commas, or a new sentence. Ranges use en dash (`3–6`); compounds use hyphen (`single-modality`) |
| **Table header weight** | Best = **bold**, second best = *underline* | Header row uniformly bold; symbols and arrows share the weight |
| **Numbers, formulas, citations, references** | Never touched | Not one character changed, added, or removed |

## Rulebook

| File | Covers | Used by |
|---|---|---|
| [`workflows/write.md`](workflows/write.md) | Writing pipeline, Step 0–8, with a completion test per step | WRITE |
| [`workflows/check.md`](workflows/check.md) | Five gates, severity levels, three-block report | CHECK |
| [`references/structure.md`](references/structure.md) | A1 abstract / A2 introduction / A3 related work / A4 method / A5 experiments / A6 conclusion + MMIF appendix | both |
| [`references/typesetting.md`](references/typesetting.md) | Glyphs, symbol consistency, figures/tables, citations, numbers and units | both |
| [`references/language.md`](references/language.md) | Iron rules, D1–D4 defensive writing, H1–H11 and E1–E11 AI-tone lists, punctuation | CHECK (and WRITE's last pass) |
| [`references/delivery.md`](references/delivery.md) | Delivery contract, four fact-checks, LaTeX engineering, final checklist, conflict table | both |
| [`examples/before-after.md`](examples/before-after.md) | Worked abstract rewrite + typesetting illustration | when the rules feel abstract |

## Three red lines

1. **Numbers, formulas, figure/table numbers, citations, references**: not one character changed, one entry added, one entry removed.
2. **Structural parity**: five paragraphs stay five, three contributions stay three.
3. **No fabricated facts**: `large improvement` may become `improves by 3–6 points (Table 2)`; no invented data, experiments, or references.

Break any of these and the correct action is to not edit at all.

## Output contract

**WRITE mode**: full section in Chinese → full section in English → change log.

**CHECK mode**: per-issue table (with severity) → statistics → risk notes. If the author only wants a list, do not edit the manuscript.

## Invariant to check on every edit

> Introduction §3 gap ≡ abstract sentence 2 ≡ contribution list ≡ conclusion "what was solved"

If these four drift apart, a reviewer will find it. Check this before anything else — in CHECK mode it is gate G0, and it is blocking.
