# An Expression-State-Aware Framework for Computational Prioritization of *Plasmodium falciparum* Vaccine Candidates

## Overview

This repository provides the data tables, supporting analyses, and candidate-level evidence assessments developed for an expression-state-aware framework for the computational prioritization of *Plasmodium falciparum* vaccine candidates.

Conventional computational prioritization approaches commonly integrate sequence-based, structural, genomic, and immunological features to identify potential vaccine candidates. However, the biological relevance of a candidate also depends on its expression across parasite developmental stages and populations, as well as the regulatory context associated with its expression.

The framework presented here brings together candidate nominations from published computational studies with transcriptomic and chromatin-state evidence to support a more comprehensive assessment of potential vaccine antigens.

The framework is designed to organize and interpret complementary evidence dimensions. It does not assume that transcript detection or chromatin annotations directly demonstrate protein abundance, surface accessibility, immune recognition, or protective efficacy. These properties require separate evidence and assessment.

## Repository contents

The repository contains two main groups of files.

### 1. Candidate prioritization and expression-related evidence

| File | Description |
|---|---|
| `Candidate_Master_Table.xlsx` | Consolidated candidate table combining nominations from four published computational prioritization studies. Candidate identifiers were harmonized using canonical PlasmoDB gene identifiers while retaining source-study information. |
| `Supplementary_Table_S1_Expression_Summary.xlsx` | Summary of single-cell transcriptomic measurements compiled for candidate genes across the developmental-stage categories reported by Chou et al. (2024). |
| `Supplementary_Table_S3_Biological_Evidence_Assessment.xlsx` | Structured assessment of the biological evidence available for the consolidated candidate set. |

The candidate master table contains **224 unique candidate proteins** compiled from four published computational prioritization studies:

- Chou et al. (2024)
- Singh et al. (2017)
- Pritam et al. (2019)
- Panda and Mahapatra (2017)

The consolidated candidates are organized into two prioritization tiers, as documented in the master table. These tiers represent the framework's candidate organization and should not be interpreted as experimental validation or direct evidence of protective vaccine efficacy.

### 2. Chromatin-state analysis and candidate-level evidence synthesis

| File | Description |
|---|---|
| `Brown_Candidate_Chromatin_Extraction.xlsx` | Candidate-level extraction of chromatin-state annotations from Brown et al. (2026), including start-codon and gene-body analyses. |
| `Supplementary_Table_S2_Evidence_Synthesis.xlsx` | Integrated evidence synthesis for the selected subset of 11 candidate proteins examined using transcriptomic and chromatin-related evidence. |
| `Supplementary_Table_S4_Evidence_Interpretation.xlsx` | Supporting interpretation of the evidence available for the selected candidate subset, including the rationale for expression-state assessments. |

The chromatin-state analysis uses the annotations reported by Brown et al. (2026), which describe chromatin organization at selected timepoints of the asexual intraerythrocytic developmental cycle.

Candidate loci were mapped to the corresponding chromatin-state intervals using genomic coordinates and chromosome assignments. The resulting candidate-level annotations provide supporting information about the chromatin context of selected genes; they do not independently establish transcriptional activation or repression.

## Expression-state framework

The framework uses three operational expression-state categories:

1. **Constitutively silent:** evidence supports sustained transcriptional repression across the relevant biological contexts examined.
2. **Stochastically switching:** evidence supports transitions between transcriptionally active and silent states among genetically similar parasites, resulting in cell-to-cell expression heterogeneity.
3. **Constitutively active:** evidence supports sustained transcriptional activity across the relevant parasite populations and biological conditions examined.

An additional designation, **Unresolved**, is used when the available evidence is insufficient to assign a candidate confidently to one of the three categories. Unresolved is an evidence-status designation, not a fourth biological expression state.

The framework applies these categories conservatively. Differences in bulk transcript abundance across developmental stages do not, by themselves, demonstrate stochastic switching. Similarly, single-cell transcript detection at a single timepoint does not establish reversible transitions between active and silent states, and chromatin-state annotations do not independently establish a gene's transcriptional state.

## Data sources and resources

The framework draws on published computational prioritization studies and publicly available transcriptomic and epigenomic resources.

