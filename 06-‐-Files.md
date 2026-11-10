## File tree map

Simplified layout for one study, using `300kb_window` and `susieR` as the window and method.
Files marked ★ are the ones most people need.

```
results/
├── checking/
│   └── opentargets_gwas_native_cache.tsv     Open Targets credible sets for all our studies (shared)
└── {study}/                                  e.g. results/GCST90476277/
    ├── {study}.log                           ★ every step's log messages, in order
    ├── raw/                                  ── munge pipeline ──
    │   ├── {study}_trait.txt                 trait name
    │   ├── {study}_filename.txt              which Catalog file was used
    │   ├── {study}_sumstats.tsv.gz           the original download
    │   └── {study}_coverage_check.txt        PASS, or missing if the check failed
    ├── munged/
    │   ├── {study}_munged.tsv.gz             cleaned GRCh38 summary statistics
    │   ├── {study}_fm_decision.txt           none / regular_only / both
    │   └── *.tsv.gz                          SNPs removed during cleaning, by reason
    ├── associations/                         ── fine-mapping pipeline ──
    │   ├── {study}_lead_snps.tsv             lead SNPs with checked GRCh38 positions
    │   └── 350kb_window/
    │       ├── {study}_ld_flags.tsv          missing-neighbour flag per lead SNP
    │       └── {study}_exclusions.tsv        ★ which loci were excluded and why
    ├── loci_pending/                         one marker per lead SNP (internal)
    ├── 300kb_window/
    │   ├── loci_eligible/                    one marker per locus that continues (internal)
    │   └── manhattan_plots_done.txt          internal marker
    ├── {locus}/                              one folder per lead SNP, e.g. rs10486567/
    │   └── 300kb_window/
    │       ├── {locus}_gwas_subset.tsv              GWAS rows in the window
    │       ├── {locus}_gwas_subset_aligned.tsv      same rows, lined up with the LD matrix
    │       ├── LD_block_check/
    │       │   ├── {locus}.region.chrpos.*          1000 Genomes window (PLINK files)
    │       │   └── {locus}_ld_check.txt             missing-neighbour check
    │       ├── LD_matrix/
    │       │   └── {locus}.locus.matrix.ld, ...     the LD matrix and its SNP list
    │       └── susieR/
    │           ├── {locus}_susie_results.tsv        ★ every SNP's PIP and credible set
    │           ├── {locus}_susie_summary.txt        SuSiE run and QC status
    │           ├── {locus}_summary.txt              ★ plain-text summary of the locus
    │           ├── {locus}_susie_plot.pdf           PIP plot
    │           ├── {locus}_lambda_diagnostic.pdf    QC plot (outlier SNPs)
    │           ├── {locus}_manhattan_plot.pdf       p-values coloured by LD
    │           └── {locus}_opentargets_pip_alignment.pdf   our PIPs vs Open Targets
    └── checking/
        ├── 300kb_window/
        │   └── {study}_opentargets_native.tsv       Open Targets credible sets for this study
        └── susieR/300kb_window/
            ├── study_finalized.txt                  "DONE" when the study is finished
            ├── {study}_final_report.txt             ★ the report to read first
            ├── {study}_snps_table.tsv               ★ all fine-mapped SNPs, study-wide
            ├── {study}_pip_full.tsv                 our PIPs and Open Targets', SNP by SNP
            ├── {study}_cs_alignment.tsv             credible-set overlap with Open Targets
            ├── {study}_alignment_summary.txt        ★ Open Targets comparison summary
            ├── {study}_locus_r2_summary.txt         agreement with Open Targets per locus
            └── {study}_pip_matched.pdf, _pip_all.pdf   PIP comparison plots

logs/
├── munge_<timestamp>.log, munge_latest.log          munge driver logs
└── finemap_<timestamp>.log, finemap_latest.log      fine-mapping driver logs
```

