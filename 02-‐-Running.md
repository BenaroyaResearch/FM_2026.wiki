## Running: run_munge.sh

`run_munge.sh` at the project root launches the munge pipeline detached under `nohup` and
gives you a clean way to stop it. Runs are long — tens of minutes per GWAS download, up to
`munge_timeout_hours` per munge — so they need to survive the terminal closing.

Before launching: run `./setup_renv.sh` once (above), list the GCST IDs you want in
`studies:` in `config/config_munge.yaml`, and make sure each one has a row in
`config/study_table.tsv`.

```bash
./run_munge.sh dryrun             # check the DAG and library discovery, creates no pods
./run_munge.sh start              # launch detached
./run_munge.sh log                # follow the live log
./run_munge.sh status             # alive? last log lines? which k8s jobs?
./run_munge.sh cancel             # graceful stop
```

Results land in `results/{study}/` inside the project directory, and each study's log at
`results/{study}/{study}.log`. The driver's own log goes to `logs/munge_<timestamp>.log`,
with `logs/munge_latest.log` symlinked to the newest.

Extra arguments are passed straight through to snakemake, so anything not covered by the
wrapper still works:

```bash
./run_munge.sh start --rerun-incomplete
./run_munge.sh start --config munge_mem_mb_schedule="[65536, 131072]"
./run_munge.sh dryrun --config ref_lib=/tmp      # skip the library check entirely
```

Environment overrides: `SNAKEMAKE` (binary path), `CONDA_ENV` (env to activate first, see
below), `PROFILE` (default `coder`), `IMAGE` (default: the `container:` key in
`config/config_munge.yaml`).

#### Which snakemake it uses

No activation step is needed: if `snakemake` is not already available, the wrapper activates
`bri-snakemake` itself. It picks an interpreter in this order, and the first hit wins.

| Order | Source | When |
|---|---|---|
| 1 | `SNAKEMAKE` | set — an explicit binary path, no activation happens |
| 2 | `CONDA_ENV` | set — activates exactly that env (a name or a full prefix path) |
| 3 | `snakemake` on `PATH` | you already activated something; the wrapper leaves it alone |
| 4 | `bri-snakemake` | nothing else resolved, so the project's env is activated for you |

Step 3 sits ahead of step 4 deliberately: the default only fires when the run would fail
anyway, so it can never silently swap out an env you chose yourself. If you have a different
env active, that is what runs. Override the default name with `DEFAULT_CONDA_ENV` if the env
is called something else in your setup.

Activating for step 2 or 4 means sourcing conda's shell hook first, because `conda activate`
is a shell function and non-interactive bash never reads `~/.bashrc`. Set `CONDA_EXE` as well
if `conda` is not on `PATH`. A failure to activate is fatal when you named the env yourself,
and only a warning when the wrapper was falling back to the default — in that case the
"snakemake not found" error reports the real problem.

`CONDA_ENV` accepts a full prefix path as well as a name, which is what you need when more
than one conda is installed. A name only resolves if the env is inside the active install's
`envs_dirs`; `conda info --envs` prints such envs with a name and everything else as a bare
path. If yours is listed without a name, pass the path — or bypass conda with `SNAKEMAKE`:

```bash
CONDA_ENV=/home/<you>/miniforge3/envs/bri-snakemake ./run_munge.sh start
SNAKEMAKE=/home/<you>/miniforge3/envs/bri-snakemake/bin/snakemake ./run_munge.sh start
```

Activation is only needed at launch. `start` resolves the binary to an absolute path before
`nohup`ing it, so the detached driver keeps running after you close the terminal or
`conda deactivate`. `status`, `log`, and `cancel` never need the env at all — they work from
the PID file, so you can stop a run from a fresh shell.

#### Username in the environment

Snakemake's run header calls `getpass.getuser()`, which reads `LOGNAME`/`USER`/`LNAME`/
`USERNAME` and only then falls back to `/etc/passwd`. Workspace pods run as an arbitrary uid
with no passwd entry, so if those variables are unset too, the driver dies with
`OSError: No username set in the environment` before building the DAG — and the traceback
points at `getpass`, not at anything in this pipeline.

The wrapper exports `USER`/`LOGNAME` when they are missing, preferring `id -un`, then the
basename of `$HOME`, then `uid-<n>`. The value is only printed in the header, so any stable
string works. Set `USER` yourself if you want a specific name in the logs.

#### Concurrency caps

With a long `studies:` list the pipeline will happily run many studies at once, which is
rarely what you want here: each munge asks for 64 GB, and each download is a multi-GB pull
from the same EBI FTP server.

