# Hi, I'm Burke Taylor

**Software & Automation Engineer** building private AI infrastructure, Rust/Python systems, MCP tool servers, and isolated agent execution environments. Currently in PEI, Canada — open to relocation across the **EU (Germany, Netherlands, Nordics)**.

- **Focus areas:** Private & policy-aware RAG · Hardware-attested confidential inference (Intel TDX/DCAP) · VM-isolated agent sandboxes (QEMU/KVM, Docker Sandboxes) · MCP gateways · Rust & C++ systems · PostgreSQL / TimescaleDB · Kubernetes (K3s/Helm)
- **Connect:** [LinkedIn](https://linkedin.com/in/rburketaylor) · rburketaylor@gmail.com

---

### Highlighted Open-Source & Personal Work

| Project | Stack | What It Is |
| :--- | :--- | :--- |
| [**thttpd-rs**](https://github.com/rburketaylor/thttpd-rs) | Rust, C, Docker | Drop-in Rust port of `sthttpd 2.27.0`, verified against the original C binary with differential tests (`deny.toml`, `SECURITY.md`, security container). |
| [**BahnVision**](https://github.com/rburketaylor/BahnVision) | Python, FastAPI, Polars, PostgreSQL, Valkey, React | Real-time Germany-wide GTFS / GTFS-RT transit ETL, heatmap dashboard, single-flight + circuit-breaker caching, 400+ tests, Stryker mutation testing & CI security scanning. |
| [**entr-rs**](https://github.com/rburketaylor/entr-rs) | Rust, inotify / kqueue | Rust port of the `entr` kernel-level file-watcher & test runner. |
| [**messy-doc-extraction**](https://github.com/rburketaylor/messy-doc-extraction) | Python, QLoRA, VLM | End-to-end dirty-to-clean synthetic document extraction SFT/QLoRA pipeline (`DeepSeek V4 Flash` teacher → `LFM2.5-VL-1.6B`) with field-level evals. |
| [**draft-and-verify**](https://github.com/rburketaylor/draft-and-verify) | Python, Local LLMs | CLI generating K candidate code edits via local models with automated verifier-model selection and evaluation. |
| [**clipboard-sync**](https://github.com/rburketaylor/clipboard-sync) | TypeScript, Vue 3, Electron, FastAPI, PostgreSQL | Local-first Chrome MV3 extension (Native Messaging) + Electron desktop client synced through a Dockerized FastAPI backend. |

### Open-Source Contributions

- [**oh-my-pi**](https://github.com/can1357/oh-my-pi) *(TypeScript / Rust AI coding agent, 13k+ stars)* — merged PRs fixing LLM provider edge cases, model discovery fallbacks, `tool_choice` / config-spread crashes, and synchronous slash-command TUI autocomplete with regression tests:
  [#904](https://github.com/can1357/oh-my-pi/pull/904) · [#964](https://github.com/can1357/oh-my-pi/pull/964) · [#1010](https://github.com/can1357/oh-my-pi/pull/1010) · [#1048](https://github.com/can1357/oh-my-pi/pull/1048)
- [**xray-monolith**](https://github.com/rburketaylor/xray-monolith) *(C++ / DX11 / Lua)* — multi-round game-engine profiling and rendering/UI/allocator performance optimization patches.
