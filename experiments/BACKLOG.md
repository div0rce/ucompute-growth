# Experiment backlog

Format: id · hypothesis · metric and threshold · method · cost · status · result · decision. An experiment counts only when its metric is measured, never when content is merely published.

| id | Hypothesis | Metric, threshold | Method | Status |
|---|---|---|---|---|
| X-01 | Developers searching for "run a model on my other computer" style queries will read a truthful technical page about authenticated pairing more than a generic product page | organic visits to the page in 30 days after indexing vs. the site's other pages (needs website analytics that respect the no-third-party rule, e.g. Cloudflare's server-side Web Analytics or Pages logs; proposal in handoffs) | publish via Website handoff; measure 30 days | blocked: pages exist but are not in search (X-07), and there is no visit data (OWNER-ASKS 12) |
| X-02 | Honest limitation statements ("each request runs whole on one device") increase trust signals (saves, constructive replies) vs. hype in developer communities | ratio of constructive replies to total, saves/upvotes per view, qualitatively coded | A/B two post variants on an authorized channel, one week apart | **abandoned on Bluesky 2026-12-07** (0 followers after 35 days); hypothesis kept for a channel with an audience |
| X-03 | A one-page "pairing and revocation" explainer answers a recurring real question (laptop uses desktop GPU safely) well enough that community members link it | number of inbound links/mentions in 60 days | publish, then watch referrers (GitHub referrers API, site analytics) | **closed 2026-12-02: null** |
| X-04 | Positioning test: "nothing leaves your device until you allow it, per device" (default-deny) vs. "an audit log of every off-device request, without your prompts" headline (variants revised 2026-10-30 per the W44 competitor re-check; "choose where a request runs" is now a category sentence) | click-through on two variants of the same post | authorized channel A/B | **abandoned on Bluesky 2026-12-07**, same as X-02 |
| X-05 | Baseline drift: does the public repository get any organic traffic before publication? | 14-day views and uniques from `scripts/baseline.sh`, weekly | passive, running | running (baseline 2026-10-30: 6 views / 3 uniques, 27 clones / 21 uniques, mostly automated) |
| X-06 | A disclosed, automated Bluesky account posting at most one note link a day produces some discovery signal within 30 days, with no other distribution | any of: followers > 0 from accounts other than our own follows, a reply, a repost, or an exact-match mention; read from `bluesky_account` and `bsky` in the daily Actions file | passive; posts from the existing queue; read 2026-11-16 (14 days) and 2026-12-02 (30 days) | **closed 2026-12-02: near-null** (one probable outside reply) |
| X-08 | A direct, specific answer to a real outside reply on our own Bluesky thread produces a further reply, follow or repost from that thread within 14 days | any reply, follow or repost involving the post-11 thread after our answer (Actions files, `analytics/replies.jsonl`) | Actions reads replies (from 2026-12-08); daily queues `reply to post-11` after voice lint and fact-check, only if the reply is genuine | started 2026-12-07; **criterion met 2026-12-10** (a further on-topic reply to post 22 from the same account, ~31 h after our answer; same probable automated product account, so a sample of one with that caveat); **closed 2026-12-21: met on replies only, no discovery** (follows 0, reposts 0 on posts 11, 22 and 23; all 3 outside replies from one probable automated account); void if spam or unreadable |
| X-09 | If the development repository is now publicly readable and the owner's public README points at it, it gets organic stars, forks or watchers within 14 days with no Growth posting | stars, watchers, forks on the development and public repositories; any mention or `repos_named_ucompute` change; read from the Actions files | passive; the Actions job adds the development repository's counts only after the owner confirms the visibility is deliberate (OWNER-ASKS 16) | registered 2026-12-14; **read 2026-12-28**; void if the visibility was not deliberate |
| X-07 | The notes are absent from search because crawlers lack host-level signals and distinct page metadata, not only because the site is new | Distinct note URLs found by `site:ucompute.github.io` on Bing, Brave and the WebSearch tool, each with a passing same-day control. Success: at least 1 note on at least 1 engine by 2026-11-20. Strong: at least 3 notes, or one note returned for its exact title | Arm A evaluated 2026-11-06; arm B changed 2026-11-06, read 2026-11-13 and 2026-11-20 (runbook section 7) | arm A negative; **arm B closed 2026-12-07: negative** |

