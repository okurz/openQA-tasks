# Responsiveness under parallel uploads: app code vs. web proxy

Related: poo#199232 (throttle worker uploads), poo#200024 (spike, mkittler's
evaluation in note-12), poo#204657 (OSD slow http response), epics poo#164514
(improved osd responsiveness), poo#157669 (support more worker instances).

## Decision needed

Should upload backpressure live in the openQA application code, or should we
lean on the web proxy (NGINX)? The objection to a proxy-centric answer:
openQA ships an Apache httpd vhost template next to the NGINX one and documents
running without any proxy (`docs/Installing.md`, "Apache proxy",
`script/configure-web-proxy`). Any mechanism that only exists in NGINX
therefore turns a documented deployment option into a second-class one.

## Findings (primary sources)

### Proxy layer: what is actually possible

- NGINX `limit_req` limits *request rate* per key with a leaky bucket
  (`burst`, `nodelay`), `limit_req_status` defaults to 503.
  <https://nginx.org/en/docs/http/ngx_http_limit_req_module.html>
- NGINX `limit_conn` limits *simultaneous connections* per key; a connection
  counts only once the whole request header is read, so it bounds concurrency,
  not bytes. <https://nginx.org/en/docs/http/ngx_http_limit_conn_module.html>
- NGINX `limit_rate` limits "the rate of response transmission to a client",
  i.e. downloads. There is **no** directive that paces request-body uploads.
  <https://nginx.org/en/docs/http/ngx_http_core_module.html#limit_rate>
- NGINX `client_body_buffer_size` defaults to 8k/16k; anything larger is
  written to a temp file whose location is `client_body_temp_path` — this is
  the mechanism that put `/var/lib/nginx/tmp` on OSD's root disk in #204657.
  <https://nginx.org/en/docs/http/ngx_http_core_module.html#client_body_temp_path>
- Apache `mod_ratelimit` is an *output* filter: "throttling is applied to each
  HTTP response while it is transferred to the client", implemented "by
  sleeping between writes to the client, so each rate-limited response
  occupies a server thread", and "can exhaust the server's available
  workers". Response side only, and it costs a worker per throttled transfer.
  <https://httpd.apache.org/docs/2.4/mod/mod_ratelimit.html>
- Apache `mod_reqtimeout` can enforce a minimum body data rate
  (`RequestReadTimeout body=10,MinRate=1000`) but it *aborts* the connection,
  it does not pace it. <https://httpd.apache.org/docs/2.4/mod/mod_reqtimeout.html>
- Apache `mod_qos` (third party, not in the httpd package) offers connection
  and bandwidth limits, but is not part of what openQA ships or tests.

Conclusion: proxy-level upload shaping exists in NGINX only, and even there it
is binary (count a connection, count a request), never a byte rate.

### Kernel layer: real prioritisation, proxy-independent

- cgroup v2 `io.max` caps BPS and IOPS per device per cgroup
  (`echo "8:16 rbps=2097152 wiops=120" > io.max`).
- cgroup v2 `io.latency` gives a group a latency target and throttles peer
  groups that miss it, via queue-depth clamping and artificial delay.
  <https://www.kernel.org/doc/html/latest/admin-guide/cgroup-v2.html>
- `tc` shaping (HTB, CAKE) is egress-only; ingress shaping needs an IFB device
  and "retransmits are more expensive in ingress mode", i.e. it works by
  dropping and provoking TCP retransmits.
  <https://man7.org/linux/man-pages/man8/tc-cake.8.html>

Conclusion: on the *receiving* side, traffic shaping can only be done at the
disk (cgroup I/O) level or by pacing the sender. Network-level policers are the
wrong tool for uploads into one host.

### Application layer: pacing the sender costs no server resources

- RFC 9218 prioritises HTTP *responses*, is client-signalled, and does not
  apply to uploads. <https://www.rfc-editor.org/rfc/rfc9218.html>
- Uploads are chunked at 10 MiB (`OpenQA::File::FILE_n`), so there is a
  natural pause point between chunks. The server can answer a chunk with 429 +
  `Retry-After` (or a hint header) and the *worker* sleeps.
