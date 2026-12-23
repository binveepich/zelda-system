# `web_platform/backup_job` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Scheduled encrypted `.zbak` backups of `config/` + `data/` with N-copy retention.  Reuses the bot core's backup primitives unchanged: * `core.backup.snapshot.build_snapshot_zip` - consistent SQLite online backup + CONTENTS.json (by design it EXCLUDES live secrets: accounts.json, auth.json, proxies.txt, captcha.toml). * `core.backup.crypto` - AES-256-GCM with a PBKDF2-derived key (`ZBAK1` header).  For disaster recovery of a 24/7 server, `include_secrets=True` additionally stores those excluded live files under `secrets/config/` inside the (still encrypted) archive, so a restore brings back every account, login and proxy. Without the password the archive is unreadable.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `ARCHIVE_PREFIX` | `'zelda-backup-'` |
| `ARCHIVE_SUFFIX` | `'.zbak'` |
| `DEFAULT_KEEP` | `7` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `BackupError`
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `resolve_password(env, password_file)` | Password from `--password-file` (first line) or the `ZELDA_BACKUP_PASSWORD` env var. |
| `build_archive_zip(base_dir, include_secrets)` | — |
| `list_archives(out_dir)` | — |
| `prune(out_dir, keep)` | Delete the oldest archives so that at most `keep` remain. Only touches our own file names. |
| `create_backup(base_dir, out_dir, password, keep, include_secrets, now)` | — |
| `open_archive(path, password)` | — |
| `verify_backup(path, password)` | Decrypt + check every SHA-256 in CONTENTS.json (and SECRETS.json when present). |
| `restore_backup(path, password, dest, force)` | Extract an archive into `dest` as a ready-to-copy tree: `dest/config` + `dest/data`.  Files from `secrets/config/` are placed into `dest/config`. Refuses a non-empty `dest` unless `force` (never extract straight over a running install: stop the service, then copy). |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `zipfile`

## 5. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
