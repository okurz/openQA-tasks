# 229 — PR CI green unless the PR regressed something

Ticket: <https://progress.opensuse.org/issues/211071>. Related: 16.1 container switch
`a5480396e` (poo#209775). Numbering: 229 follows
`tasks/228_poo199232_responsiveness_under_parallel_uploads.md`.

## Context

On 2026-11-27 every PR was red in `compose / webui-docker-compose` with

```
- the to be installed openQA-…-lp161.9992.1.x86_64 requires 'openssh-clients',
  but this requirement cannot be provided
```

Measured cause, none of it in any PR:

| artifact | state |
|---|---|
| `docker.io/opensuse/leap:16.1` | OBS rebuild 2026-11-26 17:43, `crypto-policies` 160100.**3.1** |
| `registry.opensuse.org/opensuse/leap:16.1` | same OBS package, build 2026-11-19, `crypto-policies` 160100.**2.1** |
| `distribution/leap/16.1/repo/oss` repomd | 2026-11-25 10:09, still `crypto-policies-scripts` 160100.**2.1** |

The base image is newer than the published repository: `patterns-base-fips` (in the
image) pulls `crypto-policies-scripts` as soon as `openssh-clients` is installed, the
only published `crypto-policies-scripts` pins `crypto-policies = 2.1`, and 3.1 is
installed, so zypper declares even `openssh-clients` unresolvable. The skew covers
several packages (`zypper dup --dry-run` wants to downgrade `curl` as well), i.e. one
releng publish lag, not one bad dependency.

## Problem statement

Invariant to reach: **a required check may only depend on (a) the PR's content, (b) an
immutable pin, or (c) a snapshot guaranteed consistent with (a).**

Current violations, both in checks that are merge gates via `.mergify.yml`
(`status-success=webui-docker-compose`, `#check-failure=0`):

| check | reads | can flip without a diff |
|---|---|---|
| `compose / webui-docker-compose` | Docker Hub base image + live distro and `devel:openQA` repositories | yes |
| `check-helm-chart / install-chart` | `…/containers16.0/openqa_*:latest` | yes (image rebuilt from master) |

`check-containers`, `javascript`, `checklist`, `commit-message-checker` are PR-scoped;
`prove` is `workflow_dispatch` only.

Checked and already covered: `.obs/workflows.yml` gained the `16.1` repository in
`e2a82b6ba ci: Enable packaging checks for Leap 16.1`, so PR projects build against
16.1 from a coherent OBS snapshot. No change needed there.

## Decision

Gate the environment-bound checks on relevance, keep the job itself always running, and
keep the install verification where the inputs are coherent.

- Relevance, not `on.pull_request.paths`: a workflow that never starts reports no
  status, so a required check stays "Expected" and `.mergify.yml`'s
  `status-success=webui-docker-compose` / `#check-success>=39` never match. The job
  must run on every PR and report success when the PR cannot influence it.
- Job-level gating is also wrong here: a skipped job reports `skipped`, which is
  neither a success nor a failure. Gate the expensive steps with `if:` instead.
- Keep the install from live repositories for container-touching PRs (it is the only
  place that verifies the published container recipes build) and accept that such a PR
  can be red during an upstream publish window; the author is the right person to judge
  it, and there are now few of them.
- No `zypper --allow-downgrade`/`dup` in `container/*/Dockerfile*`: those files are the
  published container recipes (`devel:openQA/openQA_container_*` download them from
  master), so the flag would hide future skew inside released images.
- No switch to `registry.opensuse.org` base images as a fix: same OBS package, older
  build, breaks identically once that tag catches up.

## Atomic tasks

### T1 — Gate the compose build on container changes

- **Files**: `.github/workflows/compose.yml`
- **Objective**: detect relevance from the PR's changed files with
  `gh api --paginate repos/$GITHUB_REPOSITORY/pulls/$PR/files` (no deep clone, no new
  action dependency; `gh` is preinstalled and used the same way in
  `.github/workflows/obs-helper.yaml`). Relevant: `container/`,
  `tools/test_containers_compose`, the workflow itself. Push and scheduled runs always
  build. Run `make test-containers-compose` only when relevant, and print the base image
  build date plus the Leap distro `repomd` revision on failure so a solver conflict is
  classifiable in one look.
- **Verification**: `make test-yaml`; run the relevance snippet locally against a
  container PR and a non-container PR and compare with their file lists.
- **Commit**: `ci(compose): Only build containers when container files change`

### T2 — (dropped) Run the container build nightly

Dropped after review: `push` stays limited to master and runs the build
unconditionally, so every merge already rebuilds the containers; a nightly run would
only add coverage on a day without any push, at ~60 runner-minutes per day. AC2 of the
ticket was updated accordingly.

### T3 — Gate the helm chart install on chart changes

- **Files**: `.github/workflows/check-helm-chart.yml`
- **Objective**: same relevance detection for `install-chart` (relevant:
  `container/helm/`, `tools/test_helm_chart`, `tools/retry`, the workflow), because it
  pulls moving `:latest` images that are rebuilt from master. `lint-chart` stays
  unconditional: it only reads repository content.
- **Verification**: `make test-yaml`; local relevance-snippet run against a chart PR and
  a non-chart PR.
- **Commit**: `ci(helm): Only install the chart when chart files change`

### T4 — (dropped) OBS 16.1 in PR projects

Already on master: `e2a82b6ba ci: Enable packaging checks for Leap 16.1` added the
`16.1` repository to `.obs/workflows.yml`, i.e. PR projects build against 16.1 from a
coherent OBS snapshot. Earlier notes claiming this gap came from a stale checkout.

## Gates

- `make test-yaml` (yamllint `--strict` over all tracked YAML) after every commit.
- `make test-gitlint` after every commit.
- `actionlint` (via `podman run --rm -v $PWD:/repo:ro -w /repo
  docker.io/rhysd/actionlint:latest -shellcheck= <file>`) for both changed workflows.
- No Perl/JS change, so no unit test adaptation is required; the plan's "new test" is
  the relevance detection, verified against real PR file lists (`gh api
  repos/os-autoinst/openQA/pulls/<n>/files`) for one container, one chart and several
  unrelated PRs.

## Known residuals

- A pull request that does change `container/**` can still be red while a releng
  publish window is open; that is the accepted cost of keeping the real Dockerfiles in
  the PR path.
- `tools/static_check_containers` runs `hadolint/hadolint:latest`, so a new upstream
  hadolint release can fail an unrelated PR. Deliberate for now: lint should stay
  current, and the failure names the rule.
- The failure diagnostic is inline bash in `compose.yml`, so `test-shellcheck`/`test-shfmt`
  do not lint it (`$(shellfiles)` covers `script/* t/* container/worker/*.sh tools/*`).
  Extracting it to `tools/report_container_state` would buy lint and a test, at the cost
  of stubbing `docker` and `curl`; deferred until the diagnostic changes again.

## Out of scope (recorded, not forgotten)

- Pinning `container/*/Dockerfile*` base images and helm image tags by digest: needs an
  update bot and a check that OBS accepts a digest-pinned `FROM`; it only removes the
  base-image half of the skew anyway.
- Building the container packages in OBS PR projects: their `_service` fetches
  `raw.githubusercontent.com/.../master`, so a PR branch is not what gets built.
- Moving the `zypper in` from PR CI to OBS-published images: removes the last residual
  case (a container PR during a publish window) at the cost of PR-level install
  coverage.

## Session starter

`git worktree add -b feature/229_poo211071_pr_ci_green_unless_pr_regressed ../worktrees/openQA-229-ci-invariant origin/master`,
then T1 → T2 → T3, one commit each, with the gates above.

## Result

Branch `feature/229_poo211071_pr_ci_green_unless_pr_regressed` in worktree
`~/local/worktrees/openQA-229-ci-invariant`, from `origin/master` (2ee727890):

| commit | change |
|---|---|
| `802a34cb9` | `ci(compose): only build containers when container files change` |
| `1af03b875` | `ci(helm): only install the chart when chart files change` |

Shared helper `tools/pr_files_match` decides relevance from `gh api --paginate
…/pulls/<n>/files`; `t/48-pr_files_match.t` covers absent pull request number, match,
non-match, unreadable pull request (fail open), invalid pattern (exit non-zero),
endpoint and pagination, and one fixture per `RELEVANT` alternative in both workflows
(read from the workflows themselves). `push` is limited to master so an in-repo branch
push cannot bypass the gate for its pull request.

Verified:

- `make test-unit-and-integration TESTS=t/48-pr_files_match.t` passes (26 tests).
- `make test-unit-and-integration TESTS="xt/00-tidy.t xt/02-perlcritic.t"` passes.
- `make test-yaml`, `make test-shellcheck`, `make test-shfmt`, `make test-gitlint`
  pass; `make test-checkstyle-standalone` passed before the test file was added.
- `actionlint -shellcheck=` passes for both changed workflows (the remaining
  shellcheck notices are pre-existing `SC2086` on unquoted `$REGISTRY_PATH`).
- Relevance detection against real PR file lists: `#8062` (16.1 containers) and `#7928`
  (`container/openqa_data/...`) build; `#8175`, `#8176`, `#8038`, `#7908`, `#8041` skip.
- Failure diagnostic run locally: prints base image build dates and
  `openSUSE Leap 16.1 repository revision 1795601351, published 2026-11-25T10:09:11Z`,
  i.e. it names today's cause in one line.

T4 dropped, see above: master already configures the 16.1 OBS PR repository.

## Blocked

Upstream tracking: <https://bugzilla.opensuse.org/show_bug.cgi?id=1292245> (openSUSE
Distribution, Containers, Leap 16.1).

