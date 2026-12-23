# `data/` — Data Models & State Store Specifications

> **Zero-Live-Data Notice**: Runtime databases, logs, backup snapshots, and live state files are never stored in this repository. Only declarative schemas and dictionaries live here.

| Artifact | Purpose |
| :--- | :--- |
| [`zelda_history.dbml`](zelda_history.dbml) | Declarative SQLite WAL schema (7 tables, 3 table groups, unique ledger constraints). |
| [`runtime_state_stores.md`](runtime_state_stores.md) | Complete dictionary of JSON/TOML/text stores and the binary `ZBAK1` envelope layout. |
| [`static_catalogs.md`](static_catalogs.md) | Schema summary for static reference catalogs (`battle_species`, `battle_weapons`, `level_dialogues`, `webhook_templates`, `zelda_quotes`). |

Back to [Root README](../README.md) · [Architecture Suite](../architecture/README.md)
