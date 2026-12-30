<div align="center">

<img src="assets/banner.png" alt="AI-paper-reviewer" width="100%" />

# 🔍 AI-paper-reviewer

**Catch reviewer comments before reviewers do.**

A strict pre-submission prompt toolkit for researchers submitting to NeurIPS, ICML, ICLR, AAAI, KDD, and other top-tier venues. It helps you audit logic, claims, experiments, citations, anonymity, reproducibility, and rebuttal readiness before your paper reaches reviewers.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[🇨🇳 中文](README.md) · 🇬🇧 English

</div>

---

> Most rejection pain does not come from one fatal flaw. It comes from many avoidable comments: unsupported claims, weak positioning, inconsistent numbers, missing citations, unclear writing, and double-blind leaks.

## What this helps you catch

- Claims that sound stronger than your evidence supports
- `significant`, `novel`, or `state-of-the-art` wording that reviewers may challenge
- Citation gaps, weak related-work positioning, and hallucinated references
- Table / figure / abstract number mismatches
- Reproducibility checklist issues before submission
- Double-blind leaks in text, links, metadata, and acknowledgments
- Rebuttal risks that can be fixed before reviews arrive

## What this project is

AI-paper-reviewer is a collection of copy-ready paper review prompts for Claude, ChatGPT, Gemini, and Codex. It synthesizes a reviewer-grade self-audit workflow from **publicly available reviewer guidelines, author-reviewer discussions on OpenReview, and the author's multi-venue submission and rebuttal experience** across NeurIPS / ICML / ICLR / AAAI / KDD.

It is not a paper-writing shortcut. It is a pre-submission audit layer that helps you see your manuscript through a reviewer's eyes before the review arrives.

---

## 🚀 Quick Start

**No installation or environment setup required.** All you need is access to your preferred AI assistant (Claude / ChatGPT / Gemini / Codex).

1. Open the [**Paragraph Audit Prompt →**](prompts_en/02_paragraph_audit.md) and copy the complete prompt code block.
2. Paste it into an AI chat and send it; wait for the assistant to confirm it is ready.
3. Paste an anonymized manuscript paragraph (plain text or LaTeX) to receive prioritized issues, evidence requests, and revision suggestions.

No manuscript at hand? Try the example below. Actual output depends on the model, input, and available evidence.

### 👀 See it in action

**Input (fictional demonstration):**

> We are the first to propose a model that significantly outperforms all existing methods.

**Illustrative review excerpt:**

| Severity | Issue | Suggested action |
|---|---|---|
| 🟠 Major | `the first` lacks novelty evidence | Verify the closest prior work |
| 🟠 Major | `significantly` lacks statistical support | Provide appropriate statistical evidence or remove the significance claim |
| 🟠 Major | `all existing methods` is overly broad | Restrict comparisons to the actual evaluated baselines |

**Suggested rewrite when results are unavailable:**

> We propose a model and evaluate its performance against existing methods.

Revisions should preserve available evidence, not invent experimental results or references. A full review also covers other dimensions and repair priorities.

### Choose a review task

| What you need | Start here |
|---|---|
| Revise a paragraph | [02 · Paragraph Audit](prompts_en/02_paragraph_audit.md) ⭐ |
| Audit an entire manuscript | [01 · Full Paper Audit](prompts_en/01_full_paper_audit.md) |
| Check experiments and tables | [06 · Experiments Check](prompts_en/06_experiments_check.md) |
| Check double-blind anonymity | [08 · Double-Blind Check](prompts_en/08_double_blind_check.md) |
| Prepare a rebuttal | [12 · Reviewer Response](prompts_en/12_reviewer_response.md) |
| Use the complete review workflow | [00 · Master Workflow](prompts_en/00_master_workflow.md) |

Chinese users can use [`README.md`](README.md) and the matching Chinese prompts in [`prompts/`](prompts/).

> **Scope & privacy:** This is a prompt toolkit, not a standalone automated reviewing service. It can review only material the assistant can actually access, cannot guarantee exhaustive checks or acceptance, and requires author verification. Do not share unpublished manuscripts, confidential reviews, or sensitive data with an AI service unless authorized; follow venue policies and check the service's data-handling settings.

---

## ✨ Highlights

- 🎯 **10-dimension audit framework** — logic / empirics / writing / citations / math / anonymity / formatting / language / structure / red flags
- 🚨 **4-tier severity system** — 🔴 Critical / 🟠 Major / 🟡 Minor / 🟢 Pass
- 📊 **Paragraph-level granular review** — 10-dimension assessment and sentence-level revision suggestions
- 🔁 **Global issue tracking** — `redefine`-class claims, `state-of-the-art` frequency, symbol consistency tracked across the material available in the current session
- 🤝 **Venue-aware checks** — apply the target venue's actual guidelines and formatting requirements
- 📋 **Reproducibility checklist helper** — evidence-based assessment using a 21-item reference template or the venue's current checklist
- 🛡️ **Double-blind compliance scanner** — flag identity cues in supplied material; check file metadata only when accessible

