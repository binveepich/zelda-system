![Zelda System Banner](assets/zeldabanner.png)

# Zelda System — Tài Liệu Kiến Trúc Thuần Đặc Tả (`Build b421`)

> **Thông báo Zero-Executable-Code (`PURE-ARCHITECTURE`):** Repository này **chỉ lưu trữ tài liệu kiến trúc, yêu cầu hệ thống, quyết định thiết kế (ADR), sơ đồ luồng/state machine, hợp đồng API/event và mô hình dữ liệu**. Toàn bộ mã nguồn thương mại, tệp thực thi, cấu hình vận hành, khóa bảo mật và hướng dẫn triển khai live đều được giữ kín nội bộ.
>
> Người đọc, chuyên gia hoặc AI có thể dựa trên bộ đặc tả tiếng Anh từ `01-requirements/` đến `07-glossary/` để hiểu sâu, phản biện hoặc tự cài đặt lại hệ thống từ đầu. Liên hệ tác giả qua Discord nếu muốn cấp phép/sở hữu mã nguồn đầy đủ đã kiểm thử thực tế.

| Thuộc tính | Giá trị |
| :--- | :--- |
| **Tên hệ thống** | Zelda System |
| **Mốc kiến trúc** | `Build b421` *(một số ảnh minh họa giao diện giữ nhãn dựng `Build b306`)* |
| **Mô hình repository** | `PURE-ARCHITECTURE` (`0` file code · `0` bề mặt thực thi ẩn · `0` secret · `0` runbook vận hành) |
| **Ngôn ngữ tài liệu** | `README.md`: Tiếng Việt · Toàn bộ đặc tả kỹ thuật (`01-requirements/` → `07-glossary/`): **English** |
| **Giấy phép** | GNU General Public License v3.0 — xem [LICENSE](LICENSE) |

---

## 1. Giới thiệu & Nền tảng Hệ thống

**Zelda System** là nền tảng điều phối tự động hóa đa tài khoản dành cho trò chơi OwO trên Discord, được thiết kế xoay quanh **vòng lặp sự kiện bất đồng bộ không chặn (non-blocking asynchronous orchestration)** để quản lý ổn định đội hình từ **2 đến 100 tài khoản** trên ba nhóm môi trường: **Windows 10/11**, **Linux / Debian 13 (môi trường dòng lệnh thuần)** và **Android Termux (ARM64)**.

Nền tảng kiến trúc được xây dựng dựa trên sáu trụ cột cốt lõi:

1. **Điều phối đội hình theo đợt sóng (Wave-based Multi-Account Orchestration):** Khởi động tài khoản theo từng đợt giới hạn, giãn cách kết nối qua `ReconnectGovernor`, hỗ trợ chế độ chờ (`standby`), chu kỳ nghỉ tự động theo phiên (`session_cycle` thoát sạch mã `75` kèm danh sách khôi phục chọn lọc loại trừ tài khoản lỗi/captcha/ban).
2. **Cách ly mạng & cấu hình hai lớp (Zero-Leak Proxy Isolation & Two-Tier Config):** Cô lập lưu lượng Gateway, REST, tải ảnh CDN và tương tác Component V2 theo từng proxy riêng của tài khoản; tách bạch cấu hình lớp người dùng với tham số lõi nội bộ và hỗ trợ ghi đè thưa (*sparse override*) cho từng tài khoản.
3. **Engine Quest & Checklist lai (Hybrid Text + 2-Pass OCR):** Tự nhận diện chế độ hiển thị chữ đa dòng (`v2_text`) hoặc bảng ảnh PNG (Disk-Staged Tesseract OCR 2 lượt quét) qua 3 tab `Quests` → `Daily` → `Weekly`, phối hợp ghép cặp nhiệm vụ liên tài khoản (`action`, `battle_friend`, `pray`/`curse`, `cookie`) và bộ bảo vệ **Smart Auto-Reroll 6 lớp**.
4. **Cách ly nghiêm ngặt HuntBot & Security Captcha:** `HuntBot` (`ah`) có state machine, mốc `cooldown_until` / `_next_run_at`, backoff cowoncy/password độc lập hoàn toàn với Captcha nghi vấn bot; trong khi `Security Captcha` chạy mô hình ONNX nội bộ kết hợp 4 nhà cung cấp web phân tầng và **Captcha Wave Shield** đóng băng dây chuyền khi nhiều tài khoản gặp cảnh báo đồng thời.
5. **Kinh tế, Guild Boss & Bền vững dữ liệu (SQLite WAL Batched Writer):** `BossCoordinator` xếp lượt an toàn cho nhiều tài khoản đánh chung kênh (ưu tiên tài khoản có Boss Quest, sau đó theo Level giảm dần, xử lý `pending_turns` và backoff `429`/slowmode theo kênh); `MoneyFlow` kiểm soát hạn mức gửi/nhận theo cấp độ 1–99 qua sổ cái SQLite WAL ghi theo lô; bản sao lưu được mã hóa `AES-256-GCM` (`ZBAK1`).
6. **Mặt phẳng điều khiển Web đa ngôn ngữ & cảnh báo tập trung:** Giao diện điều khiển web hỗ trợ `VNM / ENG`, giao diện sáng/tối và di động (`<= 900px`), phân quyền `admin` / `operator`, luồng sự kiện SSE thời gian thực và hệ thống Discord Webhook chuẩn bảng màu `#0EA5E9` giới hạn tốc độ chung `3 req/s`.

