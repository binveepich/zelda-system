![Zelda System Banner](dashboard/static/assets/zeldabanner.png)

# Zelda System — Blueprint Kiến Trúc Toàn Hệ Thống (`Build b421`)

> Kho này mô tả đầy đủ kiến trúc của **Zelda System** để người đọc hoặc AI có thể tự dựng lại công cụ. Trong kho chỉ có tài liệu và đặc tả, không có mã nguồn, không có token hay khóa bí mật.
>
> **Bạn muốn nhờ AI dựng lại?** Fork kho này, mở bằng công cụ AI bạn dùng và bảo nó đọc [`AGENTS.md`](AGENTS.md) trước.

| Thuộc tính | Giá trị |
| :--- | :--- |
| **Tên hệ thống** | Zelda System |
| **Mốc kiến trúc** | `Build b421` *(một số ảnh minh họa giao diện giữ nhãn dựng `Build b306`)* |
| **Cấu trúc phân tầng** | **6 tầng** (`01-overview/` → `06-rebuild/`) · **13 file YAML theo miền** cho **108 module** |
| **Định dạng** | **5 `.md`** · **24 `.yaml`** · **6 `.schema.json`** · **10 `.mmd`** · **1 `.dbml`** |
| **Mô hình kiểm soát** | `3-NO` Gate (`0` code file · `0` bề mặt thực thi ẩn · `0` secret / runbook vận hành) |
| **Ngôn ngữ** | `README.md`: Tiếng Việt · Toàn bộ đặc tả kỹ thuật: **English** (tối ưu cho chuyên gia & AI) |
| **Giấy phép** | GNU General Public License v3.0 — xem [LICENSE](LICENSE) |

---

## 1. Bản đồ 6 tầng kiến trúc

```text
zelda-system-arch/
├── README.md                                  # Trang tổng quan, điều hướng & ghi công (VNM)
├── AGENTS.md                                  # Hướng dẫn cho AI dựng lại hệ thống (đọc đầu tiên)
├── LICENSE                                    # GNU GPL v3.0
├── 01-overview/                               # Tầng 1 — Tầm nhìn, yêu cầu, quyết định & thuật ngữ
│   ├── architecture-arc42.md                  # 12 mục arc42 / ISO 42010 (§07 khái niệm)
│   ├── requirements.md                        # SRS, FR-01–FR-10, NFRs, BR-01–BR-19 (ISO 29148)
│   ├── decisions.md                           # Nhật ký ADR MADR 4.0.0 (0001–0008)
│   └── glossary.yaml                          # Từ điển thuật ngữ miền (YAML)
├── 02-diagrams/                               # Tầng 2 — 10 sơ đồ kiến trúc, state machine & ER
│   ├── 01-system-context.mmd                  # Ngữ cảnh hệ thống
│   ├── 02-container-components.mmd            # Phân tách thành phần & ranh giới lỗi
│   ├── 03-quest-and-reroll-flow.mmd           # Luồng Quest & Reroll 6 lớp
│   ├── 04-boss-coordinator-state.mmd          # Máy trạng thái BossCoordinator
│   ├── 05-huntbot-state-machine.mmd           # Máy trạng thái HuntBot (tách biệt Captcha)
│   ├── 06-captcha-and-wave-shield.mmd         # Giải Captcha đa tầng & WaveShield
│   ├── 07-eco-gem-dormancy-state.mmd          # Pha Eco/Farm & Gem Dormancy
│   ├── 08-session-cycle-and-restart.mmd       # Vòng đời phiên & mã thoát 75
│   ├── 09-manual-vote-flow.mmd                # Nhắc vote, người dùng tự vote bằng tay
│   └── 10-entity-relationship.mmd             # Quan hệ thực thể dữ liệu
├── 03-modules/                                # Tầng 3 — 108 module chia theo 6 miền (13 file YAML gọn)
│   ├── manifest.yaml                          # Chỉ mục tổng & thứ tự đọc khuyến nghị cho AI
│   ├── bootstrap/
│   │   └── entrypoints.yaml                   # 6 module: khởi chạy, wave launch, standby, CLI
│   ├── core/
│   │   ├── runtime-and-config.yaml            # 7 module: bot, state, defaults, presets, limiter
│   │   ├── coordinators-and-eco.yaml          # 11 module: boss/quest/reroll/eco
│   │   ├── safety-and-recovery.yaml           # 13 module: WaveShield, watchdogs, reconnect, cycle
│   │   └── backup-zbak.yaml                   # 2 module: mã hóa ZBAK1 AES-256-GCM & snapshot
│   ├── features/
│   │   ├── farm-and-economy.yaml              # 16 module: huntbot, boss, quest, gambling, weapon, ...
│   │   └── control-and-security.yaml          # 8 module: security, response, reaction, ...
│   ├── integrations/
│   │   ├── captcha-solvers.yaml               # 9 module: tiered/web/huntbot solver & 4 providers
│   │   ├── discord-and-webhooks.yaml          # 5 module: Component V2, webhooks, giả lập người dùng
│   │   └── engines-and-logging.yaml           # 6 module: quest/setup engine, phân loại quest, logs, ASCII
│   ├── infrastructure/
│   │   └── utilities.yaml                     # 9 module: atomic I/O, proxy, SQLite WAL, migrator
│   └── control-plane/
│       ├── web-platform.yaml                  # 13 module: RBAC auth v2, presets, bulk 200, blueprint DI
│       └── dashboard.yaml                     # 3 module: server, SPA song ngữ, health rules
├── 04-contracts/                              # Tầng 4 — Hợp đồng giao tiếp & suy luận AI
│   ├── http/control-plane-openapi.yaml        # OpenAPI 3.2.1 (REST & SSE)
│   ├── events/zelda-events-asyncapi.yaml      # AsyncAPI 3.0.0 (Webhook & sự kiện nội bộ)
│   └── ai-models/best-onnx-contract.yaml      # Hợp đồng CPU ONNX dùng chung (0 file .onnx)
├── 05-schemas/                                # Tầng 5 — Lược đồ cấu hình & dữ liệu máy đọc
│   ├── config/                                # 6 file JSON Schema Draft 2020-12 (0 secret)
│   │   ├── accounts.schema.json
│   │   ├── auth.schema.json
│   │   ├── captcha.schema.json
│   │   ├── global_settings.schema.json
│   │   ├── proxies.schema.json
│   │   └── sparse_overrides.schema.json
│   └── data/
│       ├── zelda_history.dbml                 # Lược đồ SQLite WAL (DBML)
│       ├── runtime_stores.schema.yaml         # Store runtime JSON/TOML/Text & khung mã hóa ZBAK1
│       └── static_catalogs.schema.yaml        # Danh mục tĩnh (species, weapons, dialogues, templates)
├── 06-rebuild/                                # Tầng 6 — Dựng lại hệ thống
│   ├── build-plan.yaml                        # 9 giai đoạn, kèm tiêu chí nghiệm thu
│   ├── behaviors.yaml                         # Hành vi, xử lý lỗi & cách kiểm tra từng module
│   ├── owo-message-catalog.yaml               # Mẫu tin nhắn của OwO để viết bộ đọc & test
│   └── extension-points.yaml                  # Phần tùy chọn, không có vẫn chạy đủ
└── dashboard/static/assets/                   # Bộ ảnh minh họa giao diện sạch
```

