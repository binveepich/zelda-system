# 07. Conceptual Deployment Topology (arc42 §07)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**
>
> **Strict `3-NO` Notice**: This section describes **conceptual execution nodes and trust boundaries only**. Operational setup steps, CLI commands, service manifests, and network addresses are intentionally excluded.

## 1. Execution Node Archetypes

| Node Class | Hardware / OS Profile | Capability Envelope | Recommended AutoVote Mode |
| :--- | :--- | :--- | :--- |
| **Desktop Workstation** | Windows 10/11 (GUI present) | Full runtime: portable OCR engine, shared CPU ONNX inference, desktop alerts, optional headless browser voting. | `browser` or `http` |
| **Headless Server / VPS** | Linux / Debian 13 (no GUI) | Full background fleet orchestration, system OCR engine, supervisor-managed restart-on-exit-`75`, memory-gated headless browser (`>= 1800 MB` RAM heuristic). | `http` (default) or `browser` if RAM allows |
| **Mobile ARM64 Node** | Android Termux (battery & memory constrained) | Isolated virtual runtime inheriting prebuilt native image/crypto/numpy libraries, system wake-lock retention, desktop alerts disabled, optional ONNX runtime (falls back cleanly to external/manual captcha resolution). | `http` only (headless Chromium excluded) |

## 2. Conceptual Trust Zones & Egress Separation

1. **Operator Access Zone**:
   - The web control plane binds privately to the host loopback or an encrypted private administrative tunnel (never exposed unauthenticated to the public internet).
   - Two conceptual operating modes exist:
     - **Integrated Fleet Mode**: Runs fleet orchestrator and control plane together (conceptual port class: primary control port).
     - **Configuration-Only Mode**: Hosts the control plane without opening Discord gateway sessions (conceptual port class: standalone setup port).
2. **Account Egress Zone (Isolated Per Identity)**:
   - Each managed account binds to an assigned proxy slot from `proxies.txt` (supporting `SOCKS5`, `SOCKS5H`, `SOCKS4`, `HTTP`, `HTTPS`, and `AutoProtocol` probing order `socks5 → http → socks4`).
   - Gateway WebSockets, REST commands, CDN image fetches, and Component V2 clicks traverse exclusively that account's proxy path.
3. **Auxiliary Egress Zone (Decoupled Services)**:
   - **AutoVote Top.gg**: Selects randomly per vote attempt from the shared proxy pool (falling back to host egress only when the pool is empty), decoupled from account-dedicated proxies.
   - **Captcha Providers**: Invoked strictly with challenge metadata and provider keys — never Discord account tokens.
   - **Discord Webhook Sink**: Single outbound transport worker protected by the process-wide `3 req/s` token bucket.
4. **Local Persistence Zone**:
   - All runtime configs, sparse overrides, JSON state ledgers, SQLite WAL database, rotating session logs, and encrypted `.zbak` backup snapshots reside on local storage under atomic-write discipline.

## 3. Process Supervision Contract (Conceptual)
- The host supervisor distinguishes normal shutdown (`0`), fatal configuration/runtime errors (non-zero, halt for inspection), and intentional **session-cycle clean restart (`75`)**, which triggers a short cooldown (`3–5s`) followed by a fresh process launch that consumes the filtered `resume_accounts.json` snapshot.
