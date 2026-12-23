---
id: "0007"
title: "Combine local ONNX inference, tiered web solvers, and a fleet-wide Wave Shield"
status: "accepted"
date: "2026-12-24"
decision-makers:
  responsible: "Security Subsystem"
  accountable: "Project Owner"
  consulted: "Core Architecture"
  informed: "Operators & AI Contributors"
tags: ["captcha", "security", "resilience"]
---

# ADR-0007: Tiered Captcha Solver and Fleet-Wide Wave Shield

## Context and Problem Statement
Automated fleets face both individual bot-suspicion challenges (letterword image captchas and web hCaptchas) and correlated fleet-wide detection bursts. Relying on a single external solver creates a single point of failure (zero balance, auth error, downtime), while ignoring concurrent hits risks cascading flags across sibling accounts.

## Decision Drivers
- Keep fast, zero-cost local solving for image captchas via a single shared CPU ONNX session.
- Provide deterministic multi-provider fallback with resilient error classification (`auth`, `network`, `no_credits`).
- Automatically dampen sibling activity when multiple accounts hit captcha in a short window.
- Allow safe manual operator override via the control plane.

## Considered Options
1. Hybrid local ONNX + ordered 4-provider web tier (`Captchaly → YesCaptcha → NopeCHA → AntiCaptcha`) + `CapSolver` for AutoVote Turnstile + `WaveShield`.
2. Single hardcoded captcha API provider.
3. Manual-only operator captcha resolution.

## Decision Outcome
Chosen option: **Option 1 — Hybrid tiered solver + `WaveShield`**. Distinguishes transient network blips from zero credits during startup balance probes, triggers `wave_hold` across non-flagged active siblings when `>= 3` distinct accounts hit captcha within `300s` (hold `20–40m`, staggered release over `10m`), and queues unresolved challenges for manual submission.

### Positive Consequences
- Cost control via local ONNX and resilient automatic failover across web providers.
- Coordinated fleet cool-off mitigates cascading account flags.
- Clean degradation on ARM64 nodes without ONNX runtime.

### Negative Consequences / Trade-offs
- External solver keys must be isolated in `captcha.toml` and excluded from distribution.
- Wave hold thresholds (`3 / 5m`, `20–40m`) remain heuristics requiring operator tuning if fleet size changes dramatically.

## Rejected Options
- **Single provider**: Fails completely on outages or depleted credits.
- **Manual-only**: Unsustainable for unattended 24/7 operation.
