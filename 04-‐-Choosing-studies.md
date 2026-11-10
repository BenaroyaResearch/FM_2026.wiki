## Choosing studies: the study table

*The munging and fine-mapping pipelines have been separated into two separate snakemake pipelines. I chose to do this because 1) I see them as two separate processes and thought a munging pipeline could be useful in the future, even unrelated to FM, 2) it makes the debugging process much easier, and 3) many studies don't make it to FM post-munge.

### Building the candidate list

`pipeline_munge/scripts/build_1008_study_table.py` picks the studies worth fine-mapping from
the lead-variant library (`config/2026_library_leadVariantTable_CSannotated.csv`). Run it from
the project root:

```bash
python pipeline_munge/scripts/build_1008_study_table.py
```

It keeps a study only if:

1. its summary statistics are available to download,
2. it is from a single ancestry group (EUR or EAS, not a mix),
3. it is a case/control (binary) trait, and
4. it has at least one association that **hasn't been fine-mapped yet** — meaning the SNP was
   not fine-mapped in an earlier immune study and is not in an existing immune credible set.

It then **ranks** the studies so the most useful come first: it repeatedly picks the study that
adds the most not-yet-fine-mapped SNPs that no higher-ranked study already covers (ties go to
the larger study). Running the studies in this order covers the most new associations soonest.

The result is `config/1008_study_table.tsv` (currently 158 studies covering 1,046 unique
not-yet-fine-mapped SNPs). Every SNP of a chosen study is kept for fine-mapping, not only the
new ones.

### The table the pipelines read: config/study_table.tsv

Both pipelines read `config/study_table.tsv` and nothing else, so **a study has to be in this
file before it can run**. It has the same first 12 columns as `1008_study_table.tsv`; to add
a study, copy its row across (the extra ranking columns at the end of the 1008 table aren't
needed). The columns are:

| Column | Meaning |
|---|---|
| `STUDY_KEY` | Study identifier from the library (PubMed ID, trait, sample description) |
| `Trait` | Disease or trait name |
| `Ancestry` | `EUR` or `EAS` — picks which 1000 Genomes reference people are used |
| `n` | Total sample size |
| `GWAS_dir_url` | GWAS Catalog folder the summary statistics are downloaded from |
| `gcst_id` | GWAS Catalog accession (e.g. `GCST90476277`) — the ID you list in the configs |
| `lead_snps` | Comma-separated lead SNPs (rsIDs, or `chr:position` when there is no rsID) |
| `pubmed_id` | Publication |
| `pct_not_finemapped` | Fraction of the study's associations not yet fine-mapped |
| `lead_snp_positions` | Comma-separated `chr:position` for each lead SNP, in the same order |
| `study_id` | Short label (`study001`, …) |
| `log_file` | Where the study's log is written (`results/{study}/{study}.log`) |

### Tracking progress

Everything that tracks fine-mapping status lives in `susie_fm_status/`; its `README.md` lists
each file and whether it's current. `susie_fm_status/build_fm_status_table.py` is the one script
that produces the status table. It looks at what every study in `config/1008_study_table.tsv`
has produced so far and writes `susie_fm_status/fm_pipeline_run_status.tsv` (plus a `.csv`
copy), with one row per study.

Both pipelines refresh the table automatically at the end of every real run, whether the run
succeeds or fails (`onsuccess`/`onerror` in `pipeline_munge/Snakefile` and
`pipeline_finemap/Snakefile`). Dry runs and `--no-hooks` skip this, and only the driver
refreshes, never a job pod. To refresh by hand, run it from `FM_2026/`:

```bash
python susie_fm_status/build_fm_status_table.py
```

**Every fine-mapping window gets its own columns.** The script finds every
`results/{study}/checking/{method}/{N}kb_window/` folder on disk, plus the window of a finemap
run in progress. For each, it adds a `{method}_{N}kb_status` and `{method}_{N}kb_detail` column
pair, for example `susieR_300kb_status`. A new window size adds its columns the next time the
table is refreshed, with nothing to edit. Per-window statuses:

| Window status | Meaning |
|---|---|
| `finalized` | Finished at this window; the detail gives how many regions were fine-mapped and excluded |
| `running` | The finemap run in progress is on this window and includes this study |
| `incomplete` | Some outputs at this window, but not finalized |
| `not run` | Fine-mappable, but never run at this window |
| (blank) | The study never reached fine-mapping |

`fm_status` is the headline: the furthest stage reached in **any** window. `windows_finalized`
lists the windows where the study is finalized (e.g. `susieR_300kb;susieR_500kb`). Headline
statuses, from furthest along to least:

| Status | Meaning |
|---|---|
| `finalized` | Fine-mapping finished in at least one window (see the per-window detail columns) |
| `fine-mapping running` / `fine-mapping incomplete` | Fine-mapping is running, or started but didn't finish |
| `ready to fine-map` | Munged and approved for fine-mapping |
| `not fine-mappable` | Munged, but too few SNPs (decision `none`) |
| `munge failed` / `munge did not finish` | The cleaning step errored or stopped partway |
| `failed coverage check` | The file is missing something fine-mapping needs, or has too few SNPs |
| `no sumstats file` | No usable summary statistics file was found on the GWAS Catalog |
| `munge pipeline running`, `downloaded`, `download incomplete`, `started`, `not started` | Earlier stages |

### Fixing problem studies

Some studies fail only because the GWAS Catalog's copy of the file is broken (for example, the
cleaned-up "harmonised" file has empty effect-size columns). You can fix these by hand and let
the pipeline carry on. `pipeline_munge/scripts/prepare_GCST90010715.py` is a worked example: it
downloads the study's original file instead, renames columns to standard names, and writes it
where the pipeline expects it.

The important trick is the order of writing: write `results/{study}/raw/{study}_filename.txt`
**first** and `results/{study}/raw/{study}_sumstats.tsv.gz` **second**. Snakemake re-downloads
a file whenever its input is newer, so writing them the other way round would make the pipeline
download over your fixed file. If the source file is on GRCh37, put `GRCh37` in the name you
write to `_filename.txt` so the munge step knows to convert it.