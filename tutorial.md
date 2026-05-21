# Methods

**Author:** Uzair Malik | MS Bioinformatics, NUST  
**Analysis Tool:** Scanpy v1.9+ | Python 3.10+

---

## Dataset

The PBMC3k dataset consists of 2,700 peripheral blood mononuclear cells from a healthy donor, sequenced using the 10x Genomics Chromium v2 chemistry. Raw gene expression data were provided as a sparse UMI count matrix (2,700 cells × 32,738 genes) in 10x HDF5 format and loaded using `scanpy.datasets.pbmc3k()`.

---

## Quality Control

Initial QC filtering was applied at both the cell and gene level:

- **Gene filtering:** Genes detected in fewer than 3 cells were removed to eliminate sparse, unreliable features.
- **Cell filtering:** Cells with fewer than 200 detected genes (likely empty droplets) or more than 2,500 detected genes (likely doublets) were excluded.
- **Mitochondrial filtering:** The fraction of counts mapping to mitochondrial genes (`MT-` prefix) was computed per cell using `sc.pp.calculate_qc_metrics()`. Cells with >5% mitochondrial content were excluded as they likely represent damaged or apoptotic cells.

QC metrics were visualised as violin plots and scatter plots prior to applying thresholds.

---

## Normalisation and Log-Transformation

Filtered cells were normalised to a total count of 10,000 UMIs per cell using `sc.pp.normalize_total(target_sum=1e4)`, equalising library size differences. Counts were then log1p-transformed (`sc.pp.log1p()`) to stabilise variance across the expression range. The pre-processed count matrix was stored in `adata.raw` for later retrieval during visualisation.

---

## Highly Variable Gene Selection

Highly variable genes (HVGs) were identified using `sc.pp.highly_variable_genes()` with parameters `min_mean=0.0125`, `max_mean=3`, `min_disp=0.5`. These thresholds select genes that are both sufficiently expressed and show meaningful variation across cells. Approximately 1,800 HVGs were retained for downstream analysis, focusing on biologically informative features while reducing noise from constitutively expressed or lowly detected genes.

---

## Regression and Scaling

To remove technical confounders, the effects of total UMI counts and mitochondrial gene fraction were linearly regressed out using `sc.pp.regress_out()`. The resulting residuals were scaled to zero mean and unit variance per gene (`sc.pp.scale(max_value=10)`), with expression values clipped at 10 standard deviations to prevent outliers from dominating PCA.

---

## Principal Component Analysis (PCA)

PCA was performed on the scaled HVG matrix using `sc.tl.pca(svd_solver='arpack', n_comps=50)`. The variance explained by each principal component was assessed via an elbow plot. The top **40 PCs** were selected for neighbourhood graph construction, as the elbow in the variance curve plateaus beyond this point, indicating that additional components capture noise rather than biological signal.

---

## Neighbourhood Graph Construction

A k-nearest neighbour (kNN) graph was constructed in PCA-reduced space using `sc.pp.neighbors(n_neighbors=10, n_pcs=40)`. This graph serves as the shared input for both the clustering algorithm and the UMAP/t-SNE embedding routines. A neighbourhood size of k=10 provides a balance between local and global structure.

---

## Dimensionality Reduction for Visualisation

Two 2D embeddings were generated for visualisation:

- **UMAP** (Uniform Manifold Approximation and Projection): `sc.tl.umap(random_state=42)` — preserves both local and global structure.
- **t-SNE** (t-distributed Stochastic Neighbour Embedding): `sc.tl.tsne(random_state=42)` — emphasises local neighbourhood relationships.

Both methods were applied to the same kNN graph to enable direct comparison.

---

## Clustering

Unsupervised graph-based clustering was performed using the **Leiden algorithm** (`sc.tl.leiden(resolution=0.5, random_state=42)`), which guarantees well-connected community detection. A resolution parameter of 0.5 was selected after visual inspection of the UMAP, producing clusters that correspond to known PBMC populations without over-fragmentation.

---

## Marker Gene Identification and Cell Type Annotation

Clusters were annotated by examining the expression of canonical PBMC marker genes using dot plots, stacked violin plots, and UMAP overlays. The following marker genes were used for annotation:

| Cell Population | Marker Genes |
|-----------------|-------------|
| CD4+ T (Naive) | IL7R, CCR7, SELL, TCF7, LEF1 |
| CD4+ T (Memory) | IL7R, S100A4 |
| CD8+ T Cells | CD8A, CD8B, CD3D |
| B Cells | MS4A1, CD79A |
| CD14+ Monocytes | CD14, LYZ, CST3, LGALS3 |
| FCGR3A+ Monocytes | FCGR3A, MS4A7 |
| NK Cells | GNLY, NKG7 |
| DC / Platelets | FCER1A, PPBP |

Cell type labels were assigned based on concordance between cluster membership and marker gene specificity.

---

## Software and Versions

| Package | Version |
|---------|---------|
| Python | 3.10+ |
| Scanpy | 1.9+ |
| AnnData | 0.9+ |
| NumPy | 1.24+ |
| Pandas | 1.5+ |
| Matplotlib | 3.7+ |
| Seaborn | 0.12+ |
| leidenalg | 0.10+ |
| python-igraph | 0.10+ |
