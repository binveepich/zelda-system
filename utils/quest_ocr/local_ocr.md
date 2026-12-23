# `utils/quest_ocr/local_ocr` — Architecture Specification

> **Subsystem**: Quest OCR Extractors | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Local 2-pass Tesseract OCR reader for OwO quest & checklist PNG cards.

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `OCR_TIMEOUT_SECONDS` | `25` |
| `POSIX_PATHS` | `('/usr/bin/tesseract', '/usr/local/bin/tesseract', str)` |

## 3. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `invalidate_tesseract_cache()` | Clear cached Tesseract executable discovery results. |
| `get_last_ocr_error()` | Return the most recent OCR failure/unavailability reason, or '' when ready. |
| `ocr_available()` | — |
| `portable_dir()` | — |
| `find_tesseract(config_path)` | Locate Tesseract executable across Windows, Linux, and Termux and configure pytesseract. |
| `tesseract_ready(tesseract_path)` | Return True if Pillow, pytesseract, and a valid Tesseract binary are available. |
| `get_text_from_image_local(image_bytes, tesseract_path)` | Run 2-pass local Tesseract OCR on PNG bytes, returning `[{text, x_axis, y_axis}]` or `None`. |
| `ocr_staged_image_file(filepath, tesseract_path)` | Run 2-pass local Tesseract OCR directly on a staged image file on disk.  Uses a context manager so Windows file handles are guaranteed closed before deletion. |
| `ocr_profile_card_file(filepath, tesseract_path)` | Run lightweight local Tesseract OCR on a staged profile/level PNG card on disk.  Returns extracted plain text (combining PSM 6 and sparse-text PSM 11 if needed) or `None`. Uses a context manager so Windows file handles are guaranteed closed before deletion. |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`utils/quest_ocr/`)](README.md)
- [arc42 Building Block View](../../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../../architecture/README.md)