---

## 2. Minh họa Giao diện & Phân hệ Kiến trúc

*(Các hình ảnh dưới đây là ảnh minh họa khái niệm/giao diện đã kiểm duyệt sạch, không chứa định danh thật, token, proxy, địa chỉ IP hay dữ liệu cá nhân.)*

### 2.1. Bảng điều khiển Web, Cổng xác thực & Giao diện Di động

| Bảng điều khiển Desktop | Cổng đăng nhập bảo mật | Trung tâm điều khiển Mobile |
| :---: | :---: | :---: |
| ![Giao diện Web Dashboard Desktop](assets/zelda-desktop-dash.jpg) | ![Cổng đăng nhập Web Dashboard](assets/zelda-auth.jpg) | ![Giao diện điều khiển trên điện thoại](assets/zelda-mob.jpg) |
| *Tổng quan đội hình, biểu đồ thông lượng lệnh và luồng sự kiện trực tiếp* | *Xác thực `scrypt`/PBKDF2, giới hạn tần suất đăng nhập, RBAC `admin`/`operator`* | *Tối ưu thao tác cảm ứng trên màn hình nhỏ (`<= 900px`)* |

### 2.2. Trung tâm Cân tải Đa Tài Khoản & Eco Automation (5 Preset)

![Trung tâm cân tải đa tài khoản và Eco Automation](assets/zelda-feat-fleet-eco.png)

- Quản lý 5 chế độ phủ không phá hủy (`farm`, `eco`, `eco_huntbot`, `eco_farm_auto`, `eco_farm_auto_huntbot`) cùng chế độ tùy chỉnh `custom`.
- Theo dõi hạn mức rơi hàng ngày theo mốc `America/Los_Angeles` (`3/3` Lootbox, `3/3` Weapon Crate), chống chuyển pha lặp (`anti-flap 30m`) và ngủ đông Gem (`Gem Dormancy`) khi cạn tài nguyên chính.

### 2.3. Quest Đa Tài Khoản & Auto-Claim `owo cl` 3-Tab

![Quest đa tài khoản và Auto-Claim owo cl 3-Tab OCR](assets/zelda-feat-quest-ocr.png)

- Hỗ trợ song song đọc văn bản Component V2 và OCR 2 lượt (`--psm 4` nội dung, `--psm 11` tiến độ `x/y`) trên 3 tab `Quests` / `Daily` / `Weekly`.
- Ghép cặp liên tài khoản không vượt ranh giới guild, bắt tay `battle_friend` có xác nhận gửi tin và chia lượt `cookie` ưu tiên cấp độ cao nhất.

### 2.4. Lá Chắn Bảo Mật 5 Lớp & Giải Captcha Đa Tầng

![Lá chắn bảo mật 5 lớp và giải Captcha đa tầng](assets/zelda-feat-security-captcha.png)

- Phân tầng từ nhận diện ONNX nội bộ (dùng chung một phiên CPU) đến 4 nhà cung cấp web (`Captchaly`, `YesCaptcha`, `NopeCHA`, `AntiCaptcha`), tách biệt `CapSolver` cho Turnstile của AutoVote.
- Bảo vệ toàn đội bằng **Captcha Wave Shield** (`>= 3` tài khoản / `5` phút), giảm tốc vùng rủi ro **Hunt Risk-Zone** và 5 cơ chế tự phục hồi (`Response Gate`, `Queue Stall`, `Lost Command`, `Loop/Memory Watchdog`, `Reconnect Governor`).

