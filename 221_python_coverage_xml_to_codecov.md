# 221: Publish Python coverage.xml to codecov

Follow-up to `156_python_coverage_and_type_checks.md`. Numbering: 221 follows
220 (`220_python_pytest_xdist.md`); no ticket, scope is local CI/reporting.

## Context

Plan 156 makes `make test-python-unit` gate the Python surface at 100%
statement and branch coverage through `[tool.coverage.report] fail_under = 100`
plus `--cov`, wired into `make test` and `make test-checkstyle`, so the
CircleCI `checkstyle` job already enforces it. Deferred was the _reporting_
half: a `coverage.xml` upload to codecov.

Current codecov wiring, `.circleci/config.yml`:

- jobs `checkstyle`, `t`, `api`, ... persist `cover_db_*` to the workspace;
- the dedicated `codecov` job merges them (`cover -write cover_db cover_db*`),
  runs `make coverage-report-html`, uploads exactly one file via the orb
  `codecov/codecov@6.0.0` (`files: cover_db/codecov.json`), then runs
  `./tools/check-line-coverage cover_db/codecov.json`;
- `codecov.yml`: `project.default` target `100.0`, `threshold: 0`,
  `changes: false`, a `patch` status, no flags, and
  `fixes: - "/home/circleci/openQA::"`.

Reference implementation in `~/local/openSUSE/qem/qem-bot`:

- `test-unit`: `--cov --cov-report=xml --cov-report=term-missing`;
- `coverage.xml` ignored in `.gitignore`;
- GitHub Actions uploads it with `codecov/codecov-action` (`files: coverage.xml`);
- `codecov.yml` additionally sets `coverage.range: 80..100`.

The openQA case is harder than the qem-bot one because two toolchains (Perl
`Devel::Cover` and Python `coverage`) feed one codecov project that is
currently pinned at exactly 100%.

## Tasks

### Task 1: emit coverage.xml

Commit: `build: emit python coverage.xml`

- `Makefile`: `PYTEST_COVERAGE_ARGS ?= --cov --cov-report=term-missing --cov-report=xml`
  (one flag list, so `fail_under` and the XML describe the same run).
- `.gitignore`: `coverage.xml` (and `htmlcov/` only if a HTML report target is
  added later).
- Acceptance: `make test-python` still reaches 100%, writes `coverage.xml`, and
  leaves `git status --porcelain` empty.

### Task 2: separate the Python coverage in codecov

Commit: `ci: upload the python coverage report with its own codecov flag`

- `.circleci/config.yml`: persist `coverage.xml` from the `checkstyle` job
  (`persist_to_workspace`) and extend the `codecov` job's upload to both
  `cover_db/codecov.json` and `coverage.xml`, tagging the Python report with its
  own flag (verify the exact parameter name of orb `codecov/codecov@6.0.0`
  before merging; the older orb used `flags:` under `codecov/upload`).
- `codecov.yml`: give each toolchain its own status instead of merging them into
  `project.default`, e.g. `flags: perl: paths: [lib, t]` and
  `flags: python: paths: [script, tools]`, with a per-flag `project` status that
  keeps `target: 100.0, threshold: 0`. Without flags, Python files would start
  influencing the Perl status, the `patch` status would gate Python-only
  changes, and PR comments would appear for them.
- Acceptance: a PR touching only `script/` or `tools/` shows a Python flag in the
  codecov comment and no change to the Perl project number; the `checkstyle` job
  still uploads nothing itself.
- Note: `script/` mixes Perl and Python files, so file paths alone cannot split
  the flags cleanly; set the Python flag at upload time rather than inferring it
  from paths.

### Task 3: keep the report non-authoritative

- The gate stays `fail_under = 100` in `pyproject.toml`, executed in `make
  test-python-unit`; the codecov upload must not become the only signal, and a
  codecov outage must not fail the `checkstyle` job (the upload lives in its own
  job already).
- `tools/check-line-coverage` continues to consume only the Perl JSON.

## Acceptance

- `make test-python` writes a `coverage.xml` whose `<sources>` are the repo
  root and whose classes are `script/openqa-label-all` and
  `tools/check-markdown.py` (plus future files).
- `coverage.xml` and `.coverage` stay out of `git status`.
- The codecov PR comment reports two flags, Python at 100%, and the Perl project
  target stays `100.0` with `threshold: 0`.

## Gates

Before each commit: `make tidy`, `make test-python`, `make test-python-static-checks`.
After each commit: `make test-gitlint`; for Task 2 also `make test-checkstyle` and
a real PR run to confirm the codecov comment. `xt/45-make-update-deps.t` needs a
clean tree, so `make test-checkstyle` runs after the commit.

## Approvals

| Decision                                                              | Approver | Date |
| :-------------------------------------------------------------------- | :------- | :--- |
| Defer coverage.xml and codecov wiring in plan 156                     | okurz    | 2026-11-25 |
| Per-flag codecov statuses instead of merging both toolchains          | pending  | -    |
| Always emit coverage.xml from `test-python-unit` (qem-bot behaviour)   | pending  | -    |

## Risks

- Adding Python files to the unfiltered codecov project number is the default if
  flags are skipped, and the existing `target: 100.0, threshold: 0` would then
  fire on unrelated PRs.
- A second required check on Python coverage duplicates the local gate; the only
  new information is the per-PR annotation, so the upload stays reporting-only.
- `coverage.xml` in the repository root is a build artifact; it must never be
  committed (`.gitignore` in Task 1) and must not be picked up by
  `pyfiles`/`vulture`.

## Session starter

```
Execute tasks/221_python_coverage_xml_to_codecov.md (openQA repo).
Load skills: python-dev, testing, git-workflow, openqa.
Base: origin/master with plan 156 merged.
Task 1 (emit coverage.xml + gitignore), then Task 2 (CircleCI workspace,
upload flags, codecov.yml per-flag statuses), then Task 3 verification.
Before Task 2 check the actual parameter names of orb codecov/codecov@6.0.0 in
its source instead of guessing, and state the findings in the commit body.
Do not turn the codecov upload into a gate that fails the checkstyle job.
```
