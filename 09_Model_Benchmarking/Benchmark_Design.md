# Single-cell multiome benchmark design

**Status** — Protocol draft. No measured results yet.

Use synthetic data first. If authorized, the [10x PBMC Multiome dataset](https://www.10xgenomics.com/datasets/pbmc-from-a-healthy-donor-granulocytes-removed-through-cell-sorting-10-k-1-standard-2-0-0) provides paired nuclear RNA and ATAC for pipeline checks. Its single donor cannot establish cross-donor generalization.

## A. Predict cell identity

| Comparison | Inputs | Evaluation question |
| --- | --- | --- |
| Logistic regression and MLP | RNA, ATAC, then both | Does either modality add predictive information? |
| scVI and [MultiVI](../04_Generative_Models/MultiVI.md) | RNA vs paired RNA and ATAC | Does joint representation improve held-out performance? |
| scGPT and Geneformer | Checkpoint-compatible RNA | How do frozen embeddings compare with PCA under the same classifier? |

Use an independently annotated multi-donor cohort for formal testing. Partition by donor, fit transformations on training data, tune on validation data and freeze choices before testing. Check label provenance and pretraining overlap. Report per-donor macro-F1, balanced accuracy, per-class recall, runtime and memory. Evaluate adaptation separately. Compare methods within the same input budget before attributing gains to architecture.

## B. Predict regulatory activity

Use [AlphaGenome 2](../08_AlphaGenome2/README.md) to predict accessibility from genomic sequence and cell-state context. Compare matched, reference and mismatched conditioning over predefined regions. Use observed paired ATAC as the target. Report per-donor differences in Spearman correlation and check whether accessibility contrasts between cell types agree. Include appropriate background regions for precision-recall analysis.

Avoid causal claims from attention or motif enrichment alone. Document uncertainty across biological replicates and limitations of nuclear RNA conditioning.
