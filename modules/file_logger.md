# `modules/file_logger` — Architecture Specification

> **Subsystem**: External Integration Modules | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Session-pinned file logger for Zelda System.  Creates a single startup-pinned session folder: Logs/<DD_MM_YYYY>/<HHMMSS>/ run.log       (human-readable plain text, rotated at 25 MB) events.jsonl  (compact 1-line JSON per event, rotated at 25 MB) errors.jsonl  (mirror of WARN/ERROR/CRITICAL/SECURITY/ALARM events)  Even when a run crosses midnight, all logs stay in the startup-pinned folder.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `NOISY_LIBRARY_WARNINGS` | `(str, str, str)` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `SessionFileLogger`
Thread-safe, startup-pinned session file logger with non-blocking queue + 25 MB rotation.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self)` | — |
| `flush(self, timeout)` | Flush all currently queued log events to disk and wait up to `timeout` seconds. |
| `shutdown(self, timeout)` | Flush pending writes and stop the background writer thread cleanly. |
| `configure(self, deep_debug, per_account_logs)` | — |
| `init(self, base_dir, start_dt, max_bytes)` | Create and pin the session directory once per process/reset. |
| `reset(self, base_dir, start_dt, disable, max_bytes)` | Reset pinned session state (intended for deterministic tests). |
| `session_dir(self)` | — |
| `is_initialized(self)` | — |
| `write_meta(self, meta)` | Write redacted session_meta.json into the active session log folder. |
| `write_event(self, level, message, account, category, ts, account_id, subsystem, ...)` | Write a sanitized log event to run.log, events.jsonl, debug.jsonl, per-account logs, and optionally errors.jsonl. |

### Class `SessionLoggingHandler`
Stdlib logging handler forwarding records into the active SessionFileLogger.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, logger_instance)` | — |
| `emit(self, record)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `redact_data(obj, _depth)` | Recursively redact secrets inside structured JSON metadata. |
| `strip_ansi(text)` | Remove ANSI escape sequences and carriage returns from text. |
| `redact_secrets(text)` | Strip ANSI codes and redact tokens, cookies, webhooks, proxy credentials, and API keys. |
| `derive_category(log_type, message)` | Infer structured log category from log_type and message prefix/content. |
| `init_session_logger(base_dir, start_dt, max_bytes, attach_stdlib_logging, install_excepthooks)` | Initialize and pin the session log folder under `Logs/DD_MM_YYYY/HHMMSS/`. |
| `get_session_log_dir()` | Return the active startup-pinned session log directory, or None. |
| `is_session_logger_initialized()` | Return True when the session logger has a pinned directory. |
| `reset_session_logger(base_dir, start_dt, disable, max_bytes, attach_stdlib_logging, install_excepthooks)` | Reset the global session logger state (for unit tests). |
| `write_log_event(level, message, account, category, ts, account_id, subsystem, data, ...)` | Write a log event into the active session log directory. |
| `write_trace_event(subsystem, event, message, account, account_id, data, level, ts)` | Write a structured deep-debug trace event to `debug.jsonl` without cluttering console/run.log. |
| `write_session_meta(meta)` | Write redacted session startup metadata to `session_meta.json`. |
| `configure_session_logger(deep_debug, per_account_logs)` | Configure deep_debug (debug.jsonl) and per_account_logs (accounts/*.log) toggles. |
| `install_asyncio_exception_handler(loop)` | Attach an asyncio event-loop exception handler that mirrors unhandled task errors into errors.jsonl. |
| `flush_session_logger(timeout)` | Flush queued log entries to disk via the background writer thread. |
| `shutdown_session_logger(timeout)` | Flush pending logs and stop the background writer thread. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`modules/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