### 2.5. Tự Động Hóa Gameplay, Kinh Tế & Webhook Sky-Blue (`#0EA5E9`)

![Tự động hóa Gameplay và Kinh tế đội hình](assets/zelda-feat-gameplay-ops.png)

![Hệ thống thông báo Discord Webhook Sky-Blue](assets/zelda-feat-webhook-alerts.png)

- Đồng bộ **Guild Boss Coordinator**, bảo vệ vũ khí Favorite/Team Builder, mua vật phẩm `#100` Weapon Crate bằng Weapon Shards, gom Cowoncy về kho qua sổ cái WAL, AutoVote Top.gg (`http` / `browser`), Giveaway và Group Level Chat.
- Toàn bộ cảnh báo Discord Webhook đi qua bộ giới hạn tốc độ dùng chung (`GlobalRateLimiter` `3 req/s`), ẩn thông tin nhạy cảm trước khi phát và giữ một thông báo khởi động gộp bắt buộc (`system_startup`) cùng 7 nhóm sự kiện tùy chọn (`rare_pet`, `captcha`, `captcha_solved`, `daily`, `boss`, `rare_boxes`, `vote`).

---

## 3. Bản đồ Điều hướng Đặc tả (English Specifications)

Toàn bộ tài liệu kỹ thuật chi tiết bên dưới được viết hoàn toàn bằng **English** theo chuẩn **ISO/IEC/IEEE 29148:2018**, **ISO/IEC/IEEE 42010:2022**, **arc42**, **MADR 4.0.0**, **Mermaid `strict`**, **OpenAPI 3.2.1**, **AsyncAPI 3.0.0** và **DBML** để tối ưu độ chính xác khi chuyên gia hoặc AI đọc và tái thiết kế:

| Thư mục / Tệp | Nội dung chính |
| :--- | :--- |
| [`01-requirements/`](01-requirements/01-srs-overview.md) | Phạm vi SRS, tác nhân, danh mục yêu cầu chức năng (FR), phi chức năng (NFR) và bất biến nghiệp vụ. |
| [`02-architecture/`](02-architecture/01-introduction-and-goals.md) | Trọn bộ 12 mục **arc42** (Mục 07 chỉ mô tả topology khái niệm, không chứa lệnh triển khai). |
| [`03-decisions/`](03-decisions/0000-template.md) | Hồ sơ quyết định kiến trúc **MADR 4.0.0** (`0001`–`0008`) kèm siêu dữ liệu RACI và các phương án bị loại. |
| [`04-diagrams/`](04-diagrams/01-system-context.mmd) | 10 sơ đồ **Mermaid `strict`** (Context, Container, Quest/OCR, Boss, HuntBot, Captcha/WaveShield, Eco/Dormancy, Session Cycle, Money Flow, ER). |
| [`05-contracts/http/`](05-contracts/http/control-plane-openapi.yaml) | Hợp đồng REST & SSE của mặt phẳng điều khiển web theo **OpenAPI 3.2.1**. |
| [`05-contracts/events/`](05-contracts/events/zelda-events-asyncapi.yaml) | Hợp đồng sự kiện Webhook, SSE và tín hiệu điều phối nội bộ theo **AsyncAPI 3.0.0**. |
| [`06-data-model/`](06-data-model/zelda-history.dbml) | Lược đồ cơ sở dữ liệu SQLite WAL (`.dbml`), từ điển tệp trạng thái JSON/TOML và cấu trúc header `ZBAK1`. |
| [`07-glossary/`](07-glossary/glossary.md) | Từ điển thuật ngữ đồng nhất (Ubiquitous Language) giữa miền OwO và các phân hệ Zelda System. |

---

## 4. Ràng buộc An toàn `3-NO` của Repository

Mọi Pull Request trên repository này đều phải đạt đồng thời ba tiêu chí:

- **`CODE_FILE_HITS: 0`** — Không tệp mã nguồn, script, cấu hình build, tệp migration `.sql` hay tệp nhị phân thực thi.
- **`HIDDEN_EXECUTION_SURFACE_HITS: 0`** — Không Mermaid `loose`/`click`, không Structurizr `!script`, không PlantUML preprocessor có logic, không `.org`/`.typ`/`.mdx`.
- **`SECRET_AND_RUNBOOK_HITS: 0`** — Không token, API key, ID thật, IP/domain nội bộ, endpoint live hay hướng dẫn/lệnh khởi chạy hệ thống.

---

## 5. Giấy phép

Xem toàn văn tại tệp [LICENSE](LICENSE) (GNU General Public License v3.0).
