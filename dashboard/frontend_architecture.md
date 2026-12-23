# `dashboard/frontend` — UI & SPA Architecture Specification

> **Subsystem**: Web Dashboard Frontend | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 HTML/CSS/JS shipped)

## 1. Purpose
Documents the client-side architecture of the Zelda System operator control plane across desktop and mobile viewports (`<= 900px`) without shipping runnable HTML, CSS, or JavaScript assets.

## 2. View Map & Logical Modules
| Logical View | Responsibility | Primary API / Event Backing |
| :--- | :--- | :--- |
| **Authentication Gate** | Operator login form, password error surface, session bootstrap | `/login`, `/api/auth/me` |
| **Dashboard Overview** | Fleet KPI cards, throughput charts, subsystem status badges, live SSE stream | `/api/fleet/overview`, `/api/stats`, `/api/stream` |
| **Accounts Fleet Manager** | Masked account cards, Add-Account wizard, lifecycle actions, bulk actions (`<= 200`) | `/api/accounts/*`, `/api/accounts/bulk` |
| **Quest & Checklist Matrix** | Grouped `Quests` / `Daily` / `Weekly` boards and modal-confirmed per-slot manual reroll | `/api/quests/fleet`, `/api/quests/reroll`, `/api/checklist/sweep` |
| **Configuration & Sparse Overrides** | Global vs per-account override editor enforcing Tier 1 allowlist and Basic view | `/api/settings`, `/api/settings/meta`, `/api/basic-settings` |
| **Preset Editor** | Immutable built-in preset selector (local color only) + editable custom preset CRUD | `/api/ui/presets*`, `/api/ui/custom-presets*` |
| **Proxies & Stealth** | Bulk 6-format proxy import, AutoProtocol test matrix, pool assignment, failure pruning | `/api/proxies*` |
| **Security & Captcha Shield** | Captcha provider key status (`captcha.toml`), balance probes, WaveShield view, manual solve modal | `/api/security/*`, `/api/captcha/*` |
| **History & Analytics** | Historical Cowoncy, hunt/battle volume, and command telemetry charts | `/api/history`, `/api/history/analytics` |
| **Users, Backup & System** | RBAC operator management (`admin`), encrypted `.zbak` export, read-only diagnostics, redacted logs | `/api/users*`, `/api/backup/export`, `/api/system/*` |

## 3. Cross-Cutting UI Architecture
- **Localization (`i18n`)**: Synchronized English (`en`) and Vietnamese (`vi`) dictionary registries; dynamic text substitution across modals, badges, and validation errors.
- **Theming**: Obsidian dark default and light theme token palette anchored on electric sky blue (`#0EA5E9`).
- **Responsive Breakpoints**: Dedicated layout adaptation collapsing navigation into a touch-optimized drawer below `900px`.
- **Security Posture**: Zero raw Discord tokens, password hashes, proxy passwords, or captcha keys rendered in DOM state; all state mutates through authenticated control-plane endpoints.
- **Showcase Assets**: 9 visually audited clean mockup images live in `dashboard/static/assets/`.