- SRE guidance: criticality classes (reject low criticality first), adaptive
  client-side throttling (reject when `requests > multiplier * accepts`), and
  short retry delays with jitter to avoid retry amplification.
  <https://sre.google/sre-book/handling-overload/>

The distinction that decides this: mkittler's objection to app-level throttling
("the chunk has already been transmitted", "the Mojolicious worker would be
tied up") holds for *rejecting or holding* a body inside the app. It does not
hold for *pacing the next chunk* — the server replies immediately and the wait
happens in the worker process. Cost on the web UI side: one request.

### osd as it actually is (probed 2026-11-28, read-only)

- Kernel 6.12, cgroup v2 unified. `cgroup.controllers` lists `io`, but the
  root `cgroup.subtree_control` enables only `memory pids`; every openQA and
  nginx unit reports `IOAccounting=no` and no `IOWeight`. `CONFIG_BLK_DEV_THROTTLING`
  and `CONFIG_BLK_CGROUP_IOCOST` are set, so `io.max`/`io.weight`/`io.latency`
  are available once delegated — but nothing is delegated today.
- `CONFIG_PSI=y` with `CONFIG_PSI_DEFAULT_DISABLED=y`: `/proc/pressure/` does
  not exist, so PSI needs `psi=1` on the kernel command line plus a reboot.
  Any app-side signal must not depend on PSI being present.
- Process layout: one `script/openqa prefork -w 30` pool (32 tasks) for
  `openqa-webui`; 4 nginx workers; `openqa-gru` (18 tasks, minion cleanup and
  archiving); `openqa-scheduler`; `openqa-websockets`; postgres.
- The chunk handler runs *inside that one prefork pool*:
  `create_artefact`/`create_asset` (`lib/OpenQA/WebAPI/Controller/API/V1/Job.pm`)
  are ordinary requests, so a human page view and a worker chunk write are the
  same process type and the same cgroup.
- Storage: `/` ext4 on vda1 (39 G, nginx temp defaults to `/var/lib/nginx/tmp`);
  `/var/lib/openqa/share` and `/assets` are the same XFS on vdc (20 T, 82 %
  full); `/var/lib/openqa` on vdd (16 T); `/srv` on vdb. Live sample: vdc is
  the hot device (hundreds of MB/s), vda sees ~20 MB/s writes, load ~15 on 32
  CPUs.
- osd already sets `client_body_buffer_size 12m` (`openqa-locations.inc`),
  above the 10 MiB chunk, so chunk uploads should not be spooled to disk there;
  `openqa-endpoints.inc.rpmnew` shows the packaged config diverges
  (poo#205308).

Consequence for cgroup I/O lanes: they work only along process boundaries that
already exist. `openqa-gru` archiving, nginx request-body buffering and
postgres can be separated from each other, but "worker chunk upload" cannot be
separated from "human page view", because one prefork pool serves both. A
per-request split would first require moving upload handling into its own
process pool (a bulkhead), since cgroup I/O is accounted per process, never per
thread or per request.

## Request classes: does the design scale?

Consumers in flight: #211068 (bulk transfer pacing), #200252 (global rate
limiting per API key at the edge), #200258 (load shedding with a degraded-mode
banner), plus the shipped three-zone NGINX limiting (heavy 10 r/s, modifying
250 r/s, normal 50 r/s) and #199406 (extending the "system load" concept).

Distinguishable populations in `lib/OpenQA/WebAPI.pm` and its plugins (37 route
declarations plus plugin routes): interactive HTML pages, frontend AJAX
(`list_ajax`, `live_ajax`, `investigation_ajax`, `details_ajax`), streaming
(websocket, `livelog`, `liveterminal`), control plane (worker `job_grab`,
`job_done`, mutex, barrier, status), bulk transfer (artefact/asset/log chunks),
and machine/optional traffic (crawlers, hooks, archive, admin, heavy search).

So two levels are already too few: the honest taxonomy is five classes
(`interactive`, `ajax`, `control`, `bulk`, `stream`, plus optional/deferred).
But the level count is not the scaling risk — mechanism count is. Four
mechanisms × five classes is twenty interaction points, each with its own
threshold, status code and test, and they interfere: a 429 on the control plane
makes workers look dead, a 503 on interactive pages is exactly the hang #204657
describes, and shedding that triggers worker retries feeds #200255.

