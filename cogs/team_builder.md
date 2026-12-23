# `cogs/team_builder` — Architecture Specification

> **Subsystem**: Domain Feature Cogs | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Safe OwO Team Builder cog (opt-in via commands.team_builder.enabled).  Coordinates safely with BossCoordinator and Weapon protection: - Yields while the account has an active BossCoordinator turn (in_turn) - Inspects zoo / current team / stored weapon inventory - Fills empty slots & equips best compatible weapons (`owo weapon <uwid> <pet>`) - Registers all planned & reserved weapon UWIDs in Weapon protection so Sell/Dismantle never touches them.

## 2. Public Interface Contract (Declarative Signatures)
### Class `TeamBuilder`
Opt-in B2 Team Builder cog cooperating with BossCoordinator and Weapon protection.

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `async register_actions(self)` | — |
| `async cog_unload(self)` | — |
| `hold_reason(self)` | — |
| `async run_cycle(self)` | — |
| `async on_message(self, message)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `load_species_table(path)` | — |
| `load_weapons_table(path)` | — |
| `score_species_for_boss(species_name)` | — |
| `parse_team_slots(text)` | — |
| `plan_team_and_weapons(zoo_species, current_team, weapons)` | Select empty slot fills and best unequipped weapons to protect & equip. |
| `async setup(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`cogs`](README.md), [`core`](../core/README.md), [`core.defaults`](../core/defaults.md)
- **External Library Roles**: `discord`

## 4. Architectural Cross-References
- [Subsystem Index (`cogs/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
