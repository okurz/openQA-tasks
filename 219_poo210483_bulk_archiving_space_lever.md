# 219 (poo#210483): bulk archiving as the primary OSD space lever

Ticket: https://progress.opensuse.org/issues/210483 (context), #210369 (one-off script), #195560
Repository: `openQA` (this checkout), branch `feature/219_bulk_archiving`
Dependency: https://github.com/os-autoinst/openQA/pull/7779 (upfront archiving of important jobs) —
see `## Blocked`.
Related plans: `tasks/148_poo210483_osd_results_full_distribution_of_test_results.md`,
`tasks/150_poo210483_osd_nonmaintenance_group_retention.md`.

## Reframed premise (2026-11-25)

The one-off script from #210369 (https://github.com/os-autoinst/openQA/pull/8133, applied 2026-11-19
and 2026-11-20 to 10,000 and 100,000 job IDs) moved data off `/results` onto `/dev/vde`. That relief
is **durable**: `/dev/vde` grew ~64 GiB for +417 GB of `result_size` (btrfs zstd, ~6.5×), and deleting
the archived directories later frees archive space, not `/results`.

`_find_expired_jobs` (`lib/OpenQA/Schema/Result/JobGroups.pm:225`) has no `archived` filter, so
archived jobs in non-important builds are deleted at their group's `keep_results_in_days`. For that
population this is **intended**: the 2-year obligation covers maintenance results, these jobs are
non-important, and the objective of archiving was space on `/results`, not longer retention. So an
archived-aware retention is not a bug fix. It is only needed if we want data kept longer than its
non-important clock (decision 1, open).

The gap is that archiving is the most effective lever measured and is not available as a standing
mechanism: `archive_job_results` is only enqueued for preserved important builds, so there is no caller
for the bulk of the population.

## Findings on OSD (2026-11-25, read-only)

Live results by age (`not archived`, `result_size > 0`):

| age | jobs | bytes |
|---|---|---|
| 0–30 d | 467,873 | 3,783 GB |
| 30–90 d | 562,564 | 881 GB |
| 90–180 d | 839,822 | 1,594 GB |
| 180–365 d | 1,366,186 | 2,864 GB |
| > 365 d | 605,613 | 1,900 GB |

Offloading everything older than 90 d: 2,811,621 jobs / **6,358 GB** → ~978 GB on `/dev/vde` at 6.5×.
`/results` free would go from 2.14 TiB (13.4 %) to ~8 TiB (~46 %). `/dev/vde` has 7.6 TB free, so the
90 d cut fits; a 30 d cut (7,162,185 jobs / 7,239 GB → ~1.1 TB) also fits.

Throughput: the script ran 100,000 jobs in ~11 h (`/var/tmp/openqa-archive-runs/20261120-080637/run.out`,
08:16 → 19:25) ⇒ ~200k jobs/day. 2.8M jobs ≈ 2 weeks. Regular nightly archiving is ~6k jobs/day.

Archived population today: 648,185 jobs, 304,240 with `result_size > 0`, 1,328 GB; 341,626 in
important builds, 114,139 non-important with results (453 GB). 2,382 archived jobs / 20 GB are past
their applicable retention and will be deleted on the next pass — that is the intended clock.

Scheduler floor: `results_min_free_storage_space_percentage` defaults to 5 (`lib/OpenQA/Setup.pm:186`),
consumed by `storage_below_threshold()` (`lib/OpenQA/Utils.pm:990`) from
`lib/OpenQA/Scheduler/Model/Jobs.pm:75`; not overridden on OSD. It also checks the archive volume when
`archive_preserved_important_jobs` is enabled, so filling `/dev/vde` stops scheduling too.

## Design

Bulk archiving as a standing phase of `limit_results_and_logs`, ahead of the deletion loop, as PR 7779
does for important jobs:

* candidates: non-archived, final, `result_size > 0`, older than a configurable fraction of the group's
  results retention, oldest first;
