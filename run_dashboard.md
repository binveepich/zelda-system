# `run_dashboard` — Architecture Specification

> **Subsystem**: Bootstrap & Entrypoints | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Zelda System - standalone Web Dashboard launcher (Dashboard-Only Mode).  Run:   python run_dashboard.py [--host 0.0.0.0] [--port 8000] [--open]  Starts ONLY the Flask dashboard. No ZeldaBot is created, nothing logs into Discord, no farming loop runs. Accounts from config/accounts.json are shown as `Offline / Standby (Dashboard-Only Mode)`.  Standalone & deletable: nothing in the project imports this file.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `STANDBY_LABEL` | `'Offline / Standby (Dashboard-Only Mode)'` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `StandbyAccount`
Inert stand-in so the dashboard lists an account that is NOT running. Never connects anywhere.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, name, user_id, proxy_id, loop)` | — |
| `is_paused_by(self, _reason)` | — |
| `pause(self, *_a)` | — |
| `resume(self, *_a)` | — |
| `log(self, *_a)` | — |
| `async sync_settings(self, *_a)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `init_environment()` | Safe, non-destructive init. Returns number of enabled accounts loaded (no bots started). |
| `main()` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `argparse`, `socket`, `webbrowser`

## 5. Architectural Cross-References
- [arc42 Building Block View](architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](architecture/README.md)
