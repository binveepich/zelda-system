# `web_platform/seed_presets` — Architecture Specification

> **Subsystem**: Control Plane Platform | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Personal seed presets: created once for the owner, then owned by the user.  A seed is an ordinary custom preset. The user can rename, recolour, edit, overwrite or delete it. The store creates each seed at most once (its key is recorded under `seeded` in `custom_presets.json`), so an edited seed is never overwritten and a deleted seed never comes back.  Secrets and user IDs never appear in this file. The following keys of the source settings are left out on purpose: `webhook.url`, `webhook.ping_user_id`, `commands.cookie.id`, `cash_transfer.warehouse_user_id`, `commands.curse.targets` and `commands.pray.targets`. Channel, guild, quest, giveaway and boss IDs are kept, because this is one person's own setup.

## 2. Public Interface Contract (Declarative Signatures)
### Class `SeedPreset`
One seed: `key` is recorded once it has been handled; `preset_id` must start with `c_`.

| Method Signature | Role |
| :--- | :--- |
| `patch(self)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `flatten_leaves(obj, prefix, out)` | Return `{dotted.path: leaf}` for every leaf of a nested settings dict (lists are leaves). |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 4. Architectural Cross-References
- [Subsystem Index (`web_platform/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
