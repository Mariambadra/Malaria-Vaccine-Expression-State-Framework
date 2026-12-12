# # An Expression-State-Aware Framework for Computational Prioritization of *Plasmodium falciparum* Vaccine Candidates

## Overview

This repository contains the data tables, candidate-level evidence assessments, and supporting analyses developed for an expression-state-aware framework for the computational prioritization of *Plasmodium falciparum* vaccine candidates.

The framework addresses an important limitation of conventional vaccine-candidate prioritization approaches: candidate assessment may rely heavily on sequence-based, structural, immunological, or predicted antigenic features without sufficiently considering when and how consistently a candidate gene is expressed across parasite populations and developmental contexts.

To address this, the framework brings together evidence from published computational prioritization studies, transcriptomic resources, and chromatin-state annotations. It aims to support a more comprehensive assessment of candidate antigens by considering expression-related evidence alongside other biological properties.

**Importantly, the framework does not treat transcript detection or chromatin annotations as direct evidence of protein abundance, surface exposure, immune recognition, or protective efficacy.** These represent distinct evidence dimensions that require separate assessment.

## Repository contents

The repository is organized into two main data categories.

### 1. Candidate prioritization and expression summaries

| File | Description |
|---|---|
| `Candidate_Master_Table.xlsx` | Consolidated candidate list from four published computational prioritization studies. Candidate identifiers were harmonized using canonical PlasmoDB gene IDs while retaining source-study information. |
| `Supplementary_Table_S1_Expression_Summary.xlsx` | Summary of transcript-expression measurements compiled for candidate genes across the developmental-stage categories reported by Chou et al. (2024). |
| `Supplementary_Table_S3_Biological_Evidence_Assessment.xlsx` | Comparative assessment of biological evidence available for the consolidated candidate set. |

The candidate master table contains **224 unique candidate proteins** identified across four computational prioritization studies:

- Chou et al. (2024)
- Singh et al. (2017)
- Pritam et al. (2019)
- Panda and Mahapatra (2017)

Candidates were organized into two prioritization tiers based on their representation in the source studies and the framework's consolidation procedure:

- **Tier 1:** 2 candidates
- **Tier 2:** 222 candidates

These tiers represent the framework's organization of computationally nominated candidates; they should not be interpreted as experimental validation or a definitive ranking of vaccine efficacy.

### 2. Chromatin-state analysis and candidate-level evidence synthesis

| File | Description |
|---|---|
| `Brown_Candidate_Chromatin_Extraction.xlsx` | Candidate-level extraction of chromatin-state annotations from Brown et al. (2026), including start-codon and gene-body analyses. |
| `Supplementary_Table_S2_Evidence_Synthesis.xlsx` | Integrated evidence synthesis for the selected subset of 11 candidate proteins assessed using transcriptomic and chromatin-related evidence. |
| `Supplementary_Table_S4_Evidence_Interpretation.xlsx` | Supporting interpretation of the evidence available for the selected candidate subset, including the rationale for expression-state assessments. |

The chromatin-state analysis uses the annotations reported by Brown et al. (2026), which describe chromatin organization during selected timepoints of the asexual intraerythrocytic developmental cycle.

The candidate-level analysis examines chromatin-state annotations at selected gene-associated regions. It is a supporting evidence layer and does not independently establish transcriptional activation, transcriptional repression, or antigen availability.

## Expression-state framework

The framework considers three operational expression-state categories:

1. **Constitutively silent:** evidence supports sustained transcriptional repression across the relevant biological contexts examined.
2. **Stochastically switching:** evidence supports transitions between transcriptionally active and silent states among genetically similar parasites, resulting in cell-to-cell expression heterogeneity.
3. **Constitutively active:** evidence supports sustained transcriptional activity across the relevant parasite populations and biological conditions examined.

An additional evidence designation, **Unresolved**, is used when the available data are insufficient to assign a candidate confidently to one of the three categories. Unresolved is an evidence-status designation, not a fourth biological expression state.

The framework applies these categories conservatively. For example, differences in bulk transcript abundance across developmental stages do not by themselves demonstrate stochastic switching, and chromatin states associated with activity or repression do not independently establish a gene's transcriptional state.