| Variable | Default | Caps |
|---|---|---|
| `JOBS` | 4 | jobs in flight overall (snakemake `--jobs`) |
| `MAX_JOBS` | 8 | hard ceiling on `JOBS` itself |
| `MAX_DOWNLOADS` | 2 | simultaneous GWAS downloads |
| `MAX_MUNGES` | 2 | simultaneous munges, i.e. 2 x 64 GB |

```bash
MAX_MUNGES=1 ./run_munge.sh start          # one munge at a time
JOBS=8 MAX_DOWNLOADS=4 ./run_munge.sh start
MAX_JOBS=16 JOBS=16 ./run_munge.sh start   # deliberately raise the ceiling
```

`JOBS` above `MAX_JOBS` is clamped with a note rather than silently honoured, and all four
are validated as positive integers before any pods are created. The two per-rule caps exist
because `--jobs` cannot express them; they are enforced by the driver's scheduler through
`--resources`, so they apply on any executor. The effective limit for a rule is the smaller
of its own cap and `JOBS`, and the wrapper says so if you set one above `JOBS`.

#### What the wrapper sets for you

- `--container-image`, read back out of `config/config_munge.yaml`. The Kubernetes executor
  ignores the Snakefile's `container:` directive and needs the image named on the command
  line, so reading the same config key keeps the two from drifting.
- `--default-resources tmpdir=<project>/.tmp`, keeping `check_gwas_coverage`'s full
  decompression of the GWAS on shared storage instead of filling the pod's ephemeral disk.
- Baseline `mem_mb`/`disk_mb` for the small rules. `munge_gwas` is deliberately left alone
  so it uses the escalating schedule declared in the Snakefile — see below.

#### Cancelling

`cancel` sends **SIGINT**, which snakemake traps: it cancels the Kubernetes jobs it
submitted and releases the `.snakemake` lock on the way out. It escalates to SIGTERM then
SIGKILL only if the driver is still alive after 120s, and in that case jobs may be
orphaned. `cancel --force` additionally deletes any leftover `snakejob-*` jobs — opt-in
because the name pattern cannot tell your jobs apart from a concurrent run's.

If a run is killed rather than interrupted, the next `start` may fail on a stale lock.
Clear it with `./run_munge.sh unlock`.

Listing and sweeping Kubernetes jobs needs `kubectl` on PATH; the wrapper says so
explicitly when it is missing rather than silently reporting nothing to clean.

#### munge_gwas memory

`munge_gwas` requests 64 GB on its first attempt and escalates on retry — 64, then 96, then
128 GB — via a `mem_mb` callable keyed to snakemake's `attempt` counter, with `retries: 2`
declared on the rule. Retrying is cheap because `download_gwas` skips a download that is
already on disk, so a retry re-runs only the munge.

Tune the schedule without editing the Snakefile:

```bash
./run_munge.sh start --config munge_mem_mb_schedule="[65536, 131072, 196608]"
```

Two caveats. On Kubernetes `mem_mb` is both the pod's memory request *and* its limit, so an
entry larger than any node's allocatable memory leaves the pod `Pending` indefinitely
rather than failing fast — keep the top entry under what a node can actually satisfy. And
`retries` applies to every failure of the rule, not just OOM kills: the pre-flight checks
fail in seconds so retrying them is cheap, but a run that hits the `munge_timeout_hours`
limit is retried too. Set `retries: 0` on the rule to disable escalation.


## Running: run_finemap.sh

`run_finemap.sh` at the project root starts the fine-mapping pipeline in the background and
gives you simple commands to watch or stop it. It works the same way as `run_munge.sh`, with
two differences: **every job runs on your own machine** (no Kubernetes), and it uses
`config/config_finemap.yaml`.

Before launching: the munge pipeline must have finished for the studies you want (each needs
`results/{study}/munged/{study}_fm_decision.txt`), the study IDs must be listed under
`studies:` in `config/config_finemap.yaml`, and each must have a row in
`config/study_table.tsv`.

```bash
./run_finemap.sh dryrun           # show what would run, without running anything
./run_finemap.sh start            # launch in the background
./run_finemap.sh log              # follow the live log (Ctrl-C stops watching, not the run)
./run_finemap.sh status           # is it still running? last few log lines
./run_finemap.sh cancel           # stop it cleanly
./run_finemap.sh unlock           # clear a stale lock after a crash
```

The driver's own log goes to `logs/finemap_<timestamp>.log`, with `logs/finemap_latest.log`
always pointing at the newest one. Each study also gets its own log at
`results/{study}/{study}.log`. A study is done when
`results/{study}/checking/susieR/{window}/study_finalized.txt` exists (for example
`.../susieR/350kb_window/study_finalized.txt`).

Anything you add after `start` or `dryrun` is passed straight to Snakemake, for example to
run just one study without editing the config:

