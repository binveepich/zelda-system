# `utils/misspell` — Architecture Specification

> **Subsystem**: Shared Utilities & Persistence | **Scale**: Compact | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Human-like typo generator for stealth command simulation.

## 2. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `swap_letter(word, rng)` | — |
| `replace_with_neighbor(word, rng)` | — |
| `double_letter(word, rng)` | — |
| `one_out(word, rng)` | — |
| `add_random_end_noise(word, rng)` | — |
| `misspell_word(word, rng)` | Return a plausible typo variant of `word`. |
| `misspell_command(command, rng)` | Generate a guaranteed-different typo variant for a command string. |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `string`

## 4. Architectural Cross-References
- [Subsystem Index (`utils/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
