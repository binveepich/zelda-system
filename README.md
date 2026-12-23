![Zelda System Banner](dashboard/static/assets/zeldabanner.png)

# Zelda System — Blueprint Kiến Trúc Toàn Hệ Thống (`Build b421`)

> **Thông báo `PURE-ARCHITECTURE` (Zero-Executable-Code):** Repository này mô phỏng **nguyên bản cấu trúc thư mục và phân tách module của Zelda System**, nhưng **mỗi tệp đều là tài liệu đặc tả kiến trúc (`.md`, `.mmd`, `.yaml`, `.dbml`)** — hoàn toàn **0 tệp mã nguồn thực thi, 0 trọng số nhị phân, 0 secret và 0 hướng dẫn triển khai live**.
>
> Chuyên gia kỹ thuật hoặc AI Agent có thể đi thẳng vào từng thư mục (`core/`, `cogs/`, `modules/`, `web_platform/`, `utils/`, ...) để đọc chính xác vai trò, hằng số, chữ ký giao diện, phụ thuộc liên module, bất biến và sơ đồ state machine của từng thành phần rồi tái thiết kế độc lập. Liên hệ tác giả qua Discord nếu muốn cấp phép bộ mã nguồn thương mại đầy đủ.

| Thuộc tính | Giá trị |
| :--- | :--- |
| **Tên hệ thống** | Zelda System |
| **Mốc kiến trúc** | `Build b421` *(một số ảnh minh họa giao diện giữ nhãn dựng `Build b306`)* |
| **Quy mô bản đồ** | **116 đặc tả module** phản ánh cấu trúc thực + bộ đặc tả chuẩn `architecture/` + schema `config/` / `data/` / `models/` |
| **Mô hình kiểm soát** | `3-NO` Gate (`0` code file · `0` bề mặt thực thi ẩn · `0` secret / runbook vận hành) |
| **Ngôn ngữ** | `README.md`: Tiếng Việt · Toàn bộ đặc tả module & `architecture/`: **English** (tối ưu cho chuyên gia & AI) |
| **Giấy phép** | GNU General Public License v3.0 — xem [LICENSE](LICENSE) |

---

## 1. Cấu trúc Dự án (Mirrored Architecture Tree)

```text
zelda-system/
├── zelda.md · zelda_setup.md · zelda_users.md · zelda_web.md · run_dashboard.md · platform_launchers.md
├── core/                  # 35 đặc tả lõi điều phối, Boss/Quest coordinator, WaveShield, Eco, MoneyFlow, ZBAK1
│   └── backup/            # Mã hóa sao lưu AES-256-GCM (ZBAK1) & đóng gói snapshot
├── cogs/                  # 25 đặc tả tính năng nghiệp vụ OwO (huntbot, boss, quest, cookie, auto_vote, security, ...)
├── component_v2_zelda/    # Bộ giải mã Component V2 & điều phối tương tác gắn nonce
├── modules/               # 16 đặc tả tích hợp ngoài (ONNX, tiered solver, Top.gg HTTP/browser, webhook, logger)
│   └── services/          # 4 bộ thích ứng nhà cung cấp captcha
├── utils/                 # 13 đặc tả hạ tầng (SQLite WAL batched worker, proxy 6 định dạng, atomic I/O, migration)
│   └── quest_ocr/         # Pipeline OCR 2 lượt quét & phân loại quest
├── web_platform/          # 14 đặc tả mặt phẳng điều khiển (RBAC auth v2, preset, bulk 200, blueprint DI)
├── dashboard/             # Máy chủ web, health rules, đặc tả SPA song ngữ & static/assets/ (ảnh minh họa sạch)
├── zelda_engines/         # Engine Quest/Checklist lai, Setup Engine & đặc tả bộ cài OCR portable
├── zelda_ascii/           # Đặc tả render banner terminal
├── config/                # Lược đồ cấu hình thuần túy (0 giá trị thật, 0 secret)
├── data/                  # Lược đồ SQLite WAL (.dbml), từ điển runtime JSON/ZBAK1 & danh mục tĩnh
├── models/                # Hợp đồng suy luận CPU ONNX dùng chung (0 file .onnx nhị phân)
└── architecture/          # Suite tài liệu chuẩn ISO 29148, arc42 (12 mục), MADR 4.0.0, Mermaid strict, OpenAPI 3.2.1, AsyncAPI 3.0.0
```

