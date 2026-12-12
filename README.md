# An Expression-State-Aware Framework for Computational Prioritization of *Plasmodium falciparum* Vaccine Candidates

## Project overview

This repository accompanies a computational framework for integrating antigen expression-related evidence into the prioritization of *Plasmodium falciparum* vaccine candidates.

The framework brings together candidate nominations from published computational prioritization studies with transcriptomic and chromatin-state evidence. It is designed to support a more comprehensive assessment of potential vaccine candidates by considering their expression-related characteristics alongside other biological evidence.

The repository provides the consolidated candidate dataset, expression summaries, biological evidence assessments, and candidate-level chromatin-state analyses developed as part of this work.

## Repository structure

```text
.
├── README.md
├── DATA_PROVENANCE.md
└── data/
    ├── candidate_prioritization/
    │   ├── Candidate_Master_Table.xlsx
    │   ├── Supplementary_Table_S1_Expression_Summary.xlsx
    │   └── Supplementary_Table_S3_Biological_Evidence_Assessment.xlsx
    │
    └── chromatin_analysis/
        ├── Brown_Candidate_Chromatin_Extraction.xlsx
        ├── Supplementary_Table_S2_Evidence_Synthesis.xlsx
        └── Supplementary_Table_S4_Evidence_Interpretation.xlsx
```

## Data files

### Candidate prioritization

| File | Contents |
|---|---|
| `Candidate_Master_Table.xlsx` | Consolidated list of 224 unique candidate proteins from four published computational prioritization studies. |
| `Supplementary_Table_S1_Expression_Summary.xlsx` | Single-cell transcriptomic expression measurements summarized across developmental-stage categories. |
| `Supplementary_Table_S3_Biological_Evidence_Assessment.xlsx` | Comparative assessment of available biological evidence for the consolidated candidate set. |

### Chromatin-state analysis

| File | Contents |
|---|---|
| `Brown_Candidate_Chromatin_Extraction.xlsx` | Candidate-level extraction of chromatin-state annotations for 11 selected candidate proteins. |
| `Supplementary_Table_S2_Evidence_Synthesis.xlsx` | Integrated evidence synthesis for the selected candidate subset. |
| `Supplementary_Table_S4_Evidence_Interpretation.xlsx` | Supporting interpretations and expression-state assessment rationale for the selected candidates. |

## Expression-state framework

The framework uses three operational expression-state categories:

- **Constitutively silent**
- **Stochastically switching**
- **Constitutively active**

Candidates for which the available evidence is insufficient for confident classification are designated **Unresolved**. This is an evidence-status designation, not a fourth biological expression state.

The framework is intended to support evidence integration and transparent candidate assessment. It does not directly predict protective vaccine efficacy.

## How to use this repository

1. Start with `Candidate_Master_Table.xlsx` to explore the consolidated candidate set and its source-study information.
2. Consult Supplementary Table S1 for the available candidate-level transcriptomic measurements.
3. Use Supplementary Table S3 to examine the broader biological evidence assessment.
4. Consult the chromatin-analysis files for the selected subset of 11 candidates.
5. Refer to `DATA_PROVENANCE.md` for detailed information about source datasets, processing procedures, and reuse conditions.

The accompanying files should be interpreted together with their source publications and the documentation provided in this repository.

## Citation

If you use the framework or its derived data, please cite the associated review article once its publication details become available, together with the original studies relevant to the data or analyses you use.

## Data provenance and licensing

The origins, processing history, and reuse considerations of the repository files are documented in [`DATA_PROVENANCE.md`](DATA_PROVENANCE.md).

Please consult this document before reusing or redistributing repository materials.
