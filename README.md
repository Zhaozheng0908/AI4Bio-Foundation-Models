# AI for Biology: From Statistical Modeling to Foundation Models

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Progress-blue)

## Overview

This repository documents my ongoing exploration of artificial intelligence, deep learning, biological foundation models, and agentic AI for computational biology and scientific discovery.

Building upon my PhD training in Biostatistics and research experience in single-cell genomics, spatial multiomics, Bayesian modeling, and cancer biology, this project aims to bridge statistical methodology with modern AI architectures and biological applications.

**Initial intensive training period:** December 28, 2026 – January 31, 2027.

## Research Objectives

- Develop a mathematical and computational understanding of modern deep learning architectures.
- Implement neural networks, autoencoders, variational autoencoders, and transformers from scratch.
- Explore pretrained biological foundation models, including scGPT, Geneformer, and AlphaGenome (the existence and access requirements of a separately named AlphaGenome2 release remain to be verified).
- Benchmark conventional statistical methods against deep learning and pretrained cellular representations.
- Investigate model generalization, biological conservation, uncertainty, and computational efficiency.
- Develop scientific AI agents for reproducible biological data analysis.

[Daily learning journals](#learning-journals) · [Start with Day 1](01_Python_PyTorch/Day01_PyTorch_Fundamentals.ipynb)

## Repository Structure

```text
AI4Bio-Foundation-Models/
├── README.md
├── .gitignore
├── environment.yml
├── 01_Python_PyTorch/
│   └── Day01_PyTorch_Fundamentals.ipynb
├── 02_Data_Preprocessing/
│   └── Day02_PBMC_AnnData.ipynb
├── 03_Deep_Learning/
│   ├── Neural_Networks.ipynb
│   ├── Backpropagation.ipynb
│   └── Optimization.ipynb
├── 04_Generative_Models/
│   ├── Autoencoder.ipynb
│   ├── VAE.ipynb
│   └── scVI.ipynb
├── 05_Transformers/
│   ├── Self_Attention.ipynb
│   └── Transformer_From_Scratch.ipynb
├── 06_scGPT/
├── 07_Geneformer/
├── 08_AlphaGenome/
├── 09_Model_Benchmarking/
├── 10_AI_Agents/
├── learning_journal/
│   ├── 2026-12-28.md
│   ├── 2026-12-29.md
│   └── 2026-12-30.md
├── papers/
├── figures/
├── results/
└── tests/
```

Empty directories use `.gitkeep` until relevant work is available.

## Learning Journals

| Date | Topic | Notebook | Status |
| --- | --- | --- | --- |
| [2026-12-28](learning_journal/2026-12-28.md) | Day 01 — Python, NumPy and PyTorch | [Notebook](01_Python_PyTorch/Day01_PyTorch_Fundamentals.ipynb) | Learning notes; execution pending |
| [2026-12-29](learning_journal/2026-12-29.md) | Day 02 — AnnData and PBMC preprocessing | [Notebook](02_Data_Preprocessing/Day02_PBMC_AnnData.ipynb) | Learning notes; execution pending |
| [2026-12-30](learning_journal/2026-12-30.md) | Day 03 — Neural networks and backpropagation | [Notebook](03_Deep_Learning/Backpropagation.ipynb) | Draft; execution pending |

The three linked notebooks contain draft exercises; all other notebooks are explicitly marked as planned placeholders. No experiments or benchmarks are claimed completed. Use synthetic examples by default unless public-data work is permitted. Keep confidential data and model credentials out of the repository.

## Getting Started

The [environment specification](environment.yml) is a starter configuration, not a validated lockfile. Model-specific environments and versions will be documented after access and compatibility checks.

```bash
conda env create -f environment.yml
conda activate ai4bio
jupyter lab
```

Alternatively, the original Day 1 minimal environment check:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy torch
python -c 'import numpy as np, torch; x = torch.from_numpy(np.arange(4)); print(torch.__version__, x @ x)'
```

Expect the PyTorch version followed by `tensor(14)`. Record versions and observed results in the [Day 1 journal](learning_journal/2026-12-28.md).

## Learning Roadmap

| Date | Topic | Practical application |
|---|---|---|
| Dec 28 | Python, NumPy, PyTorch | Environment configuration |
| Dec 29 | AnnData and sparse matrices | PBMC data preparation |
| Dec 30 | Neural networks and backpropagation | Manual gradient implementation |
| Dec 31 | Biological foundation models | Literature review and project design |
| Jan 1 | Environment verification and PBMC preprocessing | Reproducible preprocessing |
| Jan 2 | Neural networks and backpropagation | Manual gradient checks |
| Jan 3 | PyTorch | Training loops and automatic differentiation |
| Jan 4 | Multilayer perceptrons | PBMC cell-type classification |
| Jan 5 | Optimization | Training and validation losses |
| Jan 6–7 | Autoencoders and VAEs | Cellular representation learning |
| Jan 8–9 | scVI | Probabilistic modeling and integration |
| Jan 10 | Review | Documentation and knowledge assessment |
| Jan 11 | Sequence models | Sequence representations |
| Jan 12 | Attention | Scaled dot-product attention |
| Jan 13 | Transformers | Encoder implementation |
| Jan 14 | Pretraining | Masking and objectives |
| Jan 15–16 | scGPT | Pretrained cellular embeddings |
| Jan 17 | Review | Model evaluation |
| Jan 18 | Transfer learning | scGPT-based classification |
| Jan 19–21 | Geneformer | Tokenization, embeddings and model adaptation |
| Jan 22 | Model benchmarking | Comparative evaluation |
| Jan 23 | Genomic language models / AlphaGenome architecture | Literature and task design |
| Jan 24 | Rest / review | Optional light review |
| Jan 25–26 | AlphaGenome setup and regulatory genomics | DNA sequence-to-function prediction |
| Jan 27 | Multimodal AI | Regulatory genomic interpretation |
| Jan 28–29 | Agentic AI | Scientific workflow automation and evaluation |
| Jan 30–31 | Project consolidation | Technical report and portfolio |

## Core Projects

### Project 1: Deep Learning from Scratch

- Neural networks and backpropagation
- Automatic differentiation
- Optimization algorithms
- Autoencoders and variational autoencoders
- Self-attention and transformer architectures

### Project 2: Single-Cell Foundation Model Benchmarking

Develop a reproducible framework for comparing:

- PCA and conventional machine learning
- Multilayer perceptrons
- Autoencoders and VAEs
- scVI
- scGPT
- Geneformer

Evaluation will include cell-type annotation, biological conservation, batch integration, cross-donor generalization, computational efficiency, and robustness.

### Project 3: AI for Regulatory Genomics

Explore AlphaGenome for sequence-based functional genomic predictions and investigate their relationships with single-cell gene expression and chromatin accessibility.

This project will be evaluated separately from cellular embedding benchmarks because sequence-to-function models have different inputs and prediction objectives.

### Project 4: Agentic AI for Computational Biology

Develop and evaluate AI-assisted scientific workflows involving:

- Biological data exploration
- Automated quality control
- Computational tool selection
- Scientific hypothesis generation
- Result interpretation
- Reproducibility and scientific validation

## Datasets

- PBMC3K: development and implementation testing
- Multi-donor PBMC datasets: generalization and model benchmarking
- Public PBMC multiome datasets: regulatory genomic analysis
- Synthetic datasets: controlled simulation and methodological evaluation

## Evaluation Principles

- Donor-disjoint training, validation, and testing
- Prevention of preprocessing-related data leakage
- Investigation of potential pretraining-data overlap
- Comparison against strong statistical and machine learning baselines
- Reproducible environments and documented model checkpoints
- Transparent reporting of limitations and uncertainty

## Learning Progress

- [ ] Python and PyTorch fundamentals
- [ ] AI-ready biological data preparation
- [ ] Neural networks and backpropagation
- [ ] Autoencoders and variational inference
- [ ] scVI implementation
- [ ] Transformer implementation
- [ ] scGPT inference and evaluation
- [ ] Geneformer inference and evaluation
- [ ] AlphaGenome regulatory analysis
- [ ] Biological foundation model benchmarking
- [ ] Scientific AI agent development
- [ ] Technical report

## Learning Resources

- [Andrej Karpathy — Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html)
- [PyTorch Tutorials](https://pytorch.org/tutorials/)
- [MIT Introduction to Deep Learning](https://introtodeeplearning.com/)
- [Stanford CS224N](https://web.stanford.edu/class/cs224n/)
- [Dive into Deep Learning](https://d2l.ai/)
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/)
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/)
- [scVI-tools](https://docs.scvi-tools.org/)
- [scGPT](https://github.com/bowang-lab/scGPT)
- [Geneformer](https://huggingface.co/ctheodoris/Geneformer)
- [AlphaGenome](https://www.alphagenomedocs.com/)

## About the Author

PhD-trained biostatistician and computational biologist with research interests in statistical machine learning, single-cell multiomics, regulatory genomics, cancer biology, and artificial intelligence for scientific discovery.

## Project Status

This is an ongoing independent educational portfolio. Planned experiments and completed results are documented separately. No institutional or confidential research data are included.


## Legacy Materials

The original [35-day learning log](LEARNING_LOG.md) and module notes remain available for reference. The updated roadmap above supersedes any conflicting dates in that initial checklist.

- [01-foundations](01-foundations/README.md)
- [02-single-cell](02-single-cell/README.md)
- [03-regulatory-genomics](03-regulatory-genomics/README.md)
- [04-scientific-agents](04-scientific-agents/README.md)

These original paths are retained to preserve existing tracked content and links. New work uses the numbered underscore-style folders listed above.
