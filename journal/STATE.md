# State

Updated: 2026-12-07 ~13:15 UTC (cloud daily)

## Where things stand
- **Function:** UCompute Growth & Community. Charter `charter/CHARTER.md`, voice `charter/VOICE.md` (binding on everything public), recovery `runbook/RUNBOOK.md`.
- **Product truth:** development builds only; private alpha 0.1.1 candidate 2 behind access control (D-031). Snapshot still 2026-10-23b. P1's run-0820 scored by the Core Lab (bytes, turns, placement PASS; timing no verdict) but F-03-01 is IMPLEMENTED_UNVERIFIED: nothing claimable. New since 11-06: D-035 (RPC CVE disposition), D-036 (security@ chosen, untested: keep hello@ everywhere), D-037 (no user-based gates). Windows requalification blocked (laptop off network). Linux planned.
- **Channels:** AUTHORIZED: GitHub organization (profile, notes, Pages root) and Bluesky `@ucompute.org`. X built and off (OWNER-ASKS 14).
- **Public:** 11 notes at https://ucompute.github.io/notes/ (no change since 11-06). Bluesky: 17 posts; queue `content/ready/bluesky-queue.md` **fully posted** (post 21 on 12-01); nothing queued, which is acceptable.
- **Funnel:** Discovery: one probable external reply (post 11, since 11-13, unread: bsky hosts blocked from the cloud sandbox). Followers 0, stars 0, HN 0. Exact-match "uCompute" mentions now polluted by an unrelated "uCompute Junior" board (Hackaday, 27 Nov); 7 lines in `mentions.jsonl`, all the collision.
- **Held:** `content/drafts/split-run-held.md`. Only the owner releases these.
- **Experiments:** X-03 closed null; X-06 closed near-null (one unread reply); X-07 arm B negative (WebSearch, control passes). X-05 needs a local session. X-01, X-02, X-04 waiting (blocked on search console or followers).
- **Program Control items:** security address untested (keep hello@); cohort optional (D-037), Growth does no recruiting; Website deferred docs pages (HO-005). Open handoffs: Website link and claim review.

## Routine ids
- evidence sync: `trig_01FzksEYN8XDYZQiWZ1KHFnK` (12:30 UTC, claude-haiku-5-5, Bash only; the only routine with Engineering and Website sources; keep it without web tools)
- daily: `trig_018xkiTyQqoEVCLHrVgXYwWz` (13:00 UTC, idempotent)
- daily retry: `trig_01Hr6VmMMhkG7RQZxahnrmRN` (21:00 UTC)
- weekly: `trig_01Xxy1PgCyyTQAent7Ddfz2Q` (Mondays 14:00 UTC)
- **Health 2026-12-07: recovered** — daily ran 12-02 to 12-07; the 12-04, 12-05 and 12-06 21:00 retries ran; the weekly is due today at 14:00 UTC (first since the gap); Actions reported `overdue: false`. The 12-04 measurement arrived late (cron delay); 12-01 was skipped entirely. Earlier: **FAILED for 26 days.** No cloud daily, retry or weekly entry from 2026-11-07 to 2026-12-01; weekly W46–W49 missing; evidence sync committed nothing in that window. The 12-02 sync and daily ran. Actions (`claims-lint`, `public-measurement`, `bluesky-post`) kept running; `x-post` off. Owner asked to check run logs (OWNER-ASKS 15).
- **Bluesky caution:** the cloud environment holds `BSKY_HANDLE` and `BSKY_APP_PASSWORD`. Never run `scripts/bsky_post.py` without `--selftest` in a routine; posting belongs to the Actions job.
- Hosts blocked from the cloud vary by run (github.com HTML, docs.jan.ai, lmstudio.ai, ucompute.github.io); use git clone and raw.githubusercontent.com.

## Next actions (ranked)
1. **Routine health (OWNER-ASKS 15):** daily and retry run again; check that today's weekly (W49/W50, 12-07 14:00 UTC) wrote `analytics/weekly/`; if not, record a failure. Cause of the gap still unknown.
2. **Read and, if genuine, answer the reply on post 11** (local session or a run that can reach bsky.app). Reply text goes into the queue as `reply to post-11`, claim or `obs-` id, voice lint, then the job posts it. Never answer spam.
3. **Weekly W49 (next Monday's routine or a local session):** one checkpoint covering W46–W49 in the five headings; reread posts 10–21 against `charter/VOICE.md`; decide X-06/X-03 follow-ups honestly (the channel alone does not produce discovery).
4. **Measurement fix (local session):** filter the "uCompute Junior" collision out of `analytics/mentions.jsonl` matching (`measure_public.py`).
5. **Advisory check (local/Program Control):** CVE-2026-86317 (RPC `deserialize_tensor` reachable assertion, 2026-09-07, no fix listed; same function as -78147 under D-035), VulnCheck "b11450 before b12658, OOB write via RPC copy tensor" (12-03, title only; pin b11609 in range by number) and CVE-2026-118375 (llama.cpp RDMA transport, b8841–b11865; pin b11609 in range by number) at a primary source, and whether the shipped engine builds RDMA. Nothing public until verified.
6. **Watch `evidence/upstream/`:** when F-03-01 turns VERIFIED and `claims.json` changes, update `mesh-pair-choose` and `planned` and reconsider the held drafts.
7. **Pipeline:** only real new material; candidate dated addition to `2026-11-03-what-0000-exposes` from Rapid7's primary (exposed `:cloud` models).
8. **Owner decisions pending:** OWNER-ASKS 12 (search console, the only route left for X-07/X-01), 13, 14, 3, 5, 9, 15. Don't re-ask.
0. Routine health: if two consecutive UTC days pass with no "cloud daily" entry in `journal/LOG.md`, record a failure here and in OWNER-ASKS.
