# Hi, I'm Burke Taylor

**Software & Automation Engineer** at MDS Coating Technologies (Jul 2026 – Present), building private AI infrastructure, Rust/Python systems, MCP tool servers, and isolated agent execution environments. Based in PEI, Canada — open to relocation across **Netherlands · Germany · Denmark · Japan**.

- **Experience:** 10+ years building software · 3+ years salaried software engineering
- **Focus areas:** Private & policy-aware RAG · Hardware-attested confidential inference (Intel TDX/DCAP) · VM-isolated agent sandboxes (QEMU/KVM, Docker Sandboxes) · MCP gateways · Rust & C++ systems · PostgreSQL / TimescaleDB · Kubernetes (K3s/Helm)
- **Work authorization:** Canadian citizen · eligible for Dutch HSM under-30 · German EU Blue Card IT route (36-month threshold clears March 2027) · 2-year Canada–Japan Working Holiday Visa
- **Connect:** [LinkedIn](https://linkedin.com/in/rburketaylor) · [rburketaylor@gmail.com](mailto:rburketaylor@gmail.com)

---

### Highlighted Open-Source & Personal Work

| Project | Stack | What It Is |
| :--- | :--- | :--- |
| [**thttpd-rs**](https://github.com/rburketaylor/thttpd-rs) | Rust, C, Docker | Drop-in Rust port of `sthttpd 2.27.0`, verified against the original C binary with 557 automated tests, differential harness, `deny.toml`, `SECURITY.md`, and hardened example container. |
| [**BahnVision**](https://github.com/rburketaylor/BahnVision) | Python, FastAPI, Polars, PostgreSQL, Valkey, React | Real-time Germany-wide GTFS / GTFS-RT transit ETL and heatmap dashboard with single-flight + circuit-breaker caching, 400+ tests, Stryker mutation testing, and CI security scanning. |
| [**entr-rs**](https://github.com/rburketaylor/entr-rs) | Rust, filesystem events | Rust port of `entr` using the `notify` crate (inotify on Linux, FSEvents on macOS). |
| [**messy-doc-extraction**](https://github.com/rburketaylor/messy-doc-extraction) | Python, QLoRA, VLM | Synthetic dirty-to-clean invoice extraction pipeline: teacher labeling, QLoRA fine-tuning of `LFM2.5-VL-1.6B`, and field-level gold evals (code complete; live GPU/API run pending). |
| [**draft-and-verify**](https://github.com/rburketaylor/draft-and-verify) | Python, Local LLMs, CI | CLI generating K candidate code edits via local models with automated verifier-model selection and evaluation. |
| [**clipboard-sync**](https://github.com/rburketaylor/clipboard-sync) | TypeScript, Vue 3, Electron, FastAPI, PostgreSQL | Local-first Chrome MV3 extension (Native Messaging) + Electron desktop client synced through a Dockerized FastAPI backend. |
| [**qwen3-tts-hub**](https://github.com/rburketaylor/qwen3-tts-hub) | Python, CUDA, Qwen3-TTS | Self-contained RTX 3090 hub and CLI for probing, running, and benchmarking Qwen3-TTS 1.7B speech models. |
| [**BookTrackr**](https://github.com/rburketaylor/BookTrackr) | Vue 3, TypeScript, Pinia, Vitest | Vue 3 + TypeScript book-tracking SPA demo with mocked auth guards, filterable library, light/dark themes, and Vitest unit tests. |

### Open-Source Contributions

- [**oh-my-pi**](https://github.com/can1357/oh-my-pi) *(TypeScript / Rust AI coding agent, 42k+ stars)* — 4 merged PRs fixing LLM provider edge cases, model discovery fallbacks, `tool_choice` / config-spread crashes, and synchronous slash-command TUI autocomplete with regression tests:
  [#904](https://github.com/can1357/oh-my-pi/pull/904) · [#964](https://github.com/can1357/oh-my-pi/pull/964) · [#1010](https://github.com/can1357/oh-my-pi/pull/1010) · [#1048](https://github.com/can1357/oh-my-pi/pull/1048)
- [**xray-monolith**](https://github.com/rburketaylor/xray-monolith) *(C++ / DX11 / Lua fork)* — multi-round game-engine profiling and rendering/UI/allocator performance optimization patches.

### What I'm Looking For

Senior backend, platform, infrastructure, or applied-AI engineering roles where I can own production systems end to end — especially teams working on secure execution, private inference, developer tooling, or data-heavy products. I write tested, documented code and separate what is built-and-locally-verified from what is deployed-and-accepted.
