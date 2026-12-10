### Hi, I'm Xintong Liao (Tim2354)

Software Engineering undergraduate at SCAU (Class of 2028). I build **Agent Harness runtimes** and **full-stack AI systems** with Rust, Go, and TypeScript.

[CST Pilot Website](https://cst-pilot.cstoa.top/) · [Email](mailto:tim2354@foxmail.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-green.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./profile-3d-contrib/profile-green.svg" />
  <img alt="3D GitHub Contribution Graph" src="./profile-3d-contrib/profile-green.svg" width="100%" />
</picture>

#### Selected Work

| Project | Stack | What It Solves |
| --- | --- | --- |
| [**CST Pilot**](https://github.com/SCAU-Computer-Serving-Team/cst-pilot) · [Live Site](https://cst-pilot.cstoa.top/) | Rust 2024 · GPUI · Ratatui · React 19 | Portable Windows field-diagnostics Agent kit (170 MiB -> 41 MiB). Pure-Rust `$MFT` parallel disk scanner, interactive Runbook execution, `PathGuard`, BitLocker secret redaction, and Ed25519 + WAL rollback updater. |
| [**CST Pilot Server**](https://github.com/SCAU-Computer-Serving-Team/cst-pilot-server) | Go · SQLite · Nginx | Production telemetry & signed release distribution backend with Ed25519 replay-protected installation auth and per-IP / per-install rate limiting. |
| [**pi (Personal Fork)**](https://github.com/Here-Tim2354/pi) | TypeScript · Node.js | Custom coding-agent toolkit fork with rule-based Prompt Cache warming extensions, boundary hooks, and Windows runtime fixes. |
| [**MinimumAgentLoop**](https://github.com/Here-Tim2354/MinimumAgentLoop) | Python · Sandbox | Minimal from-scratch Agent loop implementing DeepSeek thinking, tool dispatch, sandboxed bash execution, and CLI permission modes. |

#### Engineering Practice

- **Agent Harness & Runtime Control**: Context budgeting, Prompt Cache hit preservation, tool safety guards, and deterministic state-machine fallbacks.
- **Spec-Driven Engineering (SDD)**: Multi-worktree parallel development backed by independent read-only security/concurrency review, static architecture boundary gates, and end-to-end tests.
- **Production Delivery**: Shipping verifiable software to real users — from portable desktop binaries and hardware/WebSocket realtime links to web performance tuning.
