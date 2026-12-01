# Plan: commented `openqa.ini` keys must state their real default

## Problem statement

`etc/openqa/openqa.ini` documents every setting as a commented line, and the value
shown is meant to be the default from `OpenQA::Setup::default_config()`. Nothing
enforces that: the `openqa.ini documentation check` subtest in `t/config.t` only
asserts that a key *appears* in the file, never that the commented value matches
the code.

While adding `[cleanup] crosscheck` (PR #8158) the ini line read
`# crosscheck = 1` although `Setup.pm` defaults to `0`, so a reader concludes the
check runs by default and the timer enqueues it. The same class of drift exists
today for at least six other keys, and one case where the ini documents a value
that the code does not implement.

## Scope and cost

- One test extension (~40 lines) in `t/config.t`.
- Only documentation edits in `etc/openqa/openqa.ini` (~10 lines), except the
  single key listed under *Blocked*, which changes code behaviour.
- Half a day including the analysis; the analysis below is already done.

## Findings (analysis of `default_config()` vs. the ini, 2026-11-25)

Parsing commented lines with the rest of the line taken as the value (values
contain spaces, e.g. `#hide_asset_types = repo iso`) compares 126 keys of 181
commented lines. After normalising durations with `OpenQA::Utils::parse_duration`
(`#default_duration = 5h` vs. default `18000`), these differ:

| Key | Ini says | Code default | Class |
| :-- | :------- | :----------- | :---- |
| `[global] branding` | `plain` | `openSUSE` | stale doc, fix ini |
| `[global] hide_asset_types` | `repo iso` | `repo` | stale doc, fix ini |
| `[global] max_rss_limit` | `180000` | `0` | stale doc, fix ini |
| `[misc_limits] all_tests_max_finished_jobs` | `10000` | `5000` | stale doc, fix ini |
| `[obs_rsync] retry_max_count` | `2` | `1400` | stale doc, verify which side is wrong |
| `[auth] method` | `Fake\|OpenID\|OAuth2\|None` | `OpenID` | enumerates alternatives instead of the default |
| `[global] auto_clone_regex` | contains `timeout: setup exceeded MAX_SETUP_TIME` | lacks that alternative | code and doc disagree; behaviour decision needed |

Keys whose default is `undef`, empty or a reference (`[oauth2]`, `[logging]`,
`[audit/storage_duration]`, `[scm git]`, `[default_group_limits]`, `[secrets]`)
are skipped by the rule: `default_config()` cannot state them.

## Design

Extend the existing `openqa.ini documentation check` subtest instead of adding a
second one, so the skip list stays in one place:

1. While collecting documented keys, also record the commented value with
   `^#\s*([a-z0-9_]+)\s*=\s*(.+?)\s*$`. Do not require a single token: several
   defaults are space separated.
2. Extract the current skip conditions into a `$is_undocumented` closure used by
   both the presence assertion and the new value assertion.
3. For every key that is not skipped, whose default is defined, not a reference
   and of non-zero length, require the commented value to match. Normalise both
   sides with `parse_duration(...) // ...` so the human-readable duration keys
   compare equal to their seconds default.
4. Assert that a fixed set of known keys was actually compared (e.g.
   `[cleanup] crosscheck`, `[worker_reservation] default_duration`,
   `[misc_limits] all_tests_max_finished_jobs`), so a parser regression cannot
   make the assertion vacuous.
5. State the convention in the file itself, at the top of `openqa.ini`:
   a commented key shows its default, and examples belong in the prose above it.

The one thing the test cannot decide is which side is wrong when behaviour and
documentation disagree; that is why `auto_clone_regex` is its own task.

## Tasks

### Task 1 (Commit 1): put the real defaults into the ini

- **Files**: `etc/openqa/openqa.ini`.
- **Objective**: fix the four stale lines (`branding`, `hide_asset_types`,
  `max_rss_limit`, `all_tests_max_finished_jobs`), turn `[auth] method` into prose
  plus `#method = OpenID`, and check `[obs_rsync] retry_max_count` against the
  obs_rsync code to decide which side is stale. Keep every removed example value
  in the prose line above the key.
- **Tests**: none new; `t/config.t` must stay green.

### Task 2 (Commit 2): document the convention in the ini

- **Files**: `etc/openqa/openqa.ini` (header), `docs/GettingStarted.md`
  (`webui-configuration` section) if a pointer is needed.
- **Objective**: one sentence saying that a commented key states its default and
  that example values belong in the prose.

### Task 3 (Commit 3): compare commented values against the code

- **Files**: `t/config.t`.
- **Objective**: the extension described under *Design*: value parsing, closure
  for the skip list, duration normalisation, non-vacuous assertion.
- **Tests**: the assertions themselves; verify locally that editing one commented
  ini value (not committed) makes the subtest fail.

### Task 4 (Commit 4): resolve the `auto_clone_regex` disagreement

- **Files**: `etc/openqa/openqa.ini` or `lib/OpenQA/Setup.pm`, plus the test file
  if the expectation moves.
- **Objective**: decide whether `timeout: setup exceeded MAX_SETUP_TIME` should be
  auto-cloned. If yes, fix the regex default in `Setup.pm` and note the behaviour
  change in the commit message; if no, drop the alternative from the ini. Do not
  touch the default without that decision.

## Out of scope

- Keys of `[hypnotoad]`, `[secrets]`, plugin sections and `[test_preset example]`,
  which are already skipped or not part of `default_config()`.
- Mode-specific overrides applied by `read_config` (e.g. `[auth] method = Fake`
  in test mode); the test compares `default_config()` only.
- Uncommented (active) values in `openqa.ini`, which are examples for operators
  rather than defaults.
- Examples inside `docs/`.

## Risks

- A too-wide rule blocks legitimate documentation styles; mitigated by the
  convention committed in Task 2 and by deciding the classes per key first.
- Long regex defaults are fragile to whitespace; the test parses the rest of the
  line and compares trimmed strings, and the failure message prints both sides.
- `auto_clone_regex` may expose a real coverage gap in auto-cloning; if the code
  is fixed, jobs previously not re-cloned become cloned, so it must not ride along
  silently with a docs commit.

## Blocked

None. The Task 4 gate is lifted by the approval below:

- `1e82a2b1a` (poo#205908) added `timeout: setup exceeded MAX_SETUP_TIME` to the
  ini only and never extended `OpenQA::Setup::default_config()`, while
  `Jobs.pm::_compute_result_and_reason` already handles `TIMEOUT_EXCEEDED` — the
  intended feature was documented but inactive by default.

## Approvals

| Decision | Approver | Date |
| :------- | :------- | :--- |
| Validate all defined scalar defaults, not only boolean switches | okurz | 2026-11-25 |
| Leave the guard out of PR #8158 and do it as separate work | okurz | 2026-11-25 |
| `auto_clone_regex`: fix the code default (setup timeouts are auto-cloned) | okurz | 2026-11-26 |

## Gates

| Commit | Scope | Verification command |
| :----- | :---- | :------------------- |
| Commit 1 | ini defaults | `make tidy && make test-checkstyle SKIP_UPDATE_DEPS=1 && COVERAGE=1 make test-unit-and-integration TESTS=t/config.t && make test-gitlint` |
| Commit 2 | convention docs | same as Commit 1 plus `make test-markdown` |
| Commit 3 | value comparison | `make tidy && make test-checkstyle SKIP_UPDATE_DEPS=1 && COVERAGE=1 make test-unit-and-integration TESTS=t/config.t && make test-gitlint`; `make check-line-coverage` only after a full-suite coverage run |
| Commit 4 | `auto_clone_regex` | same as Commit 3, plus a run of the auto-clone related tests found via `rg -l auto_clone` |

## Progress

Done on branch `feature/222_ini_defaults_vs_code_check` (worktree
`~/local/os-autoinst/oqa-222-ini-defaults`, from `origin/master` `295f34894`):

- Task 1: `fix(etc): state real defaults in openqa.ini` — the six stale keys
  (`branding`, `hide_asset_types`, `max_rss_limit`, `all_tests_max_finished_jobs`,
  `[obs_rsync] retry_max_count`, `[test_preset example] info`) plus `[auth] method`;
  the same `[auth]` enumeration also removed from the container's
  `data.template/conf/openqa.ini`. `retry_max_count` is `1400` (code side
  intentional since `7c7e635a6`: 1400 x 60 s ≈ one day).
- Task 2: `docs(config): document what a commented ini key means` — header of
  `openqa.ini`; the `auto_clone_regex` prose now marks its value as an example.
- Task 3: `test(config): compare commented ini values against the defaults` —
  `%commented_value`, `$is_skipped` closure, `parse_duration` normalisation,
  non-vacuous key list; `[carry_over]` is no longer section-skipped, so its two
  keys are compared too. Verified to fail on a single mutated commented value.
- Task 4: `fix(auto_clone): clone jobs exceeding the setup time` — code default
  extended (poo#205908), `%pending_decision` exemption removed so the ini value
  is compared again, `incomplete_ancestors` was renamed
  `not_complete_ancestors` and follows `NOT_COMPLETE_RESULTS` so
  `auto_clone_limit` also bounds setup-timeout restarts (without it the count
  stayed 0 and a job would restart forever), the invalid-regex warning and
  `docs/Installing.md` mention the new reason class and the fresh-budget rule,
  and two subtests in `t/09-job_clone.t` cover restart and limit via a shared
  `create_clone_chain` helper (each fails when its code change is reverted).
- Pre-push review (`/pre-push-review model=deepseek`) ran eight rounds and ended
  without open blocker/should-fix items; remaining notes: `[test_preset example]`
  stays section-skipped in the test although its documented value now matches.
  Commit 4 carries the poo#205908 `Related issue:` trailer.
- `make check-line-coverage` cannot pass on a targeted `TESTS=t/config.t` run; no
  `lib/` line changes, and `t/config.t` itself has no uncovered line in
  `cover_db/codecov.json`.

## Published

- Ticket: https://progress.opensuse.org/issues/210981 (feature, Feedback, okurz,
  parent epic #177886 "[epic] videos, tutorials, documentation")
- PR 1: https://github.com/os-autoinst/openQA/pull/8170 — commits 1-4, base `master`
- PR 2 (stacked, draft): https://github.com/os-autoinst/openQA/pull/8172 — adds
  `test(config): compare the remaining documented keys`: `[test_preset example]`
  (documents `needles_dir`, `settings`) and `[misc_limits] mcp_max_result_size`
  are compared now. Open against `master` because GitHub cannot use a fork branch
  as base; rebase onto `master` once #8170 has merged.
- Open: the first three commits carry no `Related issue:` trailer although
  poo#210981 now exists; adding it needs a force-push of #8170.

## Session starter

Work in a fresh worktree from current `origin/master`, e.g.
`~/local/os-autoinst/oqa-<NNN>-ini-defaults`, never on the crosscheck branch.

1. Re-run the analysis: compare `OpenQA::Setup::default_config()` with the
   commented values of `etc/openqa/openqa.ini`, taking the rest of the line as the
   value and normalising with `OpenQA::Utils::parse_duration`.
2. Task 1: edit the ini, keep the example values in the prose.
3. Task 2: add the convention sentence at the top of the ini.
4. Task 3: extend `openqa.ini documentation check` in `t/config.t`
   (`$is_skipped` closure, `%commented_value`, duration normalisation,
   non-vacuous key list).
5. Task 4 only after the approval in `## Approvals` is recorded here.