Running again with a different `locus_window_bp` or `finemapping_method` writes to new
`{window}` / `{method}` folders and leaves earlier results alone. The study log
(`{study}.log`) and the files above the window folders are shared between runs. The status
table picks up the new folders on its own, adding a column pair for the new method/window (see
[Tracking progress](#tracking-progress)).


## Final files, explained

Start with the **final report**, then use the **SNPs table** for analysis. The QC and Open
Targets files explain *why* a result looks the way it does.

### Results files

#### `{study}_snps_table.tsv` — every fine-mapped SNP in the study

One row per SNP for every fine-mapped locus (excluded loci aren't in it). This is the main
table for downstream analysis.

| Column | Meaning |
|---|---|
| `TRAIT`, `STUDY` | Trait name and GCST ID |
| `LOCUS` | The lead SNP this region was built around |
| `CS_BPS` | The window's edges: "lead position + window, lead position − window" |
| `SNP`, `CHR`, `BP` | SNP ID and GRCh38 position |
| `REF`, `ALT` | The SNP's two alleles, lined up with the reference panel |
| `MAF` | Minor allele frequency in the 1000 Genomes reference people |
| `PVAL`, `Z` | The GWAS p-value and Z-score |
| `PIP` | **Posterior inclusion probability**: the chance this SNP is a causal variant (0–1) |
| `CS` | Which credible set the SNP belongs to (`L1`, `L2`, …), or `NA` if none |
| `CS_SIZE` | How many SNPs are in that credible set (smaller = more precise) |
| `LAMBDA` | The locus's lambda QC score (same for every SNP in a locus) |

#### `{locus}_susie_results.tsv` — one locus, every SNP

The same columns as above (with `A1`/`A2` for the alleles), plus four QC columns:

| Column | Meaning |
|---|---|
| `logLR`, `z_std_diff`, `KRIGING_Z` | Numbers from the outlier check: how far the SNP's Z-score is from what its LD with other SNPs predicts |
| `QC_OUTLIER` | `TRUE` if the SNP's Z-score clearly disagrees with the LD — a "red" SNP. A few are normal; many suggest a mismatch between the study and the reference people. |

### Summary files

#### `{study}_final_report.txt` — read this first

1. **Header:** study ID, date, number of lead associations.
2. **Munging summary:** SNP counts before and after cleaning.
3. **Top 20 SNPs by PIP** across the study (QC-passing loci only).
4. **Loci with QC_WARN or QC_FAIL**, with the reason (e.g. "lambda 0.134 exceeds warn
   threshold 0.100", "did not converge").
5. **One entry per lead SNP:** `FINE-MAPPED: YES` followed by that locus's summary (below), or
   `FINE-MAPPED: NO` with the reason (excluded, SuSiE didn't run, and so on).

#### `{locus}_summary.txt` — one locus in plain text

| Field | Meaning |
|---|---|
| `STATUS` | `OK`, `NOT_RUN` (SuSiE didn't run) or `ERROR` |
| `SUSIE_CONVERGED_UNDER_50_ITER`, `niter` | Whether SuSiE settled on an answer, and how many rounds it took |
| `MISSING_LD_NEIGHBORS_R2_GE_0.8`, `MISSING_LD_NEIGHBORS_R2_0.6_TO_0.8` | How many of the lead SNP's close LD partners are missing from the GWAS. Missing partners with r² ≥ 0.8 matter most: the true causal SNP could be one of them. |
| `SNPS_RESCUED` | Partners added back by the optional rescue step |
| `N_CREDIBLE_SETS`, `CS_SIZES` | How many credible sets SuSiE found and their sizes (e.g. `L1=2`) |
| `N_SNPS_PIP_APPROX_1`, `SNPS_PIP_APPROX_1` | SNPs with PIP ≈ 1. Occasionally real, but several at one locus often signal a problem. |
| `LAMBDA` | Agreement between GWAS and reference LD (near 0 is good; high values mean the reference panel doesn't match the study well) |
| `PCT_SNPS_FAILING_QC`, `N_RED_SNPS`, `RED_SNPS` | Outlier ("red") SNPs from the outlier check |
| `R2_VS_OPENTARGETS` | How well our PIPs agree with Open Targets' at this locus (needs ≥ 3 shared SNPs) |
| Four `..._HIGH_PIP_...` counts | SNPs one side calls high-PIP (> 0.9) but the other calls low or doesn't have at all |
| Final table | SNP, credible set and PIP for every credible-set member |

#### `study_finalized.txt`

Just says `DONE`. Its existence means every step for the study finished.

### QC files

| File | What to look at |
|---|---|
| `{study}_exclusions.tsv` | One row per lead SNP: `LD_FLAG`, `ALIGN_STATUS`, `EXCLUDE` (TRUE/FALSE) and `EXCLUSION_REASON`. Lead SNPs dropped by get_associations aren't in this table — their reasons are in the study log. |
| `{study}_ld_flags.tsv` | Just the missing-neighbour flag per lead SNP (see stage 2e). |
| `{locus}_ld_check.txt` | The flag, the number of missing partners, and a list of them with their r². |
| `{locus}_susie_summary.txt` | `SUSIE_STATUS` (OK / FAILED / SKIPPED), `QC_STATUS` (QC_PASS / QC_WARN / QC_FAIL / NOT_RUN), lambda, convergence, number of credible sets, largest credible set, number and rate of outlier SNPs, and any warnings. |
| `{locus}_lambda_diagnostic.pdf` | The outlier check as a plot: each SNP's observed vs. expected Z-score. Red points are outliers. |
| `{locus}_susie_plot.pdf` | PIP for every SNP in the window, with credible sets highlighted. |
| `{locus}_manhattan_plot.pdf` | GWAS p-values along the window, coloured by LD with the lead SNP. Useful to see whether the signal is one clean peak. |

**"Fine-mapped, but no credible set"** means SuSiE ran fine but couldn't narrow the signal
down to a small, tightly correlated group of SNPs with 95% confidence. Common causes: a weak
signal, a very long stretch of LD, or GWAS results that don't fit the reference LD well (check
lambda and the red SNPs).

### Open Targets comparison files

Open Targets fine-maps many of the same studies with its own methods (mostly SuSiE-inf, and
PICS for older studies). Close agreement is reassuring; big differences are worth a look.

| File | What it contains |
|---|---|
| `{study}_opentargets_native.tsv` | Open Targets' credible sets for this study, as downloaded. |
| `{study}_pip_full.tsv` | Every SNP from either side, matched by position: `my_pip`, `my_cs`, `ot_pip`, `ot_cs_id`, `ot_finemapping_method` and `match_status` — `both`, `mine_only` (only we have it, usually a low-PIP SNP Open Targets didn't report) or `OT_only`. |
| `{study}_cs_alignment.tsv` | Each of our credible sets paired with each overlapping Open Targets set: their sizes, shared SNPs and **Jaccard** overlap (shared ÷ combined; 1 = identical). Sets bigger than 50 SNPs are skipped. |
| `{study}_alignment_summary.txt` | Study-level summary: SNP counts by match status; agreement statistics per Open Targets method (n, R, R², mean absolute error, RMSE); the 10 biggest PIP disagreements; how many loci agree with R² > 0.8; mean and median credible-set Jaccard. |
| `{study}_locus_r2_summary.txt` | Agreement (R²) for each locus with at least 3 shared SNPs. |
| `{study}_pip_matched.pdf`, `{study}_pip_all.pdf`, `{locus}_opentargets_pip_alignment.pdf` | Our PIPs plotted against Open Targets', study-wide and per locus. |

### Logs

- `results/{study}/{study}.log` — every step of both pipelines adds lines here, so it is the
  place to find out why a study or lead SNP stopped. Search it for `WARNING`, `ERROR` or `FAIL`.
- `logs/munge_latest.log`, `logs/finemap_latest.log` — the Snakemake driver output for the
  latest run (which jobs ran, failed or are waiting).