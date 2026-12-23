# `core/backup/crypto` — Architecture Specification

> **Subsystem**: Encrypted Backup Engine | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Password-derived AES-256-GCM backup archive encryption (.zbak).  Header format: MAGIC ("ZBAK1", 5 bytes) | SALT (16 bytes) | NONCE (12 bytes) Authenticated via GCM associated_data=header; 16-byte authentication tag appended automatically by `AESGCM.encrypt`.

## 2. Design Invariants & Contracts
- Envelope layout (`33B` header): `MAGIC ('ZBAK1', 5B) | SALT (16B CSPRNG) | NONCE (12B CSPRNG)`.
- Key derivation: `PBKDF2-HMAC-SHA256`, `200,000` iterations, `32`-byte AES key.
- Header bytes are authenticated as `AES-256-GCM` `associated_data`; tamper or wrong password raises `DecryptError` without writing partial plaintext.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `MAGIC` | `bytes` |
| `SALT_LEN` | `16` |
| `NONCE_LEN` | `12` |
| `PBKDF2_ITERATIONS` | `200000` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `KeyDerivationError`
Raised when the backup password is missing or invalid (never stores the password).

### Class `DecryptError`
Raised when an archive cannot be verified/decrypted with the provided password.

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `derive_key(password, salt)` | Derive a 256-bit AES key from `password` and 16-byte `salt` via PBKDF2-HMAC-SHA256. |
| `encrypt_bytes(plaintext, password)` | Encrypt `plaintext` bytes using password-derived AES-256-GCM. |
| `decrypt_bytes(blob, password)` | Verify & decrypt a `ZBAK1` payload; raises `DecryptError` on tamper or wrong password. |
| `encrypt_file(src_path, dst_path, password)` | Atomically encrypt `src_path` to `dst_path` (`.tmp` + `os.replace`). |
| `decrypt_file(src_path, dst_path, password)` | Atomically decrypt `src_path` to `dst_path` only if the GCM tag validates. |

## 5. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `cryptography`

## 6. Architectural Cross-References
- [ADR-0008: Encrypted ZBAK1 Backup Format](../../architecture/decisions/0008-encrypted-zbak-backup-format.md)
- [ZBAK1 Binary Layout](../../data/runtime_state_stores.md)
- [Subsystem Index (`core/backup/`)](README.md)
- [arc42 Building Block View](../../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../../architecture/README.md)
