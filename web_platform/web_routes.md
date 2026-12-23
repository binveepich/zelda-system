# `web_platform/web_routes` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Phase 2 web API (Flask blueprint): presets, Basic mode, Add-Account wizard, bulk control, System tab.  The blueprint is created by `create_blueprint(deps)` so it never imports `dashboard.app` (no cycles). `deps` supplies the dashboard's auth decorator and account / fleet helpers.  Security rules enforced here: * every route requires a logged-in user (admin or operator); * raw Discord tokens never leave the server (responses carry masked previews / opaque refs only); * settings writes are limited to the user tier (`web_platform.ui_presets.assert_user_tier`), validated, backed up and written atomically (`web_platform.config_ops`); * the System tab is read-only; the log bundle is redacted.

## 2. Design Invariants & Contracts
- Dependency-injected blueprint factory (`create_blueprint(deps)`) eliminates circular imports with the host web module.
- Never returns raw Discord tokens; enforces `assert_user_tier` on settings writes and caps bulk operations at `MAX_BULK = 200`.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `MAX_BULK` | `200` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `Deps`
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `create_blueprint(deps)` | — |

## 5. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `config_ops`, `flask`

## 6. Architectural Cross-References
- [OpenAPI 3.2.1 Control Plane Contract](../architecture/contracts/http/control-plane-openapi.yaml)
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
