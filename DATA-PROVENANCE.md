# Data Provenance and Reuse Information

## Purpose and scope

This document records the origins, processing history, analytical procedures, and reuse considerations for the data and files included in the *Malaria Vaccine Expression State Framework* repository.

The repository combines information extracted or derived from published studies and public databases with candidate harmonization, data organization, genomic mapping, chromatin-state extraction, and evidence interpretation developed for the present framework.

The distinction between source-derived information and analyses performed for this framework is maintained throughout this document.

---

## 1. Source studies and public resources

### 1.1 Computational candidate-prioritization studies

The consolidated candidate dataset was compiled from four published computational prioritization studies:

1. **Panda and Mahapatra (2017).** *Parasitology Research*, 116, 1293–1305.  
   DOI: https://doi.org/10.1007/s00436-017-5408-z

2. **Singh et al. (2017).** *3 Biotech*, 7, 318.  
   DOI: https://doi.org/10.1007/s13205-017-0947-7

3. **Pritam et al. (2019).** *BMC Bioinformatics*, 19 (Suppl 13), 468.  
   DOI: https://doi.org/10.1186/s12859-018-2482-x

4. **Chou et al. (2024).** *npj Systems Biology and Applications*.  
   DOI: https://doi.org/10.1038/s41540-024-00365-1

These studies constitute the source of the candidate nominations consolidated in the master table. Their original publications and supplementary materials should be consulted for the original study-specific prioritization methods and candidate definitions.

### 1.2 Transcriptomic resources

Two distinct transcriptomic evidence sources are represented in this repository and should not be conflated.

**A. Chou et al. (2024): single-cell transcriptomic measurements**

Chou et al. (2024) is the source of the single-cell transcriptomic measurements summarized in:

- `Supplementary Table S1.xlsx`

The source measurements were reorganized into a candidate-oriented format, including:

- Proportion of cells with detectable transcript counts.
- Median normalized gene counts.
- Mean normalized gene counts.

These measurements describe transcript detection and abundance in the sampled parasite populations. They do not independently establish protein abundance, protein localization, surface accessibility, antibody recognition, or protective immune responses.

The original publication and supplementary materials should be consulted for the experimental design, underlying datasets, and detailed processing methods.

**B. Toenhake et al. (2018): directional RNA-seq tracks**

The Brown analysis notebook also uses directional RNA-seq bedGraph tracks from the public GEO resource GSE104075.

Source publication:

Toenhake CG et al. (2018). *Chromatin accessibility based characterization of gene regulatory network of Plasmodium falciparum blood stage development.*  
*Cell Host & Microbe*. 2018;23(4):557–569.e9.  
DOI: https://doi.org/10.1016/j.chom.2018.03.007

GEO series: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE104075

The notebook downloads the following directional tracks:

| GEO sample | Local file prefix | RNA-seq sampling description |
|---|---|---|
| GSM2789033 | `GSM2789033` | T15, late ring |
| GSM2789037 | `GSM2789037` | T35, medium schizont |
| GSM2789038 | `GSM2789038` | T40, late schizont |

For each sample, plus-strand and minus-strand bedGraph files are downloaded from GEO.

These RNA-seq tracks are used in the notebook to summarize signal over candidate coding sequences and compare transcript-associated evidence with chromatin-state annotations. They are separate from the Chou et al. single-cell measurements summarized in Supplementary Table S1.

### 1.3 Identifier harmonization and genomic annotation resources

The following public resources were used for candidate identifier harmonization and genomic mapping:

- **PlasmoDB:** used primarily to harmonize candidate identifiers to canonical *P. falciparum* gene identifiers.
- **NCBI Gene and RefSeq:** used for genomic coordinates, chromosome assignments, and reference sequence information.
- **NCBI Assembly resources:** used by the Brown analysis notebook to retrieve genomic annotation and assembly information.

The Brown analysis notebook downloads:

- Genomic annotation: `GCA_000002765.3_GCA_000002765_genomic.gff.gz`
- Assembly report: `GCF_000002765.5_GCA_000002765_assembly_report.txt`

These files are downloaded from the corresponding NCBI assembly directories during notebook execution rather than being stored as separate repository inputs.

