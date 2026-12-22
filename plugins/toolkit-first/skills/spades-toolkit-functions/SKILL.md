---
name: spades-toolkit-functions
description: Which existing SpaDES toolkit function does a job - run many simulations, resume, collect results, measure memory or time, save objects, name output folders, plot, download, cache. Use BEFORE writing any new R function, script, shell script, loop, launcher, queue, wrapper, logger, cache or plot code in a SpaDES project. Also lists where our practice differs from PredictiveEcology's shared skills.
---

# Which toolkit function does this job?

Look here, then confirm in the current code (`args()`, help page, or the `development` branch): this list
goes out of date. If nothing fits, say in the commit or pull request what you checked.

| Job | Use | Watch for |
|---|---|---|
| Run many simulations | `SpaDES.project::experiment(df, run = "global.R", backend = )` | See "Newer than the shared skill" below |
| Seeds, replicates, before/after comparisons | skill `spades-experiments` | |
| Launch, stop, restart, install while runs are live | skill `spades-running-projects` | |
| Collect results | `SpaDES.project::experimentResults()` | Returns the last value of `run` for each row |
| Watch a queue | `queueRead()`, `experimentMonitor(ef, stats = TRUE)` | Memory is shown live, not recorded |
| Peak memory | `options(spades.memoryUseInterval = 10)` before the run, then `SpaDES.core::memoryUse(sim)` | Needs future and future.callr. Off by default. The R process only: not ws3's Python workers |
| Run time by event | `SpaDES.core::elapsedTime(sim)` | |
| Save objects | the `outputs` argument of `simInit()`; `saveSimList()` for the whole simList | Not `saveRDS()` of terra objects |
| Output folder names | `SpaDES.project::pathBuild()` | |
| Figures of one run | `SpaDES.core::Plots()` in the module, behind `.plots` | Default it to `NA` |
| Download and prepare data | `reproducible::prepInputs()` | |
| Reuse a slow result | `reproducible::Cache()` | Not for stochastic events |

## Newer than the shared skill

`spades-experiments` describes SpaDES.project before 2026-12-18. From development 1.2.0.9072 (89ef6a1):

- `experiment()` is the one entry point; `backend` is `"sequential"`, `"parallel"`, `"tmux"`, `"slurm"` or `"future"`.
- The old `experimentFuture()` is now `experimentParallel()`. `experimentFuture()` now uses your `future::plan()`.
- Only `"tmux"` starts a fresh R session for each run. The others reuse one session per worker, so memory peaks,
  options and `.libPaths()` carry over between runs (tested 2026-12-22).
- Stopping a `"parallel"` launcher does not stop its workers; use `killExperimentFuture()` (tested).
- `"tmux"` runs can drift to the wrong package library until SpaDES.project pull request 274 is merged (tested).
  If the library it falls back to has a SpaDES.project older than `experiment()`, the run is `DONE` with no result saved:
  compare `experimentResults()` with the number of `DONE` rows.
  Idle tmux workers stay at their prompt: end their tmux server when the queue is done.
- **One folder per queue.** Launches from the same folder share a hidden settings file (`.tmux_dots.rds`,
  `.future_dots.rds`, `.sbatch_dots.rds`), so a second experiment sends the first one's later results to its own
  results folder, overwriting them (seen with tmux; Slurm jobs that start later too). Fix: AllenLarocque/SpaDES.project,
  branch `upstream/settings-file-per-queue`. Give each its own `queue_path` folder.
- Release 1.3.0 (`main`) does not have this, although its number is higher. Pin the commit.

## On a Slurm cluster (DRAC and others)

Read from the code and a `dry_run`; not yet run on a cluster.

- `experiment(..., backend = "slurm", sbatch_opts = list(account = , time = , mem = , cpus_per_task = ))`. It submits
  and returns, so tmux is not needed. `dry_run = TRUE` writes the job scripts without submitting.
- `n_workers` is the number of Slurm jobs. Each takes rows until none are left, in one R session, and is killed at its
  `time` limit; launch again on the same queue to pick up the interrupted row. For one row per job, give every row its
  own `.group` and set `n_workers = 1` (one job per group).
- Different sizes in one queue: a `.group` column plus `sbatch_opts` per group. See `?experimentGroups`.
- The job scripts load no modules: load R and the spatial libraries in the shell you launch from.
- Workers do not install packages. Install, and download inputs, before launching: many compute nodes have no internet.
- Queue, library, inputs and outputs must be on storage every node can see.

## Where we differ from PredictiveEcology's shared skills

Our rule wins in our projects. Never edit the shared copies here: add a row instead.

| Topic | Shared | Ours | Status |
|---|---|---|---|
| (none yet) | | | offer upstream / disagree / ours only |

## Where the shared copies come from

Unmerged drafts by Eliot McIntire, copied unchanged from github.com/PredictiveEcology/AI on 2026-12-22 to try them:
`spades-experiments` (pull request 1, commit 57d72e8) and `spades-running-projects` (pull request 6, commit 516d662).
Delete the copies when they arrive through the PredictiveEcology plugins.
