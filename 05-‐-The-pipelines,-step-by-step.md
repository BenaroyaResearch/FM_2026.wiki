## The munge pipeline, step by step

**Goal:** turn each study's GWAS Catalog file into one clean, standard file on genome build
GRCh38, or record clearly why that wasn't possible.

**Inputs:** `config/config_munge.yaml` (which studies) and `config/study_table.tsv` (where to
download each one).

**Outputs** (all in `results/{study}/`):

| File | What it is |
|---|---|
| `raw/{study}_trait.txt` | The trait name, for reference |
| `raw/{study}_filename.txt` | Which file on the GWAS Catalog was chosen |
| `raw/{study}_sumstats.tsv.gz` | The downloaded summary statistics, untouched |
| `raw/{study}_coverage_check.txt` | `PASS` if the file has what fine-mapping needs |
| `munged/{study}_munged.tsv.gz` | **The cleaned file** the fine-mapping pipeline reads |
| `munged/{study}_fm_decision.txt` | `none`, `regular_only` or `both` (see step e) |
| `munged/*.tsv.gz` (others) | SNPs the cleaning step removed, one file per reason (e.g. `snp_strand_ambiguous.tsv.gz`, `dup_row.tsv.gz`) |
| `{study}.log` | Everything that happened, step by step |

The code is `pipeline_munge/Snakefile` plus `pipeline_munge/scripts/munge_sumstats.R`. Each
step below is one Snakemake rule.

### a. Write trait file

Writes the study's trait name to a small text file so every results folder says what it is.

- Output: `results/{study}/raw/{study}_trait.txt`

### b. Find the summary statistics file

Each GWAS Catalog study folder is laid out a little differently, so this step works out which
file to download and records its name.

**Logic:**

