# `core/backup/snapshot` — Architecture Specification

> **Subsystem**: Encrypted Backup Engine | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Consistent SQLite Online Backup snapshots with SHA-256 CONTENTS.json & secret exclusion.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `CONTENTS_NAME` | `'CONTENTS.json'` |
| `SQLITE_MAGIC` | `bytes` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `SnapshotError`
Raised when SQLite online backup or integrity check fails.

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `sha256_bytes(data)` | — |
| `sha256_file(path)` | — |
| `backup_sqlite_db(src_db, dst_db)` | Copy `src_db` in one transaction via SQLite Online Backup API (pages=-1) + quick_check. |
| `create_snapshot(staging_dir, config_dir, data_dir)` | Stage sanitized config + state files and consistent SQLite backups, plus CONTENTS.json. |
| `build_snapshot_zip(config_dir, data_dir)` | Create a temporary staged snapshot and return `(zip_bytes, contents_manifest)`. |

## 4. Dependencies & Collaborators
- **Internal Modules**: [`core`](../README.md)
- **External Library Roles**: `zipfile`

## 5. Architectural Cross-References
- [Subsystem Index (`core/backup/`)](README.md)
- [arc42 Building Block View](../../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../../architecture/README.md)
