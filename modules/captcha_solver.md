# `modules/captcha_solver` — Architecture Specification

> **Subsystem**: External Integration Modules | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Internal external integration modules component for Zelda System.

## 2. Public Interface Contract (Declarative Signatures)
### Class `CaptchaSolver`
Solves OwO classic letter-word (3-8 char) security captchas. Tier 1: Local process-shared ONNX model (best.onnx) with alpha compositing, contrast normalization, secondary NMS, confidence filtering, and strict expected_length left-to-right x_center ordering. Tier 2: Fallback external case-sensitive OCR (YesCaptcha / Anti-Captcha ImageToTextTask) when ONNX fai

| Method Signature | Role |
| :--- | :--- |
| `__init__(self, bot)` | — |
| `onnx_session(self)` | — |
| `async solve_image(self, url, letter_count)` | Solve an image captcha for a given URL, file path, base64 string, or bytes. Tries local ONNX first on initial attempt (non-blocking via `asyncio.to_thread`), falling back to configured external OCR APIs if ONNX fails or on wrong-code retry. |

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `setup_solver(bot)` | — |

## 3. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).
- **External Library Roles**: `PIL`, `aiohttp`, `numpy`

## 4. Architectural Cross-References
- [Subsystem Index (`modules/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
