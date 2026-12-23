---
id: "0004"
title: "Isolate HuntBot prompts and scheduling strictly from security captcha flows"
status: "accepted"
date: "2026-12-24"
decision-makers:
  responsible: "HuntBot & Security Cogs"
  accountable: "Project Owner"
  consulted: "Core Architecture"
  informed: "Operators & AI Contributors"
tags: ["huntbot", "security", "state-machine"]
---

# ADR-0004: Strict Isolation Between HuntBot and Security Captchas

## Context and Problem Statement
OwO's HuntBot (`ah` / `huntbot`) presents inline password challenges (`BEEP BOOP`) and variable multi-hour return timers. Previously, conflating HuntBot password prompts with bot-suspicion captchas caused false fleet-wide `WaveShield` pauses, while mixing real OwO cooldowns with short recheck delays caused 12–24h delay leakage or `is_busy = True` race conditions (`Build b421` overhaul).

## Decision Drivers
- Never allow a gameplay password prompt to freeze farming or trigger `WaveShield`.
- Preserve freshly synced real OwO cooldowns (`cooldown_until`) and short restart/probe timers (`_next_run_at`) across `trigger_action()` and config reloads.
- Keep HuntBot cowoncy/password failures local to the HuntBot timer.

## Considered Options
1. Dedicated HuntBot state machine with dual timers (`cooldown_until`, `_next_run_at`), anchored duration parser, and zero coupling to `bot.pause("captcha")`.
2. Reuse the security captcha pipeline for all password/image challenges.

## Decision Outcome
Chosen option: **Option 1 — Strictly isolated HuntBot state machine**. Uses `DEFAULT_CHECK_INTERVAL = 900s`, `RETURN_RESTART_DELAY = 20s`, `CONFIRM_RECHECK_DELAY = 120s`, `STATUS_PROBE_DELAY = 60s`, markdown-stripped anchored duration parsing (plus `<t:...:R>`), reply-aware `BEEP BOOP` detection, and isolated HuntBot-only backoff.

### Positive Consequences
- Zero false `WaveShield` triggers from HuntBot challenges.
- Accurate dashboard status summaries (`enabled`, `running`, `ready`, `ready_in_seconds`).
- Eliminates 12–24h stale delay leakage into subsequent cycles.

### Negative Consequences / Trade-offs
- Separate solver interface (`huntbot_solver`) must be maintained alongside `captcha_solver`.

## Rejected Options
- **Unified security captcha path**: Violates fault isolation and causes cascading false-positive fleet holds.
