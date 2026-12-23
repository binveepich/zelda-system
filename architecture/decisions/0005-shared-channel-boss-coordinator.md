---
id: "0005"
title: "Coordinate shared-channel Guild Boss fights with a thread-safe fleet planner"
status: "accepted"
date: "2026-12-24"
decision-makers:
  responsible: "Boss Coordinator"
  accountable: "Project Owner"
  consulted: "Core Architecture"
  informed: "Operators & AI Contributors"
tags: ["boss", "coordination", "concurrency"]
---

# ADR-0005: Process-Wide Shared-Channel Guild Boss Coordinator

## Context and Problem Statement
When multiple managed accounts share a Guild Boss channel, uncoordinated clicks race for the same card, deny Boss Quest holders timely progress, spam refreshes on expired cards (`>600s`), repeatedly poke deleted (`404`/`10008`) messages, or escalate Discord `429`/slowmode penalties into unrelated farm lanes.

## Decision Drivers
- Guarantee Boss Quest holders attack first, followed by highest-level accounts.
- Track both `"first"` turns and `"extra"` ticket grace windows accurately across threads (`pending_turns`).
- Isolate `429`/slowmode penalties strictly to boss channel refreshes.
- Avoid false clicks on `Inspect`/`Leaderboard` or stale/deleted cards.

## Considered Options
1. Thread-safe process-wide `BossCoordinator` managing `_BossPlan`, refresh gates, eviction caches, and per-channel `429` backoff.
2. Independent per-account random delays with no shared state.

## Decision Outcome
Chosen option: **Option 1 — Thread-safe `BossCoordinator`**. Implements deterministic `fight_order()`, thread-safe `pending_turns(battle_id, now)` (`TURN_GRACE_SECONDS = 30s`, `EXTRA_AFTER_FIRST_SECONDS = 5s`), nonce/gateway click confirmation, `claim_channel_refresh()` (`300s` cooldown, `30s` in-flight guard), `evict_message()` (`TTL = 3600s`), and scaled channel `429` backoff (`60–600s`).

### Positive Consequences
- Maximizes quest completion speed and reward tiers across the fleet.
- Eliminates redundant refreshes and `404` retry storms.
- Preserves uninterrupted `hunt`/`battle` execution during boss channel slowmode.

### Negative Consequences / Trade-offs
- Requires consistent clock injection (`now=now_ts`) across callers to avoid timing skew during `already_fought_reply` and grace checks.

## Rejected Options
- **Uncoordinated per-account timers**: High click collision rate, wasted refreshes, and elevated `429` risk.
