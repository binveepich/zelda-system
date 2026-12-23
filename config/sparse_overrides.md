# Per-Account Sparse Override & Precedence Model

Effective runtime configuration resolves in strict four-layer order:

1. **Internal Core Defaults** (Tier 2): Non-user-facing protocol constants, timeouts, and backoff envelopes.
2. **Global User Settings** (Tier 1): `config/global_settings.json`.
3. **Sparse Per-Account Override**: `config/<uid>_settings.json` — persists ONLY dotted keys differing from global defaults. Deleting an override cleanly restores global inheritance.
4. **Non-Destructive Runtime Preset Overlay**: Applied dynamically in memory by [`core/presets`](../core/presets.md) (`custom`, `farm`, `eco`, `eco_huntbot`, `eco_farm_auto`, `eco_farm_auto_huntbot`) without destroying underlying saved keys.