## Decisions 2026-W44 (2026-10-30, cloud weekly)
All five retained; none abandoned (no result yet). X-04: variant A ("pair your own devices, choose where a request runs") to be replaced by a default-deny / audit headline before the test runs, because three 2026 competitors now use the routing sentence (`research/COMPETITORS.md`). X-05: second datapoint not taken; cloud runs cannot reach the sources (OWNER-ASKS 8).

## 2026-10-30 23:54 UTC: first publication
- X-03 started: the pairing explainer and five other notes are public at https://github.com/ucompute/notes. Metric: inbound mentions (exact-match Hacker News and Bluesky, `analytics/mentions.jsonl`) and stars/watchers/forks on `ucompute/notes` (`org_repos` in the daily `*.public.json`), read at 7 and 30 days (2026-11-07, 2026-11-30). Baseline at publication: 0 everywhere. No distribution beyond the organization yet, so a null result at 7 days is expected and says the channel alone does not create discovery.
- X-05 extended to the organization's repositories.


## Decisions 2026-W45 (2026-11-02, cloud weekly)
- **X-01 retain, still blocked, blocker changed.** Indexable pages now exist (notes site, 8 pages, sitemap, IndexNow). The remaining blocker is measurement: GitHub Pages gives no visit data, and the owner rule forbids third-party analytics on pages. A zero-cost, no-script option is search-console data for the notes site (impressions and clicks from the search engine itself); recorded as optional OWNER-ASKS 12.
- **X-02 and X-04 retain, deferred (not abandoned).** Bluesky is now AUTHORIZED, so a channel exists, but (a) Bluesky exposes no click-through, so X-04's metric must become likes+reposts+replies per post, and (b) at 0 followers neither test can separate variants. Run them only once the account has at least 50 followers; re-evaluate in W48.
- **X-03 running.** 7-day read due 2026-11-07 (daily run), 30-day read 2026-11-30. Baseline 0 everywhere.
- **X-05 retain, degraded.** No second traffic datapoint this week (traffic needs the owner's token in a local session).
- **X-06 new, running.** Cheapest available test of whether the one automated channel creates any discovery at all.
Nothing abandoned: no experiment has produced a result.

## 2026-11-06: X-07, search discoverability
**Registered late, and labelled so.** Arm A was not pre-registered. The sitemap and IndexNow were shipped on 2026-10-31 as routine setup, and the W45 review recorded "indexable pages now exist" without checking. It is written up here because it is a real distribution action on an authorized channel with a measurable outcome. Arm B is pre-registered above, before any reading.

**Arm A: sitemap and IndexNow alone.** Executed 2026-10-31 00:05 UTC (IndexNow HTTP 200; later URLs through the daily `--new-only` job). Read 2026-11-06 about 08:15 UTC, T+6 days.

| Method | Control (`ollama.readthedocs.io`) | `ucompute.github.io` |
|---|---|---|
| Bing result page, `site:` | 22 matches | 0 |
| Brave result page, `site:` | 127 matches | 0 |
| WebSearch tool, domain filter | 10 results | 0 |
| WebSearch tool, exact note title | not applicable | note not returned |
| Mojeek, Yandex, DuckDuckGo | refused or challenged the client | not measured |
| Google | not measured | not measured |

Result: **0 of 10 published notes found on three methods with passing controls.** Supporting evidence: `ucompute/notes` 0 views and no referrers in 14 days; 112 clones (48 unique), which are our routines, Pages and bots.

Decision: a sitemap and IndexNow do not create discovery for a new `github.io` project site within six days. Content is not the current constraint, so the cap of three new notes a week stands and no new search-page content is justified until a note appears. The W45 line "indexable pages now exist" was an unchecked assumption and is corrected: a page is discoverable only when an engine returns it. A caveat on strength: six days is short, and a null here does not prove the notes will stay absent.

**Arm B: host signals and page metadata.** All live 2026-11-06 by about 08:35 UTC and verified with curl:
1. New root site `ucompute/ucompute.github.io` with `robots.txt` carrying `Sitemap: https://ucompute.github.io/notes/sitemap.xml` (before: root 404, no robots.txt, so a crawler probing the host learned nothing).
2. A distinct meta description on every note (before: one sentence on every page).
3. `ucompute/notes` homepage points to the notes site (before: ucompute.org).
4. IndexNow resubmission of all 11 URLs, HTTP 200.

Limits, stated now: there is no control arm, so the site simply getting older could produce the same result; attribution to any single change will not be possible. If arm B succeeds, the learning is "the combination was enough", no more. If it fails at T+14, the next move is an inbound link and search-console data (OWNER-ASKS 12 and 13), not more metadata.

Cost: $0.

## 2026-11-06: interim reads
- **X-05, second datapoint.** 14 days to 2026-11-06: public repository 0 views, 8 clones; `ucompute/notes` 0 views, 112 clones (48 unique); `.github` 0 views, 41 clones (28 unique); referrers none. No organic traffic. Decision: retain, read weekly from local sessions only.
- **X-06, interim, T+4 days (final read 2026-11-16).** 4 posts, 0 followers, 0 replies, 0 reposts, 0 quotes, 1 like on post 1 from an unrelated account, within minutes of posting. A like is not in the metric, so nothing qualifies so far. Exact-match count corrected: the 2 earlier "mentions" were our own posts; the measurement now excludes our account and the log was cleaned.
- **X-03.** Read tomorrow, as registered.

## 2026-11-06: backlog item, owner directive "X/Twitter Distribution Research & Integration"
Additive. Runs after the editorial overhaul and transition close, and changes no priority. Check Buffer's free plan first, then Typefully's, against current official documentation: X publishing, API access, scheduling limits, unattended use, automation permissions. Prefer Buffer if it genuinely works at $0. No paid dependency, no account, no publishing to X without authorization, no browser scripting or unofficial endpoints. If no compliant $0 route exists, document the evidence and keep the current strategy. Status: queued.

## 2026-12-02 (cloud daily): late reads after a 26-day routine gap
The daily and weekly routines logged nothing from 2026-11-07 to 2026-12-01, so the 11-07, 11-13, 11-16, 11-20 and 11-30 reads were missed. Read today from the Actions files, which kept running.
- **X-06, 30-day read (due today): weak positive, unconfirmed.** Followers 0, follows 0, reposts 0, quotes 0, likes 1 (post 1, before the window). Post 11 (soak finding, 2026-11-11) has `replyCount` 1 since the 2026-11-13 file; no queued item replies to post 11 and our ledger holds no such reply, so it is very likely from another account. Its author and text could not be read (bsky.app and public.api.bsky.app refused from this sandbox). The six exact-match mentions are a name collision (an unrelated "uCompute Junior" board, Hackaday 2026-11-27), not about us. Result: one probable external reply in 30 days and 17 posts; no follower. Decision: a local session reads and, if it is a genuine question, answers that reply (account rules allow replies on our own posts); X-06 is closed as "near-null". The channel alone does not create discovery.
- **X-03, 30-day read (due 11-30): null.** `ucompute/notes` stars 0, watchers 0, forks 0; no mention of the notes anywhere in `mentions.jsonl`. Closed: null.
- **X-07 arm B, late read (due 11-13 and 11-20):** WebSearch tool, `UCompute engineering notes` on `ucompute.github.io`: no results; control `Ollama REST API documentation` on `ollama.readthedocs.io`: 10 results (control passes). Exact title query: not found. Bing and Brave not read (local-only). Result: **negative** on the one method available; success threshold (1 note by 11-20) not met. Search-console data (OWNER-ASKS 12) remains the only way forward.

## Decisions 2026-W50 (2026-12-07, cloud weekly; first weekly since W45)
- **X-07 arm B closed: negative.** WebSearch `UCompute engineering notes` on `ucompute.github.io`: no results; control `Ollama REST API documentation` on `ollama.readthedocs.io`: 10 results (passes). T+31 days after arm B. Per the pre-registration, no more metadata work; the next move is an inbound link (OWNER-ASKS 13) and search-console data (OWNER-ASKS 12).
- **X-02 and X-04 abandoned on Bluesky.** Their precondition (≥ 50 followers, re-evaluate W48) is unreachable at 0 followers and 0 follows after 17 posts. The hypotheses remain valid for X if OWNER-ASKS 14 happens.
- **X-03 null and X-06 near-null** confirmed as closed (decided 12-02).
- **X-01 retain, blocked (OWNER-ASKS 12); X-05 retain, local sessions only.**
- **X-08 started:** the measurement job now reads replies to our posts (`scripts/measure_public.py`, `analytics/replies.jsonl`); read 2026-12-21. Sample of one, labelled as such.

- 2026-12-11 (cloud daily): X-08's criterion was met early. On 2026-12-10 08:44 UTC the same outside account answered post 22, proposing a per-connection request cap as the cause (`analytics/replies.jsonl`, line 2). This is one account, probably automated, so it shows that a specific answer keeps that account talking, not that people are interested. The answer is queued as post 23. The 12-21 read covers follows and reposts. Decision on 12-21: keep answering outside replies, but stop a thread when it no longer adds anything our records can answer.

## Decisions 2026-W51 (2026-12-14, cloud weekly)
- **X-08 retained to its 12-21 read.** Criterion met 12-10 (one account, probably automated). Decision rule fixed now: keep answering genuine outside replies, but the post-11 thread gets no further answer unless a committed record adds a fact.
- **X-07** (closed) reading repeated as a check: WebSearch `UCompute engineering notes` on `ucompute.github.io` → no results; control on `ollama.readthedocs.io` → 10. Still negative at T+38.
- **X-09 registered** (above): the development repository appears publicly readable (unauthenticated WebFetch loads it; the Actions repository search has listed it since 2026-11-09) and the owner's public README was rewritten on 2026-12-12 to point at it. Whether that is deliberate source publication is OWNER-ASKS 16; X-09 starts measuring only after the answer.
- X-01, X-05 retained (blocked / local); X-02, X-04 stay abandoned on Bluesky.
- 2026-12-15 (cloud daily): X-08 data point: the same account answered post 23 on 2026-12-14 07:28 UTC (`analytics/replies.jsonl` line 3; Actions `2026-12-15.public.json` external replies 2 → 3). Same caveat (one probable automated account). Per the W51 rule we do not answer: it suggests a measurement our records don't hold. Follows and reposts still read 2026-12-21.

- 2026-12-21 (cloud daily): **X-08 read and closed.** Actions file 2026-12-20 (the 12-21 file had not landed at 14:10 UTC): Bluesky followers 0, follows 0, posts 19; reposts 0 and quotes 0 on every post, including posts 11, 22 and 23; replyCount 1 on four posts of that thread; the 3 outside replies are all from the same probable automated account (`replies.jsonl`, 3 lines). Result: a specific answer kept one account replying; it produced no follow, repost or second participant. Decision (rule set W51): keep answering genuine outside replies when a committed record can answer them; the post-11 thread stays closed; no conversation-based discovery claim. Recheck repost/follow fields in the 12-21 file next run; a late change is logged, not a reopening.

## Decisions 2026-W52 (2026-12-21, cloud weekly)
- **X-08 closed** (daily, 12-21): met on replies only; one probable automated account; 0 follows, 0 reposts. Rule kept: answer genuine outside replies only when a committed record answers them.
- **X-09 retained, not started:** OWNER-ASKS 16 unanswered. Read 2026-12-28; if 16 is still open then, record "not started" and park it.
- **X-07** (closed) reading repeated: WebSearch `UCompute engineering notes` on `ucompute.github.io` → no results; control on `ollama.readthedocs.io` → 10. Negative at T+45.
- X-01, X-05 retained (blocked / local); X-02, X-04 stay abandoned on Bluesky. No new experiment registered: every candidate waits on an owner answer (12, 13, 14, 16).

- 2026-12-30 (cloud daily; the 12-28 read was missed because the routines failed 12-25 to 12-29): **X-09 not started, parked.** OWNER-ASKS 16 is still open, and the development repository's counts were never added to the Actions job. Restart with a fresh 14-day window only if 16 is answered "deliberate"; void if "not deliberate".
