# 01. Introduction and Goals (arc42 §01)

> Standard: **arc42** / **ISO/IEC/IEEE 42010:2022** | Baseline: **Zelda System `Build b421`**

## 1. System Overview
Zelda System is a multi-account asynchronous automation orchestrator built for Discord's OwO ecosystem. It manages a coordinated fleet of 2 to 100 accounts inside a single host process while maintaining strict network isolation, low memory footprint, deterministic state machines, and a bilingual (`ENG` / `VNM`) web control plane.

## 2. Primary Architectural Goals

| Priority | Quality Goal | Architectural Mechanism |
| :---: | :--- | :--- |
| **1** | **Account Safety & Anti-Correlation** | Per-account proxy isolation (zero real-IP/token leak), Hunt Risk-Zone pacing, Captcha Wave Shield, human-like jitter, and strict HuntBot/Captcha isolation. |
| **2** | **Fleet Reliability & Self-Healing** | Five recovery watchdogs (`Response Gate`, `Queue Stall`, `Lost Command`, `Loop/Memory`, `Reconnect Governor`), atomic persistence, clean exit-`75` session cycling, and selective restart resume. |
| **3** | **Deterministic Multi-Account Coordination** | Thread-safe process-wide coordinators (`BossCoordinator`, `QuestCoordinator`) enforcing guild boundaries, turn ordering, send-confirmed handshakes, and channel-scoped `429` backoff. |
| **4** | **Maintainable Configuration & Low Footprint** | Two-tier config (`USER_DEFAULTS` vs internal core tuning), sparse per-account overrides, shared CPU ONNX inference session, batched SQLite WAL writer, and dependency-injected web blueprints. |
| **5** | **Cross-Platform Parity** | Identical domain logic across Windows desktop, Linux headless server, and Android Termux ARM64 with graceful degradation when optional OCR, ONNX, or headless browser layers are unavailable. |

## 3. Stakeholders

| Role | Concern |
| :--- | :--- |
| **System Author / Owner** | Keep commercial source code private while publishing complete, reviewable, re-implementable architectural specifications. |
| **Independent Architects / Engineers / AI Builders** | Understand state machines, invariants, data schemas, HTTP/SSE contracts, and edge cases clearly enough to evaluate or independently re-implement the design. |
| **Fleet Operators** | Predictable lifecycle transitions, safe defaults, transparent telemetry, encrypted backups, and zero accidental secret exposure. |
