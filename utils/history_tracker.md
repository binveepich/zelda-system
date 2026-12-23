# `utils/history_tracker` — Architecture Specification

> **Subsystem**: Shared Utilities & Persistence | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal shared utilities & persistence component for Zelda System.

## 2. Design Invariants & Contracts
- Dedicated `BatchedSQLiteWorker` thread groups up to `BATCH_LIMIT = 200` writes per transaction (`POLL_SECONDS = 0.05s`).
- Each statement executes inside a SQLite `SAVEPOINT` so one bad row never rolls back sibling writes.
- WAL mode (`synchronous=NORMAL`, `busy_timeout=10000`) with explicit `PRAGMA wal_checkpoint(TRUNCATE)` on clean exit.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `HISTORY_FILE` | `'data/zelda_history.db'` |
| `LEGACY_HISTORY_FILE` | `'data/history.json'` |
| `POLL_SECONDS` | `0.05` |
| `BATCH_LIMIT` | `200` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `BatchedSQLiteWorker`
Dedicated background aiosqlite writer batching up to 200 writes per commit.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, db_path, keep_open)` | — |
| `enqueue(self, op, params, wait)` | — |
| `update_database(self, sql, params, wait)` | — |
| `async enqueue_async(self, op, params)` | — |
| `flush(self, timeout)` | — |
| `stop(self, timeout)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `flush_writes(timeout, db_path)` | — |
| `shutdown_workers(timeout)` | — |
| `migrate_legacy_history_db(new_path, legacy_path)` | Move data/neura_history.db (+ -wal/-shm) to data/zelda_history.db when the new file does not exist yet.  Zero data loss: files are renamed (not copied/truncated); if the target already exists nothing is touched. |
| `get_db(db_path)` | — |
| `init_db(db_path)` | — |
| `migrate_legacy_json()` | — |
| `load_history()` | — |
| `start_session(history_data, user_id, db_path, wait)` | — |
| `end_session(history_data, user_id, db_path, wait)` | — |
| `track_command(history_data, cmd_type, user_id, db_path, wait)` | — |
| `track_cash(history_data, amount, user_id, db_path, wait)` | — |
| `get_session_stats(history_data, user_id, db_path)` | — |
| `get_all_time_stats(history_data, user_id, db_path)` | — |
| `get_analytics_data(start_date, end_date, user_id, db_path)` | — |
| `get_topgg_vote(user_id, db_path)` | Return the `topgg_votes` row for `user_id`, or None. |
| `upsert_topgg_session(user_id, session_token, cookies_json, session_expires_at, db_path)` | Create or update Top.gg session credentials for `user_id`. |
| `record_topgg_vote(user_id, last_vote_at, next_vote_at, total_votes, db_path, retry_after)` | Record a completed vote or synced cooldown for `user_id` (preserving retry_after=0 on success). |
| `record_topgg_retry(user_id, retry_after, db_path)` | Persist temporary 429/error retry backoff without clobbering genuine next_vote_at or last_vote_at. |
| `clear_topgg_session(user_id, db_path)` | Clear stale cached Top.gg session credentials without resetting vote timestamps. |
| `has_joined_giveaway(user_id, message_id, db_path)` | Return True if `user_id` already recorded joining `message_id`. |
| `record_joined_giveaway(user_id, message_id, joined_at, db_path)` | Record a joined giveaway for `user_id`; returns False if already present. |
| `list_joined_giveaways(user_id, limit, db_path)` | Return recently joined giveaway message IDs for `user_id`. |
| `async async_track_command(history_data, cmd_type, user_id, db_path, wait)` | — |
| `async async_track_cash(history_data, amount, user_id, db_path, wait)` | — |

## 5. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `aiosqlite`, `concurrent`

## 6. Architectural Cross-References
- [ADR-0006: Batched SQLite WAL Writer](../architecture/decisions/0006-batched-sqlite-wal-writer-and-money-ledger.md)
- [SQLite WAL Data Model (DBML)](../data/zelda_history.dbml)
- [Subsystem Index (`utils/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