The notebook uses the assembly report to map RefSeq and GenBank chromosome accessions to the *P. falciparum* 3D7 chromosome naming convention (`Pf3D7_XX_v3`).

---

## 2. Candidate master table provenance

**Repository file:** `Malaria_Vaccine_Candidate_Master_Table.xlsx`

### 2.1 Source information

Candidate records were collected from the four computational prioritization studies listed in Section 1.1.

### 2.2 Processing procedure

The following steps were performed:

1. Candidate records were compiled from the four source studies.
2. Source identifiers were mapped to canonical *P. falciparum* gene identifiers, using PlasmoDB information where applicable.
3. Duplicate candidate nominations were identified and consolidated at the gene level.
4. Original source-study information and relevant source annotations were retained to preserve traceability.
5. The consolidated candidate set was organized into the prioritization tiers documented in the master table.

### 2.3 Result

The resulting master table contains **224 unique candidate proteins**.

The source-study records and annotations are retained to allow users to trace individual candidates to the studies in which they were originally nominated.

The 224-candidate master set should be distinguished from the smaller 11-candidate subset selected for the detailed chromatin-state analysis described in Section 5.

---

## 3. Expression summary provenance

**Repository file:** `Supplementary Table S1.xlsx`

### 3.1 Source information

The expression measurements were derived from the single-cell transcriptomic data compiled and reported by Chou et al. (2024), as described in Section 1.2.

### 3.2 Processing procedure

The source measurements were reorganized into a candidate-oriented summary to facilitate comparison across the developmental-stage categories reported in the source study.

The summarized measurements include:

- Proportion of cells with detectable transcript counts.
- Median normalized gene counts.
- Mean normalized gene counts.

### 3.3 Interpretation and limitations

These measures provide complementary information about transcript detection and abundance in the sampled parasite populations.

The proportion of cells with detectable transcript counts should not be interpreted as a direct measurement of the proportion of parasites expressing a protein at the cell surface. Similarly, transcript abundance does not independently establish protein abundance, localization, surface accessibility, or immunological recognition.

The original Chou et al. (2024) publication and supplementary materials should be consulted for the experimental design, underlying datasets, and detailed processing methods.

---

## 4. Biological evidence assessment and evidence synthesis

### 4.1 Biological evidence assessment

**Repository file:** `Supplementary Table S3.xlsx`

The assessment draws on candidate information from the four computational prioritization studies and relevant published or publicly available biological evidence.

Available evidence was organized into a structured table to support comparative assessment of the consolidated candidate set.

This table represents an evidence compilation and interpretation developed for the present framework. It should not be interpreted as a new experimental validation dataset.

The original publications should be consulted for the methods and evidence underlying individual source-study claims.

### 4.2 Evidence synthesis

**Repository file:** `Supplementary Table S2.xlsx`

This table integrates the available evidence for the selected candidate subset. It organizes evidence dimensions used in the framework and supports comparison of the evidence available for individual candidates.

### 4.3 Evidence interpretation

**Repository file:** `Supplementary Table S4.xlsx`

This table documents supporting interpretations and the rationale used for expression-state assessment in the selected candidate subset.

The synthesis and interpretation tables should be read together. They represent structured evidence integration rather than direct experimental confirmation of expression states or vaccine protection.

---

## 5. Brown et al. candidate-level chromatin-state analysis

### 5.1 Source study and data

The chromatin-state analysis uses the published chromatin-state annotations reported by:

**Brown et al. (2026).** *Chromatin state dynamics during the Plasmodium falciparum intraerythrocytic development cycle.*  
*BMC Genomics*, 27, 142.  
DOI: https://doi.org/10.1186/s12864-025-12455-3

Associated data repository:  
https://github.com/seqcode/pfal-chrom-states-trackhub

The source study reports an 11-state chromatin model and genome-wide chromatin-state annotations for selected timepoints of the asexual intraerythrocytic developmental cycle.

The present repository includes the following three chromatin-state BED files:

- `10hpi_chrom-states.bed`
- `30hpi_chrom-states.bed`
- `40hpi_chrom-states.bed`