---

## 2. Nền tảng Kiến trúc & Giao diện Minh họa

**Zelda System** được thiết kế trên kiến trúc **Asyncio không chặn** điều phối **2–100 tài khoản Discord OwO** trong cùng một tiến trình chủ, tách biệt chặt các miền lỗi (*failure domains*) để tránh hiệu ứng dây chuyền trên cả Windows, Linux/Debian 13 CLI và Android Termux ARM64.

### 2.1. Bảng điều khiển Web, Cổng xác thực & Giao diện Di động

| Bảng điều khiển Desktop | Cổng đăng nhập bảo mật | Trung tâm điều khiển Mobile |
| :---: | :---: | :---: |
| ![Giao diện Web Dashboard Desktop](dashboard/static/assets/zelda-desktop-dash.jpg) | ![Cổng đăng nhập Web Dashboard](dashboard/static/assets/zelda-auth.jpg) | ![Giao diện điều khiển trên điện thoại](dashboard/static/assets/zelda-mob.jpg) |
| *Tổng quan đội hình, thông lượng lệnh & luồng SSE trực tiếp* | *Xác thực `scrypt`/PBKDF2, giới hạn tần suất, RBAC `admin`/`operator`* | *Tối ưu thao tác cảm ứng trên màn hình nhỏ (`<= 900px`)* |

### 2.2. Cân tải Đa Tài Khoản & Eco Automation (5 Preset)

![Trung tâm cân tải đa tài khoản và Eco Automation](dashboard/static/assets/zelda-feat-fleet-eco.png)

- Phủ cấu hình không phá hủy (`farm`, `eco`, `eco_huntbot`, `eco_farm_auto`, `eco_farm_auto_huntbot`) tách biệt với ghi đè thưa (*sparse override*).
- Theo dõi hạn mức rơi hàng ngày `3/3` Lootbox & Weapon Crate theo mốc `America/Los_Angeles`, chống chuyển pha lặp (`1800s`) và ngủ đông Gem (`Gem Dormancy`).

### 2.3. Quest Đa Tài Khoản & Auto-Claim `owo cl` 3-Tab

![Quest đa tài khoản và Auto-Claim owo cl 3-Tab OCR](dashboard/static/assets/zelda-feat-quest-ocr.png)

- Lai giữa đọc văn bản Component V2 (`v2_text`) và OCR 2 lượt quét (`--psm 4` nội dung, `--psm 11` tiến độ `x/y`) qua 3 tab `Quests` / `Daily` / `Weekly`.
- Ghép cặp liên tài khoản không vượt ranh giới guild, bắt tay `battle_friend` xác nhận gửi tin và bảo vệ reroll 6 lớp.

### 2.4. Lá Chắn Bảo Mật 5 Lớp & Giải Captcha Đa Tầng

![Lá chắn bảo mật 5 lớp và giải Captcha đa tầng](dashboard/static/assets/zelda-feat-security-captcha.png)

- Cách ly tuyệt đối `HuntBot` (`BEEP BOOP`) khỏi luồng security captcha.
- Suy luận CPU ONNX nội bộ dùng chung + 4 nhà cung cấp phân tầng (`Captchaly` → `YesCaptcha` → `NopeCHA` → `AntiCaptcha`) + `WaveShield` (`>= 3` tài khoản / `5` phút) + 5 Watchdog tự phục hồi.

### 2.5. Gameplay, Kinh Tế & Webhook Sky-Blue (`#0EA5E9`)

![Tự động hóa Gameplay và Kinh tế đội hình](dashboard/static/assets/zelda-feat-gameplay-ops.png)

![Hệ thống thông báo Discord Webhook Sky-Blue](dashboard/static/assets/zelda-feat-webhook-alerts.png)

