<p align="center">
  <img src="assets/profile-banner.svg" alt="Jinyang (@XingXingYuoos) — LLM Architecture &amp; AI Engineering" width="100%">
</p>

<p align="center">
  <a href="https://sanqixian.com"><img src="https://img.shields.io/badge/Live%20Platform-sanqixian.com-C62B38?style=flat-square&labelColor=11161C" alt="Live Platform"></a>
  <a href="https://sanqixian.cn"><img src="https://img.shields.io/badge/Mirror-sanqixian.cn-D9B45A?style=flat-square&labelColor=11161C" alt="CN Domain"></a>
  <a href="https://github.com/XingXingYuoos/sanqixian-llm-atlas"><img src="https://img.shields.io/github/actions/workflow/status/XingXingYuoos/sanqixian-llm-atlas/ci.yml?style=flat-square&label=Atlas%20CI&labelColor=11161C&color=0C6E54" alt="Atlas CI"></a>
  <a href="https://pypi.org/project/sleep-kit-psg/"><img src="https://img.shields.io/badge/PyPI-sleep--kit--psg-0C6E54?style=flat-square&labelColor=11161C&logo=pypi&logoColor=E9C46A" alt="PyPI sleep-kit-psg"></a>
  <a href="https://github.com/XingXingYuoos?tab=repositories"><img src="https://img.shields.io/github/stars/XingXingYuoos?affiliations=OWNER&style=flat-square&label=Total%20Stars&labelColor=11161C&color=D9B45A" alt="Total Stars"></a>
  <a href="mailto:jinyang03702@163.com"><img src="https://img.shields.io/badge/Contact-jinyang03702%40163.com-334155?style=flat-square&labelColor=11161C&logo=maildotru&logoColor=E9C46A" alt="Email"></a>
</p>

---

### About

AI Researcher &amp; Engineer focusing on **Large Language Model architecture, inference memory systems, agentic research workflows, and reproducible multimodal physiological AI**.

I care deeply about **auditability and first-principles engineering**: every dataset, formula, interactive visualizer, and preprocessing pipeline I ship is schema-checked, primary-source verified (`null` over guesswork), and backed by automated tests.

