<p align="center">
  <img src="assets/header.png" alt="Paper Writing Spec —— 写作与检查两种模式" width="100%">
</p>

<p align="center">
  <img alt="domain" src="https://img.shields.io/badge/domain-multimodal%20image%20fusion-0969da">
  <img alt="pairs" src="https://img.shields.io/badge/pairs-IR%E2%80%93VIS%20%7C%20CT%E2%80%93MRI%20%7C%20PET%E2%80%93MRI%20%7C%20SPECT%E2%80%93MRI-6e7781">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-2da44e">
  <img alt="deps" src="https://img.shields.io/badge/dependencies-none-brightgreen">
</p>

<p align="center"><a href="README.md">English</a> · <b>简体中文</b></p>

---

## 这是什么

一套**面向多模态图像融合（Multimodal Image Fusion, MMIF）论文的写作规范**，打包成无依赖、可被 LLM 直接执行的 skill。

**范围。** MMIF 指把同一场景的两种及以上成像模态合成一张图。本规范覆盖投稿量最大的两类——红外可见光（IR–VIS）与医学（CT–MRI、PET–MRI、SPECT–MRI）——规则同样适用于其他模态对。

图像融合的稿件被拒，原因高度可预测。缺口写成"融合质量仍有提升空间"。互补信息只是断言，从未定义。融合图看起来更好，但指标是挑着报的。六个指标堆上去，却没有一个下游任务。审稿人每次都问那四个问题，而大多数稿件没有准备好答案。

这个仓库就是答案。它预先固定了四件事：

- 每一节必须写什么、按什么顺序（`references/structure.md`）
- 一个符号该用斜体、粗体还是正体（`references/typesetting.md`）
- 投稿前哪些词必须删掉（`references/language.md`）
- 一次交付长什么样、最后检查什么（`references/delivery.md`）

它是有立场的。能随便商量的规范没有用。

## 适合谁

- 正在写 IR–VIS、CT–MRI、PET–MRI、SPECT–MRI 融合论文
- 返修阶段，需要动结构而不是只改措辞
- 审别人的融合稿件
- 带课题组，希望所有人的稿子收敛成同一个形状

## 它不做什么

- 不是论文生成器。不会替你编方法、编结果、编文献。
- 不是指标工具箱。它告诉你审稿人会要哪些对比，不教你算指标。
- 不是绕检测的工具。它删的是空话，不是证据。

---

## 四条已裁决的默认规则

写作时最容易反复争论的地方。一次性定死，放在 `SKILL.md` 顶部。那张表是唯一真源——要改就改表，不要在自己脑子里改。

| 主题 | 决定 |
|---|---|
| **冒号** | 正文不用冒号。唯一例外：引出公式（`as follows:` / `如下：`）。贡献列表保留 |
| **破折号** | 正文禁用 em dash（`---` / `——`）。要插入解释就改括号、逗号或拆句。数值范围用 en dash（`3–6`），复合词用连字符（`single-modality`） |
| **表头字重** | 最优 = **加粗**，次优 = *下划线* |
| **数字、公式、引文、参考文献** | 一字不改、一条不删、一条不加 |

---

## 两种模式

同一套规则，两条流程。

| 模式 | 什么时候用 | 入口文件 | 顺序 |
|---|---|---|---|
| **写作** | 还没有稿子，或要整节重写 | [`workflows/write.md`](workflows/write.md) | claim → 摘要 → 引言 → 相关工作 → 方法 → 实验 → 结论 → 数字回填 → 转检查 |
| **检查** | 审现成稿、语言体检、投稿前把关、返修 | [`workflows/check.md`](workflows/check.md) | G0 一致性 → G1 结构 → G2 排版 → G3 语言 → G4 事实 → G5 终检 |

顺序不能换。结构没定就改语言，等于白改；一边写一边审，必然自相矛盾。**G0 是阻断级**——引言缺口、摘要第 2 句、贡献条目、结论四处对不上，先停下来对齐，别往下走。

检查模式的每条发现都标级别：🔴 阻断 / 🟡 应改 / 🔵 建议。

---

## 包含什么

| 文件 | 内容 |
|---|---|
| [`SKILL.md`](SKILL.md) | 入口：模式判断、四条默认规则、三条红线、交付契约 |
| [`workflows/write.md`](workflows/write.md) | 写作流程 Step 0–8，每步带完成判据 |
| [`workflows/check.md`](workflows/check.md) | 检查流程五道闸门、严重度分级、三块报告格式 |
| [`references/structure.md`](references/structure.md) | 摘要四句 · 引言四部分 · 相关工作 · 方法三部分 · 实验十二条 · 结论五句 · MMIF 补充 |
| [`references/typesetting.md`](references/typesetting.md) | 数学字形、符号一致性、图表、引用检查、数字与单位 |
| [`references/language.md`](references/language.md) | 去 AI 味（中英清单）、防御性写作、标点硬规则 |
| [`references/delivery.md`](references/delivery.md) | 交付三件套、事实核查、LaTeX 工程、终检清单、冲突裁决 |
| [`examples/before-after.md`](examples/before-after.md) | 实例：一段 IR–VIS 摘要改写 + 字形示意 |

