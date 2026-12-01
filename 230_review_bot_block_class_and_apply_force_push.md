# 230 — Review bot owns its open block; `--apply` covers the rebase force-push

Ticket: none. Follow-up from the `/pr-sweep` session on openQA PR 8088, 2026-11-27.
Numbering: 230 follows `tasks/229_poo211071_pr_ci_green_unless_pr_regressed.md`.

## Context

`/pr-sweep` worked the openQA queue on 2026-11-27: 16 PRs, 15 `ok`, 10 pushes, then a bot
re-review and one more cycle on three PRs. Three gaps surfaced, all in the tooling rather
than in a repo.

**1. The batch selector never sees a standing bot block.** `review-bot-batch -R
os-autoinst/openQA --only-blocked` reported `census: 107 open PRs, 13 owed, 13 eligible`
and never listed 7849, 7913, 7920, 7989, 8085 or 8088, although each carried an
`os-autoinst-review` `CHANGES_REQUESTED` on its current head. Cause: `obligation()`
(`~/bin/review-bot-batch:309`) returns `None` when the bot's last decisive verdict sits on
the current head and nothing happened since, so the PR never enters `owed`; `CLASS_ORDER`
and `CLASS_RESERVES` (line 57) have no class for "my own block is still open". Clearing
those six took six explicit `/review-as-bot <url> --post` runs, which turned three into
`COMMENTED` and left three with concrete findings — work the automated pass should have
scheduled.

**2. `--apply` does not visibly authorize the force-push a rebase needs.** The session on
7920 rebased, verified, and stopped with "This is the human-only gate, so here is the
complete fix set before I rewrite the remote branch". `--apply` is documented as "let the
nested session fix, verify, commit and push", so this is a wording gap, not policy: the
fix sat unpushed in the worktree until a human pushed it later.

**3. A session that stopped before pushing is recorded as `ok`.** `pr-sweep` writes
`{"status": "ok"}` for any exit code 0, so `swept 1 of 1` read the same whether the
session pushed or only wrote a report. 7920 is the concrete case.

## Problem statement

- A PR whose latest `os-autoinst-review` review is `CHANGES_REQUESTED` must be selectable
  without a head change, and `--only-blocked` must keep meaning "everything the bot still
  blocks".
- `PR_SWEEP_APPLY=1` must cover the `git push --force-with-lease` that publishing a
  rebased branch requires, and nothing beyond it: no merge, no label, no review dismissal.
- The sweep summary must separate a session that pushed from one that only reported.

## Decision

- New class `C6` in `review-bot-batch`, ordered after `C2` and before `C3`, owed when
  `blocked_on_head(bot, head)` holds and no `C1`/`C2` already applies. No reserved slots:
  outside `--only-blocked` it only runs when slots remain, so stale blocks cannot starve
  fresh heads.
- One rule sentence in `skills/pr-followup/SKILL.md` and in the `--apply` help of
  `pr-sweep` and `commands/pr-sweep.md`.
- `pr-sweep` records `pushed`, but only from evidence: the worktree tip after the session
  differs from the PR head recorded before it.

## Tasks

### 1. `pr-sweep`: record and report whether a session pushed

- `Outcome` gains `pushed: bool`; `sweep_one` compares `git -C <worktree> rev-parse HEAD`
  with `pr.head` after `run_logged` returns, and `write_ledger` stores `pushed`.
- Summary line becomes `swept N of M (P pushed), F failed, T timed out, U unusable`; a
  per-PR line reads `ok        repo#N  <worktree>  pushed` or `ok        repo#N
  <worktree>  no push  <log>`.
- Tests in `test/test_pr_sweep.py`: pushed when the tip differs, not pushed when it
  matches, skip (unusable worktree) reports neither, ledger carries `pushed`, summary
  prints the count. Keep 100% statement and branch coverage.
- Commits: one `feat: report whether a sweep session pushed`.

### 2. docs: `--apply` covers the rebase force-push

