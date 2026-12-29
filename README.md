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
- Explore pretrained biological foundation models, including scGPT, Geneformer, and AlphaGenome2.
- Benchmark conventional statistical methods against deep learning and pretrained cellular representations.
- Investigate model generalization, biological conservation, uncertainty, and computational efficiency.
- Develop scientific AI agents for reproducible biological data analysis.

[Open the daily learning log](LEARNING_LOG.md) · [Start with Day 1](01-foundations/README.md)

## Learning Roadmap

| Date | Topic | Practical application |
|---|---|---|
| Dec 28 | Python, NumPy, PyTorch | Environment configuration |
| Dec 29 | AnnData and sparse matrices | PBMC data preparation |
| Dec 30 | Neural networks and backpropagation | Manual gradient implementation |
| Dec 31 | Biological foundation models | Literature review and project design |
| Jan 1–5 | Deep learning fundamentals | PBMC cell-type classification |
| Jan 6–7 | Autoencoders and VAEs | Cellular representation learning |
| Jan 8–9 | scVI | Probabilistic modeling and integration |
| Jan 10 | Review | Documentation and knowledge assessment |
| Jan 11–14 | Attention and transformers | Transformer implementation |
| Jan 15–16 | scGPT | Pretrained cellular embeddings |
| Jan 17 | Review | Model evaluation |
| Jan 18 | Transfer learning | scGPT-based classification |
| Jan 19–21 | Geneformer | Tokenization, embeddings and model adaptation |
| Jan 22 | Model benchmarking | Comparative evaluation |
| Jan 23–26 | AlphaGenome | DNA sequence-to-function prediction |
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
- AlphaGenome2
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