## Data sources

The analyses draw on published studies and public resources, including:

- **Chou et al. (2024):** computational prioritization of malaria vaccine candidate antigens and downstream characterization using transcriptomic data. [Article](https://doi.org/10.1038/s41540-024-00365-1).
- **Brown et al. (2026):** chromatin-state dynamics during the *P. falciparum* intraerythrocytic developmental cycle. [Article](https://doi.org/10.1186/s12864-025-12455-3) | [Associated data repository](https://github.com/seqcode/pfal-chrom-states-trackhub).
- **PlasmoDB:** used as an identifier and genome-annotation resource to support gene-level harmonization and mapping.
- **Malaria Cell Atlas:** a public resource for exploring single-cell transcriptomic data across parasite stages and datasets.
- **GEO and SRA:** public repositories used to identify and access published functional-genomics datasets.

The original publications and repositories should be consulted for complete experimental details, source datasets, and the specific conditions under which the data were generated.

## Methods overview

The overall workflow comprises the following steps:

1. **Candidate collection:** candidate proteins were collected from four published computational prioritization studies.
2. **Identifier harmonization:** source identifiers were mapped to canonical PlasmoDB gene identifiers to consolidate candidate records across studies while retaining their original source information.
3. **Candidate evidence compilation:** available biological and expression-related evidence was organized into structured tables.
4. **Chromatin-state mapping:** selected candidate loci were mapped to the chromatin-state annotations reported by Brown et al. (2026), using genomic coordinates and chromosome assignments.
5. **Evidence synthesis:** transcriptomic and chromatin-related observations were assessed together to determine whether the available evidence supported an expression-state assignment.
6. **Conservative classification:** candidates were assigned to an operational expression-state category only when the evidence was sufficiently informative; otherwise, their status was retained as unresolved.

Further details of the extraction procedures, data sources, and interpretation criteria are provided in the accompanying workbooks and documentation.

## Interpretation and limitations

The repository provides a structured evidence resource for computational candidate assessment. Its contents should be interpreted in light of the following considerations:

- Recurrence across computational prioritization studies does not constitute experimental validation.
- Transcript abundance does not necessarily reflect protein abundance or surface accessibility.
- Bulk transcriptomic profiles cannot resolve cell-to-cell expression heterogeneity.
- Single-cell transcript detection at a single timepoint does not, by itself, establish stochastic switching.
- Chromatin-state annotations represent combinations of measured epigenomic signals and should not be interpreted as definitive indicators of transcriptional activity or repression.
- Evidence generated under particular strains, developmental stages, or experimental conditions should not automatically be generalized to all parasite contexts.
- An unresolved classification indicates insufficient evidence for a confident assignment, not biological absence or transcriptional inactivity.

The framework is intended to support evidence integration and transparent candidate assessment, rather than to predict protective vaccine efficacy directly.

## Data provenance and licensing

This repository combines original data organization and analyses with information derived from previously published studies and public resources.

Source publications and datasets are cited in the relevant tables and documentation. Where source data are reused or adapted, the applicable source terms and attribution requirements must be respected. In particular, the licensing status of individual source datasets should be distinguished from the licensing of original analyses and materials contributed to this repository.

The Chou et al. (2024) article is distributed under a Creative Commons Attribution 4.0 International (CC BY 4.0) license. The Brown et al. (2026) article is also published under CC BY 4.0. These article licenses should not automatically be assumed to cover third-party materials or every separately distributed dataset.

**The repository-wide license and the reuse conditions for materials derived from Singh et al. (2017), Pritam et al. (2019), and Panda and Mahapatra (2017) will be specified after the relevant source-license checks are completed.** Until then, please consult the original publications and their supplementary-material terms before redistributing source-derived material.

## Citation

If you use the framework, tables, or analyses in this repository, please cite the associated review article once its publication details are available, as well as the original studies and datasets relevant to your analysis.

## Contact

For questions about the framework, data organization, or interpretation of the accompanying tables, please contact the corresponding authors of the associated review article.
