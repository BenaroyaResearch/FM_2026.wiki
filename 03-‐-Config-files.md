## Config files

Each pipeline reads one config file in `config/`. These hold every setting you might want to
change, so you shouldn't need to edit the pipeline code.

### config/config_munge.yaml

| Setting | Current value | What it does |
|---|---|---|
| `studies` | list of GCST IDs | Which studies to download and munge. Each must also be in `config/study_table.tsv`. |
| `container` | `ghcr.io/benaroyaresearch/fm_2026:latest` | The software image the munge jobs run in. |
| `ref_lib` | `renv/library/linux-ubuntu-noble/R-4.4/x86_64-pc-linux-gnu` | Where the reference R packages live (see the renv setup). |
| `finemap_thresholds: snp_mid_low` | 500000 | A study with fewer SNPs than this after cleaning is marked `none` (not fine-mapped). |
| `finemap_thresholds: n_high`, `snp_high` | 100000, 2000000 | A study with more people than `n_high` **and** more SNPs than `snp_high` is marked `both` (see the munge decision below). |
| `finemap_thresholds: n_mid_low` | 30000 | Not currently used. |
| `munge_timeout_hours` | 4 | A munge job that runs longer than this is stopped. |
| `munge_mem_mb_schedule` | not set (default 64, 96, 128 GB) | Memory for the first, second and third munge attempt. Set it in a YAML file (see [Known issues](#known-issues-and-ideas)). |
| `use_functional_annotations` | false | Not currently used. |

### config/config_finemap.yaml

| Setting | Current value | What it does |
|---|---|---|
| `studies` | list of GCST IDs | Which studies to fine-map. Each must be munged and in `config/study_table.tsv`. |
| `finemapping_method` | `susieR` | Fine-mapping method: `susieR` (standard SuSiE), or the variants `susie-inf` / `susie-ash`, which also model many tiny background effects. The method name becomes part of the output folder. |
| `susie_unmappable_estimate_residual_variance` | false | Only used by `susie-inf` / `susie-ash`. |
| `locus_window_bp` | 350000 | How far either side of each lead SNP to look (350,000 bases = a 700 kb region). Results go in a folder named after it, e.g. `350kb_window`, so runs with different windows never overwrite each other. |
| `susie_max_causal` | 10 | The most causal signals SuSiE may find in one region (SuSiE's `L`). |
| `lambda_warn_threshold`, `lambda_fail_threshold` | 0.1, 0.3 | Cut-offs for the **lambda** quality score: above 0.1 a region is flagged `QC_WARN`, above 0.3 `QC_FAIL`. |
| `thousand_genomes_plink_dir` | `.../1000g_hg38_30x_dedup_plink` | The LD reference panel (see setup). |
| `thousand_genomes_file_prefix` | `1000g_hg38_30x` | File-name prefix inside that folder. |
| `thousand_genomes_sample_dir` | `/home/gdenonno/fine_mapping/1000_genome_files` | Where `EUR.1000g.sample.ID.txt` / `EAS.1000g.sample.ID.txt` live. |
| `ld_r2_threshold`, `ld_window_kb` | 0.6, 300 | For the "missing neighbours" check: SNPs within 300 kb of the lead SNP with r² ≥ 0.6 count as its close neighbours. |
| `rescue_missing_ld_neighbors` | false | If true, tries to recover close neighbours that the munge step removed. |
| `ref_lib` | renv library path | Where the dbSNP reference packages live. |
| `grch37_to_grch38_chain` | `pipeline_finemap/reference/hg19ToHg38.over.chain` | The build-conversion file (see setup). |
| `opentargets_raw_table` | `FM_checking/credible_set_merged_25.03.tsv.gz` | Open Targets credible sets used for comparison. |
| `opentargets_cs_size_exclude_threshold` | 50 | Credible sets bigger than this are left out of the set-by-set comparison. |
| `locus_summary_thresholds: pip_approx_1_threshold` | 1.00 | A SNP at or above this PIP is reported as "PIP ≈ 1". |
| `locus_summary_thresholds: opentargets_high_pip_threshold` | 0.9 | What counts as a "high" PIP when comparing with Open Targets. |
| `lead_variant_table` | `config/2026_library_leadVariantTable_CSannotated.csv` | Only used by an optional comparison step that is currently switched off. |
| `locus_output_root` | not set (`results`) | Optional: write the per-region outputs somewhere other than `results/`. |