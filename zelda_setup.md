# `zelda_setup` — Architecture Specification

> **Subsystem**: Bootstrap & Entrypoints | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Zelda System — Setup & Account/Proxy Manager CLI

## 2. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `clean_screen()` | — |
| `show_accounts(accounts)` | — |
| `async account_manager(add_only)` | — |
| `show_proxies_table()` | — |
| `async proxy_manager_cli(bulk_only)` | — |
| `async setup_menu()` | — |
| `async quick_start()` | — |
| `main()` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`core.state`](core/state.md), [`modules.webhook_manager`](modules/webhook_manager.md), [`zelda_ascii.zelda_ascii`](zelda_ascii/zelda_ascii.md), [`zelda_engines.setup_engine`](zelda_engines/setup_engine.md)
- **External Library Roles**: `argparse`

## 4. Architectural Cross-References
- [arc42 Building Block View](architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](architecture/README.md)