* bounded by `archive_max_duration`, an archive floor, and the results free-space target;
* skipped when results and archive share a device (as in 7779);
* throughput is the binding constraint, so the fraction and the time budget are the tuning knobs.

No schema change is required for this. Shape B (`keep_results_in_archive_in_days`) is only added if
decision 1 asks for preservation beyond the non-important clock.

## Tasks

### T1: bulk archiving caller for non-important jobs
**Files:** `lib/OpenQA/Task/Job/Limit.pm`, `lib/OpenQA/Schema/Result/JobGroups.pm`,
`t/42-df-based-cleanup.t`, `t/14-grutasks.t`.
**Depends on:** 7779 merged. **Commit:** `feat: archive non-important jobs before their results retention expires`
**Acceptance criteria**
- [ ] Candidates are non-archived, final, `result_size > 0`, older than the configured fraction of the group's results retention, ordered oldest first
- [ ] Bounded by `archive_max_duration` and the archive floor; stops when the results target is reached
- [ ] Skipped when results and archive share a device
- [ ] Jobs already archived are never re-archived (`Jobs::archive` returns early on `archived`)
- [ ] Minion notes state candidates considered, archived, bytes offloaded, and the reason for stopping

### T2: throughput and batch control
**Files:** `lib/OpenQA/Task/Job/Limit.pm`, `lib/OpenQA/Setup.pm`, `etc/openqa/openqa.ini` (comments),
`t/42-df-based-cleanup.t`.
**Depends on:** T1. **Commit:** `feat: bound bulk archiving by batch size and time budget`
**Acceptance criteria**
- [ ] Enqueues in batches with a configurable size, respecting the `limit_tasks` guard that the 20–27 h cleanup pass holds
- [ ] A `--dry-run` path prints candidate count and sample job IDs without enqueuing
- [ ] A misconfigured floor/time budget fails the minion job early, as 7779 validates settings

### T3: docs
**Files:** `docs/UsersGuide.md`, `etc/openqa/openqa.ini` (comments only).
**Depends on:** T1/T2 wording. **Commit:** `docs: document bulk archiving as a space lever`
**Acceptance criteria**
- [ ] States that archiving offloads and compresses, that the deletion clock for non-important archived jobs is unchanged, and that this is intended
- [ ] Documents the scheduler floor `results_min_free_storage_space_percentage` and that it also checks the archive volume when archiving is enabled
- [ ] `make test-markdown` passes

### T4: OSD rollout (external, approval-gated, no commit here)
**Depends on:** T1/T2 deployed, approval. **Deliverable:** settings + verification recorded here.
* Enable the phase with `archive_important_jobs_min_free_percentage`, `archive_keep_free_percentage`,
  `archive_max_duration` plus the new bulk settings, through `salt-states-openqa`, verified with the
  actor that runs at boot.
* Start with the > 365 d population (605,613 jobs / 1,900 GB), verify, then widen to > 90 d.

**Verification:** `df -B1 /results /var/lib/openqa/archive`;
`select count(*), sum(result_size) from jobs where not archived and result_size > 0` and the same for
`archived`; `select id, state, finished, notes from minion_jobs where task='limit_results_and_logs'
order by id desc limit 3`; `select count(*) from minion_jobs where task='archive_job_results' and
created > now()-interval '1 day'`.

## Optional: archived-aware retention (Shape B)

Add `keep_results_in_archive_in_days` to `job_groups` and `default_keep_…` to `job_group_parents`,
with a third branch on `me.archived` in `_find_expired_jobs`. Only justified by decision 1. Files:
`lib/OpenQA/Schema/Result/JobGroups.pm`, `db/`, `lib/OpenQA/WebAPI/Controller/API/V1/JobGroup.pm`,
`t/36-job_group_settings.t`, `t/api/10-jobgroups.t`. Commit
`feat: add keep_results_in_archive_in_days to job groups`.

## Blocked

