# An Expression-State-Aware Framework for Computational Prioritization of *Plasmodium falciparum* Vaccine Candidates

## Project overview

This repository accompanies a computational framework developed to support the prioritization and comparative assessment of *Plasmodium falciparum* vaccine candidates by integrating antigen expression-related evidence with other biological evidence.

Conventional candidate-prioritization approaches often emphasize sequence-based, structural, functional, or immunological properties. This framework adds an expression-state-aware perspective by organizing available transcriptomic and chromatin-related evidence and examining how these evidence types can inform the interpretation of candidate antigen expression.

The repository contains:

- A consolidated candidate master table compiled from four published computational prioritization studies.
- Candidate-level transcriptomic expression summaries.
- A structured assessment of biological evidence.
- An integrated evidence synthesis and expression-state interpretation for a selected candidate subset.
- Candidate-level chromatin-state analyses based on the published *P. falciparum* chromatin-state maps reported by Brown et al. (2026).

The framework is intended to support transparent evidence integration and candidate assessment. It does **not** directly predict vaccine efficacy or establish protective immunity.

## Repository contents

All files are currently located in the repository root.

| File | Description |
|---|---|
| `Malaria_Vaccine_Candidate_Master_Table.xlsx` | Consolidated dataset containing 224 unique candidate proteins collected from four published computational prioritization studies. |
| `Supplementary Table S1.xlsx` | Candidate-level expression summary derived from the single-cell transcriptomic measurements reported by Chou et al. (2024). |
| `Supplementary Table S2.xlsx` | Evidence synthesis table integrating the available evidence for the selected candidate subset. |
| `Supplementary Table S3.xlsx` | Structured assessment of biological evidence available for the consolidated candidate set. |
| `Supplementary Table S4.xlsx` | Supporting interpretation of the integrated evidence and rationale for expression-state assessment in the selected candidate subset. |
| `Brown_2026_candidate_chromatin_state_extraction.xlsx` | Candidate-level chromatin-state extraction workbook for 11 selected candidate proteins. It includes the initial start-codon state annotations used as an input for subsequent analysis. |
| `Brown_data_analysis.ipynb` | Jupyter/Google Colab notebook for the candidate-level analysis integrating Brown et al. chromatin-state annotations with genomic annotation and directional RNA-seq evidence. |
| `10hpi_chrom-states.bed` | Brown et al. chromatin-state BED file for the 10 hours post-invasion timepoint. |
| `30hpi_chrom-states.bed` | Brown et al. chromatin-state BED file for the 30 hours post-invasion timepoint. |
| `40hpi_chrom-states.bed` | Brown et al. chromatin-state BED file for the 40 hours post-invasion timepoint. |
| `DATA-PROVENANCE.md` | Detailed documentation of source datasets, processing procedures, analytical contributions, and reuse considerations. |
| `LICENSE` | License information for repository materials, subject to the third-party data and source-material conditions described in `DATA-PROVENANCE.md`. |

## Candidate dataset and evidence organization

### Consolidated candidate set

The candidate master table consolidates candidate nominations from four published computational prioritization studies:

1. Panda and Mahapatra (2017).
2. Singh et al. (2017).
3. Pritam et al. (2019).
4. Chou et al. (2024).

The source-study records were harmonized using canonical *P. falciparum* gene identifiers, and duplicate nominations were consolidated at the gene level. The resulting dataset contains **224 unique candidate proteins** while retaining information that allows candidates to be traced to their original nomination studies.

### Expression summary

Supplementary Table S1 reorganizes the single-cell transcriptomic measurements reported by Chou et al. (2024) into a candidate-oriented summary across the developmental-stage categories available in that study.

The summary includes:

- Proportion of cells with detectable transcript counts.
- Median normalized gene counts.
- Mean normalized gene counts.

These measurements describe transcript detection and abundance in the sampled parasite populations. They do not independently establish protein abundance, localization, surface accessibility, antibody recognition, or protective immune activity.

### Biological evidence and evidence synthesis

Supplementary Table S3 organizes available biological evidence for the consolidated candidate set.

Supplementary Tables S2 and S4 provide a more focused synthesis and interpretation for the selected subset of 11 candidates examined in the chromatin-state analysis. These tables integrate different evidence dimensions and document the rationale and limitations underlying candidate-level interpretation.

## Expression-state framework

The framework uses three operational biological expression-state categories:

- **Constitutively silent**
- **Stochastically switching**
- **Constitutively active**

