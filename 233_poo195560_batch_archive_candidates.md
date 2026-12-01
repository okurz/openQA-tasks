# 233 — Skip archiving candidates whose results are already gone

Status: planned
Ticket: poo#195560 (follow-up to PR #7779)

## Context

`_archive_important_jobs_upfront` in `lib/OpenQA/Task/Job/Limit.pm` picks one candidate at
a time with a query whose `important` conditions expand to two large `IN` lists built from
every job group's important builds. `Jobs::archive` then returns early and only sets
`archived => 1` when the result directory no longer exists.

Measurements from the OSD run on 2026-12-01 (job 25850540, `openqa_gru.1.xz`):

- 1804 candidates, 1790 s, stopped on the time budget.
- 1520 candidates had no result dir: 0.85 s each, 1347 s in total, 75 % of the budget.
- 284 candidates had results: 1.4 s each (median 1.32 s), 442 s, 564 MB moved.
- The 0.85 s per no-op stays constant over the run (0.79 s to 0.95 s per 400 iterations),
  so it is the per-candidate query cost, not a growing `NOT IN (@skipped_ids)` list.

`Jobs::delete_results` sets `result_size => 0` (`lib/OpenQA/Schema/Result/Jobs.pm`),
`delete_logs` and `delete_videos` decrement it. A candidate whose results were deleted by
an earlier space-aware cleanup therefore has `result_size = 0` and cannot be archived
retroactively.

## Design

1. Select candidates in batches (e.g. 200 rows per query) instead of once per candidate.
2. Exclude rows with `result_size = 0` from the batch query, after confirming the column
   is populated for the affected rows.
3. Count the examined, skipped and moved candidates in the job notes together with the
   archived byte count, so the next runs are diagnosable.

The per-job guard `process_job_results_for_<id>` and the `@skipped_ids` handling stay as
they are.

## Atomic Tasks

### T1 — Note candidate counters and moved bytes

- **Files**: `lib/OpenQA/Task/Job/Limit.pm`, `t/14-grutasks.t`
- **Objective**: note `candidates_examined`, `candidates_without_results` and
  `archive_bytes` (sum of copied sizes) in addition to `archived_jobs` and
  `archiving_stopped`.
- **Test**: extend the upfront-archiving subtest in `t/14-grutasks.t` to assert the notes.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/14-grutasks.t`
- **Commit**: `feat(archiving): Note candidate counters and archived bytes`

### T2 — Confirm result_size is usable as a "results present" marker

- **Files**: `t/42-df-based-cleanup.t`, `docs/UsersGuide.md`
- **Objective**: assert in the cleanup tests that `delete_results` leaves `result_size = 0`,
  and document the OSD check for how many important candidates have
  `result_size IS NULL OR result_size = 0`.
- **Read-only check on OSD** (as `geekotest`, no writes):
  `sudo -u geekotest psql -d openqa -c "select count(*) filter (where result_size is null) as null_size, count(*) filter (where result_size = 0) as zero_size, count(*) from jobs where not archived and state in ('done','cancelled','incomplete','obsoleted')"`
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/42-df-based-cleanup.t`
- **Commit**: `test(cleanup): Cover result_size after result deletion`

### T3 — Fetch candidates in batches

- **Files**: `lib/OpenQA/Task/Job/Limit.pm`, `t/14-grutasks.t`
- **Objective**: replace the per-iteration `rows => 1` query with a batch of 200
  candidates, refilled when exhausted; keep the ordering by id and the guard/skip logic.
- **Test**: subtest with more than one batch of candidates, asserting all are archived and
  the query count does not grow linearly.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/14-grutasks.t`
- **Commit**: `perf(archiving): Select upfront archiving candidates in batches`

### T4 — Exclude candidates without results

- **Files**: `lib/OpenQA/Task/Job/Limit.pm`, `t/14-grutasks.t`
- **Objective**: add the `result_size` filter to the batch query, keeping rows with
  `result_size IS NULL` only if T2 shows they can still have results.
- **Test**: candidates with `result_size = 0` are skipped without an `Archiving important
job` log line and are flagged `archived => 1` when their directory is gone.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/14-grutasks.t`
- **Commit**: `perf(archiving): Skip upfront archiving candidates without results`

## Gates

- `make tidy`
- `make test-checkstyle`
- `make test-gitlint`
- `COVERAGE=1 make test-unit-and-integration TESTS="t/14-grutasks.t t/42-df-based-cleanup.t"`
- `make check-line-coverage`

## Session starter

```sh
cd ~/local/os-autoinst/openQA
git status
git worktree add ../oqa-233-archive-candidates -b feature/233_poo195560_batch_archive_candidates origin/master
cd ../oqa-233-archive-candidates
make tidy && make test-checkstyle
```

## Approvals

- Decision: none recorded; do not start before okurz approves.
- Approver: -
- Date: -