Scaling rule: one taxonomy, one decision point, one response vocabulary.

| class | pressure behaviour |
| --- | --- |
| `control` | never shed, never hinted; shed last |
| `interactive` | degraded banner, no hard reject |
| `ajax` | 429 + `Retry-After` (frontend already retries) |
| `bulk` | pause hint, no reject (#211068) |
| `stream` | leave alone, cap concurrency instead |
| optional | 503 + banner first (#200258) |

New endpoints then declare a class instead of a mechanism, and a new mechanism
becomes one row in a precedence table. NGINX zones stay at the edge as a
documented last resort (#200252 already calls it that), never as the class
scheme itself.

## Recommendation

Two lanes, and the decision lives in the application:

1. **Lane 1 — in openQA, proxy-agnostic.** The signal is measured where the
   problem is: the chunk handler times its own write (and the enclosing request
   latency) and answers the next chunk with a pause hint, scaled by the recent
   write latency. No kernel feature, no telemetry agent, no cross-process
   state; PSI `io some avg10` is used as an *optional* refinement when present
   (`load_avg` stays a coarse fallback). The worker sleeps with jitter and the
   existing 429 handling, so it costs the web UI one request. Works behind
   NGINX, behind Apache httpd, and with no proxy at all.
2. **Lane 2 — deployment hardening, documented for every deployment.** NGINX
   `client_body_buffer_size`/`client_body_temp_path` off the root disk and
   Apache `RequestReadTimeout` MinRate as the abort-side guard. Config only,
   needed by every proxy-based deployment and by none of the code paths.

Neither lane suffices alone: Lane 1 cannot stop NGINX from buffering the
in-flight 10 MiB chunk to disk, and Lane 2 cannot pace a burst that has not
arrived yet.

## Ticket actions

**poo#200024** — closed (note + status Closed). Its note-12 evaluation stands; the
follow-ups are #205236, #205308 and #211068.

**poo#211068** "Pace worker uploads on local I/O pressure" — new, carries the
implementable scope: AC1 hint + worker-side wait, AC2 off by default, AC3 no
parked handler, AC4 jitter and `UPLOAD_INACTIVITY_TIMEOUT`, AC5 self-measured
write-duration signal (no PSI, no cgroups), AC6 p95 baseline, AC7 logging. It
names its class `bulk` and routes the decision through the shared decision
point, so #200252 and #200258 add rows rather than mechanisms.

**poo#199232** — open, status Blocked, "blocks" relation from #211068. It stays
the place where "pacing turns out ineffective" would be recorded.

**Bulk-upload load test** — no ticket; it lives in the local plan and is
implemented as a throwaway script when #211068 needs a number.

**Further tickets to file**

1. `Handle artefact chunk uploads in a separate process group` — extends the
   live-view separation of poo#164502 so a stalled upload cannot starve UI
   handlers. Not needed for #211068; only a prerequisite if upload writes ever
   need their own kernel-level I/O lane.

No kernel-level follow-up: PSI and cgroup `io.*` are rejected as defaults —
specific to a deployment, absent on osd as it stands, and a distraction from
what openQA can improve on its own.

**poo#200255** — noted: it owns worker-side backoff/jitter, #211068 owns the
server-side hint and the wire contract.

## Slice 0 on a throwaway instance (2026-11-29)

Harness: `local/storm/storm.pl` (git-ignored), N forked clients using the real
`OpenQA::Client::Upload` chunk loop, plus a sampler process on the client host
polling `/api/v1/jobs?limit=1` and `/tests` every 250 ms. Budget guard 4096 MiB.

Environment: a throwaway QE test VM (`ok1`, 4 vCPU, 16 GiB RAM), rootless podman,
image `openqa-single-instance`, addressed by its IPv4 address (its name resolves
only to an IPv6 address nothing listens on).

What had to be fixed before any number meant anything:

- The image's first boot aborts its `setup-db` on `duplicate key ... "users_username_provider"`,
  rolls back and leaves no `minion_jobs`. Dropping the database and re-running
  `setup-db` once fixes it.
- The image is fronted by Apache httpd, and its POST path stalled bodies here:
  a 1 MiB upload never returned, 10 MiB died at the app's `-i 100` inactivity
  (502). nginx was installed in the container (config: `client_body_buffer_size
  12m`, `client_max_body_size 0`, `proxy_request_buffering on`, upstream
  `[::1]:9526`, 900 s proxy timeouts) and Apache stopped; uploads then work.
- `[auth] method = None` plus `_is_api_request` defined as "carries API
  credentials" means a job-token-only POST is auto-logged-in as admin and
  answered with `{"error":"Bad CSRF token!"}`. Real workers send API
  credentials from `client.conf`, so the harness does too (`openqa api_keys` row
  seeded, `OPENQA_API_KEY`/`OPENQA_API_SECRET`).
- The container's own scheduler and worker grab any seeded `running` job without
  a live websocket ("Dead job 900001 aborted and duplicated 1") and break the
  token association, so they are stopped for the duration of a run.

Numbers (16 MiB per client, one job, after the fixes):

| clients | wall | throughput | p50 | p95 | p99 |
| ------- | ---- | ---------- | --- | --- | --- |
| 1       | 39.6 s  | 0.4 MiB/s | 41 ms | 44 ms | 47 ms  |
| 2       | 412 s   | 0.1 MiB/s | 41 ms | 43 ms | 50 ms  |
| 4       | 35.9 s  | 1.8 MiB/s | 43 ms | 45 ms | 69 ms  |
| 8       | 356 s   | 0.4 MiB/s | 43 ms | 46 ms | 48 ms  |
| 8 (rerun)| 25.4 s | 5.0 MiB/s | 41 ms | 70 ms | 113 ms |
| 16      | 137 s   | 1.9 MiB/s | 46 ms | 51 ms | 53 ms  |

Reading: the UI percentiles barely move (41-70 ms p95) while identical runs
finish 14x apart. The spread tracks host load (1.3 -> 4.0 on 4 vCPU during a
run), not client count, so this VM measures its own neighbours, not openQA.
What it does establish: at ≤ 16 concurrent 10 MiB chunk uploads no *app-side*
serialisation appeared (the 30-wide prefork pool keeps answering), and the
chunk handler is not CPU-saturating the container.

End-to-end validation (2026-12-01, same container, branch code copied into
`/usr/share/openqa/lib`, app restarted): with 4 clients x 16 MiB per client and
one job, `chunk_write_threshold = 100` (pacing off) gave pauses=0 and 13.9-16.0 s
per client; `chunk_write_threshold = 0.05`, `chunk_pause_max = 1` gave pauses=2
per client and 16.2-21.9 s, i.e. the worker waits as asked. UI latency stayed at
p50 ~55 ms, p95 66 -> 72 ms, inside the host noise measured above. The measured
chunk write time for a 10 MB chunk on this instance is ~0.1 s, which is the order
of magnitude a real threshold has to sit above.

Consequence for slice 0: the threshold numbers have to come from osd
(read-only latency sampling plus a bounded number of real worker uploads), or
from a quiet machine. ok1 stays useful for validating the harness and the
hint/pause loop of slices 2-3.

## osd read-only baseline (2026-11-30, 20 min)

Method: `local/storm/osd-probe.pl` (git-ignored), one `GET /api/v1/jobs?limit=1`
and one `GET /tests` every 3 s over 20 minutes from the workstation, 383 samples
each, plus `GET /api/v1/jobs?state=running&limit=1000` every fifth cycle as an
upload-activity proxy. Analysis: `local/storm/osd-analyse.pl`.

| endpoint | n | p50 | p95 | p99 | max |
| --- | --- | --- | --- | --- | --- |
| `/api/v1/jobs?limit=1` | 383 | 31 ms | 63 ms | 266 ms | 1090 ms |
| `/tests` | 383 | 55 ms | 82 ms | 212 ms | 667 ms |

Decomposition on a fresh connection (15 samples each, `curl -w` deltas):
TCP 9 ms, TLS 13 ms, then time to first byte `/api/v1/jobs?limit=1` p50 27 ms /
p95 71 ms and `/tests` p50 64 ms / p95 154 ms; body transfer ~0. The persistent
series above therefore carries ~22 ms of request/response round trip on top of
roughly the same server-side time.

Context: osd had only 22-30 running jobs in this window (the poo#204657 cap of
420 is in place), so every sample falls in one load bucket and no latency-vs-load
gradient can be derived from it. What the run does show: osd's tail is spiky even
at 22-30 jobs (p99 266 ms, one request at 1.09 s on the cheap endpoint) while the
median stays 31/55 ms.

Consequence for the trigger value: page latency is already 154 ms p95 on a quiet
osd, so it is a bad threshold input. The mechanism must trigger on the chunk
handler's own measured write duration, and that distribution does not exist yet
(neither `OpenQA::Worker::Job` nor `OpenQA::Client::Upload` logs per-upload
durations today). Slice 1 therefore ships in measure-only mode first: record the
per-process EWMA at debug level, let osd collect it, then set the default from
those numbers and only then enable pacing.

## Gates

- Each commit: `make tidy && make test-checkstyle` plus the touched test file.
- Local caveat: `t/api/04-jobs.t` fails subtests 40 (`cancel job`) and 66
  (`marking job as done`) on untouched origin/master here, because the local
  test database lacks the Minion schema (`relation "minion_workers" does not
  exist`); the parallel `cover_db` also writes unreadable Sereal files, so
  coverage was checked with a single-process `Devel::Cover` run instead of
  `make check-line-coverage`.
- 199232 mechanism: unit test for the hint/threshold logic, integration test
  that a paused worker neither times out nor resumes synchronously.
- Lane 2: verified on osd with `io.stat`/PSI readings and the #204657
  dashboards before the temporary `max_running_jobs` cap is removed.

## Implementation slices

0. **Calibrate (not committed).** Local script: 20 clients × 2 GiB in 10 MiB
   chunks against a local instance; record idle p95 vs. storm p95 and the
   per-chunk web UI write duration. Yields the two numbers the default
   threshold must sit between.
1. `lib/OpenQA/Backpressure.pm` — per-process EWMA of measured chunk write
   durations plus `decision($class)` returning seconds to pause (0 = none),
   disabled by default; logs the EWMA at debug level so osd can supply the
   threshold. Instrument `create_artefact`/`create_asset` in
   `lib/OpenQA/WebAPI/Controller/API/V1/Job.pm` with `Mojo::Util::steady_time`.
   Test: EWMA maths, disabled default; controller test that a sample is recorded.
   Done: commit 357b029e7 on `feature/228_backpressure_measure` (worktree
   `~/local/worktrees/oqa-228-backpressure`, based on origin/master), measure
   only — no threshold, no hint yet.
2. **Hint.** Chunk response carries a bounded `pause` field only when the
   process average exceeds `[uploads] chunk_write_threshold`, capped by
   `chunk_pause_max`. Done: commit af7de927d. `Retry-After` was dropped: the
   value is a hint to a worker, not an HTTP retry semantic. Tests: absent while
   disabled, present and bounded when over.
3. **Worker side.** Done: commit dd943cb23. The chunk loop waits the hinted time
   plus 0-25 % jitter in the worker process (`usleep`, as the existing
   `usleep_backoff` retry path already does — `Mojo::IOLoop->one_tick` returns
   immediately inside a running loop, so pumping the loop is not an option) and
   emits `upload_chunk.pause`, which the worker logs and reports as subprocess
   progress so `_reset_upload_inactivity_timeout` (4f54b8311) fires. Tests:
   `t/32-openqa_client.t` (pause requested, bounded, actually waited, asset
   complete), `t/24-worker-jobs.t` (log line and progress on the event).
4. **Config + docs.** `[uploads] chunk_write_threshold`/`chunk_pause_max` are
   documented in `etc/openqa/openqa.ini` (part of commit 0b13aa0d4). A `docs/`
   entry is deliberately deferred: the knob must stay unset until a threshold is
   measured, and this repo has no operator-facing config reference to extend.

The class table stays a hash of `class => behaviour`; no plugin, no middleware
chain, no second mechanism until a second consumer actually needs one.

## Session starter

Read this file and #211068. Implement slices 1-4 in order, slice 0 first for
the threshold numbers; the load test stays a local script, not a ticket.
