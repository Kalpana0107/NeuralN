# NeuralN

# CharForge (NeuralN)

A character-level, decoder-only Transformer language model built **from scratch in pure NumPy** over 6 weeks (42 days) — no PyTorch, no TensorFlow, no autograd libraries.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1EzVvSHoDgdhRKIRO8zkwsZ6N0qxzPHIi)

## Project Roadmap (3 Versions)

| Version | Days | Milestone | Key Components |
| :--- | :--- | :--- | :--- |
| **v1.0** | Days 1–14 | Bigram & Bengio-Style MLP Baseline | `CharTokenizer`, `softmax`, Cross-Entropy, `Embedding`, `Linear`, `Tanh`, Gradient Checker |
| **v2.0** | Days 15–28 | Decoder-Only Transformer | `LayerNorm`, `GELU`, Causal `MultiHeadAttention`, `AdamW`, `CharTransformer` |
| **v3.0** | Days 29–42 | Visualizer & Open-Source Polish | Weight `.npz` checkpointing, Temperature/Top-k sampling, Streamlit Attention Heatmap Viewer, CI/CD |

## Team Practice & Execution Guide

* **Start Here:** See [`guide.md`](guide.md) for the mandatory **V1 Interactive Colab Practice Lab (Days 1–14)** and team reference links.
* **Rotating Roles:** A 4-person team (`M1`, `M2`, `M3`, `M4`) rotating across Data/Infra, Core Math, Architecture/Optimization, and Testing/Visualization every 2 weeks.
* **Daily Cadence:** 2 hrs/day (1 hr theory/math derivation + 1 hr pure-NumPy implementation & unit tests).

## Benchmarks (Update as You Ship)

| Version | Model | Context (`block_size`) | Optimizer | Val Loss |
| :--- | :--- | :--- | :--- | :--- |
| `v1.0` | Bengio MLP | 4–8 | SGD | *TBD (Day 14)* |
| `v2.0` | CharTransformer | 32–64 | AdamW | *TBD (Day 28)* |

## Repository Structure

```text
NeuralN/
├── data/                # Code corpus (code_corpus.txt)
├── docs/                # Math derivations, architecture notes, benchmarks
├── notebooks/           # Interactive Colab practice labs (V1 & V2)
├── src/
│   ├── core/            # tokenizer, tensor_ops, layers, attention, optimizers
│   ├── models/          # v1_mlp.py, v2_transformer.py
│   ├── train.py         # Training loop & evaluation
│   └── generate.py      # Inference script (added in V3)
├── tests/               # Gradient checks & causal mask invariants
├── visualizer/          # Streamlit attention heatmap app (added in V3)
├── guide.md             # Mandatory daily practice guide & Colab link
└── README.md
