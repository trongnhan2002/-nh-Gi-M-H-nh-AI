# Evaluating Multi-Ancestry Concordance and False-Positive Rates of AlphaMissense, ESM1b, and REVEL on Common Benign Missense Variants

- **Reference Genome:** GRCh38 / hg38 (22 autosomes + chrX; chrY and chrM excluded)
- **Primary Sequencing Dataset:** 1000 Genomes Project 30x High-Coverage WGS (NYGC, 2,504 unrelated individuals partitioned into 5 non-overlapping superpopulations: AFR, AMR, EAS [incorporating 99 KHV], EUR, SAS)
- **AI Models Evaluated:** AlphaMissense v1.0, ESM1b v1.0, REVEL v1.3
- **Generated On:** 2026-11-29 20:34:12 (Google Colab Pro)

## Streamlined 6-Step Pipeline (Cells 1–42)
1. **Step 1 (Cells 1–9):** Unrelated 2,504 sample filtering (698 related excluded), parallel HTTPS streaming of GENCODE v47 CDS (±2 bp), multiallelic splitting, GRCh38 left-normalization, SNV filtering, 5-superpopulation AF calculation (`ALL`, `AFR`, `AMR`, `EAS`, `EUR`, `SAS`), early genotype dropping (`-G`), and 2-tier Excel export.
2. **Step 2 (Cells 10–16):** Missense variant identification on GRCh38 via DuckDB and score-agnostic canonical transcript deduplication (`MANE Select` priority), plus 2-tier Excel export.
3. **Step 3 (Cells 17–23):** Integration of `AlphaMissense v1.0`, `REVEL v1.3`, `ESM1b v1.0` (parallel in-ZIP extraction with strict wild-type `AA_REF` verification), and `ClinVar GRCh38` (0–4 stars), plus 2-tier Excel export.
4. **Step 4 (Cells 24–29):** Missingness bias testing (Chi-square across 5 superpopulations & Fisher vs. EUR with BH-FDR), 5 AF-bin stratification, and ClinVar-independent `BA1` (`AF > 5%`) & `Complete-Case` cohort creation, plus parallel 2-file Excel data export.
5. **Step 5 (Cells 30–36):** False-Positive Rate (FPR) evaluation on `BA1` under Default & ClinGen SVI `PP3` thresholds (48 & 80 Fisher exact tests with BH-FDR), Spearman ρ / Cohen's κ / Fleiss' κ concordance matrices, 6 binary conflict patterns, and 2-sheet discordant variant Excel export.
6. **Step 6 (Cells 37–42):** 600 DPI Okabe-Ito publication figures (`Figure 1` [5-stage workflow] & `Figure 2` in PDF/SVG/PNG), `Step6_Data_Figures_SourceData.xlsx`, reproducibility archive with SHA-256 checksums, and 8-sheet consolidated Master Final Report.

## Reproducibility Note
Export your Google Colab notebook (`.ipynb`, Cells 1–42) into this `Code_Archive/` directory alongside `requirements.txt`, `all_steps_tool_versions.json`, and `artifact_checksums_sha256.tsv` before depositing to Zenodo/GitHub.
