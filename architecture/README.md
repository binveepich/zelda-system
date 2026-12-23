# `architecture/` — Cross-Cutting Architecture Suite

> Standard-aligned specification layer complementing the mirrored module blueprints at repository root (`core/`, `cogs/`, `modules/`, `utils/`, `web_platform/`, `dashboard/`, `zelda_engines/`, `component_v2_zelda/`, `config/`, `data/`, `models/`).

| Directory / File | Standard | Contents |
| :--- | :--- | :--- |
| [`requirements/`](requirements/01-srs-overview.md) | ISO/IEC/IEEE 29148:2018 | SRS overview, functional requirements (`FR-01`–`FR-10`), NFRs, and business invariants (`BR-01`–`BR-22`). |
| [`arc42/`](arc42/01-introduction-and-goals.md) | arc42 / ISO 42010:2022 | All 12 arc42 architecture sections (Section 07 is conceptual topology only). |
| [`decisions/`](decisions/0000-template.md) | MADR 4.0.0 | Template + ADRs `0001`–`0008` with RACI metadata and rejected alternatives. |
| [`diagrams/`](diagrams/01-system-context.mmd) | Mermaid `strict` | 10 architectural flowcharts, state machines, sequence diagrams, and ER view. |
| [`contracts/http/`](contracts/http/control-plane-openapi.yaml) | OpenAPI 3.2.1 | Full control-plane REST & SSE contract (conceptual non-live placeholder URL). |
| [`contracts/events/`](contracts/events/zelda-events-asyncapi.yaml) | AsyncAPI 3.0.0 | Webhook, SSE, and internal coordinator event contracts (`BACKWARD_TRANSITIVE`). |
| [`glossary.md`](glossary.md) | Ubiquitous Language | Canonical domain and subsystem terminology glossary. |

Back to [Zelda System Root README](../README.md)