1. If the folder has a `harmonised/` subfolder (the Catalog's cleaned-up version), take the
   file in it whose name contains `.h.`.
2. Otherwise take a file in the main folder ending in `.sumstats.tsv.gz`.
3. Otherwise take the first `.tsv` file whose name contains the study ID, and write a warning
   to the log (it may not be the right file).
4. If nothing is found, log "no sumstats file found" and stop this study.

- Output: `results/{study}/raw/{study}_filename.txt`

### c. Download

Downloads the chosen file to a temporary name, checks it isn't empty, and moves it into place,
compressing it first if the Catalog served it uncompressed. Snakemake only re-runs this if the
file is missing or older than `_filename.txt`.

- Input: `raw/{study}_filename.txt`
- Output: `raw/{study}_sumstats.tsv.gz`

### d. Coverage check

Checks the file has everything fine-mapping needs **before** spending hours cleaning it. The
header line and SNP count are always written to the log first.

**Logic:**

1. Look for these kinds of columns (each kind has a list of accepted names, e.g. `p_value`,
   `PVAL`, `P`, `p_val`). A column only counts if it actually contains values — a column that
   is entirely `NA` or `#NA` is treated as missing.
   - **Position:** chromosome and base-pair position
   - **P-value**
   - **Effect signal**, any one of: a Z-score; **or** an effect size (beta or odds ratio) plus
     its standard error; **or** an odds ratio plus its 95% confidence interval
2. **Fail** if position, p-value or effect signal is missing, or if the file has **fewer than
   500,000 SNPs**. The downloaded file is kept so you can look at it.
3. **Warn** (but pass) if it has 500,000–1,000,000 SNPs — fine-mapping will work but with
   lower coverage.
4. Otherwise write `PASS`.

- Input: `raw/{study}_sumstats.tsv.gz`
- Output: `raw/{study}_coverage_check.txt`

### e. Munge (clean and standardise)

Uses the R package MungeSumstats to put the file into one standard format on GRCh38, then
decides whether the study can be fine-mapped.

**Logic:**

1. Refuse to start unless the coverage check says `PASS`, and check the reference R packages
   are in place.
2. **Work out the genome build.** Look for a hint in the file name (`GRCh38`, `hg38`, `b38`,
   `.h.` mean GRCh38; `GRCh37`, `hg19`, `b37` mean GRCh37). If there's no hint, or the hints
   disagree, MungeSumstats works the build out from the data itself.
3. **Clean** with MungeSumstats: convert to GRCh38 if needed, standardise column names and
   alleles, and remove problem SNPs (strand-ambiguous A/T and C/G SNPs, duplicates, SNPs whose
   alleles don't match the reference genome, and so on). Removed SNPs are saved by reason in
   `munged/`.
4. **Decide** what the study is good for:
   - fewer than 500,000 SNPs left → `none` (not fine-mapped)
   - more than 100,000 people **and** more than 2,000,000 SNPs → `both` (suitable for regular
     and, in future, functional fine-mapping)
   - otherwise → `regular_only`

   Functional fine-mapping isn't built yet, so `both` and `regular_only` are currently
   fine-mapped the same way.

**Memory and time limits:** the first attempt gets 64 GB of memory. If it fails, Snakemake
retries with 96 GB, then 128 GB. Each attempt is stopped after `munge_timeout_hours` (4).
The log says which kind of failure happened:

| Exit code in the log | Meaning |
|---|---|
| 124 | Ran out of time |
| 137 | Probably ran out of memory |
| 2 | MungeSumstats itself errored (the R error is in the log) |
| 3 | The cleaned file came out empty or unreadable |
| 4 | The genome build couldn't be worked out |

- Inputs: `raw/{study}_sumstats.tsv.gz`, `raw/{study}_coverage_check.txt`,
  `raw/{study}_filename.txt`
- Outputs: `munged/{study}_munged.tsv.gz`, `munged/{study}_fm_decision.txt`
- Script: `pipeline_munge/scripts/munge_sumstats.R`


## The fine-mapping pipeline, step by step

**Goal:** fine-map every lead SNP of every study, check the results, and compare them with
Open Targets.

**Inputs:** the munge outputs (`munged/{study}_munged.tsv.gz` and `_fm_decision.txt`),
`config/config_finemap.yaml`, `config/study_table.tsv` (the lead SNPs and ancestry), and the
reference files from setup.

**Outputs:** see [File tree map](#file-tree-map) and
[Final files, explained](#final-files-explained).

**How it works, in plain terms.** Each lead SNP defines a **locus** (region): the lead SNP
plus `locus_window_bp` bases either side. For each locus the pipeline:

1. cuts that window out of the study's GWAS results,
2. cuts the same window out of the 1000 Genomes reference for the study's ancestry,
3. checks whether the lead SNP's close LD partners are present in the GWAS,
4. builds an LD matrix (every SNP's correlation with every other SNP),
5. lines the GWAS results up with the LD matrix SNP by SNP,
6. runs SuSiE, which uses the GWAS signal plus LD to estimate each SNP's PIP and credible sets,
7. runs quality checks and compares with Open Targets.

Then it gathers every locus into study-level tables and a final report.

A note on paths: three settings are part of most output paths. Below, `{window}` is the window
folder (e.g. `350kb_window`, from `locus_window_bp`) and `{method}` is the fine-mapping method
(e.g. `susieR`). Each lead SNP gets its own folder, `results/{study}/{locus}/`, where `{locus}`
is the lead SNP's name. **Output paths below are inside `results/{study}/`** unless they start
with `results/`.

The code is `pipeline_finemap/Snakefile` plus the scripts in `pipeline_finemap/scripts/`.

### Stage 1: Get the lead SNPs ready

#### a. get_associations — check each lead SNP's position

Lead SNPs come from the study table, which mixes genome builds and sometimes has no rsID. This
step makes sure every lead SNP has a correct GRCh38 position, using the dbSNP database
(version 155) for both builds.

**Logic:**

1. If the munge decision is `none`, write an empty table and stop (the study isn't fine-mapped).
2. For each lead SNP **with an rsID**: look it up in dbSNP on GRCh38 and GRCh37.
   - Position matches GRCh38 → keep it.
   - Position matches GRCh37 → replace it with the GRCh38 position.
   - Matches neither → **drop** it ("does not match either GRCh37 or GRCh38 dbSNP position").
3. For each lead SNP **without an rsID** (named like `chr16:77507275`): check which build that
   position is a known SNP on.
   - Known only on GRCh38 → keep it.
   - Known only on GRCh37 → convert it to GRCh38 with the liftOver chain file; drop it if the
     conversion fails or is ambiguous.
   - Known on **both** builds, or neither → **drop** it, because we can't tell which build it
     is on ("genome build could not be confidently resolved").
4. Write the kept lead SNPs and log a summary ("N of M resolved to GRCh38").

Dropped lead SNPs are listed in the study log with their reason.

- Output: `results/{study}/associations/{study}_lead_snps.tsv` (columns SNP, CHR, BP)
- Script: `get_associations.R`

#### b. gather_loci — one job per lead SNP

Creates one empty marker file per lead SNP so Snakemake knows how many loci there are.

- Output: `results/{study}/loci_pending/`

### Stage 2: Build each locus

#### c. subset_gwas_locus — cut the GWAS window

Keeps only the GWAS rows on the lead SNP's chromosome within ±`locus_window_bp` of it.

- Output: `{locus}/{window}/{locus}_gwas_subset.tsv`
- Script: `subset_gwas_locus.R`

#### d. subset_1000g_and_plink — cut the reference window

Takes the same window from the 1000 Genomes panel, keeping only people of the study's
ancestry (EUR or EAS), and renames every reference SNP to `chr:position` so it can be matched
to the GWAS by position.

- Output: `{locus}/{window}/LD_block_check/{locus}.region.chrpos.bed/.bim/.fam`

#### e. compute_ld_r2 and ld_neighbor_check — are the lead SNP's close partners present?

If SNPs strongly correlated with the lead SNP are missing from the GWAS (often removed during
cleaning), fine-mapping can't consider them and may point at the wrong SNP. This check flags
that. It finds every reference SNP within `ld_window_kb` (300 kb) of the lead with
r² ≥ `ld_r2_threshold` (0.6), then sees which are missing from the GWAS window (missing indels
aren't counted).

| Flag | Meaning |
|---|---|
| `PASS` | No close partners missing |
| `MOD_LOW` | One missing partner, r² below 0.8 |
| `MOD_HIGH` | One missing partner, r² 0.8 or higher |
| `HIGH` | More than one missing partner |
| `NOT_IN_REFERENCE` | The lead SNP itself isn't in the reference panel — **locus excluded** |
| `CHECK_FAILED` | The check errored — **locus excluded** |

Only the last two stop a locus; the others are recorded and fine-mapping goes ahead.

- Outputs: `{locus}/{window}/LD_block_check/{locus}_1000g_0.6_ld_snps.ld`,
  `{locus}/{window}/LD_block_check/{locus}_ld_check.txt`
- Script: `ld_neighbor_check.R`

**Optional — rescue_missing_ld_neighbors:** if `rescue_missing_ld_neighbors: true`, missing
partners are looked up in the SNPs the munge step removed and added back when their alleles
match the reference. Off by default.

#### f. build_ld_flag_table and filter_eligible_loci

Collects every locus's flag into one table, then lists the loci that may continue (everything
except `NOT_IN_REFERENCE` and `CHECK_FAILED`).

- Outputs: `associations/{window}/{study}_ld_flags.tsv`, `{window}/loci_eligible/`

#### g. ld_matrix_and_freq — build the LD matrix

Keeps only the reference SNPs that are also in the GWAS window, have a minor allele frequency
of at least 1% and have only two alleles, then calculates the LD matrix and allele frequencies.

- Outputs: `{locus}/{window}/LD_matrix/{locus}.locus.matrix.ld` (the matrix),
  `.locus.matrix.snplist` (its SNP order), `.locus.frq`, `.locus.plink.bim`

#### h. align_gwas_bim — line the GWAS up with the LD matrix

SuSiE needs the GWAS rows in exactly the same order as the LD matrix, with alleles counted the
same way round.

**Logic:**

1. If the GWAS has no Z-score, make one: from beta ÷ standard error, or from the odds ratio
   and its confidence interval. If neither is possible, the locus fails.
2. Drop positions that have more than one allele in the reference.
3. Put the GWAS rows in the LD matrix's order. If the counts still don't match, the locus fails.
4. Where the GWAS alleles are the reverse of the reference, flip the sign of the effect and Z.
5. Final safety check: the row order must exactly match the LD matrix, otherwise the locus
   fails. (This guards against a past bug where rows were silently re-sorted.)

A failed locus gets `ALIGNMENT_STATUS: FAILED` and is excluded.

- Output: `{locus}/{window}/{locus}_gwas_subset_aligned.tsv`
- Script: `align_gwas_bim.R`

#### i. build_exclusions_table — which loci were excluded and why

One row per lead SNP with its LD flag, alignment status, and whether it is excluded:

| Reason | Meaning |
|---|---|
| `none` | Not excluded — fine-mapped |
| `lead SNP not in 1000G reference panel` | Flag `NOT_IN_REFERENCE` |
| `LD-neighbor check errored; ...` | Flag `CHECK_FAILED` |
| `GWAS/LD-matrix dimension mismatch after alignment` | Alignment failed (any cause) |
| `did not reach alignment step (check pipeline for gaps)` | Shouldn't happen — investigate |

- Output: `associations/{window}/{study}_exclusions.tsv`
- Script: `build_exclusions_table.R`

### Stage 3: Fine-map

#### j. run_susie

Runs SuSiE (`susie_rss`, from the R package susieR) on each eligible locus.

**Logic:**

1. Skip if alignment failed. Stop safely (status `FAILED`) if the GWAS and LD matrix don't
   have the same SNPs in the same order, or the LD matrix has missing values.
2. Calculate **lambda**, a score for how well the GWAS Z-scores agree with the reference LD
   (0 = perfect; larger = they disagree, often because the reference people don't match the
   study's people well).
3. Run SuSiE with up to `susie_max_causal` (10) signals. With `susie-inf` / `susie-ash` it also
   models many tiny background effects.
4. Record each SNP's PIP and credible set. SuSiE only reports a credible set if it reaches 95%
   coverage and its SNPs are reasonably correlated with each other (susieR's defaults).
5. Flag individual SNPs whose Z-score disagrees with what LD predicts (a "kriging" check): these
   are the **outlier** ("red") SNPs.
6. Give the locus a QC status: `QC_FAIL` if lambda > 0.3; `QC_WARN` if lambda > 0.1 or SuSiE
   didn't converge; otherwise `QC_PASS`.

- Outputs in `{locus}/{window}/{method}/`: `{locus}_susie_results.tsv`,
  `{locus}_susie_summary.txt`, `{locus}_susie_plot.pdf`, `{locus}_lambda_diagnostic.pdf`
- Script: `run_susie.R`

### Stage 4: Compare with Open Targets

Open Targets publishes fine-mapping for many GWAS Catalog studies. Comparing ours with theirs is
a sanity check.

#### k. build_opentargets_cache and subset_opentargets_native

Pulls every Open Targets credible set for the studies in `study_table.tsv` out of the large Open
Targets table once (a shared cache), then keeps just this study's rows.

- Outputs: `results/checking/opentargets_gwas_native_cache.tsv`,
  `checking/{window}/{study}_opentargets_native.tsv`

#### l. build_opentargets_comparison

Matches our SNPs to theirs **by position** and compares PIPs and credible sets.

- Outputs in `checking/{method}/{window}/`: `{study}_pip_full.tsv`, `{study}_cs_alignment.tsv`,
  `{study}_pip_matched.pdf`, `{study}_pip_all.pdf`

#### m. build_locus_pip_plots and build_opentargets_alignment_summary

Per-locus agreement (R²) and a study-level summary of the comparison, plus one PIP-vs-PIP plot
per locus.

- Outputs: `checking/{method}/{window}/{study}_locus_r2_summary.txt`,
  `{study}_alignment_summary.txt`, and `{locus}/{window}/{method}/{locus}_opentargets_pip_alignment.pdf`

### Stage 5: Summarise

#### n. build_manhattan_plot

One plot per locus: every SNP's p-value along the window, coloured by its LD with the lead SNP.

- Output: `{locus}/{window}/{method}/{locus}_manhattan_plot.pdf` (once every locus has one,
  `collect_manhattan_plots` writes the marker `{window}/manhattan_plots_done.txt`)

#### o. locus_summary

A plain-text summary of each locus that combines the LD check, SuSiE and Open Targets results.

- Output: `{locus}/{window}/{method}/{locus}_summary.txt`
- Script: `locus_summary.R`

#### p. build_snps_table

Stacks every fine-mapped locus's SNPs into one study-wide table.

- Output: `checking/{method}/{window}/{study}_snps_table.tsv`

#### q. build_final_report

The human-readable report: one entry per lead SNP saying whether it was fine-mapped and, if not,
why.

- Output: `checking/{method}/{window}/{study}_final_report.txt`

#### r. finalize_study

Writes a summary banner (total, excluded and fine-mapped loci) and a list of output files into
the study log, then writes the "done" marker.

- Output: `checking/{method}/{window}/study_finalized.txt`

**Not currently used:** `build_reference_comparison` (compares each lead SNP's PIP with the
lead-variant library's earlier fine-mapping) is still in the Snakefile, but nothing asks for its
output, so it never runs. `aggregate_ld_matrices` and `aggregate_susie_results` are debugging
helpers.