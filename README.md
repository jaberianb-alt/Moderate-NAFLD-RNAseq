
RNA-seq NAFLD Documentation
RNA-seq Transcriptomic Analysis
Moderate NAFLD vs Healthy Control
This document provides a comprehensive documentation of the RNA-seq analysis comparing Moderate NAFLD and Healthy Control. All analysis steps were performed on the Galaxy Server, and the purpose of this file is to present the final results, QC, summaries, and biological interpretation.
1. Overview
The study aimed to identify gene expression changes associated with NAFLD and to uncover the biological pathways involved in the disease. This file includes:
• Complete QC report
• Alignment and counting
• DESeq2 results
• Volcano plot and Heatmap
• Functional enrichment
• Biological interpretation
2. Workflow Summary (Galaxy-Based)
All analysis steps were executed on Galaxy, and this file serves solely as Documentation.
Key steps: 1. FastQC 2. Cutadapt 3. STAR Alignment 4. Infer Experiment (strandness) 5. featureCounts 6. DESeq2 7. Visualization (volcano/heatmap) 8.
Functional Enrichment
 

3. Quality Control (FastQC)
QC results indicated: - Excellent read quality - Uniform read lengths - Absence of poor-quality bases - Suitability for downstream analysis
4. Alignment (STAR)
• Reference: GRCh38
• sjdbOverhang = 75
• All samples achieved successful alignment
5. Strandedness
Using the Infer Experiment tool, it was determined that: - Libraries are reverse-stranded - Counting was performed accordingly
6. Gene Counting (featureCounts)
Summary of sample performance: - Assigned rate: 71–79% - Multi-mapping: Approximately 15–18% - NoFeature: Approximately 3%
These values are standard and acceptable for RNA-seq.
7. Differential Expression (DESeq2)
DESeq2 results revealed significant differential expression between the two groups.
Examples of significant genes:
• ENSG00000225972.1 → log2FC = −10.72• ENSG00000198074.12 → log2FC = +8.61• ENSG00000289901.2 → log2FC = −8.47
 

All important genes had a padj < 0.05. 
File: DESeq2 results.txt
8. Volcano Plot
The Volcano plot showed clear separation between Up/Down regulated genes. Key genes: - IGFBP1 - IRS2 - DUSP1 - GADD45B - FASN - AKR1B10 
File: Volcano Plot PDF
9. Heatmap
The heatmap demonstrated strong sample clustering.
Prominent genes: - MS4A7 - RGS5 - CEBPD - FASN - AKR1B10 File: heatmap.png
10. Functional Enrichment Analysis
Based on the Metascape file: 
Highly activated pathways: - Extracellular matrix organization - Matrisome remodeling - Lipid metabolism - Cholesterol metabolism - Inflammatory response- Cytokine signaling - TNF signaling - PI3K-Akt pathway - MAPK signaling - Insulin signaling - Apoptosis / stress response 
File: Enrichment_heatmap_HeatmapSelectedGOTop100.pdf
 

11. Biological Interpretation
The synthesis of results indicates that Moderate NAFLD exhibits a gene signature including:
• Dysregulation of lipid/cholesterol metabolism• Activation of inflammatory signaling
• Remodeling of the extracellular matrix
• Impairment in insulin/PI3K/Akt signaling
• Activation of stress and apoptosis
This pattern is consistent with the pathological mechanisms of NAFLD.
12. Repository Structure
qc/

results/

readme-assets/

docs/

metadata/
13. Notes
• This project does not include any scripts.
• All steps were executed with Galaxy.
• This file is for Documentation and reproducibility purposes only.
14. Conclusion
This transcriptomic analysis demonstrated that Moderate NAFLD involves metabolic, inflammatory, ECM remodeling, and stress response alterations, and can serve as a foundation for further studies in the field of NAFLD.
