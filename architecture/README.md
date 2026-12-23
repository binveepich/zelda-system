# `architecture/` — Multi-Format Pure-Architecture Suite

> Standard-aligned specification layer using **format-by-purpose** discipline: narrative `.md` is kept minimal (`5` files total across the entire repository), while module blueprints, APIs, events, configs, glossary, diagrams, and data models live in native machine-readable formats (`.yaml`, `.schema.json`, `.dbml`, `.mmd`).

| Artifact | Format / Standard | Contents |
| :--- | :--- | :--- |
| [`requirements.md`](requirements.md) | Markdown · ISO/IEC/IEEE 29148:2018 | Consolidated SRS overview, `FR-01`–`FR-10`, NFRs, and business invariants (`BR-01`–`BR-22`). |
| [`arc42.md`](arc42.md) | Markdown · arc42 / ISO 42010:2022 | All 12 arc42 architecture sections in one document (§07 is conceptual topology only). |
| [`decisions.md`](decisions.md) | Markdown · MADR 4.0.0 | Consolidated ADR registry (`0001`–`0008`) with RACI metadata and rejected options. |
| [`glossary.yaml`](glossary.yaml) | YAML · Ubiquitous Language | Structured term → definition dictionary for domain & subsystem vocabulary. |
| [`contracts/http/control-plane-openapi.yaml`](contracts/http/control-plane-openapi.yaml) | YAML · OpenAPI 3.2.1 | Full control-plane REST & SSE contract (conceptual non-live placeholder URL). |
| [`contracts/events/zelda-events-asyncapi.yaml`](contracts/events/zelda-events-asyncapi.yaml) | YAML · AsyncAPI 3.0.0 | Webhook, SSE, and internal coordinator event contracts (`BACKWARD_TRANSITIVE`). |
| [`diagrams/`](diagrams/01-system-context.mmd) | Mermaid `strict` (`.mmd`) | 10 architectural flowcharts, state machines, sequence diagrams, and ER view. |

## Machine-Readable Blueprints & Schemas

| Location | Format | Contents |
| :--- | :--- | :--- |
| [`../specs/manifest.yaml`](../specs/manifest.yaml) | YAML | Master index of all 118 module blueprints across 8 subsystems + format map. |
| [`../specs/`](../specs/core.yaml) | YAML | Structured module specs (`entrypoints`, `core`, `cogs`, `modules`, `utils`, `web_platform`, `dashboard`, `engines`, `models`). |
| [`../schemas/config/`](../schemas/config/global_settings.schema.json) | JSON Schema Draft 2020-12 | Validatable config schemas (`accounts`, `auth`, `captcha`, `global_settings`, `proxies`, `sparse_overrides`). |
| [`../schemas/data/`](../schemas/data/zelda_history.dbml) | DBML + YAML | `zelda_history.dbml` relational model, `runtime_stores.schema.yaml` (`ZBAK1` envelope), `static_catalogs.schema.yaml`. |

Back to [Zelda System Root README](../README.md)