Candidates for which the available evidence is insufficient to support a confident assignment are designated **Unresolved**. This is an evidence-status designation, not a fourth biological expression state.

Chromatin-state annotations are interpreted as evidence about the regulatory context of a locus. They are not treated as direct measurements of transcription or as proof of a particular expression state. Similarly, transcript detection alone does not establish protein production or antigen availability to the host immune system.

## Brown et al. chromatin-state analysis

### Source data

The chromatin analysis uses the 11-state chromatin-state maps reported by Brown et al. (2026) for selected timepoints of the asexual intraerythrocytic developmental cycle:

- 10 hours post-invasion (10 hpi).
- 30 hours post-invasion (30 hpi).
- 40 hours post-invasion (40 hpi).

The corresponding BED files are included in this repository:

- `10hpi_chrom-states.bed`
- `30hpi_chrom-states.bed`
- `40hpi_chrom-states.bed`

### Candidate subset and analysis

The analysis focuses on 11 selected candidate proteins rather than the complete set of 224 candidates.

The notebook performs genomic coordinate harmonization, candidate gene and coding-sequence mapping, and extraction of chromatin-state information across candidate gene bodies and upstream regions. It also examines chromatin-state distributions in a 600 bp window around candidate start codons and compares the recalculated results with the initial extraction workbook.

The notebook additionally integrates directional RNA-seq signal over candidate coding sequences and compares RNA-related measurements with chromatin-state evidence.

**Important stage-matching limitation:** the RNA-seq and chromatin-state datasets were not generated at identical timepoints or from matched samples. The notebook therefore uses approximate temporal correspondences:

| Directional RNA-seq sample | GEO accession | Approximate chromatin timepoint |
|---|---|---|
| T15 (late ring) | GSM2789033 | 10 hpi |
| T35 (medium schizont) | GSM2789037 | 30 hpi |
| T40 (late schizont) | GSM2789038 | 40 hpi |

These comparisons are exploratory and should not be interpreted as matched-sample multi-omics measurements or as evidence of direct temporal correspondence.

### Running the notebook

The notebook is designed for a Python 3 / Google Colab environment.

It requires the following repository inputs to be available in its working directory:

- The three chromatin-state BED files listed above.
- `Brown_2026_candidate_chromatin_state_extraction.xlsx`, including the `Start-codon states` worksheet.

The notebook downloads the directional RNA-seq tracks, the genomic GFF annotation, and the assembly report from NCBI resources. It uses Python packages including NumPy, pandas, and openpyxl, and calls the `bedtools` command-line utility for interval intersections.

The current notebook uses `/content/Brown_RNAseq` as its working directory (`BASE`). Before running it, place the required repository input files in that directory. The notebook creates `intermediate/` and `results/` subdirectories for intermediate files and generated outputs.

The notebook's output section lists candidate coordinate tables, RNA-seq summaries, chromatin-state distributions, upstream-region summaries, comparison metrics, and the 600 bp start-codon recalculation workbook. These generated outputs should be interpreted together with the input files and the methodological notes in the notebook.

## How to use this repository

1. Start with `Malaria_Vaccine_Candidate_Master_Table.xlsx` to explore the consolidated set of 224 candidates and their source-study information.
2. Consult `Supplementary Table S1.xlsx` for the candidate-level transcriptomic expression summary.
3. Use `Supplementary Table S3.xlsx` to examine the broader biological evidence assessment.
4. Consult `Supplementary Table S2.xlsx` and `Supplementary Table S4.xlsx` for the integrated evidence synthesis and interpretation of the selected candidate subset.
5. Examine `Brown_2026_candidate_chromatin_state_extraction.xlsx` and the three chromatin-state BED files for the source and initial candidate-level chromatin annotations.
6. Use `Brown_data_analysis.ipynb` to inspect the genomic mapping, RNA-seq integration, and chromatin-state analysis workflow.
7. Refer to `DATA-PROVENANCE.md` for detailed source attribution, processing information, and reuse conditions.

## Citation

If you use the framework, its derived tables, or its analysis workflow, please cite the associated review article once its publication details become available, together with the original source studies and datasets relevant to the material used.

Relevant source publications and resources are documented in `DATA-PROVENANCE.md`.

## Data provenance and licensing

The sources, processing history, and reuse considerations for the repository materials are documented in [`DATA-PROVENANCE.md`](./DATA-PROVENANCE.md).

The repository-level `LICENSE` does not override the copyright, licensing, or reuse conditions applicable to third-party datasets, publications, or annotations. Users should consult the provenance document before reusing or redistributing source-derived materials.
