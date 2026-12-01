# 226 — Reference poo#211011 in the local-auth commits and PR

Ticket: <https://progress.opensuse.org/issues/211011> (parent 167284). Numbering: 226
follows `tasks/225_poo211011_bcrypt_via_libxcrypt.md`.

## Context

PR os-autoinst/openQA#7928 ("feat: Add local user management") landed on
`feature/104_local_user_management` before ticket 211011 existed:

```
$ git log --format=%B origin/master..HEAD | grep -c 'Related issue'
0
$ git log --oneline origin/master..HEAD | wc -l
11
```

The PR body carries only screenshots, and the plans that carry the design
(`tasks/203_local_user_management.md`, `tasks/204_local_user_management_extended.md`,
`tasks/review/223_switch_away_from_decommissioned_openid_default.md`) name no ticket.
`~/.config/opencode/review-checklist.md` requires a `Related issue:` line in every
feature/fix commit, so reviewers cannot reach the ticket from the code or the PR.

## Atomic tasks

### T1 — Add the trailer to all PR commits

- **Objective**: rewrite the 11 commits of `origin/master..HEAD` so each carries
  `Related issue: https://progress.opensuse.org/issues/211011` as its last paragraph.
  All 11 belong to the feature (8 `feat`, 2 `docs`, 1 `refactor`); do not skip the
  `refactor` one, it is part of the same change.
- **Command** (in the PR worktree, clean tree required; `--trailer` replaces an
  existing value for the same token, so re-running is safe):

  ```sh
  GIT_SEQUENCE_EDITOR=true git rebase -i --exec \
    'git commit --amend --no-edit --trailer "Related issue: https://progress.opensuse.org/issues/211011"' \
    origin/master
  ```

- **Verification**:
  - `git log --format=%B origin/master..HEAD | grep -c 'Related issue: https://progress.opensuse.org/issues/211011'`
    prints `11`
  - `git log -1 --format=%B` shows the body, one blank line, then the trailer
  - `make test-gitlint`
  - `make tidy` and `make test-checkstyle` stay green (no tree change expected)
- **Push**: read the current remote sha first with
  `git ls-remote okurz refs/heads/feature/104_local_user_management`, then
  `git push --force-with-lease=refs/heads/feature/104_local_user_management:<that sha> okurz pr-7928:refs/heads/feature/104_local_user_management`
  — needs explicit confirmation, and only after CI on the previous head was green.

### T2 — Link the ticket from the PR

- **Objective**: add a first body line `Related issue:
  https://progress.opensuse.org/issues/211011` (or a `## Related issue` bullet, matching
  the repo's PR layout) and keep the screenshots; drop any claim the diff and CI already
  show.
- **Verification**: `gh pr view 7928 --json body` contains the ticket URL and no
  `Evidence`/`Merge Danger` section; `gh pr checks 7928` unchanged.
- **Command**: `gh pr edit 7928 --body-file <file>`, needs explicit confirmation.

### T3 — Annotate the plans

- **Files**: `tasks/203_local_user_management.md`,
  `tasks/204_local_user_management_extended.md`,
  `tasks/review/223_switch_away_from_decommissioned_openid_default.md`
- **Objective**: add `Ticket: poo#211011` next to each plan's header/context line so the
  decision trail is reachable from the plan; do not rewrite their content.
- **Verification**: `grep -l 'poo#211011' tasks/203_*.md tasks/204_*.md tasks/review/223_*.md`
  lists all three files.
- **Commit**: none (plan files are never committed in the code repo; they live in the
  plans repo).

## Gates

- `git log --format=%B origin/master..HEAD | grep -c 'Related issue'` prints `11`
- `make test-gitlint`
- `make tidy` and `make test-checkstyle` (clean tree)
- `gh pr checks 7928` after the force-push: no failing check

## Session starter

```
Read this plan in full and run `git status` in the PR worktree
(`/home/okurz/local/worktrees/openQA-7928`) first. Load the `git-workflow` skill.
Commit unit for this session: T1 — a history rewrite of the 11 PR commits, no file
changes; then T3 (plan annotations, no repo commit). T2 needs approval per run because
it writes the shared PR body, and the force-push needs approval per run as well.

Confirm before: the `git rebase -i --exec` rewrite, the `git push --force-with-lease`,
and `gh pr edit`. Nothing else in this plan is destructive.
```

## Approvals

| Decision | Approver | Date |
|---|---|---|
| Ticket 211011 is the reference for this PR | okurz | 2026-11-26 (ticket created on request) |
| Adding the trailer to all 11 commits including `refactor` | pending | |
| Force-push after the rewrite | pending | |
