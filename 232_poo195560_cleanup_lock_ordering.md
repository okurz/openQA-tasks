# 232 — Start the results cleanup on time despite the archiving backlog

Status: planned
Ticket: poo#195560 (follow-up to PR #7779)

## Context

`_limit` in `lib/OpenQA/Task/Job/Limit.pm` acquires two global Minion locks in this order:

1. `process_job_results_task` with the default limit of 1, which requires zero holders
2. `limit_results_and_logs_task`

`OpenQA::Task::Job::ArchiveResults::_archive_results` takes the same
`process_job_results_task` lock with `{limit => 5}`, so any running `archive_job_results`
job blocks the cleanup. OSD runs `openqa gru -m production run --reset-locks --jobs 4
--spare 2 --spare-min-priority 10`, i.e. four workers that are almost always busy with
the archive backlog (9389 `archive_job_results` task runs in the 2026-12-01 gru log alone).

Observed on OSD 2026-12-01: `openqa-enqueue-result-cleanup.timer` enqueued job 25850540 at
00:00:16, the job retried 512 times at one-minute intervals and only started the upfront
archiving phase at 08:49:00. The cleanup therefore runs eight hours later than scheduled
every night, and the 30-minute archiving budget is spent at 09:00 instead of 00:00.

The reverse dependency already exists: `ArchiveResults` retries while
`limit_results_and_logs_task` is held. The cleanup only needs to announce itself first so
that the holders drain instead of continuously renewing.

## Design

1. Acquire `limit_results_and_logs_task` first, so new `archive_job_results` jobs back off
   and running ones finish without successors.
2. Replace the immediate one-minute retry for `process_job_results_task` with a bounded
   in-process wait (12 attempts, 5 s apart), because a Minion `retry` releases the limit
   lock and would let the archive jobs queue up again.
3. Keep the existing `retry` as the fallback after the bounded wait, and note the waited
   time on the job for diagnosis.

Sketch (`lib/OpenQA/Task/Job/Limit.pm`):

```perl
my $limit_results_and_logs_guard = $app->minion->guard('limit_results_and_logs_task', ONE_DAY)
  or return $job->finish('Previous limit_results_and_logs job is still active');
my $process_job_results_guard
  = _acquire_process_guard($app, attempts => 12, interval => 5)
  or return $job->retry({delay => ONE_MINUTE});
```

`_acquire_process_guard` is a small helper so tests can mock the interval instead of
sleeping.

## Atomic Tasks

### T1 — Reorder the locks and wait for running archiving jobs

- **Files**: `lib/OpenQA/Task/Job/Limit.pm`, `t/14-grutasks.t`
- **Objective**: take `limit_results_and_logs_task` first; add `_acquire_process_guard`
  with bounded attempts; keep `retry` as fallback.
- **Test**: new subtest in `t/14-grutasks.t` that holds `process_job_results_task` with
  `{limit => 5}` and releases it after one interval; assert the cleanup job finishes the
  archiving phase instead of staying inactive. A second case keeps the lock and asserts
  the job retries.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/14-grutasks.t`
- **Commit**: `fix(cleanup): Let results cleanup wait for archiving instead of starving`

### T2 — Note and log the wait for archiving

- **Files**: `lib/OpenQA/Task/Job/Limit.pm`, `t/14-grutasks.t`
- **Objective**: note `archiving_wait_seconds` on the job and log a debug line when the
  wait exceeded one interval, so the next OSD run shows whether the wait still happens.
- **Test**: assert the note in the subtest from T1.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/14-grutasks.t`
- **Commit**: `feat(cleanup): Note how long the cleanup waited for archiving`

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
git worktree add ../oqa-232-cleanup-lock -b feature/232_poo195560_cleanup_lock_ordering origin/master
cd ../oqa-232-cleanup-lock
make tidy && make test-checkstyle
```

## Approvals

- Decision: none recorded; do not start before okurz approves.
- Approver: -
- Date: -
