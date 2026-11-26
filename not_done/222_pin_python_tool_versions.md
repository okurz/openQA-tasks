# 222: Pin the Python tool versions (not planned)

Status: **not planned**. Nobody is working on this and nothing requires it today.
Parked so that a future contributor who does want a reproducible Python
toolchain finds the analysis instead of redoing it.

Follow-up to `156_python_coverage_and_type_checks.md` and to the
`build: declare python tool version floors` commit, which deliberately chose
version floors over exact pins. Numbering: 222 is the next free sequential
number after `221_python_coverage_xml_to_codecov.md`.

## Why this is parked

Plan 156's `build:` commit declares `>=` floors in `dependencies.yaml`
(`python3-ruff >= 0.11.13`, `python3-ty >= 0.0.4`, `python3-vulture >= 2.15`,
taken from Leap 16.0) and `make test-python-tool-versions` fails when an
installed tool is older than its floor. That prevents the dangerous direction
(an old local tool silently passing checks the CI image fails) but is not
reproducible: every environment above the floor is accepted.

Measured on 2026-11-25:

| Tool | local Tumbleweed-Slowroll RPM | local `~/bin` | Leap 16.0 OSS | CI `openqa_ci` |
| :--- | :---------------------------- | :------------ | :------------ | :------------- |
| ruff | 0.17.3 | - | 0.11.13 | Tumbleweed snapshot at image build |
| ty | 0.0.92 | 0.0.110 (not an RPM) | 0.0.4 | same |
| vulture | 2.16 | - | 2.15 | same |
| pytest / pytest-cov | 9.0.3 / 7.1.0 | - | 8.3.5 / 5.0.0 | same |
| gitlint | 0.19.1 | - | 0.18.0 | same |

The local `ty` binary being 18 releases ahead of the distro package is exactly
the drift this plan would remove. With `[tool.ruff] preview = true` and ~40
selected rule categories, every ruff release changes which rules run, so
"green locally, red in CI" and the reverse are both normal today.

Three producers feed those tools: `dependencies.yaml` → `openQA-devel` → the
`openqa_ci` image, and the contributor's own distro. Pinning in
`dependencies.yaml` controls the first two only.

## What the plan would do

### Task 1: determine the pin values

- Read the versions from the image CI actually uses, not from the repository:
  `podman run --rm registry.opensuse.org/devel/openqa/containers/opensuse/openqa_ci:latest rpm -q python313-ruff python313-ty python313-vulture python313-pytest python313-pytest-cov`.
- Record them in the plan before changing anything; they move with every
  Tumbleweed snapshot.

### Task 2: pin the style-check tools

Commit: `build: pin python style-check tool versions`

- `dependencies.yaml` `style_check_requires`: replace the `>=` floors with
  `python3-ruff: '== <version>'`, `python3-ty: '== <version>'`,
  `python3-vulture: '== <version>'`, then `make update-deps`. The repository
  already pins a Perl tool this way (`perl(Perl::Tidy): '== 20260826'`), and the
  dependency cron is the mechanism that bumps such pins.
- Verify `make test-python-tool-versions` reports exactly the pinned versions in
  the CI image.

### Task 3: make the devel package Tumbleweed-only

This is the precondition that makes Task 2 possible, and the reason this plan is
not a one-line change.

- An unsatisfiable `Requires` of any subpackage fails the **whole** build on that
  distribution, so `python3-ruff == 0.17.3` would break the Leap 16.0 builds of
  `openQA`, `openQA-worker`, `openQA-client` and `openQA-common`, not just
  `openQA-devel`.
- Change the `%bcond_without devel_package` guard in `dist/rpm/openQA.spec` so
  the two devel subpackages are built on Tumbleweed only. The current guard is
  `%if 0%{?is_opensuse} && 0%{?suse_version} < 1600 → with`, i.e. Leap 16.0
  builds them today. Determine the correct discriminator empirically on both
  distributions (`rpm --eval '%{?is_opensuse} %{?sle_version} %{?suse_version}'`)
  instead of assuming that Tumbleweed has no `%sle_version`.
