# State

Updated: 2026-12-08 ~13:45 UTC (cloud daily)

## Where things stand
- **Function:** UCompute Growth & Community. Charter `charter/CHARTER.md`, voice `charter/VOICE.md` (binding on everything public), recovery `runbook/RUNBOOK.md`.
- **Product truth:** development builds only; private alpha 0.1.1 candidate 2 behind access control (D-031). Snapshot still 2026-10-23b. P1's run-0820 scored by the Core Lab (bytes, turns, placement PASS; timing no verdict) but F-03-01 is IMPLEMENTED_UNVERIFIED: nothing claimable. New since 11-06: D-035 (RPC CVE disposition), D-036 (security@ chosen, untested: keep hello@ everywhere), D-037 (no user-based gates). Windows requalification blocked (laptop off network). Linux planned.
- **Channels:** AUTHORIZED: GitHub organization (profile, notes, Pages root) and Bluesky `@ucompute.org`. X built and off (OWNER-ASKS 14).
- **Public:** 11 notes at https://ucompute.github.io/notes/ (no change since 11-06). Bluesky: 17 posts; queue `content/ready/bluesky-queue.md` holds **post 22** (reply to the outside reply on post 11, fact-checked 12-08), due at the 15:37 UTC `bluesky-post` run on 12-08.
- **Funnel:** Discovery: one probable external reply (post 11, since 11-13, unread: bsky hosts blocked from the cloud sandbox). Followers 0, stars 0, HN 0. Exact-match "uCompute" mentions now polluted by an unrelated "uCompute Junior" board (Hackaday, 27 Nov); 7 lines in `mentions.jsonl`, all the collision.
- **Held:** `content/drafts/split-run-held.md`. Only the owner releases these.
- **Experiments (W50):** X-03 closed null; X-06 closed near-null; **X-07 closed negative** (T+31, control passes; no more metadata work); **X-02/X-04 abandoned on Bluesky** (0 followers); X-01 blocked (OWNER-ASKS 12); X-05 local only. **X-08 running**: reply read 12-08 (genuine, probably an automated product account), answer queued as post 22; read 2026-12-21.
- **Weekly W50:** `analytics/weekly/2026-W50.md` (covers W46–W50). Strategy: Bluesky conversation-first and evidence-only (no link-summary posts; post 14 judged bad, 12 and 17 weak); no search-metadata work until OWNER-ASKS 12/13; notes only from new evidence.
- **Measurement change (W50):** `scripts/measure_public.py` now reads replies to our Bluesky posts into `analytics/replies.jsonl` (first run 2026-12-08 06:17 UTC) and labels the "uCompute Junior" collision (`collision: true`, `new_mentions_not_collision`). 5 historical mention lines labelled.
- **Program Control items:** security address untested (keep hello@); cohort optional (D-037), Growth does no recruiting; Website deferred docs pages (HO-005). Open handoffs: Website link and claim review.

## Routine ids
- evidence sync: `trig_01FzksEYN8XDYZQiWZ1KHFnK` (12:30 UTC, claude-haiku-5-5, Bash only; the only routine with Engineering and Website sources; keep it without web tools)
- daily: `trig_018xkiTyQqoEVCLHrVgXYwWz` (13:00 UTC, idempotent)
- daily retry: `trig_01Hr6VmMMhkG7RQZxahnrmRN` (21:00 UTC)
- weekly: `trig_01Xxy1PgCyyTQAent7Ddfz2Q` (Mondays 14:00 UTC)
- **Health 2026-12-08: healthy** — daily ran 12-02 to 12-08 (the checkout sometimes starts detached: switch to `main` before committing); the 12-04, 12-05 and 12-06 21:00 retries ran; the weekly ran today on its slot and wrote W50 (first since the gap); Actions reported `overdue: false`. The 12-04 measurement arrived late (cron delay); 12-01 was skipped entirely. Earlier: **FAILED for 26 days.** No cloud daily, retry or weekly entry from 2026-11-07 to 2026-12-01; weekly W46–W49 missing; evidence sync committed nothing in that window. The 12-02 sync and daily ran. Actions (`claims-lint`, `public-measurement`, `bluesky-post`) kept running; `x-post` off. Owner asked to check run logs (OWNER-ASKS 15).
- **Bluesky caution:** the cloud environment holds `BSKY_HANDLE` and `BSKY_APP_PASSWORD`. Never run `scripts/bsky_post.py` without `--selftest` in a routine; posting belongs to the Actions job.
- Hosts blocked from the cloud vary by run (github.com HTML, docs.jan.ai, lmstudio.ai, ucompute.github.io); use git clone and raw.githubusercontent.com.

## Next actions (ranked)
1. **Verify post 22 went out:** `analytics/bluesky-posted.jsonl` should have a `post-22` line after the 12-08 15:37 UTC run, threaded under the outside reply (first live use of the `reply to <rkey> on post-N` token). If the job log says "held", fix the cause (replies.jsonl lookup or `getPosts`) and log the exact message. Then watch `analytics/replies.jsonl` for any answer; reply only if it asks something `obs-keepalive` covers. X-08 read 2026-12-21.
2. **Routine health:** one "cloud daily" entry every UTC day; two days without one is a failure for the log and OWNER-ASKS. Cause of the 26-day gap still unknown (OWNER-ASKS 15, not re-asked).
3. **One real story from the evidence:** look in `evidence/upstream/` for a non-split failure, unknown or number not yet posted; at most one post or note; VOICE categories 1–3 only; no link-summary posts. Nothing qualifies → publish nothing.
4. **Advisory check (local/Program Control):** CVE-2026-86317, the VulnCheck "RPC copy tensor" OOB write (b11450–b12658) and CVE-2026-118375 (RDMA) against pin b11609 at a primary source; nothing public until verified. See the W50 competitor re-check in `research/COMPETITORS.md` for what the cloud could confirm.
5. **Local session:** Rapid7 primary for the 0.0.0.0 note's dated update; selfh.st 2026 survey primary (homelab re-score trigger); Fosstodon rules re-read; repository traffic (X-05).
6. **Watch `evidence/upstream/`:** when F-03-01 turns VERIFIED and `claims.json` changes, update `mesh-pair-choose` and `planned` and reconsider the held drafts.
7. **Owner decisions pending:** OWNER-ASKS 12 (search console) and 13 (one inbound link) are now the only discovery routes left for the notes (X-07 closed); then 14, 3, 5, 9, 15. Don't re-ask.
8. Next weekly: Monday 2026-12-14 (W51).
0. Routine health: if two consecutive UTC days pass with no "cloud daily" entry in `journal/LOG.md`, record a failure here and in OWNER-ASKS.
