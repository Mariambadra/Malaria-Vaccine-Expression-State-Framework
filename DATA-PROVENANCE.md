# Data Provenance and Reuse Information

This document records the sources, processing procedures, and reuse considerations for the data files included in this repository.

It distinguishes information obtained from published studies and public resources from the data organization, harmonization, extraction, and evidence assessments developed for the present framework.

## 1. Source studies and resources

### 1.1 Computational candidate prioritization studies

The consolidated candidate dataset was compiled from four published computational prioritization studies:

1. **Chou et al. (2024).** *npj Systems Biology and Applications*.  
   DOI: https://doi.org/10.1038/s41540-024-00365-1

2. **Singh et al. (2017).** *3 Biotech*, 7, 318.  
   DOI: https://doi.org/10.1007/s13205-017-0947-7

3. **Pritam et al. (2019).** *BMC Bioinformatics*, 19 (Suppl 13), 468.  
   DOI: https://doi.org/10.1186/s12859-018-2482-x

4. **Panda and Mahapatra (2017).** *Parasitology Research*, 116, 1293–1305.  
   DOI: https://doi.org/10.1007/s00436-017-5408-z

### 1.2 Transcriptomic and genomic resources

- **Chou et al. (2024):** source of the single-cell transcriptomic measurements summarized in Supplementary Table S1.
- **Malaria Cell Atlas:** public resource for exploring single-cell transcriptomic datasets.
- **PlasmoDB:** used primarily for harmonizing candidate gene identifiers across source studies.
- **NCBI Gene and RefSeq:** used to obtain genomic coordinates and chromosome assignments for candidate-locus mapping.

### 1.3 Chromatin-state resource

**Brown et al. (2026).** *Chromatin state dynamics during the Plasmodium falciparum intraerythrocytic development cycle.* BMC Genomics, 27, 142.

DOI: https://doi.org/10.1186/s12864-025-12455-3

Associated data repository: https://github.com/seqcode/pfal-chrom-states-trackhub

The chromatin-state annotations reported in this study were used for the candidate-level extraction and analysis described below.

## 2. Candidate master table provenance

**Repository file:** `Candidate_Master_Table.xlsx`

### Source information

Candidate records were collected from the four computational prioritization studies listed in Section 1.1.

### Processing procedure

The following steps were performed:

1. Candidate records were compiled from the four source studies.
2. Source identifiers were mapped to canonical *P. falciparum* gene identifiers from PlasmoDB.
3. Duplicate candidate records were identified and consolidated at the gene level.
4. Original source-study information and relevant source annotations were retained to preserve traceability.
5. The consolidated candidate set was organized into the prioritization tiers documented in the master table.

### Result

The resulting master table contains **224 unique candidate proteins**.

The source-study records and annotations are retained to allow users to trace individual candidates to the studies in which they were originally nominated.

## 3. Expression summary provenance

**Repository file:** `Supplementary_Table_S1_Expression_Summary.xlsx`

### Source information

The expression measurements were derived from the single-cell transcriptomic data compiled and reported by Chou et al. (2024).

### Processing procedure

The source measurements were reorganized into a candidate-oriented summary to facilitate comparison across the developmental-stage categories reported in the study.

The summarized measurements include:

- Proportion of cells with detectable transcript counts.
- Median normalized gene counts.
- Mean normalized gene counts.

These measures provide complementary information about transcript detection and abundance in the sampled parasite populations.

### Interpretation

The summary represents transcriptomic evidence reported in the source study. It does not independently establish protein abundance, protein localization, surface accessibility, or protective immune responses.

The original Chou et al. (2024) publication and supplementary materials should be consulted for the experimental design, underlying datasets, and detailed processing methods.

## 4. Biological evidence assessment provenance

**Repository file:** `Supplementary_Table_S3_Biological_Evidence_Assessment.xlsx`

### Source information

The assessment draws on candidate information from the four computational prioritization studies and relevant published or publicly available biological evidence.

### Processing procedure

Available evidence was organized into a structured table to support comparative assessment of the consolidated candidate set.

The table represents an evidence compilation and interpretation developed for the present framework. It should not be interpreted as a new experimental validation dataset.

The original publications should be consulted for the methods and evidence underlying individual source-study claims.

## 5. Candidate-level chromatin-state analysis

### 5.1 Source data

**Repository file:** `Brown_Candidate_Chromatin_Extraction.xlsx`

The analysis used chromatin-state annotations reported by Brown et al. (2026).

The source study generated chromatin-state maps for selected timepoints of the asexual intraerythrocytic developmental cycle, including:

- 10 hours post-invasion (10 hpi).
- 30 hours post-invasion (30 hpi).
- 40 hours post-invasion (40 hpi).

The source annotations were used to examine the chromatin context of a selected subset of candidate genes.

