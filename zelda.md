# `zelda` — Architecture Specification

> **Subsystem**: Bootstrap & Entrypoints | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Zelda System — Multi-Account OwO Fleet Automation Entry Point

## 2. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `show_banner()` | — |
| `detect_platform()` | — |
| `run_dashboard()` | — |
| `async main()` | — |
| `run_cli()` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`core`](core/README.md), [`core.bot`](core/bot.md), [`core.state`](core/state.md), [`dashboard.app`](dashboard/app.md), [`modules.file_logger`](modules/file_logger.md), [`modules.webhook_manager`](modules/webhook_manager.md), [`utils`](utils/README.md), [`zelda_engines.setup_engine`](zelda_engines/setup_engine.md)
- **External Library Roles**: `rich`

## 4. Architectural Cross-References
- [arc42 Building Block View](architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](architecture/README.md)
