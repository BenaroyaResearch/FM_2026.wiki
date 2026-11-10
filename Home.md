# FM_2026: automated GWAS fine-mapping with SuSiE

## Purpose

A genome-wide association study (GWAS) finds regions of the genome linked to a disease, but each
region usually holds dozens to thousands of SNPs that are inherited together (they are in
"linkage disequilibrium", or LD). The GWAS can tell you a region matters; it cannot tell you
which SNP in that region is actually responsible. **Fine-mapping** answers that question
statistically. For every SNP in a region it estimates the probability that the SNP is causal
(its **PIP**), and it groups the most likely candidates into **credible sets** — small lists of
SNPs that together very probably contain a causal variant. To do this it needs two things: the
GWAS results for the region, and a picture of how the SNPs in that region are correlated, which
we take from a reference population (the 1000 Genomes Project).

Doing this by hand for one study is tedious; doing it for hundreds is not realistic. Every
study in the GWAS Catalog is formatted a little differently, some are on an older genome build,
some are missing columns fine-mapping needs, the files are several gigabytes each, and every
study has tens of regions that each need their own reference data, alignment and checks. This
repository automates all of it. You give it a list of study IDs; it downloads each study,
checks whether it is usable, cleans it into one standard format, fine-maps every lead SNP,
runs quality checks, compares the answers to the published fine-mapping in Open Targets, and
writes a plain-text report saying what was fine-mapped and, for anything that was not, why.

The work is split into two pipelines that run one after the other, each started with a single
command:

```
study list  ──►  munge pipeline (run_munge.sh)  ──►  fine-mapping pipeline (run_finemap.sh)  ──►  results/{study}/
                 download, check, clean             per-region LD, SuSiE, QC, Open Targets
```

- **Munge pipeline** (`pipeline_munge/`): downloads each study's summary statistics, checks
  they contain the data required for fine-mapping, converts them to a standard format on genome build
  GRCh38, and consults parameters to decide if the study can be fine-mapped.
- **Fine-mapping pipeline** (`pipeline_finemap/`): for every lead SNP, subsets a window of
  the genome, builds the matching LD matrix from 1000 Genomes, fine-maps it with SuSiE, checks the
  result, and compares it with Open Targets (if possible).
- **What you get per study:** a SNP-level results table, a human-readable final report, QC
  summaries for every region, Open Targets comparison tables and plots, and a log of every
  step.