Condition: the compose build of this branch fails on the same upstream cause the change
classifies, because the branch touches `tools/pr_files_match` and `compose.yml` and thus
runs the gated build. Run 46133096973 (`webui-docker-compose`, 2026-11-28) failed with
`crypto-policies-scripts 160100.2.1 requires crypto-policies = 160100.2.1`; the new
diagnostic printed `openSUSE Leap 16.1 repository revision 1795601351, published
2026-11-25T10:09:11Z`.

Read-only verification:

```
curl -sL https://download.opensuse.org/distribution/leap/16.1/repo/oss/repodata/repomd.xml | grep -o '<revision>[0-9]*'
```

Blocker gone once that revision is newer than `1795601351` (and
`crypto-policies-scripts-20250714.cd6043a-160100.3.1` is served).

Resume: `gh run rerun --failed 46133096973 --repo os-autoinst/openQA`; no code change is
planned for this.

A detached watcher polls the PR every 15 minutes for up to 7 days
(`~/.cache/pr-watch/openQA-8180/watch.sh`, pid in `watcher.pid`, log `watch.log`). It
reruns the failed compose job exactly once when the Leap 16.1 revision exceeds
`1795601351`, records new reviews/comments in `ACTIONABLE`, and exits when the pull
request leaves `OPEN`. Inspect with `tail -f ~/.cache/pr-watch/openQA-8180/watch.log`;
stop with `kill "$(cat ~/.cache/pr-watch/openQA-8180/watcher.pid)"`.