> 专注于**大模型架构与推理工程、科研智能体工作流与多模态生理信号 AI**。偏爱可核验、配置驱动、具备自动化测试与真实线上交付的工程系统；**「三七弦 · 大模型图鉴」([sanqixian.com](https://sanqixian.com) / [sanqixian.cn](https://sanqixian.cn))** 作者。

---

### Live Flagship · 「三七弦 · 大模型图鉴」

<p align="center">
  <img src="https://img.shields.io/badge/7%20Labs-161%20Models-D9B45A?style=flat-square&labelColor=11161C" alt="7 Labs 161 Models">
  <img src="https://img.shields.io/badge/154-SVG%20Plates%20%26%20Workbenches-C62B38?style=flat-square&labelColor=11161C" alt="154 SVG Plates & Workbenches">
  <img src="https://img.shields.io/badge/49%20Chapters-147%20Dilemma%20Cards-1E293B?style=flat-square&labelColor=11161C" alt="49 Chapters 147 Dilemma Cards">
  <img src="https://img.shields.io/badge/136-VRAM%20Estimable-0C6E54?style=flat-square&labelColor=11161C" alt="136 VRAM Estimable">
  <img src="https://img.shields.io/badge/10%20Stages-76%20Quiz%20Items-334155?style=flat-square&labelColor=11161C" alt="10 Stages 76 Quiz Items">
</p>

> **7 家机构 · 161 型号 · 154 交互矢量结构图与全组件深潜工作台 · 49 章架构演化故事 · 147 张两难选型卡 · 136 显存实算 · 10 关 76 题实战闯关** — 搭配全站 22 路由 Editorial Precision 排版、零依赖 Karplus-Strong 物理弦交互声景与新加坡双域 `Caddy + FastAPI + SQLite WAL` 线上交付。

---

### Featured Projects

#### 1 · LLM Architecture, Inference &amp; Agentic Systems

| Repository | Focus | Highlights | Stack |
|---|---|---|---|
| **[sanqixian-llm-atlas](https://github.com/XingXingYuoos/sanqixian-llm-atlas)** | LLM Architecture KB &amp; Inference Sizing | Config- &amp; paper-verified open KB (**154 LLMs**, **136 VRAM-estimable**), analytical **MHA / GQA / MLA KV-Cache** &amp; multi-GPU Decode HBM roofline CLI, strict JSON Schema validator + CI. Companion live platform (**7 labs · 161 variants · 154 SVG component workbenches · 49 chapters · 147 dilemma cards · 10 stages / 76 questions**): **[sanqixian.com](https://sanqixian.com)** | `Python` · `Caddy` · `FastAPI` · `SQLite WAL` · `Web Audio` |
| **[dialectical-paper-writing](https://github.com/XingXingYuoos/dialectical-paper-writing)** | Agentic Research Workflow | Codex Skill that diagnoses research logic gaps, designs claim-driven ablation experiments, rewrites academic papers, and runs structured iterative peer review | `LLM Agents` · `Prompt Systems` · `LaTeX` |

#### 2 · Reproducible Multimodal Biosignal &amp; Data Infrastructure

| Repository | Focus | Highlights | Stack |
|---|---|---|---|
| **[PSGPrep](https://github.com/XingXingYuoos/PSGPrep)** | Auditable PSG Preprocessing | Config-driven preprocessing across **22 public sleep-staging cohorts** with deterministic file pairing, QC provenance reports, and privacy-aware outputs — published on **[PyPI (`sleep-kit-psg`)](https://pypi.org/project/sleep-kit-psg/)** | `Python` · `YAML` · `MNE` · `PyPI` |
| **[PSG_data_prepare](https://github.com/XingXingYuoos/PSG_data_prepare)** | Multi-Source Dataset Standardization | Unified pipeline converting heterogeneous public PSG datasets into standardized deep-learning formats with improved reproducibility and diagnostics | `Python` · `Signal Processing` |
| **[sleep_kit_project](https://github.com/XingXingYuoos/sleep_kit_project)** | Modular Sleep AI Toolkit | Modular Python framework supporting **20+ PSG datasets** (EDF / H5 / MAT), automated EEG/EOG/EMG channel mapping, and standardized filtering | `Python` · `PyTorch` · `EEG/PSG` |

---

### Technical Focus &amp; Engineering Stack

| Domain | Core Capabilities &amp; Tools |
|---|---|
| **LLM Architecture &amp; Inference** | Transformer · Sparse MoE · GQA / MLA / Hybrid-Linear SSM · KV-Cache &amp; HBM Roofline Analysis · Quantization (`BF16 / FP8 / INT4`) · RAG &amp; Agentic Tooling |
| **Deep Learning &amp; Multimodal** | `PyTorch` · `Python` · `NumPy` · `SciPy` · `MNE-Python` · Time-Series &amp; Multimodal Physiological Representation Learning (PSG / EEG) |
| **Systems &amp; Production Delivery** | `FastAPI` · `SQLite (WAL)` · `Caddy (HTTP/3, zstd/gzip)` · `Web Audio (Karplus-Strong)` · `GitHub Actions CI` · Schema Validation &amp; Deterministic Pipelines |

---

### Open Collaboration

- Looking for **LLM Algorithm / AI Engineering** roles and open-source collaborations.
- Interested in contributing a newly released open-weight model's `config.json` or GPU inference presets? Check **[`good first issue`](https://github.com/XingXingYuoos/sanqixian-llm-atlas/labels/good%20first%20issue)** in `sanqixian-llm-atlas`!
- Reach out via **[jinyang03702@163.com](mailto:jinyang03702@163.com)** or explore the live platform at **[sanqixian.com](https://sanqixian.com)**.