These files correspond to:

- 10 hours post-invasion (10 hpi).
- 30 hours post-invasion (30 hpi).
- 40 hours post-invasion (40 hpi).

The BED files contain genomic intervals and their corresponding chromatin-state identifiers. The state labels and their biological interpretations are defined in the analysis notebook and should be interpreted according to the original Brown et al. study.

### 5.2 Candidate selection

The detailed chromatin-state analysis was performed on **11 selected candidate proteins**, rather than on the complete set of 224 candidates.

The selected candidates are:

- EBA181 — `PF3D7_0102500`
- MSP4 — `PF3D7_0207000`
- CSP — `PF3D7_0304600`
- RH4 — `PF3D7_0424200`
- SURFIN 4.2 — `PF3D7_0424400`
- RON4 — `PF3D7_1116000`
- PSOP2 — `PF3D7_1367800`
- AP2-G2 — `PF3D7_1408200`
- OSCP/PfEAF1 — `PF3D7_1417600`
- P113 — `PF3D7_1420700`
- PTEX150 — `PF3D7_1436300`

The initial candidate-level extraction is documented in:

**Repository file:** `Brown_2026_candidate_chromatin_state_extraction.xlsx`

The workbook includes the `Start-codon states` worksheet, which is used by the analysis notebook as an input for the subsequent 600 bp start-codon-window recalculation.

### 5.3 Genomic mapping and coordinate harmonization

The candidate genes were mapped to the genomic intervals represented in the Brown et al. chromatin-state BED files.

The analysis uses NCBI genomic annotation and the assembly report to harmonize chromosome identifiers between the annotation and chromatin-state tracks.

The mapping procedure includes:

1. Retrieving gene and coding-sequence (CDS) annotations for the selected candidate genes.
2. Identifying chromosome assignments, gene boundaries, and strand orientation.
3. Mapping RefSeq and GenBank accessions to the `Pf3D7_XX_v3` chromosome naming convention.
4. Converting GFF coordinates where necessary to comply with the BED zero-based, half-open interval convention.
5. Extracting chromatin-state annotations over candidate CDS intervals and upstream regions.
6. Recalculating chromatin-state distributions within a 600 bp window centered on the annotated start-codon coordinate.

GFF coordinates are 1-based and inclusive, whereas BED intervals are 0-based and half-open. The coordinate conversion is explicitly handled in the notebook.

The upstream region is defined relative to the annotated gene boundary and strand orientation. Because the annotation used does not provide experimentally determined transcription start sites for this analysis, the 1 kb upstream interval should not be described as a measured promoter or a confirmed transcription-start-site region.

### 5.4 Chromatin-state extraction and interpretation

The analysis examines chromatin-state annotations across:

- Candidate coding sequences.
- The 1 kb upstream region of candidate genes, with overlap checks and correction where applicable.
- A 600 bp window centered on the annotated start-codon coordinate.

The extraction workbook documents the initial candidate-level state annotations. The notebook recalculates the 600 bp start-codon-window distributions and compares the recalculated results with the initial workbook.

The notebook also summarizes the distribution of chromatin states across gene bodies and upstream regions.

The proportion of a genomic interval assigned to a particular chromatin state represents **genomic base-pair coverage**. It does not represent the proportion of individual parasites exhibiting that chromatin state.

Chromatin-state annotations are interpreted as evidence of regulatory context, not as direct measurements of transcriptional activity or proof of a biological expression state.

### 5.5 Integration with directional RNA-seq evidence

The notebook integrates candidate-level chromatin-state information with directional RNA-seq signal from the GEO samples described in Section 1.2.

RNA-seq signal is summarized over candidate coding sequences using strand-aware comparisons between candidate gene orientation and the corresponding plus- or minus-strand bedGraph track.

The analysis includes measures such as:

- Mean RNA-seq signal over covered CDS bases.
- Fraction of CDS bases with positive signal.
- Chromatin-state distributions over CDS and upstream intervals.
- Comparisons between CDS and upstream chromatin-state distributions.
- Candidate-level integrated evidence summaries.

