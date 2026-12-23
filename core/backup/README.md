# `core/backup/` — Encrypted Backup Engine

> **Mode**: `PURE-ARCHITECTURE` (`Build b421`) — Specification blueprints only; zero executable code.

Password-derived ZBAK1 (PBKDF2-HMAC-SHA256 + AES-256-GCM) atomic archive and snapshot builder.

## Module Specifications
| Specification | Scale | Summary |
| :--- | :--- | :--- |
| [`crypto.md`](crypto.md) | Compact | Password-derived AES-256-GCM backup archive encryption (.zbak) |
| [`snapshot.md`](snapshot.md) | Medium | Consistent SQLite Online Backup snapshots with SHA-256 CONTENTS.json & secret exclusion. |

---
Back to [Zelda System Root README](../../README.md) · [Architecture Suite](../../architecture/README.md)
