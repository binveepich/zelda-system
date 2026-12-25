# Rebuild Guide for AI Agents

This repository describes a complete multi-account OwO automation system. It contains no source code. Your job, if you were asked to rebuild it, is to turn these specifications into a working program.

## 1. Read in this order

1. This file.
2. [`06-rebuild/build-plan.yaml`](06-rebuild/build-plan.yaml): the phases, what each delivers and how to check it.
3. [`01-overview/requirements.md`](01-overview/requirements.md): what the system must do. Section 04 holds the rules that must never break.
4. [`01-overview/architecture-arc42.md`](01-overview/architecture-arc42.md), sections 04 to 06: how the parts work together.
5. [`03-modules/manifest.yaml`](03-modules/manifest.yaml): the index of all modules. Open only the module files named by the phase you are building.

While you build a phase, keep these open:

| File | Use it for |
| :--- | :--- |
| [`06-rebuild/behaviors.yaml`](06-rebuild/behaviors.yaml) | Trigger, steps, failure handling and acceptance checks of each module |
| [`06-rebuild/owo-message-catalog.yaml`](06-rebuild/owo-message-catalog.yaml) | The texts, item IDs and buttons OwO sends, for parsers and test fixtures |
| [`05-schemas/`](05-schemas/config/global_settings.schema.json) | Config files, state files and the database |
| [`04-contracts/`](04-contracts/http/control-plane-openapi.yaml) | HTTP, event and ONNX model contracts |
| [`02-diagrams/`](02-diagrams/02-container-components.mmd) | State machines and flows |

## 2. When two files disagree

Use the first one in this list: requirements section 04 (rules), `behaviors.yaml`, module `invariants`, contracts and schemas, module `interface`, diagrams, other prose.

Module `interface` blocks show how the original was divided. You may choose other names and signatures. You may not change the behaviour, the file formats or the HTTP contract.

## 3. Technology

The original uses Python 3.10 or newer, asyncio, a Discord user-client library, aiohttp, Flask with Waitress, SQLite in WAL mode and ONNX Runtime on CPU. Another stack is fine if it can hold many Discord gateway connections in one process and keeps the rules below.

## 4. Rules that must hold from the first phase

1. **One account, one proxy.** All traffic of an account goes through its assigned proxy. If the proxy is unavailable the account stays stopped. It never falls back to the host address.
2. **Never block an event loop.** Database writes, file writes, webhooks and model inference run in workers.
3. **One way out.** Every automated command goes through the priority queue and the send gate. No module sends directly.
4. **Captcha stops everything for that account** before anything else happens. HuntBot password prompts are not captchas and never stop the account.
5. **Fail closed.** If text is not recognised, do nothing destructive: no sell, no dismantle, no claim, no reroll.
6. **Secrets stay local.** Tokens, keys, proxy credentials and password hashes never appear in logs, API responses, webhooks or commits.
7. **The OwO day** starts at 00:00 `America/Los_Angeles`, with daylight saving. Never use the host's local midnight.

## 5. How to work

- Build one phase at a time. Do not start the next phase until every acceptance check of the current one passes as an automated test.
- Test without Discord. Write a fake gateway that feeds messages from the catalog and records what the account sends, plus a clock the test can move. Use random seeds you control.
- Values marked `tunable` are deliberately left open. Put them in the internal settings with a careful default, and log what was used. Start slow and shorten delays only with your own measurements.
- OwO changes its texts. Keep all patterns in one module, and log unknown messages in redacted form.
- Before you deliver, scan the project for tokens, keys, webhook URLs and real Discord IDs. Only the OwO bot ID `408785106942164992` is public.

## 6. What is not included

- Source code, trained ONNX weights and deployment steps. The model contract describes the inputs and outputs, so any model that fits can be used. Without one, captchas go to a provider or to the operator.
- The exact values of the built-in presets. The structure is described in `core/presets`.
- Optional parts, listed in [`06-rebuild/extension-points.yaml`](06-rebuild/extension-points.yaml): reading boards that arrive only as an image, and a reminder for voting by hand. The system is complete without them.
