# `config/accounts` — Account Registry Schema

- **Logical Root**: Object with key `accounts` (array of account records).

| Field | Type | Required | Semantics |
| :--- | :--- | :---: | :--- |
| `name` | string | Yes | Operator-facing alias used in control plane and logs. |
| `token` | string (secret) | Yes | Discord credential; NEVER returned raw by API or logs (masked previews only). |
| `channels` | array of strings/IDs | Yes | Target guild channel identifiers assigned to this account. |
| `enabled` | boolean | Yes | Controls participation in wave launches and fleet bulk starts. |
| `proxy_id` | string or null | No | References an entry in the proxy pool for zero-leak isolation. |
| `settings_mode` | enum | No | `"shared"` (inherits global) or `"per_account"` (applies `<uid>_settings.json` sparse override). |
