# Case 01 · Abstract 改前 / 改后对比

> **声明**:本案例是**虚构的 ML paper abstract**,用来演示 AI-paper-reviewer 的 audit + 改写流程。任何与真实 paper 的相似仅为巧合。

---

## 📝 原始 Abstract

```
Time series models have achieved remarkable progress in both non-financial and 
traditional financial domains. In specific market types, however, characterized 
by extreme volatility and rapid regime shifts, existing time series approaches 
often fall short, hindering progress in the field. In this work, we conduct a 
comprehensive empirical study that revisits the intrinsic structure of the 
data, challenging the prevailing assumption that time series models should 
serve as the primary backbone for forecasting in this domain. Motivated by 
this, we are the first to redefine the prediction problem as a graph learning 
problem, and we introduce a simple yet effective model, called GraphForecaster, 
which utilizes graph attention layers to aggregate cross-entity information. 
On real-world datas, GraphForecaster achieves state-of-the-art forecasting 
accuracy and investment performance than prior approaches. We hope these 
findings open a new research direction in this domain.
```

(168 词)

---

## 🔍 审查结果（示意，不是模型评测或真实论文结果）

| 优先级 | 原文问题 | 证据与修复 |
|---|---|---|
| 🟠 Major | `we are the first to redefine` | 尚未提供相关工作证据，不应保证首创；使用更限定的描述。 |
| 🟠 Major | `state-of-the-art ... than` | 比较范围与结果未给出，语法也有问题；需实际 baseline、指标及数值。 |
| 🟠 Major | `comprehensive empirical study` | 未给出实验覆盖范围，请补充数据集、baseline 或实验设计。 |
| 🟡 Minor | `real-world datas` | 改为 `real-world data`。 |
| 🟡 Minor | `We hope these findings open...` | 用准确且有证据支持的研究结论取代泛化表达。 |
| 待核实 | 相关工作、跨表数字、匿名性 | 尚未提供正文、表格、引用与文件 metadata，不能判定合规或通过。 |

## ✏️ 仅依据原始输入的保守改写

> We investigate forecasting in markets characterized by extreme volatility and rapid regime shifts. We recast the forecasting task as a graph learning problem and introduce GraphForecaster, a model that uses graph attention to aggregate cross-entity information. We evaluate the model on real-world data against existing forecasting approaches.

该改写仅保留输入中已陈述的内容，并移除未提供证据的性能优越性主张。作者还需要补上真实实验结果、最相关的比较对象以及与研究问题有关的限制。

## 📋 如果作者补充了结果，如何写得具体？

以下表中的值**纯属虚构教学数据**，仅演示如何让有证据的结果进入摘要；不得用于真实论文。

| 模拟材料 | 教学值 |
|---|---|
| 样本范围 | 66 entity pairs |
| 参与比较的基线 | 11 baselines |
| 相对于已评估最强基线的年化风险调整收益提升 | 30%（相对提升，非百分点） |

在此虚构证据下，可以示范以下结果句：

> In an illustrative evaluation across 66 entity pairs and 11 baselines, GraphForecaster improves annualized risk-adjusted return by 30% relative to the strongest evaluated baseline.

**真实使用时**：如果作者没有提供这三个数值，AI 必须请求补充，而不是照抄或猜测。未提供统计检验时也不能声称具有统计显著性。

## 🎓 Takeaway

- 审查不仅检查措辞，更应追溯 claim 对应的证据。
- 对缺失的数值和引用标注待核实；对未检查的文档不要判 Pass。
- 建议改写必须保留事实与方法，由作者最终核验。

## 🔗 相关 Prompt

- [03 · Abstract Audit](../prompts/03_abstract_polish.md)
- [02 · Paragraph Audit](../prompts/02_paragraph_audit.md)
