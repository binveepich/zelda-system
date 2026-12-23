# 02. Architecture Constraints (arc42 §02)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

## 1. Technical Constraints
- **TC-01 (Single-Process Cooperative Concurrency)**: Managed accounts share a host process; blocking synchronous I/O inside any account's event loop starves heartbeat and message dispatch. Heavy I/O (SQLite commits, webhook HTTP delivery, file stats flushing, OCR execution) MUST be offloaded to dedicated background workers or executors.
- **TC-02 (Platform Environment Variance)**:
  - Windows imposes transient file-locking semantics requiring bounded atomic-replace retries (`4` attempts, `30ms` spacing).
  - Modern Debian/Linux enforces isolated runtime environments and often lacks display servers.
  - Android Termux ARM64 lacks reliable headless Chromium support and may lack prebuilt ONNX runtime packages.
- **TC-03 (External Protocol Reality)**: OwO mixes plain text replies, rich embeds, Component V2 interactive cards, ephemeral notices (invisible to other accounts), and dynamically generated PNG board images hosted on Discord's CDN (subject to expiring URLs and `404` responses).
- **TC-04 (Discord Rate Limits & Component Expiry)**: Interactive Component V2 buttons expire/disable roughly `600s` after the last click; outbound webhooks and channel interactions face `HTTP 429` (`Retry-After`) penalties.
- **TC-05 (SQLite Single-Writer Concurrency)**: Concurrent multi-loop writes to one SQLite database risk `database is locked` errors unless serialized through a WAL-mode batched writer thread.

## 2. Organizational & Security Constraints
- **OC-01 (Zero-Secret Specification Boundary)**: Public specifications never include live Discord tokens, webhook URLs, password hashes, captcha keys, proxies, real Discord user/channel/guild IDs, personal handles, internal IPs, or real domains. The only public Discord ID permitted in specs is the global public OwO bot ID (`408785106942164992`).
- **OC-02 (Zero-Executable-Code Repository)**: This repository permits declarative prose, diagrams (`strict`), interface/event contracts, and DBML data models only — no source code, binaries, migrations, or deployment runbooks.
- **OC-03 (Licensing)**: Distributed under GNU General Public License v3.0 (see `LICENSE`).
- **OC-04 (Bilingual UX Contract)**: End-user control-plane UI and webhook notifications support Vietnamese (`vi`) and English (`en`); internal specification artifacts remain English for unambiguous tooling and AI consumption.