四份 reference 用中文写（本规范面向中英双语写作流程）。`A1`–`A6`、`D1`–`D4`、`H1`–`H11`、`E1`–`E11` 是稳定编号，只用于交叉引用，本身没有含义。

---

## 安装

### 作为 DSH skill

```bash
git clone https://github.com/<your-name>/paper-writing-spec.git \
  ~/.dsh/skills/paper-writing-spec
```

Windows：

```powershell
git clone https://github.com/<your-name>/paper-writing-spec.git "$env:USERPROFILE\.dsh\skills\paper-writing-spec"
```

重开一个会话，技能以 `paper-writing-spec` 出现。
文件夹名必须保持 `paper-writing-spec`，与 `SKILL.md` 里的 `name:` 一致。

### 作为系统提示词（任意 LLM）

把 `SKILL.md` 贴成系统提示词，按需附上 reference。

### 作为纯手册（不用 LLM）

打印 `workflows/check.md` 和 `references/structure.md`，单独当手册也成立。

---

## 用法

直接说人话：

```
按写作规范检查这段摘要。
用 paper-writing-spec 帮我写 IR–VIS 融合论文的引言。
第 3 节过一遍语言体检。
投稿前终检。
```

默认交付：**整节中文 → 整节英文 → 改动三件套**（改了什么 / 为什么改 / 改前改后）。只要检查不要改写时，给"逐条修改表 + 统计 + 风险提示"。

---

## 针对融合论文的固定检查项

这些写进了章节规则里，因为融合稿件最容易在这几处翻车：

| 方面 | 检查什么 |
|---|---|
| **互补性** | "互补信息"必须在某处被**定义**过，不能只是断言。缺口写成"融合质量仍有提升空间"一律打回 |
| **基线** | 经典代表方法 **+** 近两年强方法。专挑软柿子会被点名 |
| **数据集** | 写清 train/val/test 划分、是否官方划分；跨数据集验证是期望项 |
| **指标** | 主指标与辅助指标分开。只堆六个指标、不解释名次，视为不完整 |
| **下游任务** | 声称对检测/分割有帮助，就要给下游数字，不能只有视觉更好看 |
| **效率** | 参数量、FLOPs、推理时间，且注明测量条件，否则数字不可比 |
| **失败案例** | 至少一个，诚实描述，并说明边界在哪 |

---

## 仓库结构

```
paper-writing-spec/
├── README.md              # 英文
├── README.zh-CN.md        # 中文
├── SKILL.md               # 入口：模式判断 + 规则 + 红线
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── workflows/
│   ├── write.md           # 写作流程 Step 0–8
│   └── check.md           # 检查流程五道闸门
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

## 怎么改

| 想改什么 | 改哪 |
|---|---|
| 模式判断 | `SKILL.md` 顶部模式表 |
| 那四条已裁决规则 | `SKILL.md` 顶部表格 |
| 写作顺序 | `workflows/write.md` |
| 检查闸门与严重度 | `workflows/check.md` |
| 章节骨架 | `references/structure.md` |
| 数学字形约定 | `references/typesetting.md` §1 |
| AI 腔禁用词表 | `references/language.md` §4–5 |
| 交付格式 | `references/delivery.md` §1 |
| 你自己论文的固定符号 | `references/typesetting.md` §1.3（那里是模板） |

规则拆成四份 reference、流程拆成两份 workflow，就是为了让你只换一层、不动其他。

---

## 路线图

宁可留空，也不瞎填：

- **图表规范**：dpi、矢量 vs 位图、子图编号 `(a)(b)`、色盲友好配色
- **引用格式细则**：IEEE vs GB/T 7714、`et al.` 规则、`[1]–[3]` 区间写法
- **融合指标选用指南**：`Q^{AB/F}`、SCD、VIF、SSIM、MI、EN、SD、SF 中哪些真正有区分度、哪些已经饱和

欢迎 PR。

---

## 致谢

`references/language.md` 的去 AI 味清单整理自两个 MIT 协议项目，只取规则、不复制代码：

- [sin0317/academic-humanizer](https://github.com/sin0317/academic-humanizer)（MIT）
- [heise3/academic-deai](https://github.com/heise3/academic-deai)（MIT）

---

## 协议

[MIT](LICENSE)。
