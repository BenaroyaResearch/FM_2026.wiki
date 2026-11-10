## Setup: R reference library (renv)

`munge_sumstats.R` needs four SNPlocs/BSgenome reference data packages. They come to
roughly 13 GB, which is too large to ship inside the container image, so they live in the
project's renv library and are mounted into the job pods instead. The container carries
MungeSumstats; the renv library carries the reference data. Both are needed.

The library **must be built against R 4.4 / Bioconductor 3.20**, matching the image
(`bioconductor/bioconductor_docker:RELEASE_3_20`, R 4.4.2). R refuses to load packages
built by a newer R minor version, so a mismatch is a guaranteed failure — and it surfaces
hours in, at the end of a long munge, not at launch.

Run `setup_renv.sh` once per checkout, from the project root:

```bash
./setup_renv.sh            # restore the library, then verify it
./setup_renv.sh check      # verify an existing setup, changes nothing
```

It checks that R matches the image before doing any work, restores the library, then
verifies the result and exits non-zero if anything is wrong. Both modes are safe to re-run.
`renv::restore()` output is logged to `logs/renv_setup_<timestamp>.log`.

A healthy `check` looks like:

```
  ok    R 4.4 matches the image (R 4.4), Bioconductor 3.20
Verifying reference library:
  ok    single library: /home/<you>/FM_2026/renv/library/linux-ubuntu-noble/R-4.4/x86_64-pc-linux-gnu
  ok    SNPlocs.Hsapiens.dbSNP155.GRCh38
  ok    SNPlocs.Hsapiens.dbSNP155.GRCh37
  ok    BSgenome.Hsapiens.NCBI.GRCh38
  ok    BSgenome.Hsapiens.1000genomes.hs37d5
```

Then confirm the Snakefile discovers the same path:

```bash
./run_munge.sh dryrun 2>&1 | grep -E 'Running [0-9]+ studies:|Reference package library:'
# Running 1 studies: ['GCST90132226']
# Reference package library: /home/<you>/FM_2026/renv/library/linux-ubuntu-noble/R-4.4/x86_64-pc-linux-gnu
```

Do not pipe a dryrun through `head`. It exits after its line count and closes the pipe, and
because Python ignores `SIGPIPE`, snakemake raises `BrokenPipeError` from inside its logger
and buries the output you wanted in two tracebacks. `grep` and `sed -n '1,20p'` read to the
end of the stream, so they are safe. The `2>&1` matters too: snakemake logs to stderr, so an
unredirected pipe sees only part of the output.

#### What it does, and what it catches

The manual equivalent is three steps — confirm R is 4.4.x, point `RENV_PATHS_CACHE` at the
shared cache (without it, restore compiles ~13 GB from source instead of symlinking out of
the cache in minutes), then `R -e 'renv::restore(prompt = FALSE)'` from the project root,
where `.Rprofile` bootstraps renv automatically.

The value is in the checks around that, each of which otherwise surfaces hours into a munge
rather than at setup time:

- **Wrong R.** Refuses to restore at all if R's major.minor does not match the image, since
  R will not load packages built under a different R minor version. The expected version is
  read out of `CONTAINER_R_VERSION` in the Snakefile, so the script cannot drift from what
  the Snakefile checks against.
- **No library** — `renv::restore()` never ran, or ran outside the project root.
- **Multiple libraries** matching `renv/library/*/*/*`, usually left over from an R upgrade.
  `resolve_ref_lib()` in the Snakefile refuses to guess between them, so this is fatal;
  delete the stale one or name the right one via `ref_lib:` in `config/config_munge.yaml`.
- **A library keyed to the wrong R**, e.g. `R-4.3` when the image ships `R-4.4`. The
  Snakefile only warns about this; the script treats it as a failure.
- **Dangling symlinks.** Library entries point into the shared `/renv` cache, so job pods
  must mount both the project directory and `/renv` — the `coder` profile does both. These
  are reported as dangling rather than merely missing, because an unmounted cache and a
  never-installed package need completely different fixes.

To use a standalone BiocManager library instead of renv, see the install command in the
Dockerfile header and set `ref_lib:` in `config/config_munge.yaml` (or pass
`--config ref_lib=/path`).

Note: keep credentials such as `GITHUB_PAT` in `~/.Renviron`, never in a project-level
`.Renviron` — the latter sits inside the repo and gets committed.

## Setup: other software and reference files

Do the renv setup above first. The rest of this section covers everything else the two
pipelines need. Most of it only has to be done once.

### Software

| What | Used by | Notes |
|---|---|---|
| **Snakemake 9.25.1** in a conda env | both pipelines | The launchers activate `bri-snakemake` for you if Snakemake isn't already available (see "Which snakemake it uses" below). Keep this version matched to the one in the `Dockerfile`. |
| **Kubernetes access** with the `coder` Snakemake profile (`~/.config/snakemake/coder/config.yaml`) | munge pipeline | The munge steps run as Kubernetes jobs inside the container image `ghcr.io/benaroyaresearch/fm_2026` (built from `Dockerfile` by `.github/workflows/build-image.yaml`). Nothing else needs installing for munging. |
| **PLINK 1.9** on your `PATH` | fine-mapping pipeline | Used to cut reference data and compute LD. Check with `plink --version`. |
| **R** with `susieR`, `data.table`, `ggplot2`, `ggrepel`, `stringr`, `readr`, `jsonlite`, `rtracklayer` | fine-mapping pipeline | The fine-mapping steps run on your own machine, not in the container, using the `R` on your `PATH`. The dbSNP reference packages are loaded from the renv library above. |
| **Python 3 with pandas** | study-table helper scripts | The Snakemake conda env already has it. |

