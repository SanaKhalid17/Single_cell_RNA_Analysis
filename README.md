# PBMC3k Single-Cell RNA-seq Analysis using Scanpy

Comprehensive single-cell RNA sequencing (scRNA-seq) analysis of the PBMC3k dataset using the Scanpy ecosystem in Python. This repository demonstrates a complete workflow including preprocessing, quality control, highly variable gene selection, dimensionality reduction, clustering, marker gene analysis, and immune cell type annotation.

---

# Project Overview

This project performs an end-to-end analysis of the canonical PBMC3k dataset from 10x Genomics. The workflow follows standard scRNA-seq analytical procedures and reproduces biologically meaningful immune cell populations using graph-based clustering and marker gene annotation.

Major objectives of this project:

* Perform rigorous quality control filtering
* Identify highly variable genes (HVGs)
* Construct PCA and nearest-neighbour graphs
* Perform Leiden clustering
* Generate UMAP and t-SNE embeddings
* Annotate immune cell populations using canonical marker genes
* Visualise cluster-specific gene expression patterns
* Quantify PBMC cell type composition

---

# Dataset

## PBMC3k Dataset

* Source: 10x Genomics
* Cells: ~2700 PBMCs
* Genes: ~32,000
* Technology: Chromium Single Cell 3′ v2

Dataset loaded directly from Scanpy:

```python
import scanpy as sc
adata = sc.datasets.pbmc3k()
```

---

# Repository Structure

