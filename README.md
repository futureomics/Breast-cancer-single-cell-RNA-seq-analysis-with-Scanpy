# Breast cancer single-cell RNA-seq analysis with Scanpy

 [Explore GSE161529 on NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE161529)

This Google Colab notebook explores how cells cluster by gene expression in four samples from GSE161529. It uses Scanpy to visualize cell neighborhoods, rank markers for each cluster and compare their expression with breast tissue and immune cell markers. A final GSEApy analysis tests for enriched biological processes in cluster 0.


# 🧬 Breast Cancer Single-Cell RNA Sequencing Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Bioinformatics](https://img.shields.io/badge/Bioinformatics-Genomics-green)
![Google Colab](https://img.shields.io/badge/Google-Colab-orange?logo=googlecolab&logoColor=white)
![scRNA-seq](https://img.shields.io/badge/Sequencing-scRNA--seq-blueviolet)
![Scanpy](https://img.shields.io/badge/Analysis-Scanpy-purple)
![AnnData](https://img.shields.io/badge/Data-AnnData-teal)
![Breast Cancer](https://img.shields.io/badge/Cancer-Breast%20Cancer-ff69b4)
[![GEO](https://img.shields.io/badge/NCBI%20GEO-GSE161529-blue)](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE161529)
![UMAP](https://img.shields.io/badge/Visualization-UMAP-orange)
![Leiden](https://img.shields.io/badge/Clustering-Leiden-success)
![PCA](https://img.shields.io/badge/Dimensionality%20Reduction-PCA-informational)
![DEG](https://img.shields.io/badge/Differential%20Expression-Wilcoxon-red)
![GSEApy](https://img.shields.io/badge/Enrichment-GSEApy-darkgreen)
![GO](https://img.shields.io/badge/Functional%20Analysis-Gene%20Ontology-purple)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy&logoColor=white)
[![YouTube](https://img.shields.io/badge/YouTube-Future%20Omics-red?logo=youtube&logoColor=white)](https://www.youtube.com/@Bioinformatics_Made_Easy?sub_confirmation=1)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Dr.%20Nilofer%20Shaikh-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=iH5LZyUAAAAJ&hl=en)
![Author](https://img.shields.io/badge/Author-Dr.%20Nilofer%20Shaikh-darkblue)


## Saved run

The notebook discovered 69 samples and selected the first four with `SUBSET_GSMS = gsms[:4]` — `GSM4909253`, `GSM4909254`, `GSM4909255` and `GSM4909256`.

| Stage | Cells | Features |
| --- | ---: | ---: |
| Combined counts | 23,173 | 33,538 |
| After quality control | 22,336 | 23,218 |

Leiden clustering produced **14 clusters** (0–13). The cluster 0 enrichment test returned **no significant GO Biological Process terms**. These observations describe the saved subset only.

<img width="996" height="1826" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/250fe5d5-87df-45cb-a99c-3cbb1aff196c" />




## Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and select **File → Upload notebook**. Choose `scRNA-seq Analysis.ipynb`.
2. Run the installation cells. If the `bs4` import fails, run `%pip install beautifulsoup4` in a new cell.
3. Run the download and extraction cells. The raw GEO archive is about 2.25 GB. Allow additional disk space for extraction, count matrices and results.
4. Review the feature reference and sample selection in the loading cell. To analyze specific samples, replace `gsms[:4]` with an explicit list of GSM accessions. The subset selection happens after download.
5. Run the remaining cells in order. Enrichment requires internet access to Enrichr. Download the results and figures before the Colab runtime resets.

The notebook uses `/content/` paths and `google.colab.files.download`. For local Jupyter use, change the base and output paths and remove the Colab imports and download calls. Package versions are unpinned, so reruns may differ.

## Analysis workflow

| Step | Method and settings |
| --- | --- |
| Import | Read sparse Matrix Market counts, barcodes and features. Combine samples in AnnData and retain GSM identifiers. |
| Quality control | Keep cells with at least 200 detected genes and less than 20% mitochondrial counts. Keep genes detected in at least three cells. |
| Normalization | Preserve counts in `adata.layers["counts"]`, normalize each cell to 10,000 total counts and apply `log1p`. |
| Feature selection and PCA | Select up to 2,000 highly variable genes using GSM as the batch key, then recompute PCA. |
| Visualization and clustering | Build a graph with 15 neighbors and 30 PCs. Compute UMAP and run Leiden at resolution 0.5. |
| Marker discovery | Compare each cluster with the remaining cells using the Wilcoxon rank-sum test. Inspect dot plots, violin plots and volcano plots. |
| Cell-type review | Compare markers such as EPCAM, CD3D and COL1A1 across clusters. The annotated UMAP uses a manually defined cluster-to-cell-type mapping. |
| Enrichment | Submit cluster 0 genes with adjusted p < 0.05 and log2 fold change ≥ 0.25 to Enrichr using `GO_Biological_Process_2023`. |

Cluster markers describe differences between groups of cells. The notebook does not test treatment or disease effects across independent donors. Reassess the manual labels after reclustering because cluster numbers can change.

## Output files

The main results directory is `/content/scRNA_GSE161529/results/`.

| File in results | Contents |
| --- | --- |
| `GSE161529_combined_raw.h5ad` | Combined counts before QC |
| `GSE161529_combined_normalized.h5ad` | Separate normalized copy before QC |
| `GSE161529_normalized.h5ad` | Filtered, normalized data with PCA, saved before clustering and annotation |
| `recommended_deg_results.csv` | Cluster marker statistics with gene identifiers |
| `deg_with_features_4_5.csv` | Marker table with available feature metadata |
| `Volcano_Cluster_*.png` | Per-cluster volcano plots |
| `Cluster_0_GO_enrichment.csv` | Significant GO terms, which may be empty |
| `Cluster_0_GO_enrichment_plot.png` | Generated only when significant terms are available |

The notebook also writes the top 20 markers per cluster to `outputs/marker_genes.csv` and saves Scanpy plots under `figures/`, relative to the working directory.

To retain UMAP coordinates, Leiden assignments and manual labels, optionally run this after the annotation cell while `adata` remains in memory.

```python
adata.write_h5ad(RESULTS / "GSE161529_annotated.h5ad")
```



<img width="4512" height="1435" alt="download" src="https://github.com/user-attachments/assets/39f0a155-4be5-4616-a74b-2993f582f2ee" />



<img width="1484" height="2080" alt="download (1)" src="https://github.com/user-attachments/assets/dd993045-c112-4c58-805e-caa4273b7d60" />


<img width="2145" height="1131" alt="download (2)" src="https://github.com/user-attachments/assets/710facc1-ee86-44c0-a8d2-2fd2177b1656" />


<img width="1403" height="1115" alt="download (3)" src="https://github.com/user-attachments/assets/aaf3432e-aaf0-40c3-a892-296bcdf87f84" />

<img width="10373" height="1606" alt="download (4)" src="https://github.com/user-attachments/assets/0b020a11-018b-4539-885b-6a715571246c" />


<img width="11354" height="868" alt="download (5)" src="https://github.com/user-attachments/assets/b5af1d31-de1e-4303-bdd1-dc25c630a2aa" />





**👩‍🔬 Author**
Dr. Nilofer Shaikh

Researcher | Bioinformatics | Computational Biology | Genomics | Multi-Omics Data Analysis


**Future Omics — Bioinformatics Made Easy**

Google Scholar
YouTube Channel
Subscribe to Future Omics



**🤝 Contributions**
Contributions, suggestions, and improvements are welcome. Feel free to open an issue or submit a pull request.


**⭐ Support**
If you find this repository useful, consider giving it a star and sharing it with the bioinformatics research community.

Follow Future Omics — Bioinformatics Made Easy for more bioinformatics pipelines, computational biology tutorials, and genomics workflows.
