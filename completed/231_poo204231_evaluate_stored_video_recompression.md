# 231 poo#204231: evaluate recompressing stored non-AV1 videos on o3+osd

https://progress.opensuse.org/issues/204231

## Context

#203847 rolled out ffmpeg-7 with SVT-AV1 (`-crf 50 -preset 7`) as encoder
default: o3 workers since 2026-07-16, osd workers since October 2026.
#204231 proposes recompressing the *older* stored videos in a background job
to recover more space. This plan evaluates the idea before any writes on
o3/osd are made.

## Finding: the premise does not hold — there is no long-term video corpus

openQA does not keep videos along with results. `OpenQA::Schema::Result::Jobs`
`delete_logs` (lib/OpenQA/Schema/Result/Jobs.pm:1184) deletes
`RESULT_CLEANUP_LOG_FILES`, `ulogs/` **and every `video.*` file**
(`find_video_files`). Video lifetime therefore equals the *log* retention, not
the result retention:

* osd: `log_storage_duration = 10`, `important_log_storage_duration = 90`
* o3: `log_storage_duration = 10..14`, `important_log_storage_duration = 25..90`

Only jobs archived before their logs expire keep videos; the archives hold
21.6 GB (osd) and 0.7 GB (o3) of videos in total.

### Measured stored video (read-only scans, 2026-11-28)

| Instance | Location | Job dirs | Video files | Video bytes | non-AV1 (VP9) bytes |
|---|---|---|---|---|---|
| osd | `testresults` (buckets ≥ 20000) | 3 369 055 | 215 615 | 123.1 GB | 0.39 GB |
| osd | `archive/testresults` (all) | 315 798 | 11 857 | 21.6 GB | 6.5 GB |
| o3 | `testresults` (VP9 era, buckets 5050–5300) | ~50 000 | 12 863 | 28.2 GB | 28.2 GB |
| o3 | `archive/testresults` (all) | 2 895 | – | 0.7 GB | 0.7 GB |

Codec was read from the Matroska `CodecID` (`V_AV1` vs `V_VP9`) in the first
8 KB of the files; month split from file mtime. osd switched to `V_AV1` in
October 2026 (2026-09 samples still `V_VP9`, 2026-10 samples `V_AV1`), o3 in
July 2026. osd videos only reach back to 2026-10-21, o3's VP9 residue is a
2025-06/07 window whose logs were never cleaned up.

### Space accounting

* o3 `/var/lib/openqa`: 5.0 T, 3.9 T used (78 %), 1.2 T free → recompressible
  video ≈ 29 GB = 0.7 % of used, 2.4 % of free.
* osd `/var/lib/openqa`: 16 T, 15 T used (89 %), 1.9 T free → recompressible
  video ≈ 6.9 GB = 0.05 % of used, 0.36 % of free.
* Halving the non-AV1 bytes (as measured for the encoder rollout) yields
  ≈ 14 GB on o3 and ≈ 3.5 GB on osd, i.e. 18 GB in total.

## Verdict

Not worth it. **AC1 is already satisfied** for everything that is still
stored: all videos written after the encoder rollout are AV1, and older videos
are removed together with the logs. Recompressing the residue saves ~18 GB
across both instances (0.1 % of the combined 20 T footprint) at the cost of
installing ffmpeg-7 on o3, days of transcoding, and risk of corrupting kept
evidence videos. The ticket should be closed, with the measurement above as
the reason.

If space is the actual concern, the levers are result/screenshot retention
(osd `result_storage_duration = 21`, `important_result_storage_duration = 0`;
sampled mean job dir ≈ 2.2 MB × 4.0 M dirs ≈ 8.8 T in `testresults`), not video
codecs.

## Read-only verification

```sh
ssh o3 'df -h /var/lib/openqa'
# Matroska codec of any stored video:
ssh osd 'f=$(ls /var/lib/openqa/testresults/25811/*/video.webm | head -1); head -c 8192 "$f" | strings | grep -oE "V_AV1|V_VP9"'
grep -n "find_video_files" lib/OpenQA/Schema/Result/Jobs.pm
```

## Tasks

1. None. No change to openQA, os-autoinst, o3 or osd.

## Approvals

* Nothing approved for writing to o3/osd or Redmine.

## Blocked

Blocked on the user: decide whether #204231 is set to `Rejected` in Redmine
(needs an explicit go-ahead; the ticket text above is the proposal for the
closing note).

## Session starter

Read this plan, then update #204231 status/note as approved.
