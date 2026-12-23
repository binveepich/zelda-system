# `zelda_users` — Architecture Specification

> **Subsystem**: Bootstrap & Entrypoints | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Zelda-Web user manager (multi-user email + password auth store).  Examples: python zelda_users.py add --username admin --name "Admin" --role admin python zelda_users.py add --username banminh --name "Friend" --role operator (--email works the same way: the login id may be a username or an email address) python zelda_users.py list python zelda_users.py passwd --email friend@example.com python zelda_users.py role --email friend@example.com --role admin python zelda_users.py disable --email friend@example.com python zelda_users.py enable --email friend@example.com python zelda_users.py delete --email friend@example.com  Password hashes are never printed. Use `--auth-file` (or `ZELDA_AUTH_FILE`) to target another file.

## 2. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `build_parser()` | — |
| `run(args)` | — |
| `main(argv)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`web_platform.auth`](web_platform/auth.md), [`web_platform.bootstrap`](web_platform/bootstrap.md)
- **External Library Roles**: `argparse`, `getpass`

## 4. Architectural Cross-References
- [arc42 Building Block View](architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](architecture/README.md)