- Acceptance on OBS: Leap 15.6 and Leap 16.0 still build openQA, -common,
  -client, -worker; only the devel subpackages disappear there.

### Task 4: document the consequence

- `AGENTS.md` and `docs/Contributing.md`: the Python toolchain is the pinned one
  from `openqa_ci`; contributors on Leap use the container
  (`make run-tests-within-container`) instead of a distro `openQA-devel`.
- State the residual gap: a contributor with a `pip`/`pipx`/`uv`-installed ruff
  is still outside the pin, and only `make test-python-tool-versions` catches
  that, by comparing against `dependencies.yaml`.

## Acceptance

- In the CI image: `make test-python` and `make test-python-tool-versions` pass
  and report exactly the pinned versions.
- Locally on Tumbleweed with the same versions: identical ruff/ty diagnostics on
  an unchanged tree.
- OBS: Leap 15.6 and Leap 16.0 builds green without the devel subpackages;
  Tumbleweed builds the devel subpackages with the pinned dependencies.
- `git status --porcelain` clean after `make test-python`.

## Risks

- Pin churn: Tumbleweed updates ruff and ty weekly, so each update needs a
  dependency-bump commit before CI and `openQA-devel` resolve again. Preview
  rules make pins stale faster than for stable rule sets.
- `ty` is 0.0.x: its diagnostics change release to release, so a pin is a
  snapshot of a moving target, and an old pin may not even accept the
  `--python` flag that `test-python-types` uses.
- Losing `openQA-devel` on Leap 16.0 removes the documented distro-based dev
  setup there; the container becomes the only supported path.
- A pin does not constrain contributors' own installs, so the version report
  stays necessary.

## Alternatives considered

- **Tool virtualenv (`uv`/`pipx`) for ruff/ty/vulture only**, RPMs for runtime
  dependencies and CI. This is what `../openSUSE/qem/qem-bot` does
  (`uv.lock` + `PYTHON_RUN` + `check-tool-versions`); it gives exact parity on
  any distribution but adds a second dependency channel, network access at
  setup, and contradicts openQA's packaging-first convention.
- **Drop `preview = true`**: reduces rule churn, but all 16 selectors in
  `[tool.ruff.lint] ignore` and `per-file-ignores` are preview-gated names
  (verified: each is rejected without preview), so they would have to be
  rewritten as rule codes and the findings re-baselined repo-wide. This is a
  plan of its own and it *reduces* what CI catches today.

## Gates

Before each commit: `make tidy`, `make test-python`, `make update-deps`
(idempotent). After each commit: `make test-gitlint`, `make test-checkstyle`
(`xt/45-make-update-deps.t` needs a clean tree), plus an OBS build check for
Leap 16.0 and Tumbleweed.

## Approvals

| Decision                                                        | Approver | Date |
| :-------------------------------------------------------------- | :------- | :--- |
| Floors instead of pins in plan 156 (this plan therefore parked)  | okurz    | 2026-11-25 |
| Pinning the toolchain at all                                     | pending  | -    |
| Making the devel subpackages Tumbleweed-only                     | pending  | -    |

## Session starter

```
Execute tasks/not_done/222_pin_python_tool_versions.md (openQA repo).
This plan is not approved; before starting, ask for approval of the two
pending rows (pinning at all, devel subpackages Tumbleweed-only).
Load skills: python-dev, testing, git-workflow, rpm-packaging, openqa.
Base: origin/master with plan 156 merged (floors in place).
Task 1 (read versions from the openqa_ci image), Task 2 (exact pins), Task 3
(devel bcond + OBS verification on Leap 15.6/16.0/Tumbleweed), Task 4 (docs).
Do not skip Task 3: exact pins without it break every Leap 16 build.
```
