# 234 — Archive upfront candidates in parallel

Status: blocked
Ticket: poo#195560 (follow-up to PR #7779)

## Context

Today the upfront archiving phase copies one job at a time inside a single Minion job.
Measured on OSD 2026-12-01: 284 copies of about 4.5 MB and 31 files took 1.4 s each,
442 s of the 1790 s budget. Candidates without results cost 0.85 s each and consumed the
remaining 1347 s, so per-copy time is not the current bottleneck. This plan only becomes
worthwhile once the candidate work is fixed by plan 233 and copies dominate the run.

Copying runs between `/var/lib/openqa/testresults` (`/dev/vdd`) and
`/var/lib/openqa/archive` (`/dev/vde`), so parallel copies compete for different devices
only up to the page cache; the host has 32 cores.

A `fork` inside the Minion job cannot reuse the parent's database handle. `archive()`
currently mixes filesystem copy, database flag and source removal, so the copy has to be
separated before it can run in a child.

## Blocked

- Condition: after plan 233 and a nightly run on OSD, copy time exceeds 50 % of the
  archiving budget. Recorded 2026-12-01, the run spent 442 s of 1790 s on copies.
- Read-only verification:
  `xzcat /var/log/openqa_gru.*.xz | grep "Archiving important job" | wc -l` together with
  the `archived_jobs`, `archive_bytes` and `archiving_stopped` notes of the last
  `limit_results_and_logs` job on https://openqa.suse.de/minion/jobs.
- Re-check after 233 is deployed; delete this section only with the measured result and
  date recorded here.

## Design

1. Split `Jobs::archive` into a fork-safe copy step (`copy_results_to_archive`: paths in,
   `.partial.<pid>` directory out), a publish step (rename into place) and the database
   update (`archived => 1`), matching the crash-safe layout from PR #8150.
2. Run up to `archive_concurrency` copies through `Mojo::IOLoop::Subprocess`; the parent
   performs the rename and the database update, so the child never touches the schema.
3. Check the results and archive thresholds between completed copies, not once per
   candidate, and keep the per-job `process_job_results_for_<id>` guard in the parent.
4. New setting `archive_concurrency` in `[archiving]`, default 1, validated like the other
   archiving settings.

## Atomic Tasks

### T1 — Split copy, publish and flag

- **Files**: `lib/OpenQA/Schema/Result/Jobs.pm`, `t/10-jobs-results.t`
- **Objective**: extract the copy step so it can run in a child process without a database
  handle; keep `archive()` behaviour unchanged for existing callers.
- **Test**: existing archiving tests keep passing; new test for a failing copy leaving no
  partial directory.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/10-jobs-results.t`
- **Commit**: `refactor(archiving): Separate copying results from publishing the archive`

### T2 — Run copies concurrently

- **Files**: `lib/OpenQA/Task/Job/Limit.pm`, `lib/OpenQA/Setup.pm`, `etc/openqa/openqa.ini`,
  `t/14-grutasks.t`, `t/42-df-based-cleanup.t`
- **Objective**: add `archive_concurrency` with default 1; run copies through
  `Mojo::IOLoop::Subprocess`, publish and flag in the parent, aggregate `archive_bytes`.
- **Test**: subtest archiving three candidates with `archive_concurrency = 3`, asserting
  all three are archived and no child writes the database.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS="t/14-grutasks.t t/42-df-based-cleanup.t"`
- **Commit**: `feat(archiving): Archive upfront candidates concurrently`

### T3 — Document the setting

- **Files**: `docs/UsersGuide.md`
- **Objective**: describe `archive_concurrency`, its default and the effect on cleanup
  duration.
- **Verification**: `make test-markdown`
- **Commit**: `docs(archiving): Document archive_concurrency`

## Gates

- `make tidy`
- `make test-checkstyle`
- `make test-gitlint`
- `COVERAGE=1 make test-unit-and-integration TESTS="t/10-jobs-results.t t/14-grutasks.t t/42-df-based-cleanup.t"`
- `make check-line-coverage`

## Session starter

```sh
cd ~/local/os-autoinst/openQA
git status
git worktree add ../oqa-234-parallel-archiving -b feature/234_poo195560_parallel_archiving origin/master
cd ../oqa-234-parallel-archiving
make tidy && make test-checkstyle
```

## Approvals

- Decision: none recorded; the gate above must be evaluated first.
- Approver: -
- Date: -
