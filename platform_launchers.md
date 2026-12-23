# Cross-Platform Lifecycle & Supervision Contract

> **Mode**: `PURE-ARCHITECTURE` (`Build b421`) — Conceptual lifecycle specification only. Zero shell scripts, batch files, or operational launch commands are included.

## 1. Supported Runtime Classes
| Environment Class | Isolation Strategy | OCR Provisioning Strategy | AutoVote Backend Policy | Exit-`75` Supervision |
| :--- | :--- | :--- | :--- | :--- |
| **Desktop (`Windows 10/11`)** | Dedicated local virtual environment | Portable local Tesseract bundle (no elevation required) | `browser` (headless) or `http` | Cooldown `3s`, relaunch cleanly; pause on fatal non-zero exit |
| **Headless Server (`Linux / Debian 13`)** | Strict isolated virtual environment (PEP 668 compliant) | System OCR package with English language data | `browser` when host RAM `>= 1800 MB`, else `http` | Cooldown `5s`, automatic restart on exit `75` |
| **Mobile ARM64 (`Android Termux`)** | Virtual environment inheriting prebuilt native image/crypto/numpy libraries | System package + fast English tessdata | **`http` strictly** (headless Chromium skipped) | Wake-lock held across lifecycle; cooldown `5s`, restart on exit `75` |

## 2. Operating Modes
1. **Integrated Fleet Mode**: Launches both fleet orchestrator and web control plane.
2. **Standby Mode**: Boots gateway connections and control plane without dispatching farm commands until explicitly resumed.
3. **Configuration-Only Mode**: Launches the web control plane alone without opening Discord gateway sessions.

## 3. Signal & Exit Code Semantics
- `0`: Graceful operator-requested shutdown.
- `75`: Intentional **session-cycle restart** emitted by [`core/session_cycle`](core/session_cycle.md) after flushing storage workers, checkpointing SQLite WAL, and writing clean UIDs to `data/resume_accounts.json`.
- Any other non-zero exit: Fatal startup/runtime fault — supervisor stops auto-restarting for inspection.