```bash
PBMC3k-scRNAseq/
│
├── notebooks/
│   └── scRNA_seq_PBMC3k.ipynb
│
├── methods/
│   └── methods.md
│
├── figures/
│   ├── qc_scatter.png
│   ├── qc_violin.png
│   ├── hvg_plot.png
│   ├── pca_variance.png
│   ├── umap_louvain.png
│   ├── tsne_louvain.png
│   ├── umap_celltype.png
│   ├── marker_genes_heatmap.png
│   ├── marker_genes_dotplot.png
│   ├── stacked_violin_markers.png
│   ├── umap_marker_expression.png
│   └── celltype_proportions.png
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

# Workflow Summary

## 1. Quality Control

Cells and genes were filtered using standard scRNA-seq QC thresholds:

* Genes detected in fewer than 3 cells removed
* Cells with:

  * <200 genes
  * > 2500 genes
  * > 5% mitochondrial counts
    > excluded

### QC Visualisations

* Violin plots
* Scatter plots
* Mitochondrial content filtering

---

## 2. Normalisation and Log Transformation

Counts were normalised to 10,000 UMIs per cell:

```python
sc.pp.normalize_total(adata, target_sum=1e4)
```

followed by logarithmic transformation:

```python
sc.pp.log1p(adata)
```

---

## 3. Highly Variable Gene (HVG) Selection

HVGs identified using dispersion-based filtering:

```python
sc.pp.highly_variable_genes(
    adata,
    min_mean=0.0125,
    max_mean=3,
    min_disp=0.5
)
```

A total of 119 HVGs retained after integrating biologically relevant marker genes.

---

## 4. Regression and Scaling

Technical effects removed:

* Total UMI counts
* Mitochondrial gene percentage

Scaling performed using:

```python
sc.pp.scale(adata, max_value=10)
```

---

## 5. Principal Component Analysis (PCA)

PCA computed using 50 principal components.

Selected:

* 40 PCs
* ~45.9% cumulative variance explained

---

## 6. Graph Construction

Neighbourhood graph generated using:

```python
sc.pp.neighbors(
    adata,
    n_neighbors=10,
    n_pcs=40
)
```

---

## 7. Dimensionality Reduction

### UMAP

```python
sc.tl.umap(adata)
```

### t-SNE

```python
sc.tl.tsne(adata)
```

---

## 8. Clustering

Leiden graph-based clustering performed using:

```python
sc.tl.leiden(
    adata,
    resolution=0.5,
    random_state=42
)
```

Result:

* 8 biologically distinct clusters identified

---

# Cell Type Annotation

Clusters annotated using canonical PBMC marker genes.

| Cell Type         | Marker Genes     |
| ----------------- | ---------------- |
| CD4+ T (Naive)    | IL7R, CCR7, SELL |
| CD4+ T (Memory)   | IL7R, S100A4     |
| CD8+ T Cells      | CD8A, CD8B       |
| B Cells           | MS4A1, CD79A     |
| CD14+ Monocytes   | CD14, LYZ, CST3  |
| FCGR3A+ Monocytes | FCGR3A, MS4A7    |
| NK Cells          | GNLY, NKG7       |
| DC / Platelets    | FCER1A, PPBP     |

---

# Identified PBMC Cell Populations

Final immune populations identified:

* CD4+ T (Naive)
* CD4+ T (Memory)
* CD8+ T Cells
* B Cells
* CD14+ Monocytes
* FCGR3A+ Monocytes
* NK Cells
* DC / Platelets

---

# Visualisations Included

## Quality Control

* QC scatter plots
* QC violin plots

## Feature Selection

* HVG dispersion plot
* PCA variance plots

## Clustering and Embedding

* UMAP embeddings
* t-SNE embeddings
* Leiden cluster visualisations

## Marker Gene Analysis

* Heatmaps
* Dot plots
* Stacked violin plots
* UMAP expression overlays

## Cell Composition

* Bar charts
* Pie charts

---

# Figures

## QC Scatter Plot

```bash
figures/qc_scatter.png
```

## QC Violin Plot

```bash
figures/qc_violin.png
```

## HVG Plot

```bash
figures/hvg_plot.png
```

## PCA Variance Plot

```bash
figures/pca_variance.png
```

## Leiden UMAP

```bash
figures/umap_louvain.png
```

## Leiden t-SNE

```bash
figures/tsne_louvain.png
```

## Annotated Cell Type UMAP

```bash
figures/umap_celltype.png
```

## Marker Heatmap

```bash
figures/marker_genes_heatmap.png
```

## Marker Dot Plot

```bash
figures/marker_genes_dotplot.png
```

## Marker Violin Plot

```bash
figures/stacked_violin_markers.png
```

## Marker UMAP Expression

```bash
figures/umap_marker_expression.png
```

## Cell Type Composition

```bash
figures/celltype_proportions.png
```

---

# Tools and Libraries Used

## Core Analysis Framework

| Tool    | Purpose                      |
| ------- | ---------------------------- |
| Scanpy  | Single-cell RNA-seq analysis |
| AnnData | Annotated matrix storage     |
| NumPy   | Numerical computation        |
| Pandas  | Data manipulation            |
| SciPy   | Scientific computing         |

---

## Machine Learning and Statistics

| Tool          | Purpose            |
| ------------- | ------------------ |
| scikit-learn  | PCA, t-SNE         |
| leidenalg     | Leiden clustering  |
| python-igraph | Graph construction |
| UMAP-learn    | UMAP embeddings    |

---

## Visualisation Libraries

| Tool       | Purpose                   |
| ---------- | ------------------------- |
| Matplotlib | Plotting                  |
| Seaborn    | Statistical visualisation |

---

# Software Environment

| Software      | Version |
| ------------- | ------- |
| Python        | 3.10+   |
| Scanpy        | 1.9+    |
| AnnData       | 0.9+    |
| NumPy         | 1.24+   |
| Pandas        | 1.5+    |
| Matplotlib    | 3.7+    |
| Seaborn       | 0.12+   |
| leidenalg     | 0.10+   |
| python-igraph | 0.10+   |

---

# Installation

Clone repository:

```bash
git clone https://github.com/yourusername/PBMC3k-scRNAseq.git
cd PBMC3k-scRNAseq
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# Running the Notebook

Launch Jupyter notebook:

```bash
jupyter notebook notebooks/scRNA_seq_PBMC3k.ipynb
```

---

# Key Outcomes

* Successful preprocessing of PBMC scRNA-seq data
* Identification of biologically meaningful immune populations
* Robust clustering using Leiden community detection
* Marker-driven annotation of PBMC subsets
* High-quality visualisation of immune cell heterogeneity

---

# References

* Wolf FA, Angerer P, Theis FJ. SCANPY: large-scale single-cell gene expression data analysis. Genome Biology (2018).
* 10x Genomics PBMC3k dataset.

