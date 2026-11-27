# 154 oqa1: Optimize Results Cleanup Performance

Context: openQA results and logs cleanup runtime optimization on https://openqa.suse.de/
Ticket: poo#210630 (oqa1)
Branch: `feature/154_oqa1_poo210630_optimize_results_cleanup` (rebased onto
`origin/master` at `789af64c4`, rebased 2026-11-27), worktree `~/local/os-autoinst/oqa-154-cleanup`,
PR https://github.com/os-autoinst/openQA/pull/8147
Numbering: Prefix `154`; builds on investigation in poo#210483 and poo#197483.

---

## Status (2026-11-20)

Plan Tasks 1–5 are implemented. The commit hashes and the measured numbers are
below; the three v1 commits were renamed on 2026-11-20 without changing the tree
(`git diff` against `backup/154-msgs-20261120` is empty). The hashes in the
`Gates` table still refer to `backup/154-msgs-squashed`; the branch head uses the
current ones.

| Plan item from v1                                                      | Commit      | State                   |
| :--------------------------------------------------------------------- | :---------- | :---------------------- |
| T1 filter already-deleted results + early return in `delete_results`   | `20a53c0f6` | done                    |
| T1 tests (also API semantics, review S2)                               | `20a53c0f6` | done                    |
| T2 fast screenshot-link guard                                          | `aabc29dad` | done                    |
| T3 skip redundant `UPDATE jobs` (+ review S1 `delete_logs` accounting) | `aabc29dad` | done, benefit was nil |
| Review extra: `result_size` filter in df-based emergency cleanup       | `7f84e2ae7` | done                    |
| Task 4 `dry_run` argument plus stats note                              | `80b8d00c5` | done                    |
| Task 5 validation procedure in `docs/Contributing.md`                  | `c42ba5a6b` | done                    |
| Task 5 run against a restored dump                                     | —           | done, see below         |
| T4 fast directory removal                                              | —           | shelved, 0.3% gain     |
| T5 bulk/batched DB operations                                          | —           | deferred               |
| T6 parallelize group cleanup                                           | —           | deferred, own rollout  |
| T7 user-facing docs                                                    | —           | open, see Task 9       |

Notable correction to v1: `t/01-jobs.t` does not exist; the tests live in
`t/10-jobs-results.t`. v1 also listed the df-based `result_size` filter only as
a reviewer nit; it became its own commit.

**Correction applied (2026-11-20):** the premise behind T3, "one no-op
`UPDATE jobs` per already-cleaned job per run", does not hold. DBIx::Class only
issues an `UPDATE` when a value actually changes, so `delete_results` never
produced those dead row versions. The guard is kept (it makes the intent
explicit) and the message of `09d4cba03` was amended accordingly on 2026-11-20
while rebasing; the anti-join guard from the same commit is the real win and is
measured.

### Rebase onto master (2026-11-27)

PR #8147 sat `CONFLICTING`/`DIRTY` for seven days against 48 newer master
commits and was rebased from branch base `0362803c0` onto `789af64c4`. Hashes:
`7a33528e1`→`20a53c0f6`, `09d4cba03`→`aabc29dad`, `b666a5c13`→`7f84e2ae7`,
`0eff38171`→`80b8d00c5`, `12fd68b81`→`c42ba5a6b`; messages unchanged, backup at
`backup/154-pre-rebase-20261127`.

Two upstream changes touched the same code:

- PR #8146 (`295f34894`, plan 121) added the `unless $dry` guards to
  `delete_results`; the rebase keeps this branch's guards and only inherits
  upstream's `screenshot_links->delete unless $dry` line.
- PR #7779 (`1dbabc4a2`, plan 114) restructured `_limit` with upfront archiving
  and the `cleanup-status.json` round robin. Merged cleanly; the dry-run
  wiring (threshold bypass, `archive_job_results` skip, no cache write,
  screenshot cleanup skip, `dry_run_stats` note) still holds.

