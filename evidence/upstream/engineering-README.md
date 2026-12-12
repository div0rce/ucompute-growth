# UCompute

**Run AI models on the best compute you have, with one install and no account.**

UCompute (formerly Common) is an open-source, local-first AI inference platform: a Rust daemon and CLI, an OpenAI-compatible API on `127.0.0.1`, and a Tauri desktop app. It detects the hardware, picks the backend, checks that a model fits in memory before loading it and, with explicit pairing, can run a request on another device you trust. Site: [ucompute.org](https://ucompute.org).

![UCompute desktop app dashboard after a local Qwen2.5 0.5B run on an Apple M2](docs/evidence/img/desktop-ui2/dashboard-1440x900-dark.png)

**Proof points** (each links to a committed record):

- Local inference on a MacBook Air M2 with 8 GB: Qwen2.5 0.5B Instruct (Q4_K_M) at 123 tokens/s decode and 37 ms to first token on Metal, 84 tokens/s on CPU. Median of 3 runs, 64 tokens ([benchmarks/results](benchmarks/results)).
- The unmodified official OpenAI JavaScript and Python clients pass against `common serve` ([verification log](docs/VERIFICATION.md), F-09-01).
- Installed macOS and Windows desktop apps paired through their UIs; a prompt from the Windows app ran on the Mac and a Mac request ran on the Windows laptop's Arc GPU ([evidence](docs/evidence/desktop-two-machine-2026-10-19.md)). This is a whole request on one peer, not pooling.
- 36 of 148 baseline (P0) requirements are VERIFIED with recorded evidence; 103 are not started ([ledger](docs/requirements/REGISTRY.md)).

**Status: pre-release.** Works: local CPU and Metal inference on macOS arm64, the API, the packaged macOS app, and trusted-device remote execution between a Mac and a Windows laptop. Experimental: the Windows x64 app and the Linux x86_64 CPU daemon, each verified on one machine. Not done: splitting one model across devices (single-host runs only), three-node runs, signed releases, the public network and cloud. No stable cross-platform release is claimed. Details: [progress](docs/PROGRESS.md), [verification](docs/VERIFICATION.md), [blockers](docs/BLOCKERS.md); further evidence for [desktop UI 2.0](docs/evidence/desktop-ui2-2026-10-22.md), [connecting without mDNS](docs/evidence/mesh-physical-2026-10-22-eduroam.md), the [Linux install](docs/evidence/linux-install-2026-10-24.md) and the [infrastructure decision](docs/decisions/ADR-0004-infrastructure-program.md).

## What works today

| Product | Status |
|---|---|
| **Common Run** (local inference) | CLI + OpenAI-compatible API + desktop app on macOS arm64; real GGUF models through a pinned, hash-verified llama.cpp engine; CPU and Metal; streaming; cancellation; memory feasibility before load; Windows x64 desktop app EXPERIMENTAL: built from caf1497, installed and paired (evidence af3e37c); a UI 2.0 build from 593d4ea is installed on the test laptop, with its firewall consent step evidenced; local first token through its UI not yet recorded |
| **Common Mesh** (trusted devices) | Opt-in authenticated pairing, encrypted remote inference, privacy policy and revocation; recorded Mac/Windows daemon and installed-desktop evidence. Whole requests run on one selected peer. Genuine pooling remains unimplemented |
| **Common Swarm** (opt-in network) | Not yet; disabled by design until security gates pass |
| **Common Cloud** | Not yet |

## Quick start (macOS, Apple Silicon)

```bash
git clone https://github.com/div0rce/ucompute-dev && cd ucompute-dev
cargo build --release -p common-cli
export PATH="$PWD/target/release:$PATH"

common setup                 # downloads + verifies the pinned llama.cpp engine (~12 MB)
common models list           # catalog with size, license and "fits on this machine"
common models pull qwen2.5-0.5b-instruct-q4_k_m   # shows the license, then downloads + verifies (491 MB)
common run qwen2.5-0.5b-instruct-q4_k_m --chat -p "Explain unified memory in two sentences."
```

Other commands: `common hardware --json`, `common models inspect <id>`, `common chat <id>`, `common serve` (OpenAI-compatible API on `127.0.0.1:8192`), `common bench <id>`, `common doctor`.

Use it from any OpenAI client:

```bash
common serve &
curl http://127.0.0.1:8192/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"qwen2.5-0.5b-instruct-q4_k_m","messages":[{"role":"user","content":"Hello"}],"stream":true}'
```

Desktop app: a control center with seven sections (Dashboard, Devices, Models, Jobs, Chat, Activity, Settings) over the same API; see [apps/desktop/README.md](apps/desktop/README.md). Development loop:

```bash
common serve                         # terminal 1
cd apps/desktop && pnpm install && pnpm dev   # terminal 2; or `pnpm tauri dev` for the native window
```

## Naming and direction

UCompute is the product's name and Common its former name ([D-021](docs/DECISIONS.md)). Code identifiers in this tree still use the former name: the `common` CLI, crate names, `COMMON_HOME`, HTTP headers such as `X-Common-Target`. A full rename is decided (D-028) and not yet applied here. The product names in this README (Common Run, Mesh, Swarm, Cloud) map one-to-one to UCompute Run, Mesh, Swarm and Cloud. Naming and trademark clearance remain open and are not claimed.

The [specification](docs/SPEC_HANDOFF_V2.md), sections 25 to 33, defines the product, device roles, developer platform, delivery backlog and release gates. Its direction: use your own compute for free, let trusted people use your hardware for free, and later share compute for credits on an opt-in network. That is a direction, not availability: no credits, purchases, Swarm or Cloud exist, and every economic figure in the specification is a hypothesis.

## Principles

Local-first, account-optional, secure by default (the API binds `127.0.0.1`; the engine port is never exposed; prompts are never logged), no silent model substitution, no fabricated benchmarks, no cryptocurrency. The threat model is in `docs/security/THREAT_MODEL.md`.

## Repository

- `crates/`: Rust workspace of 11 crates (`common-core`, `-hardware`, `-models`, `-artifacts`, `-runtime`, `-api`, `-cli`, `-network`, `-identity`, `-policy`, `-observability`)
- `apps/desktop/`: Tauri 2 + React desktop app
- `catalog/`: pinned models (revision + SHA-256 + license) and engine releases
- `docs/`: specification, requirements registry, decisions (ADRs), research, security, verification evidence
- `tests/`, `benchmarks/`: integration tests and benchmark results with hardware manifests
- `AGENTS.md`: how engineering sessions (human or AI) work in this repo

## Developing

```bash
scripts/fetch-fixtures.sh                 # engine + tiny test models into ./.common
COMMON_HOME=$PWD/.common cargo test       # includes real-inference tests
cargo clippy --all-targets -- -D warnings
python3 scripts/validate_registry.py      # requirements ledger must stay valid
python3 -m unittest discover -s tests/distributed/two_machine   # offline two-machine driver tests (synthetic fakes)
```

Runs on two physical machines (daemon API runs, not app UI runs), the test laptop's setup and the accessibility tree dumps: `docs/environment/windows-test-host.md`.

See `CONTRIBUTING.md`. Security reports: `SECURITY.md`.

## License

Apache-2.0. Model weights are governed by their own licenses, shown in the catalog and before every download. The inference engine is [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT), pinned by hash and downloaded by `common setup`; it is not bundled in this repository.

Built by Moustafa Nasr ([GitHub](https://github.com/div0rce), [LinkedIn](https://www.linkedin.com/in/mn801)).
