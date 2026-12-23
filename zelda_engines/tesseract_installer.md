# `zelda_engines/tesseract_installer` — Architecture Specification

> **Subsystem**: High-Level Engines | **Scale**: Medium | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
True-portable Tesseract OCR placement into `<repo_root>/third_party/tesseract/`.  No installer is ever executed: no UAC/admin prompt, no Registry writes, and no chance of the  Flow (Windows): 1. Download the official UB-Mannheim setup `.exe` into a temp dir (it is only READ as an archive). 2. Extract it with a 7-Zip that understands NSIS. `7zr.exe` alone cannot open NSIS (verified), so when no suitable `7z.exe` is on PATH / in Program Files we download the official `7zr.exe` (7z-format only), use it to unpack the official 7-Zip package (`7z*-x64.exe` is a plain 7z-format SFX that is also only unpacked, never run) and obtain `7z.exe` + `7z.dll`, which do read NSIS. 3. Strip NSIS leftovers, make sure `tessdata/eng.traineddata` exists (download from tessdata_fast if not). 4. Delete every temp file in `finally` and validate: exe exists, eng.traineddata > 1 MB, `--version` == 0.  Usage:  python -B -m zelda_engines.tesseract_installer [--from-dir <existing install dir>]

## 2. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `TESSERACT_VERSION` | `'5.4.0.20240606'` |
| `VERSION_TIMEOUT` | `30` |
| `EXTRACT_TIMEOUT` | `600` |
| `JUNK_NAMES` | `('$PLUGINSDIR', '$R0', 'doc', 'Uninstall.exe', 'tesseract-uninstall.exe', 'winpath.exe')` |

## 3. Public Interface Contract (Declarative Signatures)
### Class `TesseractInstallError`
Raised with an actionable message when portable placement fails.

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `default_target_dir()` | — |
| `validate_install(target_dir)` | Return `(ok, reason)`; ok only if exe + eng.traineddata exist and `--version` exits 0. |
| `install_portable(target_dir, downloader, extractor, find_7z)` | Extract Tesseract into `target_dir` (default `third_party/tesseract`); return the version line. |
| `install_from_directory(source_dir, target_dir)` | Offline alternative: copy an existing, complete Tesseract install into the target folder. |
| `main(argv)` | — |

## 4. Dependencies & Collaborators
- **Internal Modules**: None (leaf module).

## 5. Architectural Cross-References
- [Subsystem Index (`zelda_engines/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
