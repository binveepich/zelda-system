# `zelda_engines/setup_engine` — Architecture Specification

> **Subsystem**: High-Level Engines | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal high-level engines component for Zelda System.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `REQUIRED_VERSION_SUFFIX` | `'+g20ae80b3'` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `ZeldaSetupEngine`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self)` | — |
| `check_python(self)` | — |
| `check_git(self)` | — |
| `install_git(self)` | — |
| `ensure_directories(self)` | — |
| `ensure_config_files(self)` | — |
| `run_bootstrap(self)` | — |
| `verify_imports(self)` | — |
| `run_full_setup(self, force_bootstrap)` | — |
| `ensure_tesseract(self)` | Install Tesseract into third_party/tesseract (Windows only). Never fatal: OCR is optional. |
| `environment_healthy(self)` | — |
| `load_accounts(self)` | — |
| `save_accounts(self, accounts)` | — |
| `load_proxies(self)` | — |
| `save_proxies(self, proxies)` | — |
| `remove_proxy(self, proxy_id)` | — |
| `async verify_token(self, token, channel_ids, proxy_url, proxy_auth)` | — |
| `parse_proxy_line(self, line)` | — |
| `bulk_import_proxies(self, text)` | — |
| `async test_proxy(self, proxy)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core.state`](../core/state.md), [`modules.file_logger`](../modules/file_logger.md), [`utils`](../utils/README.md), [`utils.platform`](../utils/platform.md)
- **External Library Roles**: `importlib`

## 5. Architectural Cross-References
- [Subsystem Index (`zelda_engines/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