- `~/.config/opencode/skills/pr-followup/SKILL.md`, `## Several PRs`: applying includes
  publishing a rebase with `git push --force-with-lease` against the fetched head, and
  excludes merge, labels and review dismissal.
- `~/.config/opencode/commands/pr-sweep.md`: the `--apply` description names it.
- `~/bin/pr-sweep`: the `--apply` help text names it.
- Tests: none for prose; the frontmatter of both markdown files must parse
  (`customize-opencode` validation) and the `~/.pi/agent` mirrors must be relinked.
- Commits: one `docs: let apply publish a rebase` in `~/.config/opencode` and, when the
  help text changes, one `docs: name the force-push in --apply` in `~/bin`.

### 3. `review-bot-batch`: class C6 for a standing own block

- `obligation()` returns `("C6", facts.bot_reviews[-1].submitted_at)` when
  `facts.state.blocked_on_head` holds and no earlier branch matched, instead of falling
  through to `None`.
- `CLASS_ORDER` becomes `("C1", "C2", "C6", "C3", "C4", "C5")` and
  `LATENCY_CLASSES` gains `C6`; `CLASS_RESERVES` stays unchanged.
- Keep `record_skip` semantics: a C6 head the session reviews and finds nothing new posts
  nothing, so the block stands — that is the correct outcome, not a regression.
- Tests in `test/test_review_bot_batch.py`: `test_obligation_c6_when_the_bot_still_blocks_the_head`,
  `test_obligation_prefers_c1_over_c6_on_a_new_head`, selection keeps C6 behind C1/C2 in
  `select_owed`, and `--only-blocked --list` selects a C6 candidate.
- Commits: one `feat: count an open own block as owed`.

## Gates

| unit | command |
|---|---|
| 1, 3 | `cd ~/bin && make test` (100% statement and branch coverage, ruff, ty, vulture, shellcheck) and `uv run gitlint --commits HEAD~1..HEAD` |
| 2 | frontmatter parse of `commands/pr-sweep.md` and `skills/pr-followup/SKILL.md`, `cmp` against the `~/.pi/agent` mirrors, `uv run --project ~/bin gitlint --commits HEAD~1..HEAD` |
| 3 (behavioural, read-only) | `review-bot-batch -R os-autoinst/openQA --only-blocked --list` lists 7849, 7913, 7920, 7989, 8085 and 8088 as long as their bot block is open, and lists none of them once a re-review supersedes it |

## Cold start (2026-11-27)

A session built `/pr-sweep` (`~/bin/pr-sweep`, `commands/pr-sweep.md`, and the
`pr-followup` `## Several PRs` rules): it audits my open PRs, gives each its own git worktree
and runs one nested `pi -p "/pr-watch <url>"` session per PR — `-j N` in parallel — applying
fixes, verification, commit and push when `--apply` is given.

It then swept the openQA queue: 16 PRs, 15 `ok`, 10 pushes; then a bot re-review pass (5
posted, 8038 approved and merged) and one more cycle on 7913, 7920, 8085. This plan records
the three gaps that run exposed, not repo changes.

State after that session: 8 PRs wait on human change requests (Martchus: 7609, 7849, 7877,
7920, 7991, 8085, 8088; perlpunk: 7843). `~/bin` and `~/.config/opencode` are committed but
unpushed. `backup/7849-local-20261127` stays until 7849 has an approval. Housekeeping (4
merged worktrees, throwaway caches) was done the same day.

## Approvals

None yet. This is a proposal from the 2026-11-27 session; no decision and no commit is
authorized by it. The `C6` ordering (after `C2`, no reserved slots) and the
"`--apply` publishes a rebase" rule are the two decisions that need approval.

## Session starter

```
Read tasks/230_review_bot_block_class_and_apply_force_push.md fully, then run unit 1 from
~/bin: add `pushed` to Outcome, sweep_one and write_ledger, extend test/test_pr_sweep.py,
and pass `make test` plus gitlint before committing. Units 2 and 3 follow in separate
commits; unit 3 needs the approval recorded in `## Approvals` first.
```
