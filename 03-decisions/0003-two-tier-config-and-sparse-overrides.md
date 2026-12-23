---
id: "0003"
title: "Separate user config from internal defaults with sparse per-account overrides"
status: "accepted"
date: "2026-12-24"
decision-makers:
  responsible: "Config & Web Platform"
  accountable: "Project Owner"
  consulted: "Core Architecture"
  informed: "Operators & AI Contributors"
tags: ["config", "presets", "security"]
---

# ADR-0003: Two-Tier Configuration and Sparse Per-Account Overrides

## Context and Problem Statement
A single monolithic config file per account caused severe file bloat across 10–100 accounts, leaked fragile internal thresholds into the UI, and risked overwriting user preferences whenever `eco` or `farm` presets toggled command flags.

## Decision Drivers
- Keep user-facing settings compact, readable, and safe to edit via the web control plane.
- Isolate internal tuning constants and secrets (`captcha.toml`, `proxies.txt`, `auth.json`).
- Allow rapid preset switching (`eco`, `farm`, `eco_huntbot`, `eco_farm_auto*`) without destroying base settings.

## Considered Options
1. Two-tier schema (`USER_DEFAULTS` vs internal core defaults) + sparse per-account override files + non-destructive runtime preset overlays.
2. Full duplicated settings JSON per account.
3. Single global JSON without per-account customization.

## Decision Outcome
Chosen option: **Option 1 — Two-tier schema + sparse overrides + runtime overlays**. Control-plane writes enforce `assert_user_tier`, create pre-write backups under `config_backups/`, and write atomically. Built-in presets stay immutable (local color only); custom presets (`c_*`) are freely editable snapshots.

### Positive Consequences
- Tiny per-account files storing only deltas from global defaults.
- Clean separation of secrets (`captcha.toml` keys, `proxies.txt` credentials, `auth.json` hashes) from gameplay settings.
- Safe preset toggling without losing custom intervals or targets.

### Negative Consequences / Trade-offs
- Reading effective settings requires deterministic 4-layer merge resolution (`internal -> global -> sparse override -> preset overlay`).

## Rejected Options
- **Full duplicated files per account**: Config drift on upgrades and high maintenance burden across large fleets.
- **Global-only config**: Cannot express heterogeneous account roles (`farm`, `eco`, `warehouse`, quest helper).
