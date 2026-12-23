# `utils/` — Shared Utilities & Persistence

> **Mode**: `PURE-ARCHITECTURE` (`Build b421`) — Specification blueprints only; zero executable code.

Atomic I/O, SQLite WAL batched worker, 6-format proxy manager, config migrator, and helpers.

## Sub-Packages
| Package | Summary |
| :--- | :--- |
| [`quest_ocr/`](quest_ocr/README.md) | Two-pass Tesseract OCR parser, quest taxonomy registry, and board normalization helpers. |

## Module Specifications
| Specification | Scale | Summary |
| :--- | :--- | :--- |
| [`atomic_io.md`](atomic_io.md) | Compact | Thread-safe atomic JSON read/write helpers. |
| [`blackjack_agent.md`](blackjack_agent.md) | Compact | Shared Utilities & Persistence module |
| [`captcha_config.md`](captcha_config.md) | Medium | Unified Captcha Solver Secrets & Provider Config (config/captcha.toml) |
| [`config_migrator.md`](config_migrator.md) | Medium-Large | Idempotent configuration migrator & per-account sparse compactor |
| [`history_tracker.md`](history_tracker.md) | Large (Core Subsystem) | Shared Utilities & Persistence module |
| [`misspell.md`](misspell.md) | Compact | Human-like typo generator for stealth command simulation. |
| [`platform.md`](platform.md) | Compact | Shared Utilities & Persistence module |
| [`proxy_manager.md`](proxy_manager.md) | Large (Core Subsystem) |  Proxy storage, universal 6-format line parser, lazy bounded-parallel AutoProtocol probing, and fail-closed aiohttp/curl_cffi proxy isolatio |
| [`utils.md`](utils.md) | Compact | Shared Utilities & Persistence module |
| [`vote_pacer.md`](vote_pacer.md) | Compact | Thread-safe bounded concurrency vote pacer. |

---
Back to [Zelda System Root README](../README.md) · [Architecture Suite](../architecture/README.md)
