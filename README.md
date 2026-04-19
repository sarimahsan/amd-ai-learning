# AMD AI Academy — Hands-on Notebooks

> Practical notebooks from **AMD AI Academy** covering large language models, diffusion pipelines, reasoning model fine-tuning, and RL-based alignment — all executed on AMD MI300X GPUs via the ROCm ecosystem.

---

## Overview

This repository contains hands-on Jupyter notebooks completed as part of the AMD AI Academy program. Each notebook was executed end-to-end, covering both the theoretical foundations and practical implementation of modern AI systems using AMD's open-source GPU stack.

The courses span four core areas of applied AI:
- **Inference optimization** — serving LLMs efficiently at scale
- **Generative modeling** — diffusion-based image and video synthesis
- **Model alignment & fine-tuning** — reasoning models, RLHF, and GRPO
- **Agentic systems** — building AI agents with MCP and open-source inference

---

## Courses

| # | Course | Key Concepts |
|---|--------|--------------|
| 1 | **AI Agents 101: Building AI Agents with MCP and Open-Source Inference** | Agent architectures, Model Context Protocol (MCP), tool use, open-source inference backends |
| 2 | **Diffusion Models: From Prompts to Images and Video** | Denoising diffusion, text-to-image, text-to-video, sampling strategies |
| 3 | **Finetuning Your Own R1 Reasoning Model on Unsloth** | QLoRA, Unsloth optimization, chain-of-thought reasoning, efficient fine-tuning |
| 4 | **Hugging Face on AMD** | Running Transformers, PEFT, and Diffusers on ROCm-based AMD GPUs |
| 5 | **LLM Serving & Inference with vLLM and MI300X GPUs** | vLLM architecture, continuous batching, PagedAttention, MI300X throughput optimization |
| 6 | **Reinforcement Learning with Large Language Models** | RLHF, PPO, GRPO, reward modeling, RL-based LLM alignment |

---

## Hardware & Stack

| Category | Details |
|----------|---------|
| **GPU** | AMD Instinct MI300X |
| **Compute Ecosystem** | ROCm (Radeon Open Compute) |
| **Inference Engine** | vLLM |
| **Fine-tuning** | Unsloth, HuggingFace PEFT, TRL |
| **Models & Datasets** | HuggingFace Hub |
| **Agent Framework** | LangChain, MCP |
| **Languages** | Python, Jupyter |

---

## Repository Structure

```
amd-ai-academy/
├── 01_ai_agents_mcp/
│   └── notebook.ipynb
├── 02_diffusion_models/
│   └── notebook.ipynb
├── 03_r1_reasoning_finetuning/
│   └── notebook.ipynb
├── 04_huggingface_on_amd/
│   └── notebook.ipynb
├── 05_vllm_inference_mi300x/
│   └── notebook.ipynb
├── 06_rl_with_llms/
│   └── notebook.ipynb
└── README.md
```

---

## Notes

- All notebooks were executed hands-on during the AMD AI Academy program
- Models and datasets are sourced from HuggingFace Hub — no proprietary data included
- Additional courses in progress; repository will be updated accordingly

---

*Part of an ongoing effort to build deep expertise across the modern AI stack — from inference optimization and model training to agentic systems and alignment.*