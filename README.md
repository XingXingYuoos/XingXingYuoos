<p align="center">
  <img src="assets/profile-banner.svg" alt="Jinyang (@XingXingYuoos) — LLM Architecture &amp; AI Engineering" width="100%">
</p>

<p align="center">
  <a href="https://sanqixian.com"><img src="https://img.shields.io/badge/Live%20Platform-sanqixian.com-C62B38?style=flat-square" alt="Live Platform"></a>
  <a href="https://github.com/XingXingYuoos/sanqixian-llm-atlas"><img src="https://img.shields.io/github/actions/workflow/status/XingXingYuoos/sanqixian-llm-atlas/ci.yml?style=flat-square&label=Atlas%20CI" alt="Atlas CI"></a>
  <a href="https://pypi.org/project/sleep-kit-psg/"><img src="https://img.shields.io/badge/PyPI-sleep--kit--psg-0C6E54?style=flat-square&logo=pypi&logoColor=white" alt="PyPI sleep-kit-psg"></a>
  <a href="https://github.com/XingXingYuoos?tab=repositories"><img src="https://img.shields.io/github/stars/XingXingYuoos?affiliations=OWNER&style=flat-square&color=E9C46A&label=Total%20Stars" alt="Total Stars"></a>
  <a href="mailto:jinyang03702@163.com"><img src="https://img.shields.io/badge/Contact-jinyang03702%40163.com-334155?style=flat-square&logo=maildotru&logoColor=white" alt="Email"></a>
</p>

---

### About

AI Researcher &amp; Engineer focusing on **Large Language Model architecture, inference memory systems, agentic research workflows, and reproducible multimodal physiological AI**.

I care deeply about **auditability and first-principles engineering**: every dataset, formula, and preprocessing pipeline I ship is schema-checked, primary-source verified (`null` over guesswork), and backed by automated tests.

> 专注于**大模型架构与推理工程、科研智能体工作流与多模态生理信号 AI**。偏爱可核验、配置驱动、具备自动化测试与真实线上交付的工程系统；**「三七弦 · 大模型图鉴」([sanqixian.com](https://sanqixian.com))** 作者。

---

### Featured Projects

#### 1 · LLM Architecture, Inference &amp; Agentic Systems

| Repository | Focus | Highlights | Stack |
|---|---|---|---|
| **[sanqixian-llm-atlas](https://github.com/XingXingYuoos/sanqixian-llm-atlas)** | LLM Architecture KB &amp; Inference Sizing | Config- &amp; paper-verified specs for **154 LLMs** (136 VRAM-estimable), analytical **MHA / GQA / MLA KV-Cache** &amp; multi-GPU Decode HBM roofline CLI, JSON Schema validator + CI. Companion live web platform: **[sanqixian.com](https://sanqixian.com)** | `Python` · `FastAPI` · `SQLite WAL` · `CI` |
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
| **Systems &amp; Production Delivery** | `FastAPI` · `SQLite (WAL)` · `Linux / Nginx / HTTPS` · `GitHub Actions CI` · Schema Validation &amp; Deterministic Data Pipelines |

---

### Open Collaboration

- Looking for **LLM Algorithm / AI Engineering** roles and open-source collaborations.
- Interested in contributing a newly released open-weight model's `config.json` or GPU inference presets? Check **[`good first issue`](https://github.com/XingXingYuoos/sanqixian-llm-atlas/labels/good%20first%20issue)** in `sanqixian-llm-atlas`!
- Reach out via **[jinyang03702@163.com](mailto:jinyang03702@163.com)** or explore the live platform at **[sanqixian.com](https://sanqixian.com)**.