### 5.2 Candidate selection and genomic mapping

The chromatin-state analysis was performed on **11 selected candidate proteins**, rather than on the complete set of 224 candidates.

Canonical PlasmoDB gene identifiers were used to identify the candidate genes. However, gene identifiers alone were insufficient for mapping the candidates to chromatin-state intervals.

Genomic coordinates and chromosome assignments were additionally obtained from NCBI Gene and RefSeq annotations.

The mapping procedure involved:

1. Retrieving the genomic coordinates and chromosome assignments for the selected candidate genes.
2. Checking the gene strand and gene-associated genomic intervals.
3. Matching chromosome identifiers to the naming conventions used in the Brown et al. chromatin-state files.
4. Converting genomic coordinates where necessary to comply with BED's zero-based, half-open interval convention.
5. Extracting chromatin-state annotations at the start-codon regions and across gene bodies.

### 5.3 Extracted evidence

The extraction workbook documents:

- Chromatin-state annotations at candidate start-codon regions.
- Distribution of chromatin states across candidate gene bodies.
- State labels and their corresponding interpretations.
- Relevant methodological notes.

The gene-body analysis summarizes the genomic coverage assigned to each chromatin state. These proportions represent genomic interval coverage, not the proportion of individual parasites exhibiting a particular chromatin state.

### 5.4 Evidence synthesis and interpretation

**Repository files:**

- `Supplementary_Table_S2_Evidence_Synthesis.xlsx`
- `Supplementary_Table_S4_Evidence_Interpretation.xlsx`

These files bring together the candidate-level evidence available for the selected subset of 11 candidates.

The synthesis combines transcriptomic observations with chromatin-related evidence to assess whether the available information supports an expression-state assignment.

Where the evidence did not distinguish confidently between constitutive activity, constitutive silencing, and stochastic switching, the candidate was retained as unresolved.

Chromatin-state annotations were treated as supporting regulatory-context evidence rather than direct measurements of transcriptional activity.

## 6. Licensing and reuse considerations

The repository contains original data organization and analyses alongside information derived from external publications and public resources. Reuse conditions must therefore be considered at the source-material level.

### 6.1 Chou et al. (2024)

The article is distributed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

Source: https://doi.org/10.1038/s41540-024-00365-1

Reuse of material covered by this license requires appropriate attribution, a link to the license, and an indication of modifications. Third-party materials identified separately in the publication may be subject to different terms.

### 6.2 Singh et al. (2017)

An explicit CC BY license for this article was not identified during the source review. The publisher's article page provides a reprints-and-permissions route.

Source: https://doi.org/10.1007/s13205-017-0947-7

Candidate information attributed to this study is recorded in the consolidated master table. The original article and supplementary files are not intended to be redistributed as source files.

### 6.3 Pritam et al. (2019)

The article is distributed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. The publication also specifies a CC0 waiver for data made available in the article, unless otherwise stated.

Source: https://doi.org/10.1186/s12859-018-2482-x

Reuse of material covered by the article license should include appropriate attribution and an indication of modifications. Separately identified third-party materials should be assessed under their own terms.

### 6.4 Panda and Mahapatra (2017)

An explicit CC BY license for this article was not identified during the source review. The publisher's article page provides a reprints-and-permissions route.

Source: https://doi.org/10.1007/s00436-017-5408-z

Candidate information attributed to this study is recorded in the consolidated master table. The original article and supplementary files are not intended to be redistributed as source files.

### 6.5 Brown et al. (2026)

The article is distributed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

Source article: https://doi.org/10.1186/s12864-025-12455-3

Source data repository: https://github.com/seqcode/pfal-chrom-states-trackhub

This repository contains candidate-level extraction and analysis derived from the published chromatin-state annotations. The original genome-wide chromatin-state tracks are referenced through the source repository rather than redistributed here.

The licensing information displayed in the source repository should be consulted separately when reusing its software or data files. The article license should not automatically be assumed to cover every separately distributed repository component.

### 6.6 Public databases and transcriptomic resources

PlasmoDB, the Malaria Cell Atlas, GEO, SRA, NCBI Gene, and RefSeq were used as public resources for identifier harmonization, data discovery, transcriptomic evidence, or genomic annotation.

Their original resource-specific terms remain applicable. Users should consult the relevant resource documentation and source-study publications before redistributing downloaded datasets or annotations.

## 7. Reuse of repository materials

The provenance information in this document is intended to help users distinguish original analytical contributions from source-derived information.

The license selected for the repository should apply only to materials for which the repository contributors have the necessary rights to grant that license. It does not override the licensing conditions or copyright restrictions applicable to third-party materials.

Users intending to redistribute or incorporate source-derived material into other databases or publications should review the relevant source terms and provide appropriate attribution.
