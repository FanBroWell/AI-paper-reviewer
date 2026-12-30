# Case 02 · Methodology 符号一致性修复

> **声明**:本案例是虚构的 ML method 段落,用来演示符号冲突的诊断 + 修复流程。

---

## 📝 原始 Methodology 片段

```latex
\subsection{Graph Construction}
We construct an inter-entity graph by computing pairwise Pearson 
correlations. An edge $(i,j) \in E$ is retained whenever 
$|\rho_{ij}| > \theta$, where $\theta$ is the correlation threshold.

\begin{algorithm}
\caption{Graph Construction}
\REQUIRE Price matrix $P$, threshold $\theta$
\STATE Compute correlation matrix $C$
\IF{$|C_{ij}| > \tau$}    % ← τ here, but REQUIRE says θ!
    \STATE $A_{ij} \leftarrow |C_{ij}|$
\ENDIF
\end{algorithm}

\subsection{Evaluation Metric}
We report the Sharpe ratio:
\begin{equation}
SR = \frac{R_t - R_f}{\theta}
\end{equation}
where $\theta$ represents the standard deviation of returns.    % ← θ again, but as std!
```

---

## 🔍 审查结果（示意）

| 优先级 | 原文问题 | 修复方式 |
|---|---|---|
| 🟠 Major | Algorithm 声明阈值 θ，却使用 τ | 统一阈值符号，核验代码中实际阈值。 |
| 🟠 Major | θ 同时表示阈值和收益标准差 | 对两个概念使用不同符号。 |
| 待核实 | 标准差定义、Sharpe ratio 的频率与算法其他细节 | 需要实际代码、数据及作者确认。 |

若符号冲突导致算法含义或结论无效，才应升级为 Critical。仅凭这一段不能断言实现存在错误。

## ✏️ 最小修复（不改变算法或指标定义）

- 将阈值统一为 τ。
- 将收益标准差统一为 σ。
- 保留原始算法步骤、公式与比较条件，不擅自添加自环、改写年度化公式或改变输入数据。

~~~latex
\subsection{Graph Construction}
We construct an inter-entity graph by computing pairwise Pearson
correlations. An edge $(i,j) \in E$ is retained whenever
$|\rho_{ij}| > \tau$, where $\tau$ is the correlation threshold.

\begin{algorithm}
\caption{Graph Construction}
\REQUIRE Price matrix $P$, threshold $\tau$
\STATE Compute correlation matrix $C$
\IF{$|C_{ij}| > \tau$}
    \STATE $A_{ij} \leftarrow |C_{ij}|$
\ENDIF
\end{algorithm}

\subsection{Evaluation Metric}
We report the Sharpe ratio:
\begin{equation}
\mathrm{SR} = \frac{R_t - R_f}{\sigma}
\end{equation}
where $\sigma$ represents the standard deviation of returns.
~~~

## 需要作者额外确认

- 算法是否应包含对称边、自环、矩阵初始化及明确的循环范围。
- Sharpe ratio 输入的收益频率、是否需要使用平均超额收益以及年化定义。
- 对照实际代码验证图构造逻辑与公式。以上是待确认建议，不应自动写进论文并声称已有实现。

## 🎓 Takeaway

先做不改变语义的符号修复；任何会改变算法行为、指标定义或事实的改动都由作者确认。

## 🔗 相关 Prompt

- [05 · Methodology Audit](../prompts/05_method_polish.md)
- [10 · Math Notation Check](../prompts/10_math_notation_check.md)
