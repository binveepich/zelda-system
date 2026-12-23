# `web_platform/runtime` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Fleet runtime for zelda-web.  `FleetManager` owns a dedicated asyncio loop thread that runs the `ZeldaBot` instances, so the Flask/Waitress web layer stays alive no matter what happens to the fleet (0 accounts, standby, stop-all, crashes). It mirrors the start-up sequence of `zelda.py` without modifying it.  Bot-core modules are imported lazily so importing this module is cheap and safe in tests.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `RESTART_EXIT_CODE` | `75` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `FleetManager`
Start / pause / resume / stop the bot fleet while the web server keeps running.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, base_dir, bot_factory, accounts_path, start_services)` | — |
| `init_services(self)` | Initialise history DB + session logger (cheap, safe in standby). |
| `request_exit(self, code)` | — |
| `start_all(self, only)` | Idempotently launch every enabled, valid account that is not already running.  `only` limits the launch to those account names (used for the restart auto-resume). |
| `stop_all(self)` | Gracefully stop every bot (Discord clients, HTTP sessions, AutoVote browsers). Web stays up. |
| `stop_account(self, name)` | — |
| `start_account(self, ref)` | Hot-start one account by name or Discord uid (idempotent). |
| `pause_all(self)` | — |
| `resume_bot(bot)` | Resume one bot. Returns `"resumed"` or `"locked"` (config-safety / captcha / ban locks stay). |
| `resume_all(self)` | — |
| `bot_for(self, name)` | Live bot instance launched for account `name` (or None). |
| `is_running(self, name)` | — |
| `snapshot(self)` | — |
| `shutdown(self)` | Process shutdown: stop all bots, flush history tracker, stop watchdogs and the fleet loop. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `boot_environment(base_dir)` | Shared boot step: configs, dirs, orphan OCR cleanup. Returns a small summary (no secrets). |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `bootstrap`

## 5. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
