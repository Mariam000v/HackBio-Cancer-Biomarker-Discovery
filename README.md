# Cancer Biomarker Discovery Using RNA-seq

**HackBio Internship 2024 · Clinical Oncology · Biomarker Discovery Track**

Which genes show differences in expression across cancer sample groups, and what biological processes do those genes suggest? This collaborative project explored RNA-seq data from glioblastoma, colon adenocarcinoma and lower-grade glioma to identify potential cancer biomarkers.

## My contribution

My main contribution was RNA-seq analysis for biomarker discovery. Other team members carried out the machine learning analyses. Their notebooks are included alongside the expression analyses to document the full team project.

## RNA-seq analyses

| Study | Focus | Project files |
| --- | --- | --- |
| Glioblastoma | Visualising gene expression patterns and exploring biological processes enriched among upregulated genes | [Notebook](Stage%202%20task/Code%20%28Final%20report%29/Stage_2_Task_FinalReport_HackBio.ipynb) · [Enrichment analysis](Stage%202%20task/Analysis/EnrichmentAnalysis.md) |
| Colon adenocarcinoma (TCGA-COAD) | Processing RNA-seq counts, identifying differentially expressed genes and comparing enriched pathways | [RNA-seq notebook](Stage%203%20task/code/Stage3_HackBio_DGE_TCGA_Biomarker.ipynb) · [Results table](Stage%203%20task/code/biomarker_differential%20analysis_output/Coad_DGE_results_.csv) · [Team report](Stage%203%20task/Analysis%20%28report%29/Stage_3_Analysis.md) |
| Lower-grade glioma (TCGA-LGG) | Examining differences in gene expression between groups defined by IDH mutation status | [RNA-seq notebook](Stage%204%20task/code/Hackbio_Stage4_DatasetPreprocessing_DGE_GliomaIDH%20%281%29.ipynb) · [Team report](Stage%204%20task/Analysis/Main_stage_4_analysis.md) |

## From expression data to candidate biomarkers

The TCGA analyses used R and Bioconductor to match counts to sample metadata, normalise expression and filter low-expression genes. Volcano plots summarised differences in expression, while heatmaps showed how samples clustered.

| Colon adenocarcinoma | Lower-grade glioma |
| --- | --- |
| ![Volcano plot of differential expression in TCGA-COAD](Stage%203%20task/figures/Volcano_DEA_CoadTCGA.png) | ![Volcano plot of differential expression in TCGA-LGG](Stage%204%20task/Images/Volcano_Heatmap_LGG-TCGA.png) |

Functional enrichment provided biological context for the candidate genes. For example, proteolysis was among the processes enriched in the glioblastoma analysis. These exploratory findings would require independent validation before any gene could be used as a clinical biomarker.

## Additional team work

- Machine learning notebooks by other team members — [Colon adenocarcinoma](Stage%203%20task/code/DGE_ML_Stage3_.ipynb) · [Lower-grade glioma](Stage%204%20task/code/Stage4_ML_Final.ipynb)
- Background reading — [TP53 literature review](Stage%200%20task%20%28Literature%20review%3A%20TP53%29%20%20.md) · [Oesophageal carcinoma summary](Stage%201%20task%20-%20oesophageal%20carcinoma%20summary%20.md)
