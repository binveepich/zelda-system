# `utils/quest_ocr/get_quest_details` — Architecture Specification

> **Subsystem**: Quest OCR Extractors | **Scale**: Medium-Large | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
Download OwO Components V2 media gallery cards, stage to disk, and parse 2-pass OCR rows.

## 2. Public Interface Contract (Declarative Signatures)
### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `cleanup_orphan_ocr_files(staging_dir)` | Remove leftover staged OCR image or `.part` files from interrupted runs. |
| `build_staged_ocr_filename(username, user_id, sweep_id, cmd, tab, idx, ts_ms)` | Build collision-proof explicit staged filename for an account/sweep/tab image slot. |
| `is_valid_image_bytes(data)` | Verify non-empty PNG, JPEG, or WebP magic header. |
| `write_staged_image_atomic(data, filename, staging_dir)` | Atomically write validated image bytes to `<staging_dir>/<filename>` via `.part` -> `os.replace`. |
| `extract_all_board_media(message, components)` | Extract all board image candidates in priority order: media_gallery (12) -> thumbnail (11) -> file (13) -> attachments -> embeds. |
| `media_from_components(components)` | Extract highest-priority media `{proxy_url, url}` from Components V2 nodes. |
| `async download_media_bytes(media, fetcher)` | Download image bytes preferring `proxy_url` (`media.discordapp.net`), falling back to `url`. |
| `async download_board_image(message, media, fetcher, message_fetcher)` | Fetch quest board image immediately, falling back once to re-fetching the message on 404. |
| `make_bot_cdn_fetcher(bot, diagnostics)` | Build a proxy-safe async `url -> bytes \| None` fetcher with structured diagnostics. |
| `extract_quests(ocr_results)` | Pair quest title lines and deduplicated `current/total` counters by vertical proximity. |
| `async quests_from_bytes(image_bytes, tesseract_path)` | Run local 2-pass OCR off the event loop (bounded concurrency) and extract quest rows. |
| `async ocr_staged_file_sequential(filepath, tesseract_path)` | Run sequential (Semaphore(1)) local 2-pass OCR on a staged disk image file. |
| `async download_and_ocr_board_staged(message, components, fetcher, message_fetcher, username, user_id, sweep_id, cmd, ...)` | Download board image -> stage with explicit collision-proof filename -> OCR sequentially -> always delete. |
| `async download_and_ocr_profile_card_staged(message, components, fetcher, message_fetcher, username, user_id, staging_dir, tesseract_path)` | Download an OwO profile/level card image -> stage to disk -> OCR sequentially -> always delete. |

## 3. Dependencies & Collaborators
- **Internal Modules**: [`utils.quest_ocr`](README.md)
- **External Library Roles**: `aiohttp`, `types`

## 4. Architectural Cross-References
- [Subsystem Index (`utils/quest_ocr/`)](README.md)
- [arc42 Building Block View](../../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../../architecture/README.md)
