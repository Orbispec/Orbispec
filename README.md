<div align="center">

# Orbispec

**CLI-First Open-Source AI Toolkit & Glass-Box Research Lab**

[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Orbispec-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)](https://huggingface.co/Orbispec)
[![License](https://img.shields.io/badge/License-Apache_2.0-38BDF8?style=for-the-badge)](./LICENSE)
[![Focus](https://img.shields.io/badge/Focus-Glass--Box_AI-8B5CF6?style=for-the-badge)]()

</div>

---

## Overview

**Orbispec** is a modular CLI engine and open-source research workspace designed to run, inspect, and distill lightweight language models locally under the **Apache 2.0** license.

## Model Lineup

- **[Orbispec-Pulse](https://huggingface.co/Orbispec/Orbispec-Pulse):** Fast local CLI model optimized for low-latency terminal workflows and rapid iteration.
- **[Orbispec-Vector](https://huggingface.co/Orbispec/Orbispec-Vector):** Balanced v1.0 daily driver for coding, instruction following, and structured reasoning.
- **[Orbispec-Probe](https://huggingface.co/Orbispec/Orbispec-Probe):** Research and inspection model for layer analysis, weight diffing, and mechanistic interpretability.

## Dual-Engine Architecture

- **`llama.cpp` (`.gguf`):** Fast, low-footprint inference for daily CLI execution.
- **`PyTorch` (`.safetensors`):** Deep inspection, activation tracing, and knowledge distillation.

## Repository Structure

```text
orbispec/
├── configs/                # Runtime and model profiles (pulse, vector, probe)
├── lab/                    # Mechanistic interpretability & weight inspection tools
├── scripts/                # Conversion, quantization, and setup utilities
├── src/
│   └── orbispec/
│       ├── cli/            # Command-line interface & entrypoints
│       ├── core/           # Core logic, flows, routing, and guardrails
│       └── engines/        # llama.cpp and PyTorch adapters
├── training/               # Distillation pipelines, datasets, and evals
├── weights/                # Local model weights (gitignored)
├── LICENSE                 # Apache License 2.0
├── NOTICE                  # Third-party attributions
└── README.md
