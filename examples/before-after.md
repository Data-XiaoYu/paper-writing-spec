# Worked example — abstract

> Illustrative only. Bracketed numbers are placeholders; no real experiment is claimed here.

---

## Before

> In recent years, infrared and visible image fusion has attracted extensive attention due to its wide applications — from surveillance to autonomous driving. Although many deep learning based methods have been proposed, they still suffer from some limitations. To address these issues, we propose a novel framework that integrates a multi-scale encoder with a cross-modal attention module. Extensive experiments demonstrate the superiority of our method, which paves the way for downstream tasks.

## What hits

| # | Fragment | Rule | Why |
|---|---|---|---|
| 1 | `In recent years, ... has attracted extensive attention` | E6 formulaic opener + E4 empty intensifier | Says nothing; the reader learns no structure |
| 2 | `— from surveillance to autonomous driving` | E1 em dash | Banned in body text |
| 3 | `they still suffer from some limitations` | D3 vague disclaimer | No testable gap |
| 4 | `a novel framework` | E5 novelty padding | `novel` carries no information |
| 5 | `Extensive experiments demonstrate the superiority` | E4 + E2 over-strong verb | No dataset, no number, no baseline |
| 6 | `which paves the way for downstream tasks` | E3 significance inflation | No specific failure mode solved |
| 7 | no number anywhere | A1 rule 2 | Sentence 3 must carry the evidence |

---

## After

> Infrared and visible image fusion merges thermal saliency with textural detail into one image for downstream perception. Existing methods estimate modality weights from global statistics, which fails when a scene contains both an extended hot background and small cool targets, so the target is diluted in the fused output. We condition the weighting on local thermal contrast rather than global statistics, and on TNO and M3FD this improves [metric] by [x] over [strongest baseline] (Table 2). The result indicates that modality weighting, not feature capacity, is the bottleneck on high-contrast scenes, which lets a single trained model cover both day and night scenes without retraining.

## Why it now passes

| Sentence | Role (A1) | Check |
|---|---|---|
| 1 | Domain and background | Locates the sub-field in one clause |
| 2 | Unresolved problem | Testable: extended hot background + small cool target |
| 3 | Method and result | Mechanism (local thermal contrast) locks onto the problem in 2; number carries baseline and dataset |
| 4 | Value | Separates the theoretical claim (weighting is the bottleneck) from the practical one (no per-scene retraining) |

Sentence 2 ↔ sentence 3 coupling: the stated failure mode is *global statistics*, and the method is exactly *local contrast*. No other change would close that gap.

---

## Typesetting illustration

The same paragraph, with glyph conventions applied (`references/typesetting.md` §1).

```latex
Given the source pair $\mathbf{X}^{a},\mathbf{X}^{b}\in\mathbb{R}^{H\times W\times C}$,
the gain field is
\begin{equation}
g_{m}=\operatorname{softmax}\!\left(\lambda_{\mathrm{g}}\,\mathbf{W}_{m}\,\mathbf{f}_{m}\right),
\qquad m\in\{a,b\},
\tag{1}
\end{equation}
where $\mathbf{f}_{m}$ is the modality feature, $\mathbf{W}_{m}$ a learnable projection,
$\lambda_{\mathrm{g}}$ the temperature, and the index $m$ runs over the two modalities.
```

| Element | Shape | Rendered |
|---|---|---|
| Image / tensor | bold upright | $\mathbf{X}^{a}$ |
| Learnable matrix | bold upright | $\mathbf{W}_{m}$ |
| Scalar temperature | italic + upright subscript | $\lambda_{\mathrm{g}}$ |
| Operator | upright | $\operatorname{softmax}$, $\max$ |
| Index | italic | $m$ |
| Space | blackboard | $\mathbb{R}^{H\times W\times C}$ |

Note that $g_{m}$ is a scalar field, so it stays italic, while $\mathbf{f}_{m}$ is a feature map, so it is bold. The subscript `g` in $\lambda_{\mathrm{g}}$ is descriptive (gain), therefore upright, whereas the subscript $m$ is an index, therefore italic.
