# Competitors (consolidated fact sheet)

Internal. Full profiles, complaints and the 45-source list: `research/raw/competitors-positioning.md` (2026-10-30, founding session). This file holds the current, re-checked facts and the positioning implications. Every fact is from a primary page fetched on the date shown; **unverified** marks anything that could not be re-read. Star counts are what the page showed and drift.

## Current facts (re-checked 2026-10-30, cloud weekly)

| Project | License | Stars | Latest release (releases page) | Distributed mode | Device auth / encryption (their words) | Revocation / removal documented |
|---|---|---|---|---|---|---|
| NVIDIA PAIR | Apache-2.0 | 1.7k | v1.0.0, 13 Oct (assets 2026-10-09); first release v0.1.0 on 26 Aug (corrects the earlier unverified "2026-09-03") | Whole request to one node: "PAIR routes each independent request to one node"; "does not pool GPU memory" | Six-digit PIN, then certificates and mutual TLS; "Cluster mTLS protects participating cluster channels only when identity and certificate material are present" | **Yes, as a UI step:** README "Remove it from another node, which any member can do from Settings → Cluster by removing that node from the list." No certificate revocation or rotation described |
| Mesh LLM | Apache-2.0 | 3.7k | v0.78.1, 05 Oct; rolling preview 30 Oct (the README's Windows section still cites v0.75/v0.76) | Route by default ("If one node can host the full model, it serves the model locally without stage traffic"); split mode available | "QUIC end-to-end encrypts traffic between Mesh nodes"; private meshes invite-token based | Partial: `mesh/docs/MESHES.md` tokens "can expire"; rotating an invite token is "just replacing the file's contents"; CLI has `auth rotate-node` / `auth rotate-owner` (certificate rotation). No node-removal procedure found |
| LM Studio LM Link | Proprietary | n/a | **unverified this run** (lmstudio.ai and tailscale.com outside the routine's allowed network domains) | Whole request to a remote device (Preview, per 2026-10-30 founding read) | End-to-end encrypted via Tailscale (founding read) | Only "disable this device" seen in a snippet (**unverified**). No GA announcement found (search snippets still say Preview, **unverified**) |
| exo | Apache-2.0 | 48.1k | v1.0.71, 23 Apr (year not shown) | Genuine partitioning | README mentions no authentication; maintainer: "exo's api is unauthorized" (#1833, founding read) | n/a (no pairing) |
| Ollama | MIT | 185.3k | v0.40.13, 28 Oct | None (cloud models instead) | "The local API at `http://localhost:11434` does not require authentication." (docs source on GitHub; docs.ollama.com unreachable this run) | n/a |
| llama.cpp RPC | MIT | 132.8k | b12002, 30 Oct (pre-release builds) | Genuine partitioning | RPC README: "the functionality is fragile and insecure."; "Never run the RPC server on an open network or in a sensitive environment!" | n/a |
| LocalAI | MIT | 50.1k | v4.12.1, 23 Oct (security-only patch) | Worker shard and federated routing (experimental) | Shared token over libp2p/EdgeVPN (founding read) | not re-checked |
| Jan | Apache-2.0 | 45.2k | v0.8.8, 28 Oct 2026 | None | Optional API key, 127.0.0.1 default (founding read) | n/a. Repository now opens at `janhq/jan` (redirect from `menloresearch/jan`; redirect itself not confirmed) |
| Petals, prima.cpp, distributed-llama | MIT | 10.7k / 125 / 3.1k (founding read) | not re-checked | Genuine partitioning | None documented | n/a |

Sources re-read this run: github.com/NVIDIA/Personal-AI-Router (README, /releases, /releases/tag/v0.1.0, SECURITY.md); github.com/Mesh-LLM/mesh-llm (README, /releases, mesh/docs/MESHES.md, mesh/docs/CLI.md); github.com/exo-explore/exo (+/releases); github.com/ollama/ollama (+/releases, docs/api/authentication.mdx); github.com/ggml-org/llama.cpp (+ tools/rpc/README.md, /releases); github.com/mudler/LocalAI (+/releases); github.com/janhq/jan (+/releases). Unreachable (`getaddrinfo ENOTFOUND`, outside allowed domains): lmstudio.ai, tailscale.com, docs.ollama.com, nvidia.com.

## What changed since the founding read (same day, earlier)
1. **PAIR documents node removal** in its README (any member, Settings → Cluster). "One-step per-device revoke" is therefore **no longer differentiated vs. PAIR**; it is parity as a capability. What PAIR still does not describe is what removal does cryptographically (no certificate revocation or rotation in README or SECURITY.md).
2. **Mesh LLM documents certificate rotation and expiring invite tokens.** Still no node-removal procedure.
3. PAIR reached 1.0.0 (13 Oct); its first public release was 26 Aug, not 3 Sep.
4. Mesh LLM is at v0.78.1; Jan moved to `janhq/jan`.

## UCompute properties: verdict as of 2026-10-30
| Property | Verdict |
|---|---|
| OpenAI-client compatibility, streaming, loopback-only API | Table stakes |
| Memory-fit before load; hash-verified downloads | Table stakes technically; reliability is the only possible opening, and only with public evidence |
| Whole request on one device | Category (PAIR, LM Link, Mesh LLM default). Say it as a limitation, not a headline |
| Authenticated pairing with pinned keys, TLS 1.3 over QUIC | Differentiated vs. partitioners; parity vs. PAIR, LM Link, Mesh LLM |
| Per-device revoke | **Parity with PAIR** (UI removal). Possible nuance only if UCompute's evidence states what revoke does to the pinned key and that a revoked device is refused (check `claims/registry.json` before saying anything) |
| Default local-only policy (nothing leaves a device until opted in per device) | Differentiated as a default (no page read describes one) |
| Audit log of off-device requests without prompt text | Differentiated (no page read documents one) |

## Implications (supersedes §5 of the raw file where they differ)
1. Lead with **default-deny off-device policy** and the **prompt-free audit log**; mention revoke as part of a complete trust lifecycle (pair → allow → audit → revoke), not as a unique feature.
2. Compare honestly against PAIR; never call any project insecure. Quote others only in their own words with links.
3. Everything is gated on shipping: every project above has a downloadable artifact; UCompute's public repository holds a LICENSE.

## Change record
- 2026-10-30 (cloud weekly): file created from the founding raw lens plus a same-day primary-source re-check; revoke verdict downgraded to parity vs. PAIR; release and repository facts updated.

## Re-check 2026-11-02 (cloud weekly W45)
Sources read: github.com HTML pages (repo, /releases, /security/advisories) via WebFetch; tags via `git ls-remote`; README/SECURITY/LICENSE via raw.githubusercontent.com; commit history since 2026-10-29 from shallow fetches. `gh api` refused for all repos (HTTP 403 "GitHub access to this repository is not enabled for this session"); lmstudio.ai `getaddrinfo ENOTFOUND`. Release-page dates show no year; 2026 taken from asset timestamps and tag commit dates.

| Project | Latest release | Stars | Change since 2026-10-30 |
|---|---|---|---|
| NVIDIA PAIR | v1.0.0, 13 Oct (unchanged) | 1.7k | None. README still: removal via "**Settings → Cluster** by removing that node from the list" or "Settings → Cluster → Leave" |
| Mesh LLM | v0.78.1, 05 Oct; rolling preview 30 Oct (unchanged) | 3.8k | On main, not released: owner-only local management actions now need "a credential held in a private local file" (`~/.mesh-llm/owner-control-token-v2`; control protocol `mesh-llm-control/2`), commit 6a0468d, 2026-11-01; "let owners require signed gossip" (origin signatures on relayed peer records; strict mode only on new meshes), commit 99e20ae, 2026-10-30. Advisories page: none published |
| exo | v1.0.71, 23 Apr 2026 (unchanged) | 48.1k | None |
| Ollama | v0.40.13, 28 Oct (unchanged) | 185.7k | None in release notes or SECURITY.md |
| llama.cpp | b12040, 02 Nov 2026 | 133.1k | RPC README wording unchanged ("fragile and insecure"; "Never run the RPC server on an open network or in a sensitive environment!"). No new advisory after 10-30; newest on page 1: GHSA-j8rj-fmpv-wcxw (RPC, Critical, 26 Mar 2026); GGUF GHSA-96jg-mvhq-q7q7 (18 Mar 2026). Page 2 not read |
| LocalAI | v4.12.1, 23 Oct (unchanged) | 50.1k | On main 2026-11-02, not released: connector calls routed through the owner runtime |
| Jan | v0.8.8, 28 Oct (unchanged) | 45.3k | 10+ GitHub security advisories published 29 Oct 2026 (not in the 10-30 file), incl. a 0.0.0.0 bind that discarded the Trusted Hosts allowlist (GHSA-x6p8-7cp8-c3p6) and DNS rebinding (GHSA-g9j3-j6vx-jqf7); fixes on main 10-30, not yet released. Page 2 not read |
| LM Studio LM Link | **unverified** (host unreachable) | n/a | Search results still say Preview, access in batches; no GA statement found (**unverified**) |

**Verdicts:** unchanged. No competitor page documents a default-deny off-device policy or an audit log of off-device requests without prompt text. Mesh LLM's signed gossip and owner-control credential strengthen its own trust model (parity-direction movement on authenticated control, not on default-deny or audit). Revoke stays parity with PAIR. Jan's advisories are category evidence that widened binds and Host-header checks are a real, recurring problem class; cite only in Jan's own advisory words, never as "Jan is insecure".

- 2026-11-02 (cloud weekly W45): section above added; no verdict change.

## Re-check 2026-12-07 (cloud weekly W50)
Fresh subagent, primary sources only: `git ls-remote --tags`, blobless shallow clones with `git log --since=2026-11-02` (no code run), raw.githubusercontent.com READMEs, WebFetch of GitHub /releases and /security/advisories pages. Release pages show no year; 2026 from tag commit dates. Star counts not obtained (github.com HTML → 403 via curl). Failures: lmstudio.ai `curl: (56) CONNECT tunnel failed, response 403`; Mesh LLM and LocalAI releases pages truncated at 100k characters (v0.81.0-rc notes unread); advisory page 2 not read for llama.cpp or Jan; Mesh commits could not be placed in release tags (shallow history).

| Project | Latest release | Change since 2026-11-02 (their words where quoted) |
|---|---|---|
| NVIDIA PAIR | **v1.1.1** (tag commit 2026-11-18; releases page "30 Nov") | Release notes: "rejection of peers without a certificate pin"; local engine addresses restricted to loopback; "Authenticated peer inventory used for routing and scheduling"; "Trusted-peer identifiers are validated"; removing a manually added node now forgets its saved address. Main: fail-closed peer TLS and a 32 MiB body cap (11-16), non-loopback engine binds rejected (11-23), simplified pairing code (11-24), hostname no longer advertised over mDNS (11-30). README removal wording unchanged. No audit logging in release notes |
| Mesh LLM | **v0.80.0, 16 Nov** (Latest); v0.81.0-rc.1 (03 Dec), rc.2 (05 Dec); v0.79.0 (10 Nov) | Signed gossip now **released** (v0.79.0: "Sign and relay gossip records (phase 1; enforcement later)", "Let owners require signed gossip"). Main 11-29: `mesh-llm auth trust policy allowlist`, **off by default** ("an omitted store keeps policy off"), and "preserve auth audit records" (auth/trust-store changes, not requests). Main: experimental CommitLLM "receipts" auditing which model a peer ran (all off by default); mesh id bound to the signed invite; client-only nodes refuse remote stage writes. Whether these are in the rc builds: undetermined |
| exo | v1.0.71, 23 Apr 2026 (unchanged) | Main 11-03 to 11-05: membership-based node removal, same-build-only connections, leaving nodes announce it. Nothing on auth, bind or audit |
| Ollama | **v0.40.21, 4 Dec**; v0.40.22-rc0 (5 Dec) | Release notes v0.40.14–0.40.21: nothing on auth, bind, distributed or audit. Main: docs for Cloud Messages API key authentication (cloud only) |
| llama.cpp | **b13046, 07 Dec**; new semver tags v1.0.0 (13 Nov), v1.1.0 (26 Nov), v1.1.1 (04 Dec) (release-page status **unverified**) | RPC README warning unchanged ("fragile and insecure"; "Never run the RPC server on an open network or in a sensitive environment!"). README now documents an **RDMA transport** (TCP fallback; macOS RDMA over Thunderbolt 5, macOS 26.2+). RPC commits: typed request helpers with one server-side validation step (11-23); "fix stale alloc_size cache entry reused for larger src tensor" whose message says it could be "overrunning the server-side compute buffer" (12-03); rdma_cm setup for IB/iWARP (12-05). No new GHSA on page 1 (newest GHSA-j8rj-fmpv-wcxw, 26 Mar). No GHSA or commit mentions "copy tensor", CVE-2026-86317 or CVE-2026-118375: all three stay **unverified** |
| LocalAI | **v5.2.0, 05 Dec** (Latest); v5.0.0 (18 Nov) to v5.1.1 (30 Nov) | v5.1.0: "Invite and revoke individual peers instead of sharing one network token across machines"; "A shared registration token no longer authorizes worker heartbeats". v5.2.0: "P2P remains off by default"; `p2p_pair` off by default; P2P devices of a disabled user revoked. No request audit log in release notes |
| Jan | v0.8.8 (unchanged) | The 29 Oct advisories still show no patched release (fixes on main only, 5+ weeks). Main: Trusted Hosts entry fix, extension host grants, MCP tool calls bound to their server, tool-permission revocation docs |
| LM Studio LM Link | **unverified** (host blocked) | not checked |

**Verdicts as of 2026-12-07:**
| Property | Verdict | Change |
|---|---|---|
| Default local-only policy (off-device requests refused until allowed per device) | Still differentiated **as a default**. Mesh LLM ships an optional allowlist trust policy, off by default; LocalAI keeps P2P off by default (feature off, not a per-request policy); PAIR now fails closed on unpinned peers (authentication, not a request policy) | Narrower: the category is moving toward it |
| Audit log of off-device requests without prompt text | Still differentiated: none found | **Watch Mesh LLM**: auth audit records and CommitLLM receipts move it toward audit, but neither records requests |
| Per-device revoke | **Parity** with PAIR, and now with LocalAI v5.1.0 (per-peer invite and revoke) | Broader parity |
| Authenticated pairing with pinned keys | Parity with PAIR (now fail-closed on missing pin), Mesh LLM, LM Link; **no longer differentiated vs. LocalAI** (per-peer invite since v5.1.0) | Weakened |
| Whole request on one device | Category, unchanged | — |

Implications: positioning holds (lead with default-deny and the prompt-free audit log), with less margin; the "complete trust lifecycle" framing (pair → allow → audit → revoke) matters more than any single property. Never call a competitor insecure. For the advisory task: llama.cpp now documents macOS RDMA, so "the shipped engine probably does not build RDMA" needs checking against Engineering's build flags, not assumption; and the 12-03 alloc_size fix ("overrunning the server-side compute buffer") is a candidate primary for the VulnCheck "RPC copy tensor" title (unconfirmed).

- 2026-12-07 (cloud weekly W50): section above added; revoke and pairing verdicts broadened to parity with LocalAI; default-deny and audit verdicts unchanged with a watch on Mesh LLM.

## Re-check 2026-12-14 (cloud weekly W51)
Fresh subagent, primary sources only (`git ls-remote --tags`, blobless clones with `git log --since=2026-12-07`, no code run; raw READMEs and docs; WebFetch of GitHub /releases and /security/advisories). Release pages show no year; the year comes from tag commit dates. The key Mesh LLM quote was re-read by the weekly itself at `raw.githubusercontent.com/Mesh-LLM/mesh-llm/v0.80.0/mesh/docs/LOGGING.md` (lines 33, 45, 53).

| Project | Latest release | Change since 2026-12-07 (their words where quoted) |
|---|---|---|
| NVIDIA PAIR | v1.1.1 (unchanged) | Main 12-11 (#258): "The inviting node now closes a pairing invitation after three incorrect PIN proofs." Nothing on audit, allowlist or bind |
| Mesh LLM | **v0.81.0, 11 Dec** | Stable now includes "Set persistent trust policies and preserve auth audit records (#2948)", "audit peer models with CommitLLM (#2981)". Trust policy **still off by default** (MESHES.md: "The default trust policy is `off`"). **Missed on 12-07: a request ledger that keeps no bodies by default, shipped since v0.80.0** (`mesh/docs/LOGGING.md`): "`metadata_only` is the default capture mode. It records no request or response body"; request callers `local_http`, `remote_quic_http`, `relay`, with `callerEndpointId` and `callerAddr`. It records requests a node **receives**, including from remote peers. Main: plugin deny reason `plugin_policy_denied` visible to the caller; log store bounded to "36 h / 100,000 rows by default" |
| exo | v1.0.71 (unchanged) | No commits since 2026-11-06 |
| Ollama | **v0.40.22** (tag commit 2026-12-10; release page says "05 Dec", conflict, date **unverified**) | Nothing on auth, bind, distributed or audit; "Malformed registry responses can no longer crash the server". v0.40.21 confirmed (tag commit 12-03, page "04 Dec") |
| llama.cpp | **b13267** (tag commit 2026-12-14); semver v1.1.1 | RPC README warning unchanged ("fragile and insecure… Never run the RPC server on an open network or in a sensitive environment!"). RPC commits: b03a763 (12-10) "rpc : do not run custom ops on the server" (message: the CPU backend read a string "at a client address: the server crashed"); de96f03 (12-08) stale graph-uid cache fix. No new GHSA (pages 1 and 2). No commit or GHSA mentions "copy tensor", "oversized", "recv msg", CVE-2026-86317, -118375, -107183 or -34159: all **unverified** |
| LocalAI | v5.2.0 (unchanged) | Main 12-08 to 12-12: "bind relay tokens to the current relay host", "keep each peer in one tenant". No request audit log found |
| Jan | v0.8.8 (unchanged) | **Still no patched release** for the 29 Oct advisories (all 10 on page 1 show none); no commits since 2026-11-18 |
| LM Studio LM Link | **unverified** | lmstudio.ai blocked (`curl: (56) CONNECT tunnel failed, response 403`; WebFetch `getaddrinfo ENOTFOUND lmstudio.ai`) |

**Verdicts as of 2026-12-14:**
| Property | Verdict | Change |
|---|---|---|
| Default local-only policy (off-device requests refused until allowed per device) | Still differentiated **as a default**; Mesh LLM's allowlist is in stable v0.81.0 but off by default | Unchanged, narrowing |
| Audit log of off-device requests without prompt text | **No longer differentiated as stated.** Mesh LLM has shipped (v0.80.0, 16 Nov) a request log with no bodies by default that records requests arriving from remote peers. What remains unmatched in what we found: a log on the **sending** device of which requests left it, by default, with no prompts. Whether that distinction holds against Mesh's `relay` rows and receipts needs a careful read before anyone leans on it | **Weakened** (our 12-07 verdict was wrong: the doc was already in v0.80.0) |
| Per-device revoke; authenticated pairing | Parity (PAIR, LocalAI, Mesh LLM); PAIR adds a PIN attempt limit | Unchanged |
| Whole request on one device | Category | — |

Candidate primary for the advisory task: llama.cpp b03a763 (12-10), a server crash on a read at a client-supplied address via custom ops, not linked to any CVE here. Pin b11609 predates it by number.

- 2026-12-14 (cloud weekly W51): section above added; audit-log verdict weakened and the 12-07 miss recorded; default-deny verdict unchanged.

## Re-check 2026-12-21 (cloud weekly W52)
Primary sources only, read by the weekly itself: `git ls-remote --tags`, blobless clones (`git log`, `git show` of release-note and doc files at the tag or `origin/HEAD`); no code run. Dates are commit dates.

| Project | Latest release | Change since 2026-12-14 (their words where quoted) |
|---|---|---|
| NVIDIA PAIR | **v1.2.0** (release-notes commit 9f71dbd, 2026-12-17) | `docs/release-notes.mdx` 1.2.0: in-app engine updates; "Pairing invitations close after three incorrect PIN attempts"; "Local engine starts reject non-loopback `bind` overrides. Operators who need one can set the `engine_allow_lan_bind` node setting, which defaults to false"; peer identifiers must be canonical UUIDs (#260); no longer advertises the hostname on mDNS. Nothing on refusing a paired peer's requests by default, and nothing on a request audit log |
| Mesh LLM | v0.81.0 (unchanged) | 53 commits on main since 12-14 (plugins, receipt-audit evidence for plugins, CLI defaults). `private-meshes.mdx` on main: "The default trust policy is `off`" |
| exo | v1.0.71 (unchanged) | — |
| Ollama | **v0.40.25** (2026-12-18; v0.40.23 12-16, v0.40.24 12-17 with llama.cpp b13448) | 69 commits since v0.40.22; none on auth, bind, origin or security by subject |
| llama.cpp | **b13574** (2026-12-21) | RPC README warning unchanged ("fragile and insecure… Never run the RPC server on an open network"). RPC commits: 9a576d6 (12-15) "add a single-op SUPPORTS_OP command"; 557d166 (12-15) "erase the cached graphs on the server when a buffer is freed". No commit names a CVE or advisory on our list |
| LocalAI | **v5.3.0** (2026-12-18) | 3b53d7c "make LAN pairing opt-in" (body: "LAN pairing advertised the instance name and version and accepted unpaired LAN connections on every share-mode server with mDNS on. Start it only with --p2p-lan-pairing"); c951c93 "bound unpaired inbound connections from LAN adverts" (an unauthenticated mDNS advert could get a libp2p connection); 3cdf9ed "named sharing groups for paired instances" |
| Jan | v0.8.8 (unchanged) | No release; advisories' patched release still not seen (not re-read at the advisory pages this week) |
| LM Studio LM Link | **unverified** | not retried (blocked from the cloud for three weeks) |

**Verdicts as of 2026-12-21:**
| Property | Verdict | Change |
|---|---|---|
| Default local-only policy for paired devices (each device's requests refused until allowed) | Still undocumented elsewhere **as a default**. PAIR and LocalAI now close *exposure* by default (LAN bind, LAN pairing discovery); that is not the same property | Unchanged, narrowing |
| Audit log of off-device requests without prompt text | Not differentiated (Mesh LLM, W51) | Unchanged |
| Per-device revoke; authenticated pairing; PIN attempt limit | Parity | Unchanged |

- 2026-12-21 (cloud weekly W52): section above added; no verdict reversed. LocalAI and PAIR moved toward closed-by-default exposure.