Diff of the 5 commits before and after the rebase is identical apart from the
merged upstream guard and one added blank line. Commit 4's gate was re-run on
the rebased tree: `make tidy` (no changes), `make test-checkstyle` pass, the
five test files pass twice under `COVERAGE=1` (105 tests), zero uncovered lines
among the 85 changed `lib` lines via `cover_db/codecov.json`,
`make test-gitlint` pass. `make check-line-coverage` is not usable for a
subset run (it reports the whole repository's untested lines), same note as
plan 161. All other CI checks pass; `webui-docker-compose` fails inside its
`zypper in` step (`crypto-policies-scripts` 2.1 vs base `crypto-policies` 3.1,
reproducible on two reruns and independent of this diff), so the PR needs a
`devel:openQA:Leap:16.1` republish before that check can go green. Resulting PR
state: `MERGEABLE`/`BLOCKED`, i.e. the missing human approval plus that
unrelated repo drift.

**Open defect found by the rebase, deliberately not fixed here:** upstream's
new `_archive_important_jobs_upfront(...)` in `_limit` still runs during a
dry run, so a `[{dry_run => 1}]` job can move results into the archive for real.
The rebase-replayed dry run wiring guards every other write. This is a separate
change on top of master, to be done in its own PR after #8147 lands; the current
tests pass because no important job qualifies in the dry-run fixture.

---

## Problem Statement

The `limit_results_and_logs` Minion task on OSD takes ~24–25.5 hours per run
(observed: 1d00h02m, 1d00h06m, 1d01h28m). Profiling worker PID 2831356 and
PostgreSQL backend 2831358 during job 25565101 identified:

1. **Phantom job loop**: `find_jobs_with_expired_results` selected every job
   past `keep_results_in_days`, including jobs already cleaned, so ~85% of the
   daily candidates were re-processed forever. `find_jobs_with_expired_logs`
   already filtered on `logs_present`.
2. **Parallel-query penalty**: the exclusive-screenshot anti-join on
   `screenshot_links` (438M rows, 38 GB) spawns 2 parallel workers and costs
   ~42 ms even when the job has no links at all.
3. **Redundant writes**: one no-op `UPDATE jobs` per already-cleaned job per
   run, i.e. ~1.19M dead row versions per day on a 13 GB table.
4. **Per-inode filesystem work**: `list_tree` plus `stat`/`unlink` per file
   before `remove_tree`, for every job that still has a directory.
5. **Serial architecture**: 578 groups processed on one gru worker while
   `gru --jobs 4` is available.

---

## Measured evidence (OSD, 2026-11-19, read-only)

| Metric                                                   | Value                                      |
| :------------------------------------------------------- | :----------------------------------------- |
| Jobs past `keep_results_in_days` (groups with retention) | 1,389,032                                  |
| … with `result_size = 0` (already cleaned)               | 1,187,818 (85.5%)                          |
| … with `result_size > 0` (still hold results)            | 148,448                                    |
| … with `result_size IS NULL`                             | 52,766                                     |
| Candidates under the new predicate                       | 201,214 (14.5%)                            |
| Exclusive-usage anti-join, zero-link job                 | 42.4 ms exec (4.65 ms planning, 2 workers) |
| Indexed `SELECT 1 … LIMIT 1` link check                  | 0.098 ms (index-only scan, 7 buffers)      |
| Derived: 1.188M × 42.4 ms                                | ≈ 14 h of the ~25 h runtime                |
| `screenshot_links` / `screenshots` / `jobs` size         | 438M rows/38G, 169M/34G, 6.4M/13G          |
| `result_size = 0`, `logs_present = false`, links left    | 312 jobs                                   |

Caveats: the per-job timings are single-row microbenchmarks; the candidate
counts ignore important-build and linked-job exceptions; the 14 h figure is an
upper bound for the screenshot query alone, not an end-to-end measurement.

---

## Task 5 validation (2026-11-20, local restore of the 2026-11-19 dump)

Setup: `~/Downloads/2026-11-19.dump` (custom format, 15.3 GB, PostgreSQL 18.6)
restored into a throwaway local cluster (port 5499, `/home/okurz/local/pg`).
Only the schema plus `jobs` (6,391,283 rows), `job_groups` (578),
`job_group_parents` (29), `comments` (678,321), `users` (642) and
`dbix_class_deploymenthandler_versions` were imported. `screenshots` (34 GB) and
`screenshot_links` (38 GB) were skipped because the first restore attempt
stalled the workstation for 14 minutes on their index builds and because the
per-link cost is already measured on OSD.

### Candidate sets (all 579 group scopes, side by side)

| Metric                                          | old (`1f7748a4d`) | new (branch) | change |
| :---------------------------------------------- | :---------------- | :----------- | :----- |
| `find_jobs_with_expired_results` candidates     | 1,230,420         | 31,846       | −97.4% |
| … of which `result_size = 0` among old ones     | 1,198,542         | —            | —      |
| `find_jobs_with_expired_logs` candidates        | 559,065           | 559,064      | —      |
| `find_expired_jobs` candidates                  | 94,506            | 94,506       | —      |
| groups with results candidates                  | 273               | 273          | —      |

- **Invariant holds**: of the 1,198,574 dropped ids, 1,198,542 have
  `result_size = 0` and 32 have `result_size > 0`. All 32 belong to group 728
  and their retention ran out *between* the two runs (expiry 15:47:21–15:47:29
  UTC, old pass started 15:52 UTC, new pass finished 15:47:14 UTC), i.e. they
  are retention drift, not filter loss. The single logs difference
  (`25024388`) is the same drift. With both passes back-to-back, no job with
  `result_size > 0` is dropped.
- The size-0 candidate count matches the OSD measurement (1,198,542 vs
  1,187,818). The new-predicate count is lower than the OSD figure (31,846 vs
  201,214) because the local config's `result_storage_duration` differs and
  because OSD ran its cleanup after the dump was taken; only 8 of the 578
  groups inherit the config default, so this affects a small share.

### Statements and wall time per group (transaction rolled back)

| Run                                     | candidates | UPDATE statements | wall time |
| :-------------------------------------- | :--------- | :---------------- | :-------- |
| old, group 444 (BCI Language Images)    | 88,872     | 10                | 68.0 s    |
| new, group 444                          | 10         | 10                | 0.8 s     |
| new, dry run, group 305 (Kernel-KOTD)   | 7,576      | 0                 | 2.8 s     |
| new, dry run, group 305, all writes     | 7,576      | 0 INSERT/UPDATE/DELETE | 2.8 s |

- The dry run issues zero write statements and reports 19,965 jobs and 7,576
  result candidates as would-be work.
- **Premise 3 of the problem statement is refuted**: DBIx::Class does not issue
  an `UPDATE` when the assigned values equal the loaded ones, so the old code
  already produced no no-op updates for fully cleaned jobs (10 statements for
  88,872 candidates). The gain of the new predicate is not fewer writes but not
  visiting those jobs at all: 68.0 s → 0.8 s for group 444.
- `results_bytes`/`logs_bytes` read 0 locally because the result directories the
  dump refers to do not exist on this machine; the byte accounting is covered by
  the test suite, not by this run.
- `screenshots_bytes` cannot be measured without the screenshot tables, so the
  42.4 ms anti-join figure from the OSD profiling remains the reference for the
  per-job cost that the new predicate and the `LIMIT 1` guard avoid.

### Filesystem probe (OSD, 2026-11-20, read-only)

Probe of 14 job directories spread over 12 of the 24,343 prefix directories
under `/var/lib/openqa/testresults` (XFS, 16 TB, 88% used), mean 176.8 files and
6.9 MB per directory, scratch copies under `/var/lib/openqa/tmp/okurz`:

| Measurement per job directory              | ms      |
| :----------------------------------------- | :------ |
| `list_tree` + `stat` per entry, cold cache | 343.9   |
| `list_tree` + `stat` per entry, warm cache | 1.87    |
| `list_tree` alone, warm                    | 1.14    |
| `remove_tree` after the walk (current)     | 3.59    |
| `remove_tree` alone (proposed in Task 6)   | 3.74    |
| current total                              | 5.46    |
| proposed total                             | 3.74    |

Saving: 1.72 ms per directory, i.e. 148,448 × 1.72 ms ≈ 4.3 min per full run
(0.3% of 25 h). The cold-cache cost is paid once by both variants, so the
saving does not scale with it.

### Task 6 status: shelved, precondition not met

The probe above shows the traversal is not where the time goes: the proposed
change only removes a warm re-walk, while cold metadata reads and the `unlink`
per file stay. 0.3% does not justify changing the df-margin accounting, so Task
6 is not started. Tasks 7 (batching, ~1–2 min of round-trip latency left) and 8
(parallel groups, a real factor but a coordination change that needs its own
rollout) are deferred to a follow-up; the current PR ships only the measured
wins.

---

## Remaining Work (re-ordered, measurement before risk)

Order rationale: make measurement possible (Task 4, 5) before changing more
behaviour; the per-inode work (Task 6) only matters for jobs that still have a
directory, so it comes only after Task 5 shows it dominates; batching (Task 7)
and parallelism (Task 8) are the remaining structural wins, parallelism last
because it changes coordination and needs the dry-run switch to roll out.

### Task 4 (Commit 4): `dry_run` argument for the periodic cleanup

- **Files**: `lib/OpenQA/Task/Job/Limit.pm`,
  `lib/OpenQA/Schema/Result/JobGroups.pm`, `t/42-df-based-cleanup.t`
- **Objective**:
  - Accept `limit_results_and_logs => [{dry_run => 1}]` and thread the flag into
    `JobGroups::limit_results_and_logs($preserved, $dry)`.
  - In the group loop: skip `$_->delete` for expired jobs, call
    `delete_results($dry)` / `delete_logs($dry)`, skip the
    `archive_job_results` enqueue, and do not advance
    `cleanup-status.json` (no round-robin state change on a dry run).
  - Write `$job->note(dry_run_stats => {groups, jobs_deleted, results_bytes,
logs_bytes, screenshots_bytes})` so a production dry run is auditable.
  - Note: `Jobs::delete` ignores `$dry`, so the skip must be explicit.
- **Tests**: dry run leaves rows, `result_size`, `logs_present`, directories and
  the cache file untouched; note carries non-zero counts; a second normal run
  still cleans everything.
- **Verification**: Gates Commit 4.

### Task 5 (Commit 5): Document and run the dump-replay validation

- **Files**: `docs/Contributing.md` (section "Validating cleanup changes
  against a production database dump")
- **Objective**: make the validation reproducible:
  1. Fetch a dump (`openqa-dump-db`, `pg_dump -Fc`, ~127 GB) from OSD; restore
     into a dedicated local database; enable `pg_stat_statements`.
  2. Check out `1f7748a4d` and the branch in two worktrees, point both at the
     dump, use a throwaway `testresults` directory.
  3. Read-only comparison first: per group, time `find_expired_jobs`,
     `find_jobs_with_expired_results`, `find_jobs_with_expired_logs`, and diff
     returned id sets between old and new.
  4. Write-path comparison with Task 4's `dry_run`: assert zero `UPDATE`s for
     `result_size = 0` + `logs_present = false` jobs (count via
     `pg_stat_statements`) and identical cleaned-job sets.
  5. Production filesystem drift sample (cannot come from a dump): count
     `result_size = 0 AND logs_present = false AND result_dir IS NOT NULL`, then
     `test -d` a random sample under `/var/lib/openqa/share/testresults`.
- **Acceptance**: ≥80% candidate reduction, no job with `result_size > 0`
  dropped, zero no-op updates, drift sample consistent with the invariant.
- **Verification**: Gates Commit 5 and Gate "Task 5 run".

### Task 6 (Commit 6): Fast directory removal in `delete_results`

- **Precondition**: Task 5 shows filesystem traversal dominating for jobs with
  results. Do not start otherwise.
- **Files**: `lib/OpenQA/Schema/Result/Jobs.pm`, `t/10-jobs-results.t`
- **Objective**: replace the `list_tree` + per-file `stat`/`unlink` accounting
  with a single `remove_tree` and use the already accounted `result_size` as the
  returned deleted size; keep the exact walking behaviour for `$dry`.
- **Design note**: the returned size feeds the df-margin accounting in
  `Limit.pm`, so state the accuracy tradeoff in the commit body.
- **Tests**: non-dry run removes the tree and reports the accounted size;
  dry run still reports the walked size and deletes nothing.
- **Verification**: Gates Commit 6.

### Task 7 (Commit 7): Batched database operations

- **Files**: `lib/OpenQA/Schema/Result/JobGroups.pm`,
  `lib/OpenQA/Schema/Result/Jobs.pm`, `t/10-jobs-results.t`,
  `t/42-df-based-cleanup.t`
- **Objective**: batch status updates and screenshot-link deletes in chunks
  (≤500 ids) instead of per job; batch expired-job deletion. Keep per-job
  screenshot exclusivity checks, since those depend on other jobs.
- **Tests**: multi-job fixtures produce the same end state as the per-job path.
- **Verification**: Gates Commit 7.

### Task 8 (Commit 8): Parallelize group cleanup over Minion workers

- **Files**: `lib/OpenQA/Task/Job/Limit.pm`, `t/42-df-based-cleanup.t`
- **Objective**: enqueue `limit_job_group_results` child tasks (one per group or
  per small group batch) instead of the serial loop; each child re-checks the
  storage threshold before acting; round-robin state is updated by children
  under `flock`; the parent records child ids in its note.
- **Rollout**: validate with Task 4's `dry_run` on OSD, then enable.
- **Tests**: enqueue count and arguments, guard interaction, cache-file
  concurrency, and behaviour when the threshold is already reached.
- **Verification**: Gates Commit 8.

### Task 9 (Commit 9): User-facing documentation

- **Files**: `docs/UsersGuide.md` (cleanup architecture, retention vs
  lower-bound cleanup, `result_size` semantics, dry-run switch)
- **Verification**: Gates Commit 9.

---

## Approvals

| Decision                                                                                            | Approver | Date       |
| :-------------------------------------------------------------------------------------------------- | :------- | :--------- |
| Implement Tasks 1–3 and the df-cleanup `result_size` filter in the 154 worktree                     | okurz    | 2026-11-20 |
| Rewrite the three commit messages to carry measured benchmark numbers                               | okurz    | 2026-11-20 |
| Order remaining work as Task 4 (dry_run) → 5 (validation) → 6/7/8 → 9 (docs)                        | okurz    | 2026-11-20 |
| `dry_run` is a Minion job argument (`[{dry_run => 1}]`), not a config setting                       | okurz    | 2026-11-20 |
| Keep the existing `cleanup_min_free_dry_run` config for the df path; no config rename               | okurz    | 2026-11-20 |
| Acceptance thresholds for the dump replay (≥80% candidates, no dropped results, zero no-op updates) | okurz    | 2026-11-20 |
| Validate on the locally synced 2026-11-19 dump instead of fetching one from OSD                     | okurz    | 2026-11-20 |
| Restore only the schema plus the tables the cleanup reads, skip the screenshot tables              | okurz    | 2026-11-20 |
| Drop the local restore cluster after the validation                                                 | okurz    | 2026-11-20 |
| Amend the `09d4cba03` message to drop the refuted no-op update claim                                | okurz    | 2026-11-20 |
| Fast directory removal only after Task 5 shows filesystem time dominating                           | okurz    | 2026-11-20 |
| Ship only the measured wins as PR #8147; Tasks 6–8 deferred                                        | okurz    | 2026-11-20 |
| Rebase #8147 onto `789af64c4`, resolve the conflicts, force-push; fix the dry-run archiving gap separately | okurz    | 2026-11-27 |
| Parallel group cleanup only after a dry-run OSD validation                                          | pending  | pending    |

Task 5 outcome against the acceptance thresholds: candidate reduction 97.4%
(≥80% ✓), no job with `result_size > 0` dropped (✓, 32 drift ids explained),
no no-op updates (✓, and none existed before either — see the correction in the
status section).

---

## Gates

| Commit                 | Scope                                         | Verification Command                                                                                                                                                                                       |
| :--------------------- | :-------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Commit 1 `20a53c0f6`   | skip jobs with deleted results (done)         | `make tidy && make test-checkstyle && COVERAGE=1 make test-unit-and-integration TESTS="t/10-jobs-results.t t/42-df-based-cleanup.t t/api/10-jobgroups.t" && make check-line-coverage && make test-gitlint` |
| Commit 2 `aabc29dad`   | skip no-op screenshot/job updates (done)      | `make tidy && make test-checkstyle && COVERAGE=1 make test-unit-and-integration TESTS="t/10-jobs-results.t t/42-screenshots.t" && make check-line-coverage && make test-gitlint`                           |
| Commit 3 `7f84e2ae7`   | skip size-0 jobs in df cleanup (done)         | `make tidy && make test-checkstyle && COVERAGE=1 make test-unit-and-integration TESTS=t/42-df-based-cleanup.t && make check-line-coverage && make test-gitlint`                                            |
| Commit 4 `80b8d00c5`   | `dry_run` argument and stats note (done)      | `make tidy && make test-checkstyle SKIP_UPDATE_DEPS=1 && COVERAGE=1 make test-unit-and-integration TESTS="t/10-jobs-results.t t/42-df-based-cleanup.t t/42-screenshots.t t/14-grutasks.t t/36-job_group_settings.t" && jq uncovered lines per changed file in cover_db/codecov.json && make test-gitlint` |
| Commit 5 `c42ba5a6b`   | dump-replay validation procedure in docs (done) | `make test-markdown && SKIP_UPDATE_DEPS=1 make test-checkstyle && make test-gitlint`                                                                                                                       |
| Task 5 run (no commit) | execute the procedure against a restored dump (done) | `pg_restore --schema-only` + `--data-only -L whitelist` + per-group candidate diff + statement counts; numbers recorded above                                                                                |
| Commit 6               | fast directory removal                        | `make tidy && make test-checkstyle && COVERAGE=1 make test-unit-and-integration TESTS=t/10-jobs-results.t && make check-line-coverage && make test-gitlint`                                                |
| Commit 7               | batched database operations                   | `make tidy && make test-checkstyle && COVERAGE=1 make test-unit-and-integration TESTS="t/10-jobs-results.t t/42-df-based-cleanup.t" && make check-line-coverage && make test-gitlint`                      |
| Commit 8               | parallel group cleanup                        | `make tidy && make test-checkstyle && COVERAGE=1 make test-unit-and-integration TESTS=t/42-df-based-cleanup.t && make check-line-coverage && make test-gitlint`                                            |
| Commit 9               | user-facing cleanup documentation             | `make test-markdown && SKIP_UPDATE_DEPS=1 make test-checkstyle && make test-gitlint`                                                                                                                       |

---

## Session starter

```markdown
Continue with execution plan `tasks/154_oqa1_poo210630_optimize_results_cleanup.md`.
Load skills: `perl-dev`, `testing`, `git-workflow`.
Worktree: `~/local/os-autoinst/oqa-154-cleanup`, branch
`feature/154_oqa1_poo210630_optimize_results_cleanup`, rebased onto
`origin/master` at `789af64c4` (2026-11-27), 5 commits, PR
https://github.com/os-autoinst/openQA/pull/8147 open (`MERGEABLE`/`BLOCKED`:
review-bot approval only, a human approval is missing).
State: Tasks 1–5 shipped in the PR; Task 6 shelved (filesystem probe: 0.3% gain);
Tasks 7–8 deferred, Task 9 (user docs) still open.
Next commit unit: Task 9 (user-facing cleanup documentation, `docs/UsersGuide.md`)
on top of the PR branch, or a follow-up covering Tasks 7–8 after the PR merged
and released on OSD. Separate PR after the merge: guard
`_archive_important_jobs_upfront` behind `!$dry_run` in
`lib/OpenQA/Task/Job/Limit.pm`.
Confirm with the user before: (a) running any cleanup in write mode against any
database, (b) restoring a production dump or accessing OSD, (c) starting
Tasks 7–8, (d) pushing to or extending the PR.
```