- `BossCoordinator` (`pending_turns()`, backoff `429` theo kênh, dọn thẻ `404`/`10008`), B2 guard vũ khí, sổ cái gom Cowoncy SQLite WAL theo cấp độ `1..99`, AutoVote Top.gg tách hàng đợi và Webhook qua `GlobalRateLimiter` (`3 req/s`).

---

## 3. Bản đồ Điều hướng Nhanh (English Specifications)

| Khu vực | Lối vào trực tiếp | Điểm nhấn kỹ thuật |
| :--- | :--- | :--- |
| **Điểm khởi chạy gốc** | [`zelda.md`](zelda.md) · [`zelda_web.md`](zelda_web.md) · [`zelda_setup.md`](zelda_setup.md) · [`zelda_users.md`](zelda_users.md) · [`run_dashboard.md`](run_dashboard.md) · [`platform_launchers.md`](platform_launchers.md) | Vòng đời tiến trình, wave launch, mã thoát `75`, chế độ Standby & Config-Only |
| **Lõi hệ thống (`core/`)** | [`core/README.md`](core/README.md) | 35 đặc tả gồm [`boss_coordinator.md`](core/boss_coordinator.md), [`quest_coordinator.md`](core/quest_coordinator.md), [`quest_reroll.md`](core/quest_reroll.md), [`captcha_wave.md`](core/captcha_wave.md), [`eco_automation.md`](core/eco_automation.md), [`money_flow.md`](core/money_flow.md), [`session_cycle.md`](core/session_cycle.md), [`backup/crypto.md`](core/backup/crypto.md) |
| **Tính năng (`cogs/`)** | [`cogs/README.md`](cogs/README.md) | 25 cog gồm [`huntbot.md`](cogs/huntbot.md), [`boss.md`](cogs/boss.md), [`quest.md`](cogs/quest.md), [`security.md`](cogs/security.md), [`auto_vote.md`](cogs/auto_vote.md), [`cookie.md`](cogs/cookie.md) |
| **Tích hợp (`modules/`)** | [`modules/README.md`](modules/README.md) | [`tiered_solver.md`](modules/tiered_solver.md), [`webhook_manager.md`](modules/webhook_manager.md), [`topgg_client.md`](modules/topgg_client.md), [`services/`](modules/services/README.md) |
| **Hạ tầng (`utils/`, `component_v2_zelda/`, `zelda_engines/`)** | [`utils/README.md`](utils/README.md) · [`component_v2_zelda/README.md`](component_v2_zelda/README.md) · [`zelda_engines/README.md`](zelda_engines/README.md) | [`history_tracker.md`](utils/history_tracker.md), [`proxy_manager.md`](utils/proxy_manager.md), [`quest_ocr/`](utils/quest_ocr/README.md) |
| **Control Plane (`web_platform/`, `dashboard/`)** | [`web_platform/README.md`](web_platform/README.md) · [`dashboard/README.md`](dashboard/README.md) | [`auth.md`](web_platform/auth.md), [`web_routes.md`](web_platform/web_routes.md), [`frontend_architecture.md`](dashboard/frontend_architecture.md) |
| **Schema (`config/`, `data/`, `models/`)** | [`config/README.md`](config/README.md) · [`data/README.md`](data/README.md) · [`models/README.md`](models/README.md) | [`zelda_history.dbml`](data/zelda_history.dbml), [`runtime_state_stores.md`](data/runtime_state_stores.md), [`best_onnx_spec.md`](models/best_onnx_spec.md) |
| **Suite chuẩn hóa (`architecture/`)** | [`architecture/README.md`](architecture/README.md) | Requirements (ISO 29148), arc42 (12 mục), MADR 4.0.0 (`0001`–`0008`), 10 Mermaid `strict`, OpenAPI 3.2.1, AsyncAPI 3.0.0, Glossary |

---

## 4. Giấy phép

Xem toàn văn tại tệp [LICENSE](LICENSE) (GNU General Public License v3.0).
