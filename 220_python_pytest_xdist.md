# 220: Parallel Python tests via pytest-xdist

Follow-up to `156_python_coverage_and_type_checks.md`. Numbering: 220 is the
next free sequential number after `219_poo210483_archived_aware_results_retention.md`.

## Context

Plan 156 wired `test-python-unit` into `make test` and `make test-checkstyle`
with 100% statement+branch coverage, but deliberately left pytest-xdist out. The
reason is size, not tooling:

| Suite on 2026-11-25 | tests | serial wall time |
| :------------------ | :---- | :--------------- |
| openQA (this repo)  | 36    | 0.47 s, 0.48 s   |
| qem-bot (reference) | 934   | 6.13 s           |

Measured in the 156 worktree (`~/local/os-autoinst/oqa-156-python-checks`,
36 tests, 16 CPUs): `-n 4` 0.97 s, `-n auto` 1.18 s, 1.20 s. Parallelism is a
2–2.5x _slowdown_ at this size because every worker pays the ~0.2 s
interpreter/pytest startup again. The repository review checklist has the
matching rule: drop a conditional `pytest -n auto` while the suite finishes in
hundredths of a second.

Reference implementation in `~/local/openSUSE/qem/qem-bot` (which has the suite
size to justify it):

```
PYTEST_XDIST := $(shell $(PYTHON_RUN) python3 -c "import xdist" 2>/dev/null && echo "-n auto" || echo "")
test-unit:
	$(UNSHARE) $(PYTHON_RUN) python3 -m pytest $(PYTEST_XDIST) --cov --cov-report=xml --cov-report=term-missing
```

and `pytest-xdist==3.8.0` pinned in its `[dependency-groups] dev`.

## Trigger to execute this plan

Execute when the serial `make test-python-unit-no-coverage` runtime exceeds
roughly 10 s, or when the suite passes ~100 tests. Re-measure before starting;
the numbers above are the baseline to compare against.

## Tasks

### Task 1: declare the dependency

Commit: `build: add pytest-xdist to the python test dependencies`

- `dependencies.yaml` `test_requires` gains `python3-pytest-xdist`, then
  `make update-deps` regenerates `dist/rpm/openQA.spec` (do not edit the macro by
  hand).
- `pyproject.toml` `[dependency-groups] dev` gains `pytest-xdist`.
- Availability verified from distribution metadata on 2026-11-25: Tumbleweed has
  `python313-pytest-xdist`/`python314-pytest-xdist` providing
  `python3-pytest-xdist`; Leap 15.6 has `python3-pytest-xdist` and
  `python311-pytest-xdist`. No packaging work is required, unlike `ty`.

### Task 2: enable parallel execution when the plugin is present

Commit: `build: run python tests in parallel when pytest-xdist is available`

- Makefile: `PYTEST_XDIST := $(shell $(PYTHON) -c "import xdist" 2>/dev/null && echo "-n auto" || echo "")`,
  following qem-bot so a checkout without the plugin still runs the tests.
- `test-python-unit` and `test-python-unit-no-coverage` pass `$(PYTEST_XDIST)`.
- Keep `--cov-report=term-missing` single-valued: pytest-cov collects per worker
  and combines before reporting, so the 100% `fail_under` must be checked with
  `-n auto` and not only serially.

### Task 3: verify the gate under parallelism

- `make test-python` and `make test-python-unit-no-coverage` twice each, to catch
  ordering flakiness.
- `python3 -m pytest -n auto --cov --cov-report=term-missing`: statement and
  branch numbers must equal the serial run (36 tests, 131 statements, 26
  branches, 100%).
- `make test-checkstyle` and `git status --porcelain`.

## Acceptance

- `make test-python` reaches 100% with `-n auto` and with the plugin absent
  (`PYTHON='python3 -c "import sys; sys.exit(1)"'`-style simulation is not
  needed; uninstall or rename the plugin once to confirm the fallback).
- No test depends on module-level state shared between tests:
  `script/openqa-label-all` keeps `openqa_cmd`/`args` module globals, reset per
  test by the `_reset_module_globals` fixture; workers are separate processes, so
  isolation improves, but any future test relying on import-time state must be
  fixed instead of pinned to one worker.
- CI wall time drops rather than grows: compare the `checkstyle` job duration
  before and after.

## Gates

Before each commit: `make tidy`, `make test-python-static-checks`. After each
commit: `make test-gitlint`, and after the last one `make test-checkstyle`.
`xt/45-make-update-deps.t` needs a clean tree, so run `make test-checkstyle`
after the commit, not before.

## Approvals

| Decision                                                        | Approver | Date |
| :-------------------------------------------------------------- | :------- | :--- |
| Defer xdist in plan 156 because 36 tests take 0.47 s serially    | okurz    | 2026-11-25 |
| Revisit once the suite exceeds ~100 tests or ~10 s serial runtime | pending  | -    |

## Session starter

```
Execute tasks/220_python_pytest_xdist.md (openQA repo).
Load skills: python-dev, testing, git-workflow, openqa.
Base: origin/master with plan 156 merged (make test-python gating 100%).
First re-measure: /usr/bin/time -f %e python3 -m pytest -q, and only continue
if the serial runtime is >= 10 s; otherwise report the measurement and stop.
Then Task 1 -> Task 3 in order, one commit per task, running the per-commit
gates and comparing serial vs -n auto coverage numbers.
```
