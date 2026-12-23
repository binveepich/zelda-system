# `web_platform/system_inspector` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Read-only System Inspector for zelda-web (Phase 2).  * `host_metrics`     - CPU / RAM / swap / disk / uptime / process stats via `psutil` (Windows + Linux). * `ocr_status`       - whether Pillow + pytesseract + a Tesseract binary are available (no paths leaked). * `proxy_summary`    - proxy pool counts only (never hosts or credentials). * `engine_config`    - the engine-tier (`INTERNAL_DEFAULTS`) values currently applied, read-only. * `Redactor`         - masks Discord tokens, webhook URLs, proxy credentials, API keys and every known secret from `config/` before anything leaves the server. * `build_log_bundle` - in-memory ZIP of redacted logs + status for bug reports.  Nothing in this module writes to `config/`.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `MAX_LOG_FILES` | `8` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `Redactor`
Masks secrets in free text. Known secret strings are replaced exactly, then generic patterns apply.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, known_secrets)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `collect_known_secrets(config_dir)` | Every secret-looking value from live config files (tokens, proxy creds, captcha keys, webhooks, auth). |
| `host_metrics(base_dir, process_started)` | Cross-platform host + process metrics. Falls back to minimal info if `psutil` is missing. |
| `ocr_status()` | — |
| `proxy_summary()` | — |
| `engine_config(raw_global)` | Engine-tier values in effect (`INTERNAL_DEFAULTS` keys only). Read-only; contains no secrets. |
| `list_log_files(logs_dir, limit)` | — |
| `build_log_bundle(base_dir, status, recent_events, redactor)` | ZIP (in memory) with redacted log tails, recent dashboard events and the status snapshot. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `zipfile`

## 5. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
