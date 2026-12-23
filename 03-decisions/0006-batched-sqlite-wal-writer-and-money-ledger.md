---
id: "0006"
title: "Use a dedicated batched SQLite WAL writer for telemetry and money-transfer ledgers"
status: "accepted"
date: "2026-12-24"
decision-makers:
  responsible: "Storage & Economy"
  accountable: "Project Owner"
  consulted: "Core Architecture"
  informed: "Operators & AI Contributors"
tags: ["sqlite", "wal", "money-flow", "durability"]
---

# ADR-0006: Dedicated Batched SQLite WAL Writer and Money Ledger

## Context and Problem Statement
Up to 100 concurrent accounts generate frequent session stats, balance snapshots, command logs, giveaway deduplication records, Top.gg vote states, and warehouse Cowoncy transfer audits. Direct synchronous SQLite writes from account loops block event loops and trigger `database is locked` errors; external database servers add deployment burden unsuitable for Windows desktops and Android Termux.

## Decision Drivers
- Zero external database daemon dependency.
- Non-blocking writes from multiple asyncio loops and Flask threads.
- Atomic per-statement failure isolation inside batched transactions.
- Clean crash/restart durability on exit-`75` cycling.

## Considered Options
1. Single-file SQLite (`WAL` mode) with a dedicated `BatchedSQLiteWorker` thread (`BATCH_LIMIT = 200`, `SAVEPOINT` per statement).
2. Flat JSON files for all historical logs and transfer ledgers.
3. External PostgreSQL server dependency.

## Decision Outcome
Chosen option: **Option 1 — SQLite WAL + `BatchedSQLiteWorker`**, with `PRAGMA journal_mode=WAL`, `synchronous=NORMAL`, `busy_timeout=10000`, `POLL_SECONDS = 0.05s`, per-op `SAVEPOINT` rollback isolation, and explicit `flush_writes()` + `PRAGMA wal_checkpoint(TRUNCATE)` on clean shutdown.

### Positive Consequences
- High write throughput without stalling gateway loops.
- SQL `UNIQUE(owo_day, sender_uid)` and composite primary keys guarantee idempotent money transfers and giveaway joins.
- Zero external infrastructure required on any target platform.

### Negative Consequences / Trade-offs
- Single-host file database limits horizontal multi-host clustering (outside current scope).
- Requires disciplined worker shutdown before process exit.

## Rejected Options
- **Flat JSON logs/ledgers**: Unbounded rewrite amplification and poor transactional guarantees for money transfers.
- **PostgreSQL**: Unacceptable setup/RAM overhead for desktop and Termux operators.