Install the R packages once from an R session:

```r
install.packages(c("susieR", "data.table", "ggplot2", "ggrepel", "stringr", "readr", "jsonlite", "BiocManager"))
BiocManager::install("rtracklayer")
```

### Reference files

The fine-mapping pipeline needs four kinds of reference data. Their locations are set in
`config/config_finemap.yaml`, so they can live anywhere you like.

#### 1. The 1000 Genomes LD reference panel

LD can't be calculated from GWAS summary statistics, so we use an out-of-reference LD matrix 
estimated from 1000 Genomes individuals of the same ancestry as the study. We use the 
high-coverage (30x) release on genome build GRCh38, in PLINK format, split by ancestry 
(EUR and EAS) and chromosome.

A ready-made copy already exists on the shared drive at
`/home/gdenonno/fine_mapping/1000_genome_files/1000g_hg38_30x_dedup_plink`, and the config
points at it. To build your own:

1. **Download the VCFs.** Get the phased VCF files (and their `.tbi` index files) for
   chromosomes 1–22 from the 1000 Genomes FTP site:
   `http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/1000G_2504_high_coverage/working/20220422_3202_phased_SNV_INDEL_SV/`
   (files named `1kGP_high_coverage_Illumina.chr{N}.filtered.SNV_INDEL_SV_phased_panel.vcf.gz`).
   They are large; check each one downloaded completely with `gzip -t <file>`.
2. **Make the ancestry sample lists.** Download the sample information file
   `ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/integrated_call_samples_v3.20130502.ALL.panel`.
   Write the sample IDs whose `super_pop` is `EUR` to `EUR.1000g.sample.ID.txt` and those whose
   `super_pop` is `EAS` to `EAS.1000g.sample.ID.txt`, one ID per line (503 people in each).
3. **Convert to PLINK, one file set per ancestry and chromosome**, keeping only that ancestry's
   people and only simple SNPs:

   ```bash
   plink --vcf 1kGP_high_coverage_Illumina.chr1.filtered.SNV_INDEL_SV_phased_panel.vcf.gz \
         --keep EUR.keep.txt \
         --snps-only just-acgt --biallelic-only strict --maf 0.01 \
         --keep-allele-order --make-bed \
         --out 1000g_hg38_30x_plink/EUR/1000g_hg38_30x_EUR_chr1
   ```

   (`--keep` takes a two-column file of family ID and sample ID, so give each sample ID twice
   per line.) Repeat for every chromosome and for EAS.
4. **Remove duplicated positions.** The 30x files store some sites as several records at the
   same chromosome position. The pipeline names SNPs by position, so these collide and break the
   alignment step. For each chromosome, find every position that appears more than once in the
   `.bim` file and drop all records at those positions:

   ```bash
   awk '{print $1"\t"$4}' in.bim | sort | uniq -d | awk '{print $1"\t"$2"\t"$2"\tdup"NR}' > dups.txt
   plink --bfile in --exclude range dups.txt --keep-allele-order --make-bed --out out
   ```

The finished panel must be laid out like this, which is what the config expects:

```
{thousand_genomes_plink_dir}/
├── EUR/1000g_hg38_30x_EUR_chr1.bed .bim .fam   ... chr22
└── EAS/1000g_hg38_30x_EAS_chr1.bed .bim .fam   ... chr22
{thousand_genomes_sample_dir}/
├── EUR.1000g.sample.ID.txt
└── EAS.1000g.sample.ID.txt
```

The file-name prefix (`1000g_hg38_30x`) is set by `thousand_genomes_file_prefix`.

There is no chrX in the panel, so studies with a chrX lead SNP can't finalize. See
[Known issues](#known-issues-and-ideas).

#### 2. Genome-build conversion file (liftOver chain)

Some lead SNPs in the study table are recorded on the older genome build (GRCh37). Converting
them to GRCh38 needs the UCSC chain file `hg19ToHg38.over.chain`. Download
`hg19ToHg38.over.chain.gz` from UCSC, **unzip it** (the R function that reads it rejects `.gz`),
and put it at `pipeline_finemap/reference/hg19ToHg38.over.chain` (or point
`grch37_to_grch38_chain` at it).

#### 3. Open Targets credible sets

To compare our answers with published fine-mapping, the pipeline reads the Open Targets
credible-set table (`credible_set_merged_25.03.tsv.gz`, about 2 GB), set by
`opentargets_raw_table`. The first run builds a smaller cache of just our studies
(`results/checking/opentargets_gwas_native_cache.tsv`) and reuses it after that.

#### 4. The lead-variant library

`config/2026_library_leadVariantTable_CSannotated.csv` lists every GWAS association in our
variant library and whether it has already been fine-mapped. It is the starting point for
choosing studies (see [Choosing studies](#choosing-studies-the-study-table)).