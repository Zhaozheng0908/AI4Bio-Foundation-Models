# AlphaGenome 2 — RNA-conditioned accessibility prediction

January 23–27, 2027 · Planned study

**Question** — Does a matched RNA profile improve chromatin accessibility predictions over a reference cell-type condition?

Use a fixed human genomic interval and supply one cell-state condition per prediction. For expression conditioning, prepare a human AnnData object with raw integer UMI counts in `X` and Ensembl gene IDs in `var_names`. The [official tutorial](https://www.alphagenomedocs.com/colabs/v2/conditioning_on_single_cell_data.html) describes sampling up to 256 cells per call and recommends at least 16 when available. Record sampling seeds, donor, cell type and whether the measurements come from nuclei.

## Planned comparison

1. Fix the reference genome, evaluation intervals and compatible accessibility track before inspecting results.
2. Compare a reference condition, matched RNA and mismatched cell-type RNA on the same intervals.
3. Request `SC_ATAC` and record the checkpoint, output units, resolution, track and imputation status.
4. Reserve measured ATAC for evaluation. Aggregate paired nuclei by donor and cell type and align observed and predicted signals to the same windows.
5. Report rank correlations and the matched-minus-reference difference by donor and cell type. Check genome holdout eligibility separately from donor independence.

## Access and reproducibility

Review the [official FAQ](https://www.alphagenomedocs.com/faqs.html) and [v2 API](https://www.alphagenomedocs.com/api/models_v2.html) before inference. Use approved data and keep API credentials outside Git. Direct research API outputs must not be used to train models. If access or data transfer is restricted, use a synthetic local mock to check the analysis and label it accordingly.

[Day 04](../learning_journal/2026-12-31.md) · [Benchmark design](../09_Model_Benchmarking/Benchmark_Design.md)
