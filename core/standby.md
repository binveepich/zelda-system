# `core/standby` — Architecture Specification

> **Subsystem**: Core Orchestration Layer | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Start-Idle / Standby boot controller and clean restart resume store.

## 2. Design Invariants & Contracts
- Treat `resume_accounts.json` as valid only when age `<= MAX_AGE_SECONDS (600.0s)` with `CLOCK_SKEW_SECONDS (60.0s)` tolerance.
- `is_flagged()` excludes accounts with `captcha_flag`, `banned`, active `captcha` pause, or fatal/kill/ban stop reasons.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `MAX_AGE_SECONDS` | `600.0` |
| `CLOCK_SKEW_SECONDS` | `60.0` |

## 4. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `configure(active, resume)` | Configure process-wide standby behavior before launching fleet tasks. |
| `is_active()` | — |
| `resumed_uids()` | — |
| `farming_started()` | Record first moment any fleet account begins active farming. |
| `farm_started_at()` | — |
| `is_flagged(bot)` | Return True when the operator must inspect this account before restarting it.  Strictly excludes accounts with `captcha_flag`, active `captcha` pause, banned status, or fatal/manual stop holds. |
| `is_resumable(bot)` | Return True if `bot` was actively running and is safe to auto-resume after restart. |
| `collect_resumable_uids(bots)` | Collect UIDs of running, unflagged accounts eligible for session-cycle restore. |
| `save_running(uids, path, now)` | Atomically write `uids` eligible to auto-resume after a session restart. |
| `clear_resume(path)` | — |
| `take_resume_payload(path, now)` | Read and consume the one-shot restart resume file.  Returns `{"uids": set[str], "names": set[str]}` for a fresh, well-formed file, or None when the file is missing, malformed or older than `MAX_AGE_SECONDS`. `names` are fleet account names (used to start accounts on boot); `uids` are Discord user ID |
| `take_resume(path, now)` | Read and consume the one-shot restart resume file, returning valid UIDs or None. |
| `remember_session(bots)` | Capture currently running clean UIDs before session-stop closes bots. |
| `persist_for_restart(bots, path, now)` | Write resume_accounts.json excluding all flagged/captcha/banned accounts. |
| `save_resume_accounts(accounts, path, now)` | Persist the accounts that should start again on the next boot (one-shot resume file).  `accounts` pairs each fleet account name with its live bot. Only accounts that pass `is_resumable` are kept (captcha, banned, manually paused or standby accounts never resume), so a restart never wakes an account  |
| `enter(bot)` | Place `bot` into Standby mode when Standby boot is enabled. |
| `leave_if_resumed(bot)` | Exit Standby immediately in `on_ready` if this account is in the restart resume set. |
| `start_account(bot)` | Start a standby-paused account from the Dashboard (refuses if captcha/ban flagged). |

## 5. Dependencies & Collaborators
- **Internal Modules**: [`core`](README.md)

## 6. Architectural Cross-References
- [Session Cycle State Diagram](../architecture/diagrams/08-session-cycle-and-restart.mmd)
- [Subsystem Index (`core/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