---

## 📑 Contents

### Part I: Core audit workflows
- [`00_master_workflow.md`](prompts_en/00_master_workflow.md) — Full 10-dimension audit (master)
- [`01_full_paper_audit.md`](prompts_en/01_full_paper_audit.md) — Whole-paper one-shot audit
- [`02_paragraph_audit.md`](prompts_en/02_paragraph_audit.md) ⭐ — Paragraph audit + global tracking (most used)

### Part II: Section-specific
- [`03_abstract_polish.md`](prompts_en/03_abstract_polish.md)
- [`04_intro_polish.md`](prompts_en/04_intro_polish.md)
- [`05_method_polish.md`](prompts_en/05_method_polish.md)
- [`06_experiments_check.md`](prompts_en/06_experiments_check.md)
- [`07_conclusion_polish.md`](prompts_en/07_conclusion_polish.md)

### Part III: Targeted checks
- [`08_double_blind_check.md`](prompts_en/08_double_blind_check.md)
- [`09_citation_ieee_format.md`](prompts_en/09_citation_ieee_format.md)
- [`10_math_notation_check.md`](prompts_en/10_math_notation_check.md)
- [`11_anti_AI_smell.md`](prompts_en/11_anti_AI_smell.md)

### Part IV: Pre / post submission
- [`12_reviewer_response.md`](prompts_en/12_reviewer_response.md) — Rebuttal helper
- [`13_repro_checklist.md`](prompts_en/13_repro_checklist.md) — Reproducibility checklist

### Part V: Red flag quick reference
- [`14_reviewer_red_flags.md`](prompts_en/14_reviewer_red_flags.md)

---

## 📊 Demonstration cases

Both cases are fictional, educational examples rather than measured results from actual papers.

- [Abstract before / after](examples/case_01_abstract_before_after.md) — Identify unsupported claims, request missing evidence, and revise the abstract.
- [Methodology consistency](examples/case_02_method_audit.md) — Diagnose a symbol conflict and distinguish notation fixes from changes requiring author confirmation.

---

## 🎓 10-dimension framework

| Dimension | Core question |
|---|---|
| [A] Logic & argument | Premise → conclusion valid? Counter-examples considered? |
| [B] Empirical rigor | Numbers consistent cross-table? Baselines fair? |
| [C] Writing quality | Ambiguous referents? Passive voice abuse? Tense consistency? |
| [D] Citations | Factual claims supported by evidence or citations? Self-citation third-person? |
| [E] Math notation | Same symbol used for different things? |
| [F] Anonymity | Identity hints beyond "we"? Metadata checked when available? |
| [G] IEEE formatting | Citation titles sentence case? Decimal alignment? |
| [H] Language purity | Chinese chars / emoji / bilingual residues? |
| [I] Structure & flow | Topic sentence? Transitions? Figures/Tables explained? |
| [J] Reviewer red flags | `we are the first` / `no matter how complex` / `obviously`? |

See [`docs/10_dimensions_explained.md`](docs/10_dimensions_explained.md) for details.

---

## 🚨 4-tier severity

| Tier | Meaning | Action |
|---|---|---|
| 🔴 Critical | Verified validity or submission-compliance risk | **Must resolve before submission** |
| 🟠 Major | Substantive concern supported by the available evidence | **Strongly recommended** |
| 🟡 Minor | Minor comment | **Recommended** |
| 🟢 Pass | No issue found in the material inspected | — |

See [`docs/severity_tiers.md`](docs/severity_tiers.md) for details.

A severity label is a review priority, not an acceptance prediction. Use **Not checked / Evidence needed** when the supplied material is insufficient.

---

## 📚 Supporting docs

- [`docs/10_dimensions_explained.md`](docs/10_dimensions_explained.md) — full 10-dimension framework
- [`docs/severity_tiers.md`](docs/severity_tiers.md) — 4-tier severity system
- [`docs/usage_guide.md`](docs/usage_guide.md) — advanced usage tips

---

## 🌟 Star History

[![Star History Chart](assets/star-history.svg)](https://github.com/FanBroWell/AI-paper-reviewer/stargazers)

[![GitHub Stars](https://img.shields.io/github/stars/FanBroWell/AI-paper-reviewer?style=for-the-badge&logo=github&label=Stars)](https://github.com/FanBroWell/AI-paper-reviewer/stargazers)

The chart is refreshed daily by GitHub Actions.

If this project helps you improve your manuscript, **give it a Star so more people can find it** ⭐

---

## 🤝 Contributing

Found a new reviewer red flag? Encountered an uncovered scenario? PRs welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## 📄 License

[MIT](LICENSE) — Commercial use / modification / distribution allowed with attribution.