### Đọc từ đâu
- **AI hoặc người muốn dựng lại**: [`AGENTS.md`](AGENTS.md), rồi [`06-rebuild/build-plan.yaml`](06-rebuild/build-plan.yaml).
- **Người muốn hiểu thiết kế**: [`01-overview/architecture-arc42.md`](01-overview/architecture-arc42.md), rồi [`02-diagrams/02-container-components.mmd`](02-diagrams/02-container-components.mmd).
- **Tra cứu một module**: [`03-modules/manifest.yaml`](03-modules/manifest.yaml).

---

## 2. Giao diện Minh họa & Năng lực Kiến trúc

**Zelda System** điều phối **2–100 tài khoản Discord OwO** theo mô hình **Asyncio không chặn** trong một tiến trình chủ, tách biệt chặt miền lỗi trên Windows, Linux/Debian 13 CLI và Android Termux ARM64.

| Bảng điều khiển Desktop | Cổng đăng nhập bảo mật | Trung tâm điều khiển Mobile |
| :---: | :---: | :---: |
| ![Giao diện Web Dashboard Desktop](dashboard/static/assets/zelda-desktop-dash.jpg) | ![Cổng đăng nhập Web Dashboard](dashboard/static/assets/zelda-auth.jpg) | ![Giao diện điều khiển trên điện thoại](dashboard/static/assets/zelda-mob.jpg) |
| *Tổng quan đội hình, thông lượng lệnh & luồng SSE trực tiếp* | *Xác thực `scrypt`/PBKDF2, giới hạn tần suất, RBAC `admin`/`operator`* | *Tối ưu thao tác cảm ứng trên màn hình nhỏ (`<= 900px`)* |

| Bảo mật & giải captcha nhiều tầng |
| :---: |
| ![Bảo mật và giải captcha nhiều tầng](dashboard/static/assets/zelda-feat-security-captcha.png) |

---

## 3. Nguồn gốc & Ghi công (Lineage & Credits)

- **Dự án gốc (Upstream Base)**: [**`routo-loop/neura-self`**](https://github.com/routo-loop/neura-self) — tác giả gốc: **`routo-loop`** (`Aka - Dev ROUTO`), phát hành theo giấy phép **GNU GPL v3.0**.
- **Hướng phát triển của kho này**: **Zelda System (`Build b421`)** khởi nguồn từ ý tưởng nền tảng của `neura-self`, sau đó được tái thiết kế và mở rộng thành kiến trúc điều phối đa tài khoản quy mô lớn hơn nhiều (multi-account coordinators, `WaveShield`, `EcoAutomation`, `ZBAK1`, RBAC control plane, v.v.). Repository công khai này chỉ lưu **bộ đặc tả kiến trúc thuần túy** (`PURE-ARCHITECTURE`, `0` mã nguồn thực thi) để tôn trọng giấy phép và chia sẻ góc nhìn thiết kế hệ thống.

---

## 4. Giấy phép

Xem toàn văn tại tệp [LICENSE](LICENSE) (GNU General Public License v3.0).
