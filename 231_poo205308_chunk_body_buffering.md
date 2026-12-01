# poo#205308 — chunk upload request bodies are always spooled to disk

Status: planned, not started. Do not execute without confirmation.
Related: poo#205308 (request-body buffering), poo#211068 (pacing), task 228
(measurements on a throwaway QE test VM, `ok1`, that produced the evidence below).

## 1. Problem

`OpenQA::File::prepare` hex-encodes every chunk (`encode_content` =
`unpack 'H*'`, `lib/OpenQA/File.pm:46,147`), so a chunk of
`DEFAULT_UPLOAD_CHUNK_SIZE = 10_000_000` bytes travels as **20,000,000 bytes**,
plus multipart framing.

Both shipped nginx configs set `client_body_buffer_size 12m`
(12,582,912 bytes) while telling the reader the value "should usually be larger"
than the request body:

- `etc/nginx/vhosts.d/openqa-endpoints.inc:5-8`
- `container/webui/nginx.conf:21-24`

12 MiB can never hold a 20 MB body, so nginx writes every chunk to
`client_body_temp_path` before the app sees it. Observed on `ok1` during the
task-228 storm with the same 12m value:

```
[warn] a client request body is buffered to a temporary file
/var/lib/nginx/tmp//0000000074, client: ..., request:
"POST /api/v1/jobs/900001/artefact HTTP/1.1"
```

Cost: every uploaded byte is written twice (temp file, then the app's chunk
write), the temp write lands on the wrong device (`/var/lib/nginx/tmp` is on `/`,
an ext4 vda1 of 39 G on osd; the asset data lives on the vdc XFS), and each
chunk gains a disk round trip before the handler even starts. This is also why
the pacing mechanism in task 228 measures the handler, not the whole request:
the body is buffered before `create_artefact` runs.

## 2. Facts to confirm before changing anything (osd, read-only)

- `nginx -T | grep -E 'client_body_(buffer_size|temp_path)'` on osd: which value
  wins after the `openqa.ini.d` drop-ins (poo#205308 already reports config
  drift), and where the temp path really is (`df` of that directory).
- Rate of the spooling warning in the osd nginx error log, to size the impact.
- Peak concurrent chunk uploads (workers uploading assets after a job finishes);
  this bounds the memory cost of any buffer increase.

## 3. Options

1. **Raise `client_body_buffer_size`** to e.g. `24m` so chunks stay in memory.
   Memory cost is per active upload, and nginx allocates up to the buffer per
   connection: with hundreds of workers finishing at once this is gigabytes on
   an instance that already runs at load ~15. Only with measured headroom.
2. **Move `client_body_temp_path`** to the filesystem that holds the assets
   (`/var/lib/openqa/share/factory`'s device). Keeps memory flat, removes the
   wrong-device write, still writes twice.
3. **`proxy_request_buffering off`** streams the body to the app instead. The
   body then lands in the prefork worker (20 MB per active upload plus hex
   decode), which is worse than option 1 for memory and makes pacing harder to
   reason about. Rejected.
4. **Lower `DEFAULT_UPLOAD_CHUNK_SIZE`** or stop hex-encoding. Protocol change
   affecting every worker; the hex encoding halves effective bandwidth but also
   keeps the wire content 7-bit safe. Out of scope here, worth its own ticket
   with numbers.

## 4. Recommended change

Option 2 as the default, option 1 only where the measurement in §2 shows
headroom, plus a guard so the shipped value cannot silently fall behind the
chunk size again:

- `etc/nginx/vhosts.d/openqa-endpoints.inc` and `container/webui/nginx.conf`:
  set `client_body_temp_path` next to the assets, and document the arithmetic
  (wire size = 2 × chunk size + framing) instead of "should usually be larger".
- A checkstyle-style test (`xt/`) that parses the shipped nginx configs and
  fails when `client_body_buffer_size` is smaller than
  `2 × DEFAULT_UPLOAD_CHUNK_SIZE`, so a future chunk-size change cannot silently
  reintroduce the spooling.
- `docs/`: one paragraph in the proxy tuning notes (`Installing.md`) stating
  that chunk bodies are twice the chunk size and where they are buffered.

## 5. Atomic tasks (one commit each)

1. `xt/` guard test for buffer size vs wire chunk size, currently failing on both
   shipped configs (proves the defect before the fix). ~1 h.
2. Config change in both nginx files + comments. ~1 h.
3. Documented temp-path recommendation for Apache deployments (no
   `client_body_temp_path` equivalent; Apache exposes `LimitRequestBody` only) so
   the guide stays proxy-neutral. ~1 h.
4. `docs/Installing.md` paragraph. ~0.5 h.
5. Measurement on `ok1`: upload wall time and per-chunk handler duration with the
   old and the new temp path, recorded here. ~2 h.

## 6. Acceptance criteria

- **AC1:** Both shipped nginx configs keep 10 MiB chunks out of the default temp
  path or document why they cannot.
- **AC2:** A chunk upload on a fresh instance logs no
  "client request body is buffered" warning at the shipped settings.
- **AC3:** The guard test fails if `DEFAULT_UPLOAD_CHUNK_SIZE` is raised above
  half the configured buffer.
- **AC4:** No change to Apache-hosted or proxy-less deployments beyond
  documentation.

## 7. Verification

- `make test-checkstyle` includes the new guard.
- On `ok1`: `podman exec openqa-storm grep -c "buffered to a temporary file"
  /var/log/nginx/error.log` before/after a storm, and the storm's per-client
  wall time from `local/storm/storm.pl`.
- On osd after deployment, read-only: same grep over the nginx error log.

## 8. Out of scope

- Halving the wire size (no hex encoding) and any chunk-size change (§3.4).
- The nginx `/api/v1/ws/` proxy observation: checked, **no action needed** —
  both `etc/nginx/vhosts.d/openqa-endpoints.inc:48-53` and
  `container/webui/nginx.conf:31-34` already carry the upgrade block; the missing
  websocket in the `ok1` test instance came from a hand-written throwaway config,
  not from the shipped one.
- Pacing (task 228) and load shedding (poo#200258).
