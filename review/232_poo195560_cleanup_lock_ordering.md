# 232 — Start the results cleanup on time despite the archiving backlog

Status: review — PR open https://github.com/os-autoinst/openQA/pull/8188, awaiting review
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
   and running ones finish without successors. Queue priority is not part of the fix: the
   cleanup job was executed 512 times, so it lost the lock race, not the queue race. The
   cleanup is already enqueued with `priority => 5` and the archive jobs it spawns with
   `priority => -20`, and Minion dequeues by `priority DESC, id`.
2. Replace the immediate one-minute retry for `process_job_results_task` with a bounded
   in-process wait (60 attempts, 5 s apart, i.e. 5 minutes), because a Minion `retry`
   releases the lock and would let the archive jobs queue up again. Once announced, the
   drain needs the slowest of at most five running archive jobs to finish; at roughly
   37 s per job on OSD the tail reaches minutes, so one minute is too short. The cap is
   mandatory: a crashed archive job leaves a lock row valid for `ONE_DAY`.
3. Keep the existing `retry` as the fallback after the bounded wait, and note the waited
   time on the job for diagnosis.

Attempts, interval and the cap stay constants; no new config, and `cleanup.concurrent`
keeps its current meaning (cleanup versus cleanup), unaffected by this wait. The wait
uses a plain `sleep`, which a signal interrupts so `SignalGuard` still retries and exits
on a service stop.

Sketch (`lib/OpenQA/Task/Job/Limit.pm`):

```perl
my $limit_results_and_logs_guard = $app->minion->guard('limit_results_and_logs_task', ONE_DAY)
  or return $job->finish('Previous limit_results_and_logs job is still active');
my ($process_job_results_guard, $archiving_wait) = _acquire_process_guard($app);
$job->note(archiving_wait_seconds => $archiving_wait) if $archiving_wait;
return $job->retry({delay => ONE_MINUTE}) unless $process_job_results_guard;
```

`_acquire_process_guard` is a small helper taking `attempts`/`interval` so tests exercise
the lock semantics with `interval => 0` and the reordering with a mock, instead of
sleeping for real.

## Atomic Tasks

### T1 — Reorder the locks and wait for running archiving jobs

- **Files**: `lib/OpenQA/Task/Job/Limit.pm`, `t/14-grutasks.t`
- **Objective**: take `limit_results_and_logs_task` first; add `_acquire_process_guard`
  with 60 attempts 5 s apart; keep `retry` as fallback.
- **Test**: two layers in `t/14-grutasks.t`. A real-guard test holds
  `process_job_results_task` with `{limit => 5}` and calls the helper with
  `interval => 0` (returns nothing while held, returns a guard after release). A mocked
  helper asserts the reordering: with the archive lock announced first the cleanup runs
  the archiving phase, and with the helper returning nothing the job retries.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/14-grutasks.t`
- **Commit**: `fix(cleanup): Let results cleanup wait for archiving instead of starving`

### T2 — Note and log the wait for archiving

- **Files**: `lib/OpenQA/Task/Job/Limit.pm`, `t/14-grutasks.t`
- **Objective**: note `archiving_wait_seconds` once when the wait ended (also on the
  fallback path) and log a debug line when the wait exceeded one interval, so the next
  OSD run shows whether the wait still happens.
- **Test**: assert the note in the subtests from T1.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/14-grutasks.t`
- **Commit**: `feat(cleanup): Note how long the cleanup waited for archiving`

## Gates

- `make tidy`
- `make test-checkstyle`
- `make test-gitlint`
- `COVERAGE=1 make test-unit-and-integration TESTS="t/14-grutasks.t t/42-df-based-cleanup.t"`
- `make check-line-coverage`

## Implementation

- Branch `feature/232_poo195560_cleanup_lock_ordering`, commits `a07784489`
  (T1), `f0c79b1f7` (T2), PR https://github.com/os-autoinst/openQA/pull/8188.
- Pre-push review ran twice on `okurz/deepseek-reviewer`; the first round's
  should-fix (wait invisible at default verbosity) and nits (test seam comment,
  gate comment, `PROCESS_LOCK_INTERVAL_SECONDS` naming, zero-path assertions)
  are applied, the second round's remaining should-fix (test asserted a log line
  while the app log was pinned to debug) is applied too.
- Verified: `make tidy`, `make test-checkstyle`, `make test-gitlint`,
  `COVERAGE=1 make test-unit-and-integration TESTS=t/14-grutasks.t` (43 tests,
  no unhandled output), `TESTS=t/42-df-based-cleanup.t` (22 tests).
- Test caveat: `make check-line-coverage` scans the whole coverage database, so
  a single-test-file run reports unrelated uncovered lines; the new lines in
  `Limit.pm` are covered by the new subtest.

## Blocked

Awaiting PR review and merge approval on
https://github.com/os-autoinst/openQA/pull/8188 (recorded 2026-12-01).
Verification: `gh pr view 8188 --repo os-autoinst/openQA --json state,mergeStateStatus,reviewDecision`.

## Post-deploy verification

After the next nightly OSD run, the `limit_results_and_logs` Minion job starts at about
00:00 instead of 08:49, and its notes carry no `archiving_wait_seconds` or only a small
value. Record both on poo#195560 before closing the ticket.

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
