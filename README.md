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
- Compare scGPT and Geneformer on RNA, evaluate MultiVI on paired RNA and ATAC, and test AlphaGenome 2 for regulatory prediction.
- Benchmark conventional statistical methods against deep learning and pretrained cellular representations.
- Investigate model generalization, biological conservation, uncertainty, and computational efficiency.
- Develop scientific AI agents for reproducible biological data analysis.

[Daily learning journals](#learning-journals) · [Start with Day 1](01_Python_PyTorch/Day01_PyTorch_Fundamentals.ipynb)

## Repository Structure

```text
AI4Bio-Foundation-Models/
├── README.md
├── LEARNING_LOG.md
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
│   ├── scVI.ipynb
│   └── MultiVI.md
├── 05_Transformers/
│   ├── Self_Attention.ipynb
│   └── Transformer_From_Scratch.ipynb
├── 06_scGPT/
├── 07_Geneformer/
├── 08_AlphaGenome2/
│   └── README.md
├── 09_Model_Benchmarking/
│   └── Benchmark_Design.md
├── 10_AI_Agents/
├── learning_journal/
│   ├── 2026-12-28.md
│   ├── 2026-12-29.md
│   ├── 2026-12-30.md
│   └── 2026-12-31.md
├── papers/
│   └── Foundation_Models_Reading_Notes.md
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
| [2026-12-31](learning_journal/2026-12-31.md) | Day 04 — Single-cell multiomics and foundation models | [Benchmark design](09_Model_Benchmarking/Benchmark_Design.md) | Study plan and reading guide |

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
| Dec 31 | scGPT, Geneformer, MultiVI and AlphaGenome 2 | [Design two multiome benchmarks](learning_journal/2026-12-31.md) |
| Jan 1 | Paired PBMC preprocessing | Verify the environment, align RNA and ATAC barcodes and record QC by donor |
| Jan 2 | Backpropagation | Check gradients through both modality encoders |
| Jan 3 | PyTorch | Build paired data loaders and verify sample IDs in each batch |
| Jan 4 | Multimodal MLP | Compare RNA, ATAC and joint classifiers on validation donors |
| Jan 5 | Optimization | Compare training and validation curves across learning rates |
| Jan 6 | Autoencoders | Measure reconstruction error by modality |
| Jan 7 | Variational autoencoders | Implement the ELBO and inspect the KL term |
| Jan 8 | scVI | Fit a count model to raw RNA and inspect the latent space |
| Jan 9 | MultiVI | Integrate paired RNA and ATAC and compare against RNA-only scVI |
| Jan 10 | Rest / review | Optional review of integration assumptions |
| Jan 11 | Sequence models | Compare representations of genes and sequences |
| Jan 12 | Self-attention | Implement scaled dot-product attention and check tensor shapes |
| Jan 13 | Transformers | Build an encoder block |
| Jan 14 | Pretraining | Compare masking and prediction objectives |
| Jan 15 | scGPT setup | Check the checkpoint, gene vocabulary and input coverage |
| Jan 16 | scGPT inference | Extract RNA embeddings and review multimodal workflow compatibility |
| Jan 17 | Rest / review | Optional audit of donor splits and preprocessing leakage |
| Jan 18 | Transfer learning | Train a classifier on frozen scGPT embeddings |
| Jan 19 | Geneformer setup | Align Ensembl identifiers and verify tokenizer resources |
| Jan 20 | Geneformer inference | Extract embeddings from rank-encoded RNA |
| Jan 21 | Model adaptation | Compare frozen and adapted representations on validation donors |
| Jan 22 | Benchmarking | Evaluate locked models on held-out donors and summarize runtime |
| Jan 23 | AlphaGenome 2 | Study the architecture and design expression-conditioning controls |
| Jan 24 | Rest / review | Optional review of genomic splits and data permissions |
| Jan 25 | AlphaGenome 2 setup | Verify API access and prepare approved RNA conditioning data or a local mock |
| Jan 26 | Regulatory prediction | Compare predicted accessibility with paired ATAC if authorized |
| Jan 27 | Multimodal interpretation | Examine cell-type specificity and motif accessibility |
| Jan 28 | Scientific agents | Design a reproducible multiome QC workflow |
| Jan 29 | Agent evaluation | Compare agent outputs with manual checks |
| Jan 30 | Portfolio | Reproduce key figures and document limitations |
| Jan 31 | Monthly review | Summarize evidence, unresolved questions and February priorities |

[Track daily progress in the 35-day checklist](LEARNING_LOG.md)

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
- scVI for RNA and [MultiVI for paired RNA and ATAC](04_Generative_Models/MultiVI.md)
- scGPT
- Geneformer

Evaluation will include cell-type annotation, biological conservation, batch integration, cross-donor generalization, computational efficiency, and robustness.

### Project 3: AI for Regulatory Genomics

[AlphaGenome 2](08_AlphaGenome2/README.md) uses a genomic interval and a cellular context. Compare predictions conditioned on human RNA counts against measured ATAC from the same donor and cell type.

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
- [ ] MultiVI paired integration
- [ ] Transformer implementation
- [ ] scGPT inference and evaluation
- [ ] Geneformer inference and evaluation
- [ ] AlphaGenome 2 regulatory analysis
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
- [AlphaGenome 2 expression conditioning](https://www.alphagenomedocs.com/colabs/v2/conditioning_on_single_cell_data.html)
- [Day 04 reading guide](papers/Foundation_Models_Reading_Notes.md)

## About the Author

PhD-trained biostatistician and computational biologist with research interests in statistical machine learning, single-cell multiomics, regulatory genomics, cancer biology, and artificial intelligence for scientific discovery.

## Project Status

This is an ongoing independent educational portfolio. Planned experiments and completed results are documented separately. No institutional or confidential research data are included.


## Legacy Materials

The original module notes are retained for reference.

- [01-foundations](01-foundations/README.md)
- [02-single-cell](02-single-cell/README.md)
- [03-regulatory-genomics](03-regulatory-genomics/README.md)
- [04-scientific-agents](04-scientific-agents/README.md)

These original paths are retained to preserve existing tracked content and links. New work uses the numbered underscore-style folders listed above.
