# MoTrPAC Endurance Exercise Training Animal Study Dataset (`rat-training-06`) on AWS

## Overview
The **Molecular Transducers of Physical Activity Consortium (MoTrPAC)** conducted the first comprehensive, multi-species, multi-omic investigation of endurance exercise training effects in young adult (6-month-old) Fischer 344 rats ([MoTrPAC Study Group, *Nature*, 2024](https://doi.org/10.1038/s41586-023-06877-w)). Male and female rats were subjected to progressive treadmill endurance exercise training over 1, 2, 4, or 8 weeks, with tissues collected 48 hours after the last exercise bout alongside sex-matched sedentary controls. Utilizing transcriptomics, epigenomics, proteomics, and metabolomics across up to 19 tissues, the study captures the temporal effects of endurance exercise training at multiple biological levels.

Hosted via the **AWS Open Data Sponsorship Program**, this S3 bucket provides open, anonymous cloud access to the complete `rat-training-06` file collection—including phenotypic metadata (`.txt`), sample-level quantification/identification matrices (`.txt`), differential analysis results (`.txt`), and raw/aligned sequencing files (`.fastq`, `.bam`, `.bai`).

---

## 📚 Official MoTrPAC Documentation & Tutorials
For comprehensive guides on the study design, object schemas, tissue/assay abbreviations, and downstream biological analysis, please refer to our official documentation portals:

* **Interactive Workshop & Orientation Tutorial:** [**Introduction to MoTrPAC Endurance Training Analysis (`MotrpacWorkshops`)**](https://motrpac.github.io/MotrpacWorkshops/docs/articles/rat-endurance-6m.html) — Full orientation to the `rat-training-06` data structure, differential analysis across training timepoints (`1w`, `2w`, `4w`, `8w`), temporal trajectory visualization, and sex-specific comparisons.
* **Processed Data Reference (`MotrpacRatTraining6moData`):** [**https://motrpac.github.io/MotrpacRatTraining6moData**](https://motrpac.github.io/MotrpacRatTraining6moData) — Detailed reference and data dictionary for every multi-omic quantification matrix, differential analysis table, and phenotypic metadata field.
* **Analysis & Visualization Functions (`MotrpacRatTraining6mo`):** [**https://motrpac.github.io/MotrpacRatTraining6mo**](https://motrpac.github.io/MotrpacRatTraining6mo) — R package documentation with functions to retrieve, explore, analyze, and reproduce key findings from the study.
* **AWS Cloud Tutorial Notebook:** [**`get-to-know-a-dataset.ipynb`**](./get-to-know-a-dataset.ipynb) — Walkthrough for streaming and querying the S3 bucket directly in Python/R on AWS.

---

## ☁️ AWS S3 Resource Information
* **S3 Bucket URI:** `s3://motrpac-rat-training-06/`
* **AWS Region:** `us-west-2` (US West - Oregon)
* **Amazon Resource Name (ARN):** `arn:aws:s3:::motrpac-rat-training-06`
* **Authentication:** Public / Anonymous read access (`--no-sign-request`)

---

## 📂 S3 Bucket Directory Structure
The bucket is organized hierarchically by data category (`phenotype`, `quantification`, `analysis`, and `raw`), stratified by omics modality and tissue:

```text
s3://motrpac-rat-training-06/
├── README.md
├── phenotype/                                    # Phenotypic & clinical sample metadata (.txt)
├── quantification/                               # Normalized molecular quantification/identification matrices (.txt)
│   ├── transcriptomics/                          # Bulk RNA-seq (TRNSCRPT)
│   ├── epigenomics/                              # ATAC-seq (ATAC) & RRBS methylation (METHYL)
│   ├── proteomics/                               # Global (PROT), phospho, acetyl, and ubiquityl proteomics
│   ├── metabolomics/                             # Targeted & untargeted LC-MS, GC-MS, NMR (METAB)
│   └── immunoassay/                              # Multiplexed cytokine & hormone panels (IMMUNO)
├── analysis/                                     # Timecourse (1w, 2w, 4w, 8w) & sex-specific differential analysis (.txt)
│   ├── transcriptomics/
│   ├── epigenomics/
│   ├── proteomics/
│   └── metabolomics/
└── raw/                                          # Raw sequencing reads (.fastq) & indexed alignments (.bam, .bai)
    ├── transcriptomics/
    └── epigenomics/
