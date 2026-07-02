README_Moderate_NAFLD_RNAseq
Overview
This repository contains a reproducible RNA-seq analysis pipeline and results comparing Moderate NAFLD samples vs Healthy Controls. All analyses were performed using the Galaxy Europe Server, without custom scripts. This README provides workflow details, dataset structure, and biological interpretation.
Workflow Summary (Galaxy-Based)
The analysis follows these major steps:
1. Quality Control using FastQC.
2. Adapter trimming using Cutadapt/Trimmomatic.
3. Read alignment to human genome GRCh38 using HISAT2. 
4. Gene-level quantification using featureCounts.
5. Differential expression analysis using DESeq2.
6. Functional enrichment analysis using Metascape.
A fully reproducible Galaxy workflow file (.ga) is available in the workflow/ folder.
Repository Structure
.

├── data/                                                        # Raw input files (counts + metadata)

├── qc/                                                          # FastQC (raw + trimmed) + MultiQC

├── results/

│   ├── 01_diff_expression/                                      # DESeq2 results and normalized counts

│   └── 02_functional_enrichment/                                # Metascape enrichment tables + heat

├── figures/                                                     # Volcano plot, expression heatmap, QC 

└── workflow/                                                    # Galaxy workflow (.ga)


Differential Expression Results
DESeq2 identified significantly altered genes (padj < 0.05). Key examples:
• Up‑regulated: IGFBP1, IRS2, DUSP1, FASN
• Down‑regulated: MS4A7, RGS5, CEBPD
Volcano plot and heatmap figures are available in the figures/ folder.
Functional Enrichment Results
Top enriched biological pathways:
• Extracellular matrix organization
• Cholesterol and lipid metabolism
• Inflammatory response
• PI3K‑Akt and MAPK signaling
The enrichment results table (Top20_Enrichment_Table.csv) and heatmap PDF are included.
Biological Interpretation
The transcriptomic profile reflects major NAFLD hallmarks:
• ECM remodeling and fibrosis initiation.
• Lipid metabolic dysregulation, especially cholesterol biosynthesis.
• Inflammatory signaling activation, linking hepatocyte stress to disease progression.
These findings agree with known NAFLD molecular mechanisms.
Reproducibility
To reproduce the pipeline:
1. Upload the .ga workflow file found in workflow/ to your Galaxy instance.
2. Provide FASTQ or count files.
3. Execute the workflow — parameters will match exactly.
No custom code was used.
Author
B. Jaberian Asl MSc Clinical Biochemistry — Freelance RNA‑seq Analyst
