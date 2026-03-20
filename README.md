# Temra–IL7R Senescence: scRNA-seq Analysis Pipeline

> **Associated Publication:**
> Pereira, De Maeyer, Covre, Nehar-Belaid et al. *Nature Immunology*, 2020
> **Sestrins induce natural killer function in senescent-like CD8+ T cells**
> [PMID: 32231301](https://pubmed.ncbi.nlm.nih.gov/32231301/) | [DOI: 10.1038/s41590-020-0643-3](https://doi.org/10.1038/s41590-020-0643-3)

---

## Abstract

Aging is associated with remodeling of the immune system to enable the maintenance of life-long immunity. In the CD8+ T cell compartment, aging results in the expansion of highly differentiated cells that exhibit characteristics of cellular senescence. Here we found that CD27⁻CD28⁻CD8+ T cells lost the signaling activity of the T cell antigen receptor (TCR) and expressed a protein complex containing the agonistic natural killer (NK) receptor NKG2D and the NK adaptor molecule DAP12, which promoted cytotoxicity against cells that expressed NKG2D ligands. Immunoprecipitation and imaging cytometry indicated that the NKG2D–DAP12 complex was associated with sestrin 2. The genetic inhibition of sestrin 2 resulted in decreased expression of NKG2D and DAP12 and restored TCR signaling in senescent-like CD27⁻CD28⁻CD8+ T cells. Therefore, during aging, sestrins induce the reprogramming of non-proliferative senescent-like CD27⁻CD28⁻CD8+ T cells to acquire a broad-spectrum, innate-like killing activity.

---

## Experimental Design

Single-cell RNA sequencing (scRNA-seq) was used to investigate the transcriptomes of ~62,000 CD8+ T cells isolated from **six healthy older donors (72–88 years old)**. CD8+IL-7R+ and CD8+IL-7R− T cells were sorted from each donor, resulting in **12 samples** total.

---

## Data Availability

| Data Type | Repository | Accession |
|---|---|---|
| scRNA-seq | [European Genome-Phenome Archive (EGA)](https://ega-archive.org/studies/EGAS00001004255) | `EGAS00001004255` |
| Microarray | [NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE98640) | `GSE98640` |

> ⚠️ scRNA-seq data access must be requested via the EGA link above.

---

## Repository Contents

| File | Description |
|---|---|
| [`aggregate.sh`](./aggregate.sh) | Shell script to aggregate Cell Ranger outputs across samples |
| [`libaries.csv`](./libaries.csv) | Library/sample manifest used for Cell Ranger aggregation |
| [`Sample_info_CD8T_IL7R_03252022.xlsx`](./Sample_info_CD8T_IL7R_03252022.xlsx) | Sample metadata sheet |
| [`DoubletRemoval_Scrublet.ipynb`](./DoubletRemoval_Scrublet.ipynb) | Jupyter notebook for doublet detection and removal using Scrublet |
| [`Pipeline-BatchCorrection.ipynb`](./Pipeline-BatchCorrection.ipynb) | Jupyter notebook for main scRNA-seq pipeline including batch correction |
| [`meta_data_figure2a.csv`](./meta_data_figure2a.csv) | Cell-level metadata used to reproduce Figure 2a |
| [`meta_data_figure3b.csv`](./meta_data_figure3b.csv) | Cell-level metadata used to reproduce Figure 3b |

---

## Pipeline Overview

1. **Aggregation** — Cell Ranger outputs are aggregated using `aggregate.sh` and the `libaries.csv` manifest.
2. **Doublet Removal** — `DoubletRemoval_Scrublet.ipynb` identifies and removes likely doublets using [Scrublet](https://github.com/swolock/scrublet).
3. **Batch Correction & Downstream Analysis** — `Pipeline-BatchCorrection.ipynb` performs normalization, dimensionality reduction, clustering, and batch correction.

---

## Citation

If you use this pipeline or data, please cite:

> Pereira, B.I., De Maeyer, R.P.H., Covre, L.P., Nehar-Belaid, D., et al. (2020).
> Sestrins induce natural killer function in senescent-like CD8+ T cells.
> *Nature Immunology*, 21, 684–694.
> https://doi.org/10.1038/s41590-020-0643-3