| Condition | Read-only verification | Date recorded |
|---|---|---|
| PR 7779 merged | `gh pr view 7779 --repo os-autoinst/openQA --json state,mergedAt,mergeable` | 2026-11-25: `OPEN`, `MERGEABLE` |

## Decisions

1. Do we want to keep archived non-important results longer than their non-important clock? If no,
   Shape B stays out of scope. Recommendation: **no** — the 2-year obligation is met by the existing
   retention, and `/dev/vde` capacity is better spent on more offload.
2. Offload trigger point: fraction of the results retention (e.g. 2/3) vs. a fixed age (90 d).
3. Archive floor on `/dev/vde` (10 % recommended, 7.6 TB free today).

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| `/dev/vde` becomes the volume that fills, and the scheduler floor stops assigning jobs | Medium | Archive floor configured; `storage_below_threshold` checks the archive when archiving is enabled; monitor `df /var/lib/openqa/archive` |
| Bulk archiving competes with the 20–27 h cleanup pass and the `limit_tasks` guard | Medium | Time budget, batch size, phase ahead of the deletion loop |
| Archive throughput is ~200k jobs/day, so a 2.8M job offload takes ~2 weeks | Low | Staged: > 365 d first, then > 90 d |
| Screenshots referenced only by offloaded jobs stay on `/results` | Low | Plan 148 I1/T3 owns the screenshot-reference measurement; reuse it before T4 |

## Open questions

1. Is `archive_preserved_important_jobs = 1` plus the bulk caller enough, or are two callers needed?
2. Should the offload fraction be per-parent (parents carry the policy) to keep the API surface small?
3. `minion_jobs` is pruned after 7 days (`minion_job_max_age = 604800`), so archiving history cannot be
   audited beyond a week — is a longer retention for `archive_job_results` worth its own ticket?

## Approvals

| Decision | Approver | Date |
|---|---|---|
| Read-only SQL on OSD for the findings above | okurz | 2026-11-25 |
| Archiving's purpose is space on `/results`, not longer retention; deletion of archived non-important results at the non-important clock is intended | okurz | 2026-11-25 |
| Shape B out of scope unless decision 1 changes | okurz | 2026-11-25 |
| Any write on OSD (salt state apply, API `PUT`, minion enqueues) | pending | – |
| Plan approved for implementation as written | pending | – |

## Gates

Gate before every commit: `make tidy && make test-checkstyle`, then the task gate, then
`make test-gitlint` after the commit.

| Commit | Exact verification command |
|---|---|
| T1 `feat: archive non-important jobs …` | `make tidy && make test-checkstyle && COVERAGE=1 make test-unit-and-integration TESTS="t/42-df-based-cleanup.t t/14-grutasks.t" && make check-line-coverage && make test-gitlint` |
| T2 `feat: bound bulk archiving …` | same as T1 |
| T3 `docs: document bulk archiving …` | `make test-markdown && make test-checkstyle && make test-gitlint` |
| T4 (ops, no commit) | `df -B1 /results /var/lib/openqa/archive`; archived/live `count(*), sum(result_size)` before/after; minion notes of the next `limit_results_and_logs` |

## Session starter

```
Read tasks/219_poo210483_bulk_archiving_space_lever.md in full and run `git status` first.
Load the `perl-dev`, `testing`, `openqa` and `git-workflow` skills before writing code.
Run the `## Blocked` verification command; if PR 7779 is not merged, stop and report.

Commit unit for this session: T1 — one commit
`feat: archive non-important jobs before their results retention expires` on branch
`feature/219_bulk_archiving`, touching only `lib/OpenQA/Task/Job/Limit.pm`,
`lib/OpenQA/Schema/Result/JobGroups.pm`, `t/42-df-based-cleanup.t`, `t/14-grutasks.t`,
with the T1 acceptance criteria and the T1 gate.

Actions needing explicit confirmation every time: any write on OSD (salt apply, API PUT, minion
enqueue, UPDATE/INSERT with anything but SELECT), any `git push`, PR creation or merge, any deletion.
Stop after the commit.
```
