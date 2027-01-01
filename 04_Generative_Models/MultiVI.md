# MultiVI for paired RNA and ATAC

January 9, 2027 · Planned exercise

For each nucleus, pair an RNA count vector with its ATAC peak measurements. MultiVI learns a shared latent representation from these modalities. Compare that representation with RNA-only scVI using the same cells and downstream classifier.

## Preparation and checks

- Join modalities on sample ID and barcode. Report how many nuclei remain after QC.
- Preserve raw counts and the feature order. Record the genome build, gene identifiers, peak coordinates and batch labels.
- Split by donor before fitting preprocessing. Define the peak set on training data or use a fixed independent reference.
- Record the scvi-tools version, model settings and random seed. Check the [official MultiVI tutorial](https://docs.scvi-tools.org/en/latest/tutorials/notebooks/multimodal/MultiVI_tutorial.html) before installation.
- Specify how held-out donors will be mapped. Report query adaptation separately from frozen inductive evaluation.

[Benchmark design](../09_Model_Benchmarking/Benchmark_Design.md)
