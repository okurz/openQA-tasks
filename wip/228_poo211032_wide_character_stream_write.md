# 228 — Fix "I/O watcher failed: Wide character in subroutine entry" in web UI

Ticket: <https://progress.opensuse.org/issues/211032>. Branch
`feature/228_poo211032_wide_character_stream_write`, worktree
`/home/okurz/local/worktrees/openQA-211032`, base `origin/master`.

## Context

logwarn reported from osd's `openqa-webui-daemon` (ticket tag `[osd]`):

```
[error] [pid:531355] I/O watcher failed: Wide character in subroutine entry at /usr/lib/perl5/vendor_perl/5.42.0/Mojo/IOLoop/Stream.pm line 93.
```

Line 93 is `utf8::downgrade $chunk;` in `Mojo::IOLoop::Stream::write`, i.e. the web UI
handed a decoded string (code point > 255) to a socket write. The exception is raised
inside the reactor, so the request never completes and the client hangs.

Root cause: the YAML renderer in `lib/OpenQA/WebAPI/Plugin/YAML.pm` removes the
encoding option (`delete $options->{encoding};`) and passes `$c->stash->{yaml}` through
unencoded. Both producers of that stash value return characters, not bytes:
`OpenQA::YAML::dump_yaml` (YAML::PP `dump_string`) and
`Schema::Result::JobGroups::to_yaml` (the decoded `template` column).

Reproduction against osd (job group `PCW` template contains U+2018):

```
$ curl -s -m 20 -o /dev/null -w '%{http_code}\n' -H 'Accept: text/yaml' \
    https://openqa.suse.de/api/v1/job_templates_scheduling/PCW
000            # no response, request hangs
$ curl -s -m 20 -H 'Accept: application/json' \
    https://openqa.suse.de/api/v1/job_templates_scheduling/PCW | grep -c ‘
```

The same in a local test shows the exact journal line and a hanging request:

```
[error] [pid:...] I/O watcher failed: Wide character in subroutine entry at .../Mojo/IOLoop/Stream.pm line 93.
```

The JSON path is unaffected because `Mojo::JSON::encode_json` already returns bytes.

## Atomic tasks

### T1 — Encode YAML responses in the renderer

- **Objective**: drop `delete $options->{encoding};` so `Mojolicious::Renderer` encodes
  the YAML output with the renderer encoding (UTF-8), matching the declared
  `text/yaml;charset=UTF-8` content type.
- **Verification**: `make test-unit-and-integration TESTS=t/api/08-jobtemplates.t`
  passes including the new non-ASCII assertions.
- **Files**: `lib/OpenQA/WebAPI/Plugin/YAML.pm`, `t/api/08-jobtemplates.t`.

### T2 — Regression test for non-ASCII YAML output

- **Objective**: in `t/api/08-jobtemplates.t`, assert that a stored template with a
  code point above 255 (e.g. `\x{2192}`) is returned intact for both the single-group
  (`/api/v1/job_templates_scheduling/<id>`) and the all-groups endpoint with
  `Accept: text/yaml`. Without T1 both requests hang until the test time limit.
- **Verification**: `COVERAGE=1 make test-unit-and-integration TESTS=t/api/08-jobtemplates.t`
  then `make check-line-coverage`.
- **Files**: `t/api/08-jobtemplates.t`.

### T3 — Project checks and commit

- **Objective**: `make tidy`, `make test-checkstyle`, `make test-gitlint`; one
  `fix(webapi):` commit referencing the ticket.
- **Verification**: all three targets green, `git log -1 --stat` shows only the two
  files above (the plan file stays unstaged).

## Gates

- `make tidy` — must pass before the commit.
- `make test-checkstyle` — must pass before the commit.
- `make test-gitlint` — must pass after the commit.

## Approvals

- Implementation of T1-T3 in this worktree: requested by the user on 2026-11-27.
- Push and PR: not approved, do not push.

## Session starter

```sh
cd /home/okurz/local/worktrees/openQA-211032
git status
make test-unit-and-integration TESTS=t/api/08-jobtemplates.t
```

## Result (2026-11-27)

Fixed and committed on `feature/228_poo211032_wide_character_stream_write`
(`fix(webapi): Encode YAML responses as UTF-8`, 2 files, 16+/5-). Not pushed, no PR
opened yet: run `/open-pr` when requested.

Verification:

- `make test-unit-and-integration TESTS=t/api/08-jobtemplates.t` — 74 tests pass; with
  the plugin change reverted the same test hits the 20 s limit and fails, so the new
  subtest is a real regression gate.
- `COVERAGE=1 make test-unit-and-integration TESTS=t/api/08-jobtemplates.t` plus
  `DEVEL_COVER_DB_FORMAT=JSON cover -report text -select_re 'WebAPI/Plugin/YAML'`
  — 100 % statement coverage of the changed file.
- `make tidy`, `make test-checkstyle`, `make test-gitlint` — green.
- `TESTS="t/40-script_load_dump_templates.t t/43-cli-api.t t/22-dashboard.t"` — green.
- Against osd, `curl -H 'Accept: text/yaml'
  https://openqa.suse.de/api/v1/job_templates_scheduling/PCW` hangs today (0 bytes);
  the same request in JSON returns the template with U+2018. After the fix the local
  reproduction with that very template returns the complete document.

## Pre-push review (model `deepseek-v4-flash`, swift router unavailable)

Findings and resolution:

- **blocker** — branch was 3 commits behind `origin/master`, so `origin/HEAD..HEAD`
  showed upstream `fix(worker)` commits as deletions. Resolved with
  `git rebase origin/master`; range is again 2 files.
- **should-fix** — commit body named "o3" for the `PCW` group, which lives on osd.
  Amended; this plan carries the same correction.
- **nit (applied)** — the new subtest restores the previous template instead of a
  hardcoded `undef`, and the all-groups request asserts `text/yaml;charset=UTF-8`.
- **nit (rejected)** — dropping the unused `$options` parameter of the renderer
  handler breaks it: Perl signatures enforce arity ("Too many arguments ... got 4;
  expected 3"; `Mojolicious/Renderer.pm` always passes `$options`), so every YAML
  response fails. The parameter stays, the regression test fails without it.

Final pre-push review rounds (same model) ended with verdict **ready**, no
blocker/should-fix; applied nits: assert the raw UTF-8 bytes of the single-group
response (`$res->body` vs `encode('UTF-8', ...)`, since `res->text` falls back to the
undecoded body), keep a one-line comment that the renderer handler must keep its
`$options` parameter (signatures enforce arity), and reword an "encoding" comment in
`JobTemplate.pm` to "serializing". Skipped as out of scope: pre-existing test
descriptions "… unicode characters encoded correctly" in the `content-type` subtest,
whose ASCII fixtures never exercised that claim.

## PR and follow-up

PR <https://github.com/os-autoinst/openQA/pull/8177> (base `master`, pushed to `okurz`,
fork tip `794777f9c` = local HEAD). Ticket 211032 got the PR URL as its only note and
status `Feedback`.

`/pr-watch` (10 cycles, 120 s) found no review comments and no new failures except
`webui-docker-compose`, which fails identically on `origin/master` HEAD `2ee727890`
(`devel:openQA/16.1`: `crypto-policies`/`openssh-clients` unsatisfiable), so it is an
external repo breakage and not caused by this change. Resume with
`/pr-watch 8177`; nothing to change in the PR, the remaining blockers are human
review/approval and that repo-side packaging conflict.
