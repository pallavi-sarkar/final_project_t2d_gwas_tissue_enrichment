# T2D GWAS signal enrichment in tissue H3K27ac regulatory regions

Final project for BIOM 5350 (Fall 2026).

Author: Pallavi Sarkar.

## Question

Are independent type 2 diabetes (T2D) association signals from Suzuki et al. 2024 (T2DGGI) enriched in active regulatory regions (Roadmap H3K27ac peaks) of metabolically relevant tissues (pancreatic islets, liver, adipose, skeletal muscle), compared with brain?

Each index SNV is compared with matched local null SNVs, and islet enrichment is compared directly with the other tissues.

## Repository contents

```
final_project_t2d_gwas_tissue_enrichment/
├── README.md
├── .gitignore            # keeps data/ (large input and intermediate files) out of the repository
├── notebooks/
│   ├── 01_Data_IndexAndNullSnv_Annotations.ipynb
│   ├── 02_EnrichmentModel_And_ControlAndSensitivity.ipynb
│   └── 03_DisplayItem_ForestPlot.ipynb
├── figures/              # display item of merit and supplementary figure (written by Notebook 3)
├── ai_chat_history/      # AI prompts/chat history and implementation plan
└── data/                 # NOT on GitHub; created when you copy the data in (see "How to run")
    ├── raw/              # input files
    └── processed/        # intermediate files, written by the notebooks
```

| Notebook | What it does | Writes to `data/processed/` |
|---|---|---|
| `01_Data_IndexAndNullSnv_Annotations.ipynb` | Checks and loads the GWAS summary statistics (MD5 check, genome build check), cleans Suzuki's 1,289 index SNVs, downloads/checks the 98 Roadmap H3K27ac peak files, picks local null SNVs around each index SNV, and annotates every SNV with all, tissue-specific and shuffled peaks plus exon/UTR overlap | `index_snvs.rds`, `roadmap_epigenomes.rds`, `chr_extent.rds`, `snv_table.rds`, `annotated_snvs.rds`, `tissue_peaks.rds` |
| `02_EnrichmentModel_And_ControlAndSensitivity.ipynb` | Fits Firth logistic regression (index vs null SNV) for each tissue and peak set, adjusted for MAF bin and exon/UTR overlap; locus-bootstrap 95% intervals (1,000 replicates); planned islet contrasts; multiple-testing correction; sensitivity analyses | `nb2_results.rds`, result `.tsv` tables, bootstrap cache files |
| `03_DisplayItem_ForestPlot.ipynb` | Draws the forest plots from `nb2_results.rds` (nothing is refit) | (writes to `figures/`) |

## Data sources

All data are public and on GRCh37/hg19.

- **T2D GWAS summary statistics:** Suzuki K. et al. (2024) *Nature*, doi:10.1038/s41586-024-07019-6. Multi-ancestry summary statistics `Suzuki.Nature2024.T2DGGI.MultiAncestry.sumstats.zip` from the DIAGRAM Consortium: https://diagram-consortium.org/downloads.html
- **Index SNVs:** Supplementary Table 4 of Suzuki et al. 2024 (`41586_2024_7019_MOESM3_ESM.xlsx`), from the paper's page.
- **H3K27ac peaks:** Roadmap Epigenomics Consortium (2015), consolidated narrowPeak files for all 98 epigenomes with H3K27ac: https://egg2.wustl.edu/roadmap/data/byFileType/peaks/consolidated/narrowPeak/ . Target tissues: E087 pancreatic islets, E066 adult liver, E063 adipose nuclei, E108 skeletal muscle (female), E071 brain hippocampus.
- **Roadmap metadata:** Roadmap "Metadata and quality control" spreadsheet, saved as `Roadmap.metadata.qc.jul2013.xlsx` (sheet 1, Consolidated_EpigenomeIDs_summary_Table). Linked from the Roadmap web portal: https://egg2.wustl.edu/roadmap/web_portal/meta.html
- **Exon/UTR annotation:** NCBI RefSeq Curated from the UCSC Table Browser (hg19), exported as coding exons, 5′ UTR exons and 3′ UTR exons.

Expected layout of `data/raw/`:

```
data/raw/
├── Suzuki.Nature2024.T2DGGI.MultiAncestry.sumstats.zip
├── 41586_2024_7019_MOESM3_ESM.xlsx
├── Roadmap.metadata.qc.jul2013.xlsx
├── roadmap/          # 98 files named E###-H3K27ac.narrowPeak.gz (Notebook 1 downloads any that are missing)
└── annotation/
    ├── hg19_refseq_coding_exons.bed.gz
    ├── hg19_refseq_utr5.bed.gz
    └── hg19_refseq_utr3.bed.gz
```

## How to run (CoCalc)

1. Clone the repository into the CoCalc home folder:
   ```
   cd ~
   git clone https://github.com/pallavi-sarkar/final_project_t2d_gwas_tissue_enrichment.git
   ```
2. Copy the input data into the repository's `data/` folder. The notebooks read data from `data/` using relative paths, and this folder is not on GitHub because the files are too large.
   ```
   mkdir -p ~/final_project_t2d_gwas_tissue_enrichment/data
   cp -r ~/P00_Final_Project_Data/. ~/final_project_t2d_gwas_tissue_enrichment/data/
   ```
   After copying, `data/raw/` should match the layout above. `data/processed/` is created by the notebooks.
3. Install the R packages if they are missing (once, from an R session):
   ```r
   install.packages(c("data.table", "tidyverse", "readxl", "logistf", "patchwork"))
   ```
4. Open the notebooks in `notebooks/` and run each one top to bottom (Run All), in order: `01` → `02` → `03`. Each notebook reads the files the previous one saved.

Notes:
- Notebook 2 must be run with `RUN_MODE <- "full"` (the default). Notebook 3 stops with an error if the results came from the quick `"dev"` mode.
- Approximate run time: under 10 minutes on CoCalc for all three notebooks (Notebook 2's 1,000 bootstrap replicates are the slowest step).

## Display item of merit

The main figure in the write-up is produced by `notebooks/03_DisplayItem_ForestPlot.ipynb` and saved to:

- `figures/fig1_forest_enrichment.png` (Figure 1: A, enrichment per tissue; B, planned islet contrasts)
- `figures/figS1_forest_sensitivity.png` (Figure S1: sensitivity analyses)

Both figures are also shown inline in Notebook 3, and the numbers behind Figure 1 are printed as tables in section 4 of that notebook.

## AI use

AI assistance was used during this project. As required by Section IV of the project specifications, ai_chat_history/` contains:

- the prompts and chat history
- the implementation plan developed with AI before writing the code