```bash
./run_finemap.sh start --config 'studies=["GCST90476277"]'
```

#### Concurrency caps

Because everything shares one machine's memory, the wrapper limits how many heavy jobs run at
once. Set these as environment variables in front of the command.

| Variable | Default | Limits |
|---|---|---|
| `JOBS` | 8 | jobs running at once overall |
| `MAX_JOBS` | 16 | hard ceiling on `JOBS` |
| `MAX_SNPLOCS` | 2 | lead-SNP checking jobs, which each load the large dbSNP reference packages |
| `MAX_SUBSET` | 1 | jobs that read a whole study's sumstats into memory (up to ~10 GB each) |

```bash
JOBS=4 ./run_finemap.sh start
```

`JOBS=4 MAX_SNPLOCS=1 MAX_SUBSET=1` keeps fine-mapping to roughly 20 GB of memory in use, which
leaves room for other work in the same workspace.

**Reading memory use.** The workspace's memory counter (`/sys/fs/cgroup/memory.current`, and the
percentage most monitors show) includes the kernel's file cache. A run reads large sumstats and
panel files, so that number can sit at 70% or more while programs are using only a few GB. The
kernel hands cache back as soon as anything needs the memory. To see what's really in use, check
the `anon` line instead:

```bash
awk '$1=="anon"{printf "%.1f GB in use\n", $2/1e9}' /sys/fs/cgroup/memory.stat
```

`SNAKEMAKE`, `CONDA_ENV` and `DEFAULT_CONDA_ENV` work exactly as described for
`run_munge.sh`.

#### Running a different window or settings without editing the config

To fine-map with a different `locus_window_bp` (or other setting) while leaving
`config/config_finemap.yaml` alone, put the overrides in a small YAML file and pass it after the
main config:

```yaml
# logs/finemap_300kb_120.yaml
locus_window_bp: 300000
studies:
  - GCST90476277
  - ...
```

```bash
JOBS=4 MAX_SNPLOCS=1 MAX_SUBSET=1 ./run_finemap.sh dryrun \
  --configfile ../config/config_finemap.yaml ../logs/finemap_300kb_120.yaml \
  --rerun-triggers mtime
```

Then run the same command with `start` in place of `dryrun`.

- **Paths are relative to `pipeline_finemap/`**, because the wrapper starts Snakemake from
  there; hence the `../`.
- **List both config files.** A second `--configfile` replaces the wrapper's own, so leaving out
  the main config would drop its settings.
- **`--rerun-triggers mtime` protects earlier results.** The window-specific outputs go into
  their own `{N}kb_window` folders, but a few files are shared by every window, such as
  `results/{study}/associations/{study}_lead_snps.tsv`. Without this flag, any edit to a script
  or setting since the last run can make Snakemake rebuild those shared files, and so change what
  earlier windows' results were built from.
- **Check the dry run before starting.** Every planned output path should contain the new
  window's folder, and `get_associations` should be scheduled only for studies that don't yet
  have a `lead_snps.tsv`.

The 300 kb results in `results/` are from such a run (2026-10-24, 120 studies, 30x dedup panel).
Earlier 300 kb test results from September, made on the wrong panels, were moved to
`archive/300kb_window_sep2026/` before that run so they couldn't mix with it.


## Running a batch from start to finish

1. **Pick the studies.** Find their GCST IDs (for example from `config/1008_study_table.tsv`,
   see [Choosing studies](#choosing-studies-the-study-table)).
2. **Make sure each study has a row in `config/study_table.tsv`.** Both pipelines only read
   this file; an ID that isn't in it is silently skipped.
3. **List the IDs** under `studies:` in `config/config_munge.yaml`.
4. **Munge:** `./run_munge.sh dryrun`, then `./run_munge.sh start`. Watch it with
   `./run_munge.sh log`. This is the slow part (downloads and memory-heavy cleaning).
5. **Check what passed.** Each study now has `results/{study}/munged/{study}_fm_decision.txt`
   (or a reason in its log for why not). Studies marked `none` are skipped by fine-mapping.
6. **List the same IDs** under `studies:` in `config/config_finemap.yaml`.
7. **Fine-map:** `./run_finemap.sh dryrun`, then `./run_finemap.sh start`.
8. **Read the results.** Start with each study's final report
   (`results/{study}/checking/susieR/{window}/{study}_final_report.txt`) — see
   [Final files, explained](#final-files-explained).

To see where every study stands, open `susie_fm_status/fm_pipeline_run_status.tsv` (or the
`.csv`). Steps 4 and 7 each refresh it automatically when the run ends; to refresh it at any
other time, run `python susie_fm_status/build_fm_status_table.py`. See
[Tracking progress](#tracking-progress).