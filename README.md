![Zelda System Banner](dashboard/static/assets/zeldabanner.png)

# Zelda System — Blueprint Kiến Trúc Toàn Hệ Thống (`Build b421`)

> **Thông báo `PURE-ARCHITECTURE` (Zero-Executable-Code):** Repository này lưu đặc tả kiến trúc chuẩn công nghiệp của **Zelda System** theo nguyên tắc **đúng định dạng cho đúng vai trò** — chỉ **5 file `.md`** cho tài liệu diễn giải, còn lại toàn bộ bản đồ module, API, sự kiện, schema cấu hình, mô hình dữ liệu và sơ đồ đều dùng định dạng máy đọc được (`.yaml`, `.schema.json`, `.dbml`, `.mmd`). Hoàn toàn **0 tệp mã nguồn thực thi, 0 trọng số nhị phân, 0 secret và 0 hướng dẫn triển khai live**.
>
> Chuyên gia kỹ thuật hoặc AI Agent có thể đọc thẳng [`specs/manifest.yaml`](specs/manifest.yaml), các file JSON Schema trong [`schemas/config/`](schemas/config/), hợp đồng OpenAPI/AsyncAPI trong [`architecture/contracts/`](architecture/contracts/) và tài liệu chuẩn trong [`architecture/`](architecture/README.md) để nắm chính xác kiến trúc, hằng số, chữ ký giao diện, bất biến và state machine. Liên hệ tác giả qua Discord nếu muốn cấp phép bộ mã nguồn thương mại đầy đủ.

| Thuộc tính | Giá trị |
| :--- | :--- |
| **Tên hệ thống** | Zelda System |
| **Mốc kiến trúc** | `Build b421` *(một số ảnh minh họa giao diện giữ nhãn dựng `Build b306`)* |
| **Định dạng lưu trữ** | **5 `.md`** (giảm từ 170) · **15 `.yaml`** · **6 `.schema.json`** · **10 `.mmd`** · **1 `.dbml`** |
| **Quy mô bản đồ** | **118 đặc tả module** + bộ chuẩn `architecture/` + JSON Schema `schemas/config/` + `schemas/data/` |
| **Mô hình kiểm soát** | `3-NO` Gate (`0` code file · `0` bề mặt thực thi ẩn · `0` secret / runbook vận hành) |
| **Ngôn ngữ** | `README.md`: Tiếng Việt · Toàn bộ đặc tả kỹ thuật: **English** (tối ưu cho chuyên gia & AI) |
| **Giấy phép** | GNU General Public License v3.0 — xem [LICENSE](LICENSE) |

---

## 1. Cấu trúc Repository (Multi-Format Blueprint)

```text
zelda-system/
├── README.md                                  # Trang giới thiệu & điều hướng tổng quan (VNM)
├── LICENSE                                    # GNU GPL v3.0
├── architecture/                              # Suite chuẩn hóa ISO 29148, arc42, MADR 4.0.0, OpenAPI, AsyncAPI
│   ├── README.md                              # Mục lục bộ đặc tả kiến trúc (ENG)
│   ├── requirements.md                        # SRS tổng hợp, FR-01–FR-10, NFRs, BR-01–BR-22
│   ├── arc42.md                               # Đầy đủ 12 mục arc42 trong 1 tài liệu liền mạch (§07 khái niệm)
│   ├── decisions.md                           # Nhật ký ADR tổng hợp MADR 4.0.0 (0001–0008)
│   ├── glossary.yaml                          # Từ điển thuật ngữ miền (YAML)
│   ├── contracts/
│   │   ├── http/control-plane-openapi.yaml    # Hợp đồng REST & SSE (OpenAPI 3.2.1)
│   │   └── events/zelda-events-asyncapi.yaml  # Hợp đồng webhook & sự kiện nội bộ (AsyncAPI 3.0.0)
│   └── diagrams/                              # 10 sơ đồ kiến trúc, state machine & ER (Mermaid strict)
├── specs/                                     # Đặc tả 118 module dạng YAML có cấu trúc (AI & tool parse trực tiếp)
│   ├── manifest.yaml                          # Chỉ mục tổng thể: thống kê & danh sách module theo phân hệ
│   ├── entrypoints.yaml                       # zelda, zelda_setup, zelda_users, zelda_web, run_dashboard, launchers
│   ├── core.yaml                              # 35 module core/ & core/backup/ (ZBAK1, coordinators, watchdogs)
│   ├── cogs.yaml                              # 25 cog nghiệp vụ OwO (huntbot, boss, quest, cookie, auto_vote, ...)
│   ├── modules.yaml                           # 16 module tích hợp ngoài & 4 services captcha
│   ├── utils.yaml                             # 13 tiện ích hạ tầng & 3 module quest_ocr
│   ├── web_platform.yaml                      # 14 module control plane (RBAC auth v2, preset, bulk 200)
│   ├── dashboard.yaml                         # app, frontend_architecture, health_rules
│   ├── engines.yaml                           # zelda_engines, component_v2_zelda, zelda_ascii
│   └── models.yaml                            # Hợp đồng suy luận CPU ONNX dùng chung (0 file nhị phân)
├── schemas/                                   # Lược đồ dữ liệu & cấu hình có thể validate tự động
│   ├── config/                                # 6 tệp JSON Schema Draft 2020-12 (0 giá trị thật, 0 secret)
│   │   ├── accounts.schema.json
│   │   ├── auth.schema.json
│   │   ├── captcha.schema.json
│   │   ├── global_settings.schema.json
│   │   ├── proxies.schema.json
│   │   └── sparse_overrides.schema.json
│   └── data/
│       ├── zelda_history.dbml                 # Lược đồ SQLite WAL (DBML)
│       ├── runtime_stores.schema.yaml         # JSON/TOML/Text runtime stores & khung mã hóa ZBAK1
│       └── static_catalogs.schema.yaml        # Danh mục tĩnh (species, weapons, dialogues, templates)
└── dashboard/static/assets/                   # Bộ ảnh minh họa giao diện sạch
```

---

## 2. Nền tảng Kiến trúc & Giao diện Minh họa

**Zelda System** được thiết kế trên kiến trúc **Asyncio không chặn** điều phối **2–100 tài khoản Discord OwO** trong cùng một tiến trình chủ, tách biệt chặt các miền lỗi (*failure domains*) trên cả Windows, Linux/Debian 13 CLI và Android Termux ARM64.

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

## 3. Điều hướng Nhanh (English Specifications)

| Khu vực | Tệp chính | Định dạng |
| :--- | :--- | :--- |
| **Chỉ mục module toàn hệ thống** | [`specs/manifest.yaml`](specs/manifest.yaml) | YAML |
| **Lõi & điều phối** | [`specs/core.yaml`](specs/core.yaml) · [`specs/entrypoints.yaml`](specs/entrypoints.yaml) | YAML |
| **Tính năng & tích hợp** | [`specs/cogs.yaml`](specs/cogs.yaml) · [`specs/modules.yaml`](specs/modules.yaml) · [`specs/engines.yaml`](specs/engines.yaml) | YAML |
| **Hạ tầng, Control Plane & ONNX** | [`specs/utils.yaml`](specs/utils.yaml) · [`specs/web_platform.yaml`](specs/web_platform.yaml) · [`specs/dashboard.yaml`](specs/dashboard.yaml) · [`specs/models.yaml`](specs/models.yaml) | YAML |
| **Schema cấu hình** | [`schemas/config/global_settings.schema.json`](schemas/config/global_settings.schema.json) · [`accounts.schema.json`](schemas/config/accounts.schema.json) · [`auth.schema.json`](schemas/config/auth.schema.json) · [`captcha.schema.json`](schemas/config/captcha.schema.json) · [`proxies.schema.json`](schemas/config/proxies.schema.json) · [`sparse_overrides.schema.json`](schemas/config/sparse_overrides.schema.json) | JSON Schema 2020-12 |
| **Mô hình dữ liệu & ZBAK1** | [`schemas/data/zelda_history.dbml`](schemas/data/zelda_history.dbml) · [`runtime_stores.schema.yaml`](schemas/data/runtime_stores.schema.yaml) · [`static_catalogs.schema.yaml`](schemas/data/static_catalogs.schema.yaml) | DBML / YAML |
| **Suite kiến trúc chuẩn** | [`architecture/README.md`](architecture/README.md) · [`arc42.md`](architecture/arc42.md) · [`requirements.md`](architecture/requirements.md) · [`decisions.md`](architecture/decisions.md) · [`glossary.yaml`](architecture/glossary.yaml) | Markdown / YAML |
| **API & Sự kiện** | [`control-plane-openapi.yaml`](architecture/contracts/http/control-plane-openapi.yaml) · [`zelda-events-asyncapi.yaml`](architecture/contracts/events/zelda-events-asyncapi.yaml) | OpenAPI 3.2.1 / AsyncAPI 3.0.0 |
| **Sơ đồ hệ thống** | [`architecture/diagrams/01-system-context.mmd`](architecture/diagrams/01-system-context.mmd) (10 sơ đồ) | Mermaid `strict` |

---

## 4. Nguồn gốc & Ghi công (Lineage & Credits)

- **Dự án gốc (Upstream Base)**: [**`routo-loop/neura-self`**](https://github.com/routo-loop/neura-self) — tác giả gốc: **`routo-loop`** (`Aka - Dev ROUTO`), phát hành theo giấy phép **GNU GPL v3.0**.
- **Hướng phát triển của kho này**: **Zelda System (`Build b421`)** khởi nguồn từ ý tưởng nền tảng của `neura-self`, sau đó được tái thiết kế và mở rộng thành kiến trúc điều phối đa tài khoản quy mô lớn hơn nhiều (multi-account coordinators, `WaveShield`, `EcoAutomation`, `MoneyFlow` SQLite WAL, `ZBAK1`, RBAC control plane, v.v.). Repository công khai này chỉ lưu **bộ đặc tả kiến trúc thuần túy** (`PURE-ARCHITECTURE`, `0` mã nguồn thực thi) để tôn trọng giấy phép và chia sẻ góc nhìn thiết kế hệ thống.

---

## 5. Giấy phép

Xem toàn văn tại tệp [LICENSE](LICENSE) (GNU General Public License v3.0).
