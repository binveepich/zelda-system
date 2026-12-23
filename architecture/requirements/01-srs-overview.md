# 01. Software Requirements Specification (SRS) Overview

> Standard: **ISO/IEC/IEEE 29148:2018** | Baseline: **Zelda System `Build b421`** | Track: `PURE-ARCHITECTURE`

## 1. Purpose and Scope

Zelda System is a non-blocking, asynchronous multi-account automation orchestrator for Discord's OwO game ecosystem. It coordinates a fleet of 2 to 100 Discord accounts with isolated network identities, automated game-loop scheduling, cross-account quest and boss coordination, OCR-assisted checklist extraction, tiered captcha resolution, SQLite-backed economic ledgers, encrypted backup archiving, and a bilingual (`ENG` / `VNM`) web control plane.

### In Scope
- Multi-account fleet lifecycle: wave startup, standby gating, selective restart recovery, and session cycling.
- Core game automation modules: hunting, battling, prayer/curse, cookies, dailies, checklists, quests, HuntBot, guild boss fights, gambling, weapon economy, shop purchases, team optimization, lootbox/crate opening, giveaways, and group level chat.
- Cross-account coordination without violating guild boundaries or spamming shared channels.
- Hybrid Component V2 text parsing and disk-staged two-pass OCR for quest and checklist boards.
- Layered anti-detection, Hunt Risk-Zone pacing, Captcha Wave Shield, and five automated recovery watchdogs.
- Zero-leak per-account proxy isolation and randomized proxy-pool routing for Top.gg AutoVote.
- Multi-user web control plane with RBAC, live SSE telemetry, preset management, and encrypted backup export.

### Out of Scope (for this public specification repository)
- Commercial implementation source code, runtime binaries, trained ONNX weights, and test suites.
- Deployment scripts, service manifests, tunnel configurations, live endpoints, and operational runbooks.
- Live credentials, tokens, proxy lists, captcha provider keys, and real Discord identifiers.

## 2. Stakeholders and Actors

| Actor | Type | Responsibilities / Interactions |
| :--- | :--- | :--- |
| **Fleet Operator (`admin` / `operator`)** | Human | Configures accounts, proxies, presets, and captcha providers; monitors telemetry; manually rerolls quests or resolves escalated captchas; exports encrypted backups (`admin`). |
| **Primary Bot Account** | Managed Identity | Executes scheduled OwO commands, participates in quests/bosses, reports balances and events, maintains an isolated proxy path. |
| **Peer / Alt Account** | Managed Identity | Assists sibling accounts in shared channels for `action_receive`, `pray`, `curse`, `cookie`, and `battle_friend` handshakes; participates in Guild Boss turn bursts. |
| **Warehouse Account** | Target Identity | Receives scheduled surplus Cowoncy transfers subject to OwO daily level-tiered limits and SQLite ledger reconciliation. |
| **Discord Gateway & REST** | External System | Delivers real-time message/interaction events (`MESSAGE_CREATE`, `MESSAGE_UPDATE`, `INTERACTION_*`) and executes outbound messages and Component V2 clicks. |
| **OwO Bot (`408785106942164992`)** | External System | Public game engine emitting text replies, embeds, Component V2 interactive cards, ephemeral ticket notices, and PNG quest/checklist boards. |
| **Captcha Solving Providers** | External Systems | Third-party APIs (`Captchaly`, `YesCaptcha`, `NopeCHA`, `AntiCaptcha`, `CapSolver`) invoked strictly in tiered fallback order after or alongside local ONNX evaluation. |
| **Top.gg Voting Surface** | External System | External voting platform targeted asynchronously via lightweight HTTP or headless browser backends outside the main farm command queue. |
| **Discord Webhook Sink** | External System | Receives rate-limited, redacted, sky-blue (`#0EA5E9`) alert embeds and startup summaries. |

## 3. Operating Environments

The specification targets three distinct runtime environment classes without altering domain logic:
1. **Desktop Workstation (`Windows 10/11`)**: Full local capabilities including portable OCR engine provisioning, optional headless browser voting, and local desktop notifications.
2. **Headless Server (`Linux / Debian 13 CLI`)**: Long-running non-GUI execution with strict virtual-environment isolation, system OCR packages, and memory-gated optional browser voting (`>= 1800 MB` RAM heuristic).
3. **Mobile ARM64 (`Android Termux`)**: Constrained-memory execution requiring wake-lock lifecycle management, pure-HTTP voting mode, disabled desktop notifications, and optional prebuilt ONNX runtime availability.

## 4. Assumptions and Dependencies

- Each managed account holds a valid Discord credential provisioned privately outside version control.
- Shared-channel coordination features (`quest`, `cookie`, `boss`, `group_chat`) assume participating accounts share visibility of the configured guild channel.
- OwO daily resets follow the `America/Los_Angeles` timezone boundary (`00:00` Pacific Time).
- All outbound traffic to Discord, OwO image CDN, or Top.gg respects the configured proxy routing policy.
- External services may enforce rate limits (`HTTP 429`), ephemeral rejections, or format migrations; all parsers and schedulers fail closed rather than issuing blind destructive actions.

## 5. Provenance and Confidence Notation

Specifications in this repository label key details using:
- **Observed**: Directly verified against the internal `Build b421` implementation.
- **Derived**: Formally abstracted from observed constants, schemas, and state transitions.
- **Unknown / Uncalibrated**: Environment-dependent thresholds or live external parameters that an independent re-implementation must calibrate experimentally.