The four computational prioritization studies used to compile the candidate master table are:

- Chou et al. (2024): [https://doi.org/10.1038/s41540-024-00365-1](https://doi.org/10.1038/s41540-024-00365-1)
- Singh et al. (2017): Full reference to be provided in the accompanying reference documentation.
- Pritam et al. (2019): Full reference to be provided in the accompanying reference documentation.
- Panda and Mahapatra (2017): Full reference to be provided in the accompanying reference documentation.

Additional resources used in the evidence compilation and analysis include:

- **Brown et al. (2026):** chromatin-state dynamics during the *P. falciparum* intraerythrocytic developmental cycle. [Article](https://doi.org/10.1186/s12864-025-12455-3) | [Associated data repository](https://github.com/seqcode/pfal-chrom-states-trackhub).
- **PlasmoDB:** used primarily to harmonize candidate gene identifiers across source studies and support gene-level identification.
- **Malaria Cell Atlas:** a public resource for exploring single-cell transcriptomic data across parasite stages and datasets.
- **Gene Expression Omnibus (GEO) and Sequence Read Archive (SRA):** public repositories for identifying and accessing published functional-genomics datasets.

Original publications and data repositories should be consulted for complete experimental details, source datasets, and the biological conditions under which the data were generated.

## Methods overview

The workflow comprises the following main steps:

1. **Candidate collection:** candidate proteins were compiled from four published computational prioritization studies.
2. **Identifier harmonization:** source identifiers were mapped to canonical PlasmoDB gene identifiers to consolidate candidate records at the gene level while retaining their original study information.
3. **Candidate evidence compilation:** available biological and expression-related evidence was organized into structured tables.
4. **Chromatin-state mapping:** genomic loci for a selected subset of candidates were mapped to the chromatin-state annotations reported by Brown et al. (2026), using genomic coordinates and chromosome assignments.
5. **Evidence synthesis:** transcriptomic and chromatin-related observations were examined together to assess the evidence available for expression-state annotation.
6. **Conservative classification:** candidates were assigned to an expression-state category only when the available evidence was sufficiently informative; otherwise, their status was retained as unresolved.

Further details of the extraction procedures, data sources, and interpretation criteria are provided in the accompanying workbooks and documentation.

## Interpretation and limitations

The repository provides a structured evidence resource for computational candidate assessment. Its contents should be interpreted in light of the following considerations:

- Recurrence across computational prioritization studies does not constitute experimental validation.
- Transcript abundance does not necessarily reflect protein abundance or surface accessibility.
- Bulk transcriptomic profiles cannot resolve cell-to-cell expression heterogeneity.
- Single-cell transcript detection at a single timepoint does not, by itself, establish stochastic switching.
- Chromatin-state annotations represent combinations of measured epigenomic signals and should not be interpreted as definitive indicators of transcriptional activity or repression.
- Evidence generated under particular parasite strains, developmental stages, or experimental conditions should not automatically be generalized to all biological contexts.
- An unresolved classification indicates insufficient evidence for a confident assignment, not biological absence or transcriptional inactivity.

The framework is intended to support evidence integration and transparent candidate assessment rather than to predict protective vaccine efficacy directly.

## Data provenance and licensing

This repository combines original data organization and analyses with information derived from previously published studies and public resources.

Source publications and datasets are cited in the relevant tables and accompanying documentation. Where source data are reused or adapted, the applicable source terms and attribution requirements must be respected.

The articles by Chou et al. (2024) and Brown et al. (2026) are published under Creative Commons Attribution 4.0 International (CC BY 4.0). However, article-level licenses should not automatically be assumed to cover all third-party materials or separately distributed datasets.

The reuse and redistribution conditions for materials derived from Singh et al. (2017), Pritam et al. (2019), and Panda and Mahapatra (2017) must be considered separately. The repository's licensing information will distinguish original contributions from third-party materials subject to their respective terms.

Please consult the accompanying data-provenance documentation and the original source publications before reusing or redistributing source-derived materials.

## Citation

If you use the framework, tables, or analyses in this repository, please cite the associated review article when its publication details become available, together with the original studies and datasets relevant to your work.

