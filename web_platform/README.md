# `web_platform/` — Control Plane Platform

> **Mode**: `PURE-ARCHITECTURE` (`Build b421`) — Specification blueprints only; zero executable code.

Dependency-injected Flask blueprint, RBAC auth, preset stores, atomic config ops, and inspection.

## Module Specifications
| Specification | Scale | Summary |
| :--- | :--- | :--- |
| [`auth.md`](auth.md) | Medium-Large | Multi-user email + password authentication, RBAC and login rate limiting for zelda-web |
| [`backup_job.md`](backup_job.md) | Medium | Scheduled encrypted `.zbak` backups of `config/` + `data/` with N-copy retention |
| [`bootstrap.md`](bootstrap.md) | Compact | Idempotent runtime bootstrap for zelda-web (config templates, Logs/, data/). |
| [`captcha_link.md`](captcha_link.md) | Compact | Remote captcha solving link for Discord webhooks |
| [`config_ops.md`](config_ops.md) | Medium | User-tier settings operations for zelda-web (Phase 2) |
| [`custom_presets.md`](custom_presets.md) | Medium-Large | User-owned settings presets for zelda-web |
| [`discord_check.md`](discord_check.md) | Compact | Discord token check for the Add-Account wizard (Phase 2) |
| [`log_rotation.md`](log_rotation.md) | Medium | Daily rollover and retention for zelda-web session logs |
| [`runtime.md`](runtime.md) | Medium-Large | Fleet runtime for zelda-web |
| [`security.md`](security.md) | Medium | Internet-facing hardening for zelda-web (Cloudflare Tunnel -> 127.0.0.1:8100) |
| [`seed_presets.md`](seed_presets.md) | Medium | Personal seed presets: created once for the owner, then owned by the user |
| [`system_inspector.md`](system_inspector.md) | Medium | Read-only System Inspector for zelda-web (Phase 2) |
| [`ui_presets.md`](ui_presets.md) | Medium | Basic-mode settings model and one-tap presets for zelda-web (Phase 2) |
| [`web_routes.md`](web_routes.md) | Medium-Large | Phase 2 web API (Flask blueprint): presets, Basic mode, Add-Account wizard, bulk control, System tab |

---
Back to [Zelda System Root README](../README.md) · [Architecture Suite](../architecture/README.md)
