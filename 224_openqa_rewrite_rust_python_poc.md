# 224: Rust+Python product-rewrite PoC for openQA (Hack Week 26)

Idea: <https://hackweek.opensuse.org/projects/rewrite-a-complete-product-in-rust-plus-python>
(project by okurz, Hack Week 26, goal G1: "Proof-of-concept of one bigger legacy
product rewritten in more modern Stack exists").

Numbering: 224 follows `tasks/review/223_switch_away_from_decommissioned_openid_default.md`.
No Redmine ticket: the request is the Hack Week project page.

## Motivation

The idea page lists an execution recipe, not a deliverable: pick a project, pick a
stack, plan the rewrite, segment it so individual components can be replaced while
the product keeps working, delegate slices to parallel agents, use on-premise
models only. openQA is the candidate product: ~40k lines of Perl under `lib/`,
a PostgreSQL schema, a Mojolicious frontend, a shell/Python tool surface.

Prior art in this repository, all single scripts, none component-sized:

- `tasks/078_rewrite_openqa_run_in_python.md`: `tools/openqa-run` in Python/Typer.
- `tasks/157_dump_db_python_rewrite_after_156.md`: `script/dump-db` in Python/Typer.
- `script/openqa-label-all` is already Python; `tools/check-markdown.py` too, both
  gated by `pyproject.toml` (`ruff`, `ty`, `vulture`) and the 100% coverage rule
  from plan 156.

This plan goes one step up: one bounded **component** per language, chosen by how
cheap its conformance oracle is, not by how attractive the rewrite looks.

## Scope: what "rewrite a complete product" can mean in one week

A full rewrite of openQA is not a Hack Week deliverable and would not be a Q1
deliverable either: `lib/OpenQA/WebAPI` (11.6k lines) plus `lib/OpenQA/Schema`
(8.8k) alone are the product, and a rewrite also replaces DBIx::Class schema
semantics, the Minion queue, and the isotovideo contract towards os-autoinst.

Deliverable is therefore the *machinery that makes slicing possible* plus two
running slices:

1. A seam inventory that names every replaceable component with its contract and
   its conformance oracle, and ranks them by rewrite risk.
2. One Rust slice and one Python slice, each reproducing an existing Perl
   behaviour under a differential harness, each packaged as an RPM, neither
   authoritative in production.
3. Written landing and stop criteria, so the PoC does not turn into dead code in
   the production repository.

### Non-goals (do not start these, even with spare capacity)

- No rewrite of `lib/OpenQA/WebAPI`, `lib/OpenQA/Schema`, `lib/OpenQA/Task`
  (Minion jobs) or the `lib/OpenQA/Worker` client.
- No schema or API change, no new database, no second scheduler.
- No Rust in the openQA production repository before the decision task; the PoC
  lives in its own checkout so `git diff origin/master` stays reviewable.
- No FFI between Perl and the new code in this window. The only permitted
  boundary is a subprocess with JSON (or the existing HTTP API).

## Component seams (measured 2026-11-26, `origin/master`)

| Component | Lines | Contract towards the rest of the product | Oracle quality | Verdict |
| :--- | ---: | :--- | :--- | :--- |
| `lib/OpenQA/Parser` | 1989 | text input (JUnit/XUnit/LTP/TAP/KTAP/IPA...) to normalized `result-N_*.json` | exact: `t/30-test_parser.t` fixtures plus real o3 uploads, no I/O | **PoC slice (Rust)** |
| `lib/OpenQA/Script` + `script/openqa-clone-job` | 513 | CLI args, stdout, exit codes, sequence of web API calls | exact: `t/09-job_clone.t`, `t/35-script_clone_job.t`, `t/40-openqa-clone-job.t` | **PoC slice (Python)** |
| `lib/OpenQA/CacheService` | 998 | HTTP endpoints (`/download`, `/jobs`, ...) plus cache directory state | medium: needs a fake web API and a filesystem diff | stretch slice (Rust) |
| `lib/OpenQA/Client` | 331 | HTTP client to the web API and the cache service | medium: recorded request/response pairs | helper for the Python slice |
| `lib/OpenQA/Scheduler` | 1102 | direct DB writes, Minion enqueue, job reservation | bad: DB state plus timing, no single output | reject |
| `lib/OpenQA/LiveHandler` + `WebSockets` | 935 | Mojolicious event loop, websocket protocol | bad: event-loop coupled, protocol versioned by clients | reject |
| `lib/OpenQA/WebAPI` | 11632 | everything user-visible | bad: cross-cutting, no bounded oracle | reject |
| `lib/OpenQA/Schema` | 8766 | PostgreSQL tables and migrations | bad: must stay, replacement is a data migration | reject |
| `lib/OpenQA/Worker` | 2797 | HTTP + websocket to the web UI, spawns isotovideo | bad: needs a real os-autoinst backend to be meaningful | reject for now |

Both selected slices are small enough for one week and have an oracle that is a
diff of two outputs, not a simulation of a running system. Both leave the Perl
implementation in place, so a failed slice costs nothing but the harness.

Honest value note: the Rust parser slice proves the capability, not a product
improvement: 2k lines of working Perl are not worth a second toolchain by
themselves. Task 6 is the gate that decides, and "park the PoC, keep the harness
design" is an acceptable outcome of the Hack Week.

## Rules every slice follows

1. **Freeze the contract first.** Name the observable surface (CLI args, stdout,
   exit codes, HTTP endpoints, file formats) and the tests that pin it today.
   Write those tests if they are missing before rewriting.
2. **Differential oracle.** A harness runs old and new on the same input and diffs
   the output. Corpus: repository fixtures plus real o3/osd data fetched read-only
   (job results, logs) via the public API.
3. **Perl stays authoritative.** The new implementation is opt-in (separate
   binary, separate repo) until the harness is green on the whole corpus and a
   maintainer approves the switch.
4. **One switch, one deletion.** When a component is switched, the old code and
   the switch are deleted in the same commit series; the parity harness moves into
   the normal test suite and stays there.
5. **No cloud in the loop.** Reproducing the work must work with on-premise
   models only; record endpoint names, never credentials, in the write-up.

## Parallel-agent ownership (no shared files between agents)

| Agent | Owns | Must not touch |
| :--- | :--- | :--- |
| A | Rust slice: parser crate, its tests, its fixtures | harness, Python slice, docs |
| B | Python slice: clone-job port, its tests | harness, Rust slice, docs |
| C | parity harness (`tools/rewrite-parity`), corpus capture | both slices' code |
| D | seam inventory ADR, packaging spec, write-up | all code |

Only agent D writes into the openQA checkout; A, B, C work in the PoC checkout.

## Tasks

### Task 1: seam inventory as ADR

Commit in openQA: `docs: record openQA rewrite seams and slice selection`

- Create `docs/adr/0001-component-seams-and-rewrite-slices.md` (first ADR, see the
  domain-docs convention) from the table above, extended with the per-component
  reasoning and the rejected candidates.
- Record the pair of selected slices, the parity oracle of each, and the
  non-goals.
- Acceptance: the ADR answers "why not the scheduler/WebAPI" without referring to
  this plan, and names line counts plus test files for every row.
- Test impact: none, docs-only; `make test-markdown` and `make test-checkstyle`
  must stay green.

### Task 2: parity harness

Commit in openQA: `test: add a parity harness for component rewrites`

- `tools/rewrite-parity` (Python, `ruff`/`ty` clean, 100% coverage like the rest
  of the Python surface): runs two commands over a corpus directory, compares
  stdout, exit code and a normalized output tree, prints per-item diffs, exits
  non-zero on any mismatch.
- `tests/` coverage as required by plan 156's gate; no new runtime dependency.
- Corpus: `t/data` fixtures for the parser slice; a recorded fixture set for the
  clone-job slice; real o3 data only through a documented fetch script that is
  not part of the test run.
- Acceptance: `tools/rewrite-parity --corpus t/data/parser-corpus --old ... --new
  ...` reports a mismatch for a deliberately broken command and success for the
  identity case.

### Task 3: Rust parser slice

Commit in the PoC checkout only: `feat: add rust result parser with perl parity`

- Crate `openqa-result-parser`: reads JUnit/XUnit/LTP/TAP/KTAP/IPA inputs, writes
  the same normalized JSON as `OpenQA::Parser`, exposes one subcommand per format.
- Test corpus from `t/30-test_parser.t` (`t/data/junit-results.xml`,
  `junit-results-fail.xml`, ...) plus at least 20 real result archives from o3.
- Acceptance: parity harness green on the whole corpus; the Perl test file's
  expectations are the specification, not the Rust code's own unit tests alone.

### Task 4: Python clone-job slice

Commit in the PoC checkout only: `feat: port openqa-clone-job to python`

- Port `lib/OpenQA/Script/CloneJob.pm` behind the same CLI (`--help` text and
  option names preserved), using the existing Python toolchain conventions from
  plans 078/157.
- Oracle: replay the request sequence of `t/09-job_clone.t`,
  `t/35-script_clone_job.t`, `t/40-openqa-clone-job.t` against a recorded mock web
  API and diff stdout plus the resulting request log.
- Acceptance: identical stdout and exit codes for every case in those tests;
  `ruff`, `ty` and the parity harness are green.

### Task 5 (stretch): Rust cache-service download path

Commit in the PoC checkout only: `feat: prototype cache download in rust`

- Only if Tasks 2-4 are green and time remains: the `/download` path of
  `lib/OpenQA/CacheService` as an axum/tokio service, with the Perl daemon's cache
  directory layout and locking as the contract.
- Acceptance: parity harness green on a fake web API, and a documented statement
  of what does not match (locking granularity, retry semantics).

### Task 6: packaging and landing decision

Commits: `build: package the rewrite poc` (PoC checkout), then a decision note in
the ADR (openQA checkout)

- RPM specs for both slices (`%cargo_build` with vendored crates, `%pyproject_wheel`)
  and one local `osc build` to prove the toolchain exists in openSUSE; the
  vendoring approach is the risk, so record the exact missing pieces rather than
  assuming a solution.
- Decision recorded in the ADR: merge a slice into openQA behind a switch, or park
  the PoC. Merge requires a named maintainer owner, parity harness in CI, CI
  runtime cost, and the packaging above. Parking keeps the harness and the ADR and
  archives the PoC checkout with the corpus.
- Acceptance: either a PR in openQA that contains only the ADR plus harness (no
  Rust code), or a closed decision with the reason.

### Task 7: write-up

- Update the Hack Week project page with results and links, plus a short
  `docs/adr` cross-reference; if a slice is parked, state the measurable reason.
- Acceptance: the page states what ran, what did not, and what a second week would
  buy; no claim beyond the parity corpus.

## Acceptance

- **AC1:** `docs/adr/0001-component-seams-and-rewrite-slices.md` exists, ranks at
  least six components with lines, contract, oracle and verdict.
- **AC2:** `tools/rewrite-parity` runs with one command, prints per-item diffs,
  fails on mismatch, and is covered by tests.
- **AC3:** Rust slice output is byte-identical (modulo documented ordering) to
  `OpenQA::Parser` for the whole corpus, including at least 20 real o3 archives.
- **AC4:** Python slice reproduces `openqa-clone-job` stdout, exit codes and
  request sequence for all cases of the three existing clone-job test files.
- **AC5:** both slices build as RPMs locally; every remaining gap is named
  explicitly, no silent `--no-verify`/`--offline` workaround.
- **AC6:** `git diff origin/master` in openQA after all tasks contains only the
  ADR and the harness: no production behaviour change, no Rust crate.
- **AC7:** Hack Week project page updated with results, and every claim traceable
  to a command in the plan.

## Gates

Before each commit in openQA: `make tidy`, `make test-checkstyle`,
`make test-unit-and-integration TESTS=t/30-test_parser.t` (Task 3 review),
`tools/rewrite-parity` on the repo corpus; for Python additions `make
test-python-unit` once plans 156/220 are merged, otherwise
`python3 -m pytest tests/` with coverage. After each commit: `make test-gitlint`.
In the PoC checkout: `cargo test`, `cargo clippy -- -D warnings`, `ruff check`,
`ty check`, parity harness.

## Approvals

| Decision | Approver | Date |
| :--- | :--- | :--- |
| PoC code lives in a separate checkout, not in openQA | pending | - |
| Parser and clone-job as the two slices | pending | - |
| Rust toolchain in openQA CI at all (needed only for a merge) | pending | - |
| Read-only use of o3/osd production data as corpus | pending | - |

## Risks

- **Second toolchain.** Rust in openQA means OBS vendoring, a second security
  update stream and no shared libraries with the Perl code. Mitigation: Task 6
  decides, and the default outcome is parking.
- **Harness rot.** A parity harness that only exists in a PoC checkout is dead
  after two weeks. Mitigation: the harness is the only artefact proposed for a
  merge into openQA, independent of the slices.
- **Corpus drift.** Real o3 archives are a moving target; pin counts and hashes in
  the write-up, keep downloads out of the test run.
- **Parallel agents.** Two agents editing one harness produce unreviewable diffs;
  the ownership table is binding.
- **On-premise models.** Model availability decides throughput, not correctness;
  if model access is unavailable the plan degrades to Task 1 plus Task 2.

## Out of scope / follow-up

WebAPI, Schema, Scheduler, Minion tasks, Worker client, os-autoinst backends, and
the frontend. If a slice lands, the next candidates in ranked order are the cache
service and the job clone path of the web API; a Worker client in Rust needs a
separate plan with a real backend in the loop.

## Session starter

```
Execute tasks/224_openqa_rewrite_rust_python_poc.md (openQA repo, Hack Week 26).
Load skills: openqa, perl-dev, python-dev, testing, rpm-packaging, git-workflow.
Read the plan fully, then `git status` before acting.
Task 1 writes docs/adr/0001-component-seams-and-rewrite-slices.md and nothing else;
re-measure the line counts and test file names instead of trusting the table.
Task 2 adds tools/rewrite-parity plus tests in this repo. Tasks 3-5 run in a
separate PoC checkout: no Rust crate and no ported script enters openQA before
Task 6's approval.
Never let the Perl implementation lose authority: the switch and the deletion of
old code are one commit series, and only after a green parity corpus.
```
