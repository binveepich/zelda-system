# `modules/web_solver` — Architecture Specification

> **Subsystem**: External Integration Modules | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
 WebSolver - handles hCaptcha solving and the manual-solve queue.  Supports both: - Single-service mode (legacy `service` key), and - Tiered mode (set "tiered": true): automatically activates Nopecha -> YesCaptcha -> Captchaly -> AntiCaptcha based on which API keys are present. Nopecha always tried first. Each tier tries 3 times before falling through. Balance gating enabled.

## 2. Public Interface Contract (Declarative Signatures)
### Class `WebSolver`
| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `async get_balance(self)` | — |
| `async solve_hcaptcha(self, retries)` | — |
| `async auto_verify(self, tries)` | — |
| `enqueue_manual_solve(cls, bot_id, captcha_url)` | — |
| `mark_verification_done(cls, bot_id)` | — |
| `async open_in_browser(captcha_url, bot)` | — |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `setup_web_solver(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`core.defaults`](../core/defaults.md), [`core.state`](../core/state.md), [`modules.services.anticaptcha`](services/anticaptcha.md), [`modules.services.captchaly`](services/captchaly.md), [`modules.services.nopecha`](services/nopecha.md), [`modules.services.yescaptcha`](services/yescaptcha.md), [`modules.tiered_solver`](tiered_solver.md), [`utils.proxy_manager`](../utils/proxy_manager.md)
- **External Library Roles**: `aiohttp`, `webbrowser`

## 4. Architectural Cross-References
- [Subsystem Index (`modules/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