The positive-signal fraction represents the fraction of genomic CDS bases with a positive bedGraph signal. It is not the proportion of parasites expressing the gene.

The mean bedGraph signal is a track-based coverage measure and should not be interpreted as TPM, FPKM, absolute transcript molecules per cell, or a single-cell expression measurement.

### 5.6 Approximate temporal correspondence

The RNA-seq and chromatin-state datasets were not generated from matched samples at identical timepoints.

The notebook uses the following approximate correspondences for exploratory comparison:

| RNA-seq sample | GEO accession | RNA-seq stage description | Approximate chromatin timepoint |
|---|---|---|---|
| T15 | GSM2789033 | Late ring | 10 hpi |
| T35 | GSM2789037 | Medium schizont | 30 hpi |
| T40 | GSM2789038 | Late schizont | 40 hpi |

These temporal correspondences are approximate. They do not establish matched-sample multi-omics relationships, direct temporal equivalence, or causal relationships between chromatin-state changes and transcriptional changes.

### 5.7 Analysis implementation

**Repository file:** `Brown_data_analysis.ipynb`

The notebook implements the genomic mapping, interval processing, RNA-seq signal extraction, chromatin-state distribution analysis, and candidate-level evidence integration described above.

The notebook uses:

- Python 3.
- NumPy.
- pandas.
- openpyxl.
- The `bedtools` command-line utility.
- NCBI and GEO resources accessed through their public download URLs.

The notebook is configured for a Google Colab-compatible working directory (`/content/Brown_RNAseq`) and expects the three Brown BED files and the initial extraction workbook to be available in that directory.

The genomic GFF annotation, assembly report, and directional RNA-seq tracks are downloaded by the notebook during execution.

Generated outputs are written to a `results/` directory, while intermediate interval files are written to an `intermediate/` directory. The notebook includes checks for input availability, coordinate mapping, interval coverage, and consistency of chromatin-state distributions.

---

## 6. Licensing and reuse considerations

The repository contains original data organization and analysis alongside information derived from external publications and public resources. Reuse conditions must therefore be considered at the source-material level.

The repository-level MIT license should not be interpreted as granting rights over third-party publications, datasets, annotations, or files whose original licensing conditions differ.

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

Three genome-wide chromatin-state BED files from the Brown et al. resource are included in this repository:

- `10hpi_chrom-states.bed`
- `30hpi_chrom-states.bed`
- `40hpi_chrom-states.bed`

The source repository's own licensing and reuse information should be consulted when reusing or redistributing these files. The article's CC BY 4.0 license should not automatically be assumed to cover every separately distributed data or software component in the associated repository.

Appropriate attribution to Brown et al. and the original data repository should accompany reuse of these chromatin-state annotations.

### 6.6 Toenhake et al. (2018) and GEO GSE104075

The directional RNA-seq bedGraph tracks used by the notebook are downloaded from GEO series GSE104075.

Source publication:  
https://doi.org/10.1016/j.chom.2018.03.007

GEO series:  
https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE104075

The notebook downloads the required plus- and minus-strand files directly from GEO. The original GEO record and source publication should be consulted for dataset-specific metadata, attribution, and reuse conditions.

### 6.7 Public databases and genomic annotation resources

PlasmoDB, GEO, NCBI Gene, RefSeq, and NCBI Assembly resources were used for identifier harmonization, data discovery, transcriptomic evidence, or genomic annotation.

Their original resource-specific terms remain applicable. Users should consult the relevant resource documentation and source-study publications before redistributing downloaded datasets or annotations.

---

## 7. Reuse of repository materials

The provenance information in this document is intended to help users distinguish original analytical contributions from source-derived information.

The repository-level MIT license applies only to materials for which the repository contributors have the necessary rights to grant that license. It does not override the licensing conditions, copyright restrictions, or reuse requirements applicable to third-party materials.

Users reusing the candidate tables, expression summaries, chromatin-state tracks, or derived analyses should cite the relevant original studies and public resources, describe any modifications, and review the source-specific reuse conditions.

For reproducibility, users should retain the original source identifiers, genome assembly information, coordinate conventions, and the approximate RNA-seq/chromatin timepoint correspondence documented above.
