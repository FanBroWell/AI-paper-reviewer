<div align="center">

<img src="assets/banner.png" alt="AI-paper-reviewer" width="100%" />

# 🔍 AI-paper-reviewer

**在 reviewer 发现问题之前，先自己发现。**

面向 NeurIPS、ICML、ICLR、AAAI、KDD 等顶会投稿场景的严格论文自审 prompt 工具箱。它帮助你在投稿前检查逻辑、claim、实验、引用、双盲匿名、可复现性和 rebuttal 风险。

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Made for Research](https://img.shields.io/badge/made%20for-academic%20research-orange.svg)](#)

🇨🇳 中文 · [🇬🇧 English](README_EN.md)

</div>

---

> 很多拒稿痛点并不是一个致命错误,而是一串本来可以提前修掉的问题:claim 过强、定位不清、数字不一致、引用缺失、写作含糊、双盲泄露。

## 它帮你提前抓什么

- 证据支撑不了的过强 claim
- reviewer 容易挑战的 `significant`、`novel`、`state-of-the-art`
- 引用缺口、相关工作定位不足、疑似幻觉引用
- Abstract / Table / Figure 里的数字不一致
- 投稿前的 reproducibility checklist 风险
- 正文、链接、metadata、acknowledgments 里的双盲泄露
- 本可以在 rebuttal 前就修掉的问题

## 这个项目是什么

AI-paper-reviewer 是一组可直接复制到 Claude / ChatGPT / Gemini / Codex 的 paper review prompts。它综合 **NeurIPS / ICML / ICLR / AAAI / KDD 多届顶会 reviewer guidelines、OpenReview 公开讨论以及作者本人的投稿与 rebuttal 经验**,整理成一套可复用的投稿前自审流程。

它不是帮你“包装”论文,而是帮你用 reviewer 的视角提前发现论文中最容易被扣分的地方。

---

## 🚀 快速开始

**无需安装、无需配置环境。** 你只需要一个可用的 AI 对话工具（Claude / ChatGPT / Gemini / Codex）。

1. 打开 [**单段精细审查 Prompt →**](prompts/02_paragraph_audit.md)，复制文件中完整的 Prompt 代码块。
2. 粘贴到 AI 对话框并发送，等待助手确认已准备好。
3. 粘贴一个去标识化的论文段落（纯文本或 LaTeX），获得分级问题、证据需求和改写建议。

还没有论文？直接用下面的示例句子试一次。AI 的具体输出取决于模型、输入和提供的证据。

### 👀 看看审查效果

**输入（虚构演示）：**

> We are the first to propose a model that significantly outperforms all existing methods.

**可能的审查反馈（节选示意）：**

| 级别 | 问题 | 建议 |
|---|---|---|
| 🟠 Major | `the first` 缺乏新颖性证据 | 核查最相关的已有研究 |
| 🟠 Major | `significantly` 没有提供统计支持 | 补充合适的统计检验或移除显著性主张 |
| 🟠 Major | `all existing methods` 比较范围过广 | 将主张限定在实际比较过的 baseline |

**建议改写（未提供实验结果时）：**

> We propose a model and evaluate its performance against existing methods.

改写应保留已有证据，而不是虚构实验数值或引用。完整审查还会覆盖其他维度及修改优先级。

### 选择你的审查任务

| 我想做什么 | 推荐入口 |
|---|---|
| 日常修改一个段落 | [02 · Paragraph Audit](prompts/02_paragraph_audit.md) ⭐ |
| 投稿前审查整篇论文 | [01 · Full Paper Audit](prompts/01_full_paper_audit.md) |
| 核查实验及表格数字 | [06 · Experiments Check](prompts/06_experiments_check.md) |
| 检查双盲匿名 | [08 · Double-Blind Check](prompts/08_double_blind_check.md) |
| 准备 rebuttal | [12 · Reviewer Response](prompts/12_reviewer_response.md) |
| 用完整审查工作流 | [00 · Master Workflow](prompts/00_master_workflow.md) |

English users can use [`README_EN.md`](README_EN.md) and the matching English prompts in [`prompts_en/`](prompts_en/).

> **使用边界：** 这是审稿 Prompt 工具箱，不是独立自动审稿软件。AI 只能审查其实际获得的内容，无法保证发现所有问题，也不能保证录用。不要在未经授权的 AI 服务中提交未公开的论文、审稿材料或敏感信息；使用前核对目标会议政策及服务的数据处理设置。

---

## ✨ 核心特色

- 🎯 **10 维度审查框架** — 逻辑 / 实证 / 写作 / 引用 / 数学符号 / 双盲 / 格式 / 语言 / 结构 / 红旗
- 🚨 **4 级红旗体系** — 🔴 Critical / 🟠 Major / 🟡 Minor / 🟢 Pass,**优先级清晰**
- 📊 **段落级精细审查** — 10 维度评估 + 逐句改写建议
- 🔁 **全局问题追踪** — `redefine` 类 claim、`state-of-the-art` 频次、符号一致性（基于当前会话可访问的内容）
- 🤝 **会议规范适配** — 根据目标会议实际指南与格式要求进行检查
- 📋 **可复现性 checklist 助手** — 基于 21 项参考模板或目标会议最新问卷，逐项核对证据
- 🛡️ **双盲合规扫描** — 检查已提供材料中的身份线索；文件 metadata 须在可访问时检查

---

## 📑 目录

### Part I: 核心审稿工作流

| 文件 | 用途 | 使用场景 |
|---|---|---|
| [`00_master_workflow.md`](prompts/00_master_workflow.md) | 完整 10 维度审稿工作流 | **主入口** |
| [`01_full_paper_audit.md`](prompts/01_full_paper_audit.md) | 整篇 paper 审查 | 大 milestone 用 |
| [`02_paragraph_audit.md`](prompts/02_paragraph_audit.md) ⭐ | 单段精细审查 + 全局追踪 | **最高频** |

### Part II: 章节专项

| 文件 | 用途 |
|---|---|
| [`03_abstract_polish.md`](prompts/03_abstract_polish.md) | Abstract 专项审查 |
| [`04_intro_polish.md`](prompts/04_intro_polish.md) | Introduction 专项(砍 cite + 去 puffery) |
| [`05_method_polish.md`](prompts/05_method_polish.md) | Methodology 专项(符号 + 算法描述) |
| [`06_experiments_check.md`](prompts/06_experiments_check.md) | Experiments + Table 数字一致性 |
| [`07_conclusion_polish.md`](prompts/07_conclusion_polish.md) | Conclusion 专项(去 marketing tone) |

### Part III: 专项 Check

| 文件 | 用途 |
|---|---|
| [`08_double_blind_check.md`](prompts/08_double_blind_check.md) | 🛡️ 双盲合规扫描(姓名 / 路径 / metadata) |
| [`09_citation_ieee_format.md`](prompts/09_citation_ieee_format.md) | BibTeX → IEEE bibitem 转换 |
| [`10_math_notation_check.md`](prompts/10_math_notation_check.md) | τ / θ / σ / ρ 符号一致性 |
| [`11_anti_AI_smell.md`](prompts/11_anti_AI_smell.md) | 去 "AI 味"(机翻痕迹 / 模板腔) |

### Part IV: 投稿前后

| 文件 | 用途 |
|---|---|
| [`12_reviewer_response.md`](prompts/12_reviewer_response.md) | Rebuttal / Response to reviewer 起草 |
| [`13_repro_checklist.md`](prompts/13_repro_checklist.md) | 可复现性证据检查（参考模板） |

### Part V: 红旗速查

| 文件 | 用途 |
|---|---|
| [`14_reviewer_red_flags.md`](prompts/14_reviewer_red_flags.md) | 顶会 reviewer 红旗速查表(随时翻) |

---

## 📊 演示案例

以下均为虚构的教学示例，不代表真实论文结果或项目性能测试。

- [Abstract 改前 / 改后](examples/case_01_abstract_before_after.md) — 识别过强主张、补证据并进行有依据的改写。
- [Methodology 符号一致性](examples/case_02_method_audit.md) — 诊断符号冲突，区分符号修复和需要作者确认的方法调整。

---

## 🎓 10 维度审查框架

| 维度 | 核心问题 |
|---|---|
| **[A] 逻辑 & 论证** | 前提 → 结论是否成立?反例考虑了吗? |
| **[B] 实证严谨性** | 数字 cross-table 一致?baseline 公平?`significantly` 有 p-value? |
| **[C] 写作质量** | 指代歧义?被动语态滥用?时态一致? |
| **[D] 引用 & 归属** | 事实性 claim 有 evidence 或 cite?自引用第三人称? |
| **[E] 数学符号** | 同一符号在不同位置代表不同含义? |
| **[F] 双盲匿名性** | "we" 之外的身份暗示?可访问的 metadata 已检查? |
| **[G] 格式 / IEEE** | citation 标题 sentence case?表格小数点对齐? |
| **[H] 语言纯净度** | 中文字符 / emoji / 双语并置残留? |
| **[I] 结构 & 衔接** | topic sentence?transition?Figure / Table 在 ref 后被解读? |
| **[J] Reviewer 红旗** | `we are the first` / `no matter how complex` / `obviously` 等危险词? |

详见 [`docs/10_dimensions_explained.md`](docs/10_dimensions_explained.md)。

---

## 🚨 4 级红旗体系

| 等级 | 含义 | 处理 |
|---|---|---|
| 🔴 **Critical** | 已确认的有效性或投稿合规重大风险 | **投稿前必须解决** |
| 🟠 **Major** | 基于现有证据的实质性问题 | **强烈建议改** |
| 🟡 **Minor** | reviewer 提 minor comment | **力推改** |
| 🟢 **Pass** | 已检查材料中未发现问题 | — |

详见 [`docs/severity_tiers.md`](docs/severity_tiers.md)。

严重程度代表修复优先级，而非录用预测。材料不足时标注 **未检查 / 待补证据**，不要直接判 Pass。

---

## 📚 支持文档

- [`docs/10_dimensions_explained.md`](docs/10_dimensions_explained.md) — 10 维度框架详解
- [`docs/severity_tiers.md`](docs/severity_tiers.md) — 4 级红旗体系详解
- [`docs/usage_guide.md`](docs/usage_guide.md) — 进阶使用指南(跨段对照 / token 优化 / 自动化 pipeline 等)

---

## 🌟 Star History

[![Star History Chart](assets/star-history.svg)](https://github.com/FanBroWell/AI-paper-reviewer/stargazers)

[![GitHub Stars](https://img.shields.io/github/stars/FanBroWell/AI-paper-reviewer?style=for-the-badge&logo=github&label=Stars)](https://github.com/FanBroWell/AI-paper-reviewer/stargazers)

曲线由 GitHub Actions 每日自动更新。

如果这个项目对你有帮助, **点个 Star 让更多人看到** ⭐

---

## 🤝 贡献

发现新的需求，欢迎参与创造。详见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

---

## 📄 License

[MIT](LICENSE) — 可自由商用、修改、分发,需保留版权与许可声明
