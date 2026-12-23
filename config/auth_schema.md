# `config/auth` — Operator Auth & RBAC Schema (`schema_version = 2`)

- Managed atomically by [`web_platform/auth`](../web_platform/auth.md) and CLI [`zelda_users`](../zelda_users.md).

| Field Group | Semantics |
| :--- | :--- |
| `schema_version` | Integer constant `2`. |
| `secret_key` | CSPRNG signing material (known placeholders rejected at startup). |
| `users[]` | Array of `{ id, email, display_name, role ("admin" \| "operator"), password_hash, created_at }`. |
| Login ID Normalization | Case-insensitive username (`3–64` chars, no spaces/@/quotes) or email (`<= 254` chars). |
| Password Policy | Length `[8, 256]`; hashed via `scrypt` (fallback `pbkdf2:sha256:600000`). |
