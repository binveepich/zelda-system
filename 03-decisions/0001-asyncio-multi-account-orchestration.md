---
id: "0001"
title: "Use single-process asyncio multi-account orchestration with thread-safe coordinators"
status: "accepted"
date: "2026-12-24"
decision-makers:
  responsible: "Core Architecture"
  accountable: "Project Owner"
  consulted: "Fleet Operations"
  informed: "Operators & AI Contributors"
tags: ["concurrency", "fleet", "scalability"]
---

# ADR-0001: Use Single-Process Asyncio Multi-Account Orchestration

## Context and Problem Statement
Zelda System must run 2 to 100 Discord accounts concurrently across Windows desktops, low-RAM Linux servers, and Android Termux ARM64 devices while coordinating shared-channel actions (`boss`, `quest`, `cookie`, `group_chat`) and sharing expensive resources (CPU ONNX model, webhook transport, SQLite database).

## Decision Drivers
- Minimize RAM overhead per managed account on VPS and Termux hardware.
- Enable sub-second cross-account coordination (`0.3–1.0s` boss quest bursts, send-confirmed `battle_friend` handshakes).
- Avoid IPC serialization complexity while preserving thread-safe state transitions.

## Considered Options
1. Single-process asyncio fleet orchestration with wave startup and lock-guarded shared singletons.
2. One OS process per account communicating over local sockets/Redis.
3. Multi-threaded blocking HTTP/WebSocket clients per account.

## Decision Outcome
Chosen option: **Option 1 — Single-process asyncio orchestration with wave startup and thread-safe coordinators**, because it keeps memory overhead minimal, shares one CPU ONNX session and webhook bucket natively, and enables direct in-memory coordination guarded by explicit locks (`BossCoordinator`, `QuestCoordinator`, `WaveShield`, `ReconnectGovernor`, `GlobalRateLimiter`, `SessionCycle`).

### Positive Consequences
- Low memory footprint per account; viable on headless VPS and ARM64 Termux.
- Single shared SQLite WAL writer, ONNX session, and webhook rate limiter (`3 req/s`).
- Deterministic wave launch (`wave_size: 10`) and clean exit-`75` cycle restarts.

### Negative Consequences / Trade-offs
- Larger fault blast radius if a native C/ONNX extension crashes the process.
- Requires strict non-blocking discipline (verified via `LoopWatchdog > 5s`).

## Rejected Options
- **One OS process per account**: High baseline RAM per Python interpreter and external IPC dependency (poor fit for Termux and small VPS).
- **Blocking multi-threaded clients**: Poor scaling near 100 accounts and high lock contention.
