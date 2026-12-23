# `zelda_web` — Architecture Specification

> **Subsystem**: Bootstrap & Entrypoints | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Zelda-Web entrypoint: dashboard-first runtime (Waitress + Flask + FleetManager).  The web UI is always started first and stays alive with 0 accounts, in `--standby` mode and after `stop-all`. Exit codes: 0 = clean stop (SIGINT/SIGTERM), 75 = session-cycle clean restart request, 1 = could not bind the port.  python zelda_web.py [--host 127.0.0.1] [--port 8100] [--standby] [--open] [--public-url URL]  tap-to-solve link to captcha webhooks and is accepted by the same-origin request check).

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `DEFAULT_HOST` | `'127.0.0.1'` |
| `DEFAULT_PORT` | `8100` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `parse_args(argv)` | — |
| `main(argv)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `argparse`, `webbrowser`

## 5. Architectural Cross-References
- [arc42 Building Block View](architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](architecture/README.md)
