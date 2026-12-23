# `web_platform/log_rotation` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Daily rollover and retention for zelda-web session logs.  `modules/file_logger.py` pins one session folder per process start, `Logs/<DD_MM_YYYY>/<HHMMSS>/`. A 24/7 run therefore keeps appending to a single `run.log`. This module starts a new session folder at every local midnight in Asia/Saigon (fixed UTC+07:00, Vietnam has no daylight saving) and deletes day folders older than the retention window.  It only uses the public session-logger API (`reset_session_logger`, `is_session_logger_initialized`, `get_session_log_dir`) and never edits core files.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `DEFAULT_RETENTION_DAYS` | `14` |
| `RETENTION_ENV` | `'ZELDA_WEB_LOG_RETENTION_DAYS'` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `DailyLogRollover`
Background thread that starts a new session log folder at each Asia/Saigon midnight.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, logs_root, retention_days, clock)` | — |
| `logs_root(self)` | — |
| `retention_days(self)` | — |
| `prune(self, today)` | Apply the retention window now, protecting the active session folder. |
| `rollover(self, now)` | Start a fresh session folder for the day of `now` and apply retention.  Returns the new session folder, or None when the session logger is not running (standby). Pruning runs in both cases. |
| `start(self)` | Start the rollover thread once. Safe to call repeatedly. |
| `stop(self, timeout)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `now_saigon()` | Current time in Asia/Saigon. |
| `midnight_saigon(day)` | Return 00:00:00 of `day` in Asia/Saigon. |
| `seconds_until_next_midnight(now)` | Seconds from `now` until the next Asia/Saigon midnight. |
| `retention_days_from_env(environ)` | Read the retention window in days. `0` keeps everything; bad values fall back to the default. |
| `parse_day_folder(name)` | Parse a `DD_MM_YYYY` folder name, or return None for anything else. |
| `prune_old_day_folders(logs_root, retention_days, today, active_dir)` | Delete `DD_MM_YYYY` folders under `logs_root` that are outside the retention window.  Keeps the newest `retention_days` calendar days, today included. Only direct children named like a day folder are touched, symlinks are skipped, and the folder that holds `active_dir` is never removed. `retention_d |
| `start_daily_rollover()` | Create (once) and start the process-wide daily rollover. |
| `stop_daily_rollover(timeout)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
