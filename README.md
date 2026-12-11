<p align="center">
  <img src="dashboard/static/assets/zeldabanner.png" alt="Zelda System Build b302 Banner" width="880" />
</p>

<h1 align="center">⚡ ZELDA SYSTEM — Build b302</h1>

<p align="center">
  <strong>Hệ thống điều phối tự động OwO Discord đa tài khoản thế hệ mới</strong><br/>
  Cân tải đội hình thông minh · Quest &amp; Checklist <code>owo cl</code> 3-Tab OCR · Cách ly Proxy SOCKS5 · Bảo mật 5 lớp &amp; Web Dashboard đa thiết bị
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Build-b302-0EA5E9?style=for-the-badge" alt="Build b302" />
  <img src="https://img.shields.io/badge/Hệ%20điều%20hành-Windows%20·%20Linux%20·%20Termux-0EA5E9?style=for-the-badge" alt="Windows Linux Termux" />
  <img src="https://img.shields.io/badge/Giao%20diện-Web%20Dashboard%20%26%20Mobile-0EA5E9?style=for-the-badge" alt="Web Dashboard và Mobile" />
  <img src="https://img.shields.io/badge/Kiến%20trúc-Asyncio%20Đa%20Tài%20Khoản-0EA5E9?style=for-the-badge" alt="Asyncio Đa Tài Khoản" />
  <img src="https://img.shields.io/badge/Giấy%20phép-GPL--3.0-0EA5E9?style=for-the-badge" alt="Giấy phép GPL-3.0" />
</p>

---

## 🧭 Mục lục nhanh

- [🌟 Giới thiệu tổng quan](#gioi-thieu)
- [🖼️ Hình ảnh giao diện & tính năng](#giao-dien)
- [✨ Các phân hệ tính năng cốt lõi](#tinh-nang)
  - [🎯 Điều phối Đa Tài Khoản & 🌿 Eco Automation (5 Preset)](#phan-he-fleet-eco)
  - [📋 Quest Đa Tài Khoản & Auto-Claim `owo cl` 3-Tab OCR](#phan-he-quest-ocr)
  - [🛡️ Lá Chắn Bảo Mật 5 Lớp & Giải Captcha Đa Tầng](#phan-he-security)
  - [⚔️ Tự Động Hóa Gameplay, Kinh Tế & Tiện Ích](#phan-he-gameplay)
  - [🔔 Hệ Thống Thông Báo Discord Webhook Sky-Blue (`#0EA5E9`)](#phan-he-webhook)
- [🚀 Hướng dẫn cài đặt & khởi chạy nhanh](#cai-dat)
- [⚙️ Giải thích cấu hình chi tiết](#cau-hinh)
- [📱 Điều khiển Web Dashboard & Điện thoại](#dashboard)
- [🛡️ Bảo mật & Sao lưu dữ liệu](#bao-mat)
- [❓ Câu hỏi thường gặp](#hoi-dap)

---

<a id="gioi-thieu"></a>
## 🌟 Giới thiệu tổng quan

**Zelda System (Build b302)** là bộ công cụ tự động hóa Discord OwO đa tài khoản xây dựng trên kiến trúc **Asyncio không chặn (non-blocking)**, tập trung vào **tính ổn định dài hạn**, **giả lập nhịp tương tác giống người thật**, **cách ly mạng sạch qua proxy riêng** và **bảng điều khiển Web thời gian thực**.

| 💎 Trụ cột thiết kế | 🔍 Điểm nổi bật thực tế |
| :--- | :--- |
| 🎨 **Giao diện Obsidian & Electric Sky** | Tông đen sâu `#05070B` kết hợp xanh trời `#0EA5E9` đồng bộ từ màn hình đăng nhập, Web Dashboard desktop, giao diện điện thoại cho tới Discord Webhook. |
| 🌐 **Cách ly Proxy Zero-Leak** | Toàn bộ kết nối Discord Gateway, gửi tin nhắn REST, tải ảnh bảng Quest/HuntBot, bấm nút Component V2 và bình chọn Top.gg đều đi qua proxy `SOCKS5` / `SOCKS4` / `HTTP` riêng của từng tài khoản. |
| ⚙️ **Cấu hình kế thừa thông minh** | Thiết lập chung nằm tập trung tại `config/global_settings.json`, còn chế độ `per_account` chỉ lưu đúng các khóa khác biệt trong `config/<user_id>_settings.json` (sparse override). |
| 🧩 **Tối ưu đa nền tảng** | Hoạt động mượt mà trên **Windows**, **Linux**, **macOS** và **Android Termux**, hỗ trợ khởi chạy kèm Dashboard (`python zelda.py`) hoặc mở riêng Dashboard cấu hình (`python run_dashboard.py`). |

---

<a id="giao-dien"></a>
## 🖼️ Hình ảnh giao diện & tính năng

### 🖥️ Trung tâm điều khiển Web & Điện thoại (Obsidian × Sky-Blue)

| 🖥️ Bảng điều khiển Desktop | 🔐 Cổng đăng nhập bảo mật | 📱 Trung tâm điều khiển Mobile |
| :---: | :---: | :---: |
| <img src="dashboard/static/assets/zelda-desktop-dash.jpg" alt="Giao diện Web Dashboard Desktop Build b302" width="440"/> | <img src="dashboard/static/assets/zelda-auth.jpg" alt="Cổng đăng nhập Web Dashboard Build b302" width="260"/> | <img src="dashboard/static/assets/zelda-mob.jpg" alt="Giao diện điều khiển trên điện thoại Build b302" width="180"/> |
| *Theo dõi trạng thái đội hình, biểu đồ lệnh, Cowoncy & log trực tiếp* | *Bảo vệ phiên đăng nhập HMAC + chống dò mật khẩu* | *Thanh điều hướng chạm nhanh cho điện thoại (`<= 900px`)* |

---

<a id="tinh-nang"></a>
## ✨ Các phân hệ tính năng cốt lõi

<a id="phan-he-fleet-eco"></a>
### 🎯 Điều phối Đa Tài Khoản & 🌿 Eco Automation (5 Preset)

<p align="center">
  <img src="dashboard/static/assets/zelda-feat-fleet-eco.png" alt="Trung tâm cân tải đa tài khoản và Eco Automation" width="840" />
</p>

Zelda System điều phối hàng loạt tài khoản theo từng đợt sóng (wave) để tránh nghẽn mạng hay đăng nhập dồn dập cùng một giây, đồng thời tự động chuyển đổi nhịp farm sang tiết kiệm tài nguyên khi cần.

#### 🔹 Điều phối Đa Tài Khoản & Cân Tải (`multi_account`)

| Tính năng | Tham số chính | Cơ chế hoạt động dễ hiểu |
| :--- | :--- | :--- |
| 🌊 **Wave Launcher & Stagger** | `wave_size`, `wave_delay`, `stagger_delay` | Chia đội hình thành từng nhóm nhỏ (mặc định `10` nick/wave), giãn cách `1.5–3.5s` giữa các nick và `3.0–6.0s` giữa các wave. |
| ⏱️ **Giãn nhịp lệnh đầu** | `first_send_stagger_step`, `first_send_stagger_cap` | Sau khi kết nối xong, các tài khoản không đồng loạt gửi lệnh `hunt`/`battle` cùng lúc mà giãn dần theo bước `4s` (tối đa `120s`). |
| 📡 **Kênh hỗ trợ chung** | `commands.quest.help_channel_id` | Chỉ định kênh chung để các nick cùng server gửi `pray`, `curse`, `cookie`, `action` và ghép trận `battle_friend` cho nhau. |
| 🔄 **Chu kỳ nghỉ & làm mới** | `session_cycle.enabled`, `rest_minutes` | Lên lịch cho toàn đội nghỉ giữa phiên (`30–90` phút) rồi tự thoát sạch với mã `75` để script giám sát khởi động lại và khôi phục các nick an toàn (`standby`). |
| ⏸️ **Chế độ Standby** | `start_idle` hoặc cờ `--standby` | Khởi động hệ thống ở trạng thái chờ để kiểm tra proxy, sửa cấu hình hoặc bật từng tài khoản thủ công trên Dashboard trước khi farm. |
| 📊 **Ma trận trạng thái live** | `Farming`, `Wave Hold`, `Adaptive Pacing`, `Deep Sleep` | Hiển thị rõ từng tài khoản đang farm bình thường, đang giữ nhịp vì bão captcha, đang tự giảm tốc hay đang ngủ đồng bộ (`DeepSleep`). |

#### 🔹 Eco Automation & 5 Preset Vận Hành (`eco_automation`)

Bạn có thể giữ nguyên chế độ `custom` (tự bật/tắt từng lệnh thủ công) hoặc chọn 1 trong **5 Preset cài sẵn** để hệ thống tự áp lớp điều chỉnh an toàn khi chạy:

| Preset | Ý nghĩa & Cách vận hành |
| :--- | :--- |
| 🚜 **`farm`** | Bật `hunt`, `battle`, `owo`, dùng Gem từ cao xuống thấp, mở rương/hộp và bật `Gem Dormancy` để tối đa hóa sản lượng farm. |
| 🌿 **`eco`** | Tắt farm/gamble mạo hiểm, giữ nguyên Lootbox & Weapon Crate chưa mở, ưu tiên làm Quest/Checklist/`daily`/`cookie`/`boss` và chỉ dùng Gem cấp thấp đến `epic`. |
| 🤖 **`eco_huntbot`** | Vận hành chế độ `eco` nhẹ nhàng kết hợp tự động gửi `HuntBot` đều đặn. |
| 🔁 **`eco_farm_auto`** | Tự động luân chuyển giữa pha **Eco** và pha **Farm** (kèm khóa chống đảo pha liên tục `anti_flap_minutes: 30` và ngưỡng tích hộp `lootbox_threshold: 100`). |
| ⚡ **`eco_farm_auto_huntbot`** | Chế độ toàn diện nhất: tự luân chuyển **Eco ⇄ Farm** kết hợp chạy **HuntBot** tự động ở cả hai pha. |

- 📦 **Drop Quota `3/3`:** Tự động đếm số **Lootbox** (`eco_lootbox_quota: 3`) và **Weapon Crate** (`eco_crate_quota: 3`) rơi trong ngày OwO (tính theo múi giờ `America/Los_Angeles`). Khi đủ quota trong pha Eco, nick tự nghỉ pha Eco an toàn.
- 💎 **Gem Dormancy (Ngủ đông Gem):** Khi bật `gem_dormancy_enabled: true`, nếu hết cả 3 loại Gem chính (`huntGem`, `empoweredGem`, `luckyGem`) và không còn hộp để mở, bot tự tạm giữ `hunt`/`battle`/`gamble` nhưng vẫn chạy `daily`, `quest`, `checklist`, `cookie`, `auto_vote` và `boss`. Ngay khi có Gem mới hoặc qua ngày OwO mới, bot tự đánh thức trở lại.
- 🌙 **DeepSleep:** Đồng bộ chu kỳ thức/ngủ toàn đội (`80–100` phút hoạt động, `120–300` phút nghỉ) mà **không ngắt kết nối Discord Gateway**, đồng thời luôn đợi nick giải xong captcha trước khi ngủ.

---

<a id="phan-he-quest-ocr"></a>
### 📋 Quest Đa Tài Khoản & Auto-Claim `owo cl` 3-Tab OCR

<p align="center">
  <img src="dashboard/static/assets/zelda-feat-quest-ocr.png" alt="Quest đa tài khoản và Auto-Claim owo cl 3-Tab OCR" width="840" />
</p>

Zelda System hợp nhất quản lý cả **Quest ngày (`owo quest`)** và **Checklist (`owo cl`)** trên giao diện Discord Components V2 mới nhất:

- 🖼️ **OCR 2-Pass đọc bảng ảnh PNG nội bộ:** Khi OwO trả về thẻ ảnh nhiệm vụ, hệ thống tải sẵn byte ảnh PNG qua proxy trước khi bấm chuyển tab (tránh lỗi `404` hết hạn CDN), phóng to ảnh `3x` và chạy **Tesseract OCR 2 lượt** (`--psm 4` đọc tên nhiệm vụ + `--psm 11` lọc dải số tiến độ `x/y`). Nếu máy chưa cài Tesseract, hệ thống tự động lùi về đọc văn bản/embed V2 mượt mà.
- 📑 **Quét đủ 3 Tab & Tự động nhận thưởng:** Tự động rà soát theo thứ tự `Quests` → `Daily` → `Weekly`, bỏ qua tab đã hoàn tất trong ngày (`data/quest_done.json`), dùng lệnh rút gọn `owo cl` (`use_shortform: true`), bấm nút Claim Component V2 (`quests:claim`, `checklist:claim`, `weeklychecklist:claim`) và xác minh lại sau khi nhận thưởng.
- 🤝 **Bắt tay `battle_friend` xác nhận gửi:** Tài khoản cần làm quest gửi lời mời `owo b @BanBe` kèm `sent_event`; chỉ khi Discord xác nhận tin nhắn đã lên kênh (`sent_message_id`), tài khoản đối tác mới đợi `3–5s` và bấm chấp nhận — loại bỏ hoàn toàn lỗi chờ mù hoặc kẹt hàng đợi.
- 🍪 **Chia lượt `cookie` thông minh theo Level:** Tự động giữ lượt cookie **10 phút đầu** sau khi OwO reset ngày (`00:00 America/Los_Angeles`) để các tài khoản quét xong bảng quest, sau đó ưu tiên gửi cookie cho tài khoản có **Level OwO cao nhất** đang cần quest cookie.
- 🫂 **Ghép cặp `action` 2 chiều:** Tự động nhận diện nhiệm vụ gửi/nhận hành động (`hug`, `pat`, `poke`, `kiss`, `cuddle`...) và điều phối các nick trong cùng server tương tác qua `help_channel_id`.
- 🎲 **Auto-Reroll an toàn:** Chỉ đổi nhiệm vụ khi `auto_reroll: true` và slot bị chặn lâu (`reroll_blocked_hours: 3`) hoặc đứng tiến độ (`reroll_stuck_hours: 6`), **tuyệt đối không reroll** khi đang có dòng nhiệm vụ hoàn thành chờ Claim (tránh lệch số thứ tự dòng).

---

<a id="phan-he-security"></a>
### 🛡️ Lá Chắn Bảo Mật 5 Lớp & Giải Captcha Đa Tầng

<p align="center">
  <img src="dashboard/static/assets/zelda-feat-security-captcha.png" alt="Lá chắn bảo mật 5 lớp và giải Captcha đa tầng" width="840" />
</p>

| Lớp bảo vệ | Công nghệ & Cơ chế chi tiết |
| :--- | :--- |
| 🧠 **Tầng 1: ONNX Image AI nội bộ** | Dùng mô hình `models/best.onnx` chia sẻ **1 phiên CPU duy nhất** cho toàn tiến trình (tiết kiệm RAM khi chạy nhiều nick). Tự ghép nền alpha, cân bằng tương phản, lọc NMS phụ và sắp chữ từ trái sang phải (`3–8` ký tự) để giải captcha ảnh qua DM. |
| 🌐 **Tầng 2: 4 Web Solver phân tầng** | Khi gặp Web hCaptcha hoặc ảnh khó, chế độ `tiered: true` tự động thử lần lượt qua **NopeCHA → YesCaptcha → Captchaly → AntiCaptcha** (tối đa `tier_retries: 3` lần mỗi tầng, kiểm tra số dư trước khi gửi). |
| 🌊 **Captcha Wave Shield** | Nếu có **≥ 3 tài khoản** dính captcha trong **5 phút**, hệ thống lập tức kích hoạt `wave_hold` tạm dừng các tài khoản còn lại trong `20–40 phút` rồi nhả dần tải trong `10 phút` để tránh dây chuyền. |
| 🛑 **Hunt Risk-Zone Rest** | Đếm số lượt `hunt` theo ngày OwO và giảm tốc 5 bậc (`200+ → 1.5x`, `250+ → 2.0x`, `300+ → 2.25x`, `350+ → 2.5x`, `400+ → 3.0x`). Khi vào vùng rủi ro (`250+`), bot tự nghỉ an toàn `2–3 giờ` nhưng vẫn cho phép các lệnh quest/daily thiết yếu. |
| ⌨️ **Human Typing & Break** | Tùy chọn giả lập tốc độ gõ phím (`fast` / `medium` / `slow` / `speed_custom` với tỷ lệ gõ nhầm tự nhiên `mistake_rate`) và nghỉ giải lao ngẫu nhiên (`human_break`: nghỉ `10` phút mỗi `45` phút). |

#### 🔒 5 Lớp Watchdog tự phục hồi (Self-Healing)

1. ⏳ **Response Gate (`12s` / tối đa `2` lần thử):** Theo dõi phản hồi từ OwO cho mỗi lệnh gửi đi; nếu quá hạn chưa thấy hồi âm sẽ thử lại có giãn nhịp thay vì treo luôn bộ đếm.
2. 🔓 **Queue Stall Recovery (`90s`):** Tự phát hiện hàng đợi bị nghẽn cờ `in_queue` / `pending_send` quá `90` giây để giải phóng và tiếp tục vận hành.
3. 🔁 **Lost Command Watch (`300s`):** Giám sát `hunt` và `battle`; nếu lệnh nào lỡ nhịp hơn `5 phút` không nằm trong hàng đợi sẽ tự đưa lại vào lịch chạy.
4. 💾 **Loop & Memory Watchdog:** Kiểm tra heartbeat `0.5s` (báo log stack không chứa biến nhạy cảm nếu event loop bị treo `> 5s`), theo dõi RAM và gọi `gc.freeze()` định kỳ.
5. 🔌 **Reconnect Governor:** Giãn cách từng kết nối lại Discord tối thiểu `3s` và tự kích hoạt backoff `30–120s` nếu phát hiện rớt mạng hàng loạt.

---

<a id="phan-he-gameplay"></a>
### ⚔️ Tự Động Hóa Gameplay, Kinh Tế & Tiện Ích

<p align="center">
  <img src="dashboard/static/assets/zelda-feat-gameplay-ops.png" alt="Tự động hóa Gameplay và Kinh tế đội hình" width="840" />
</p>

| Phân hệ | Mô tả chức năng chính |
| :--- | :--- |
| 🐉 **Guild Boss Fleet Coordinator** | Điều phối đánh Boss chung kênh: ưu tiên các nick có **Boss Quest** đánh trước (`0.3–1.0s`) kèm tự xác nhận dùng thêm vé; các nick còn lại đánh theo thứ tự **Level cao → thấp** để tối đa hóa phần thưởng, tự làm mới thẻ Boss cũ hơn `10` phút. |
| 🗡️ **Weapon Economy (B2 Guard)** | Quét danh sách `owo w` và chỉ số chi tiết từng vũ khí; tự gắn sao **Favorite** bảo vệ vũ khí đang đeo / Empowered / thuộc Team Builder; tự đổi mảnh vũ khí mua Crate (`40 shards/crate`). Đặc biệt: **hủy ngay thẻ xác nhận Sell/Dismantle** nếu phát hiện dính vũ khí được bảo vệ hoặc bị ẩn bằng `...and N more`. |
| 🛡️ **Team Builder B2** | Tự đọc `owo zoo`, chấm điểm thú theo chỉ số đánh Boss để điền vào các ô đội hình còn trống (`1–3`), tự trang bị vũ khí mạnh nhất (`owo weapon <uwid> <pet>`) và tự nhường lượt khi tài khoản đang vào lượt đánh Boss. |
| 💰 **Warehouse Money Flow** | Tự động chuyển Cowoncy dư về tài khoản kho (`warehouse_user_id`), luôn giữ lại khoản dự phòng (`reserve`), tuân thủ bảng hạn mức gửi/nhận theo Level (`1–99`) trong ngày OwO và ghi sổ giao dịch vào SQLite WAL chống trùng lặp. |
| 🗳️ **Top.gg AutoVote HTTP** | Chạy nền qua HTTP hoàn toàn tách biệt với hàng đợi farm (không cần mở trình duyệt, không làm chậm nhịp hunt), hỗ trợ giải Cloudflare Turnstile qua `YesCaptcha` / `Captchaly` / `Capsolver`, dùng proxy riêng từng nick và cách ly cooldown `429` theo từng IP đầu ra. |
| 🎁 **AutoJoin Giveaway & Level Chat** | Tự động tham gia Giveaway tại các kênh cấu hình với độ trễ ngẫu nhiên (`join_delay`) và chống tham gia trùng bằng SQLite. Tính năng **Group Level Chat** giúp nhiều nick trò chuyện tiếng Việt tự nhiên theo ngữ cảnh, không lặp kịch bản trong `3` ngày và tự giảm tốc vào ban đêm (`00:00–06:00`). |

---

<a id="phan-he-webhook"></a>
### 🔔 Hệ Thống Thông Báo Discord Webhook Sky-Blue (`#0EA5E9`)

<p align="center">
  <img src="dashboard/static/assets/zelda-feat-webhook-alerts.png" alt="Hệ thống thông báo Discord Webhook Sky-Blue" width="840" />
</p>

Hệ thống webhook được thiết kế gọn nhẹ với **1 thông báo khởi động bắt buộc** và **6 nhóm sự kiện tùy chọn**, dùng chung bộ giới hạn tốc độ `GlobalRateLimiter` (`3 req/s`) để tránh lỗi 429 từ Discord:

| Sự kiện | Chế độ | Mô tả chi tiết |
| :--- | :---: | :--- |
| 🚀 **`system_startup`** | Bắt buộc | Gửi **1 tin nhắn gộp duy nhất** sau khi toàn bộ các wave khởi chạy xong, thống kê tổng số tài khoản đang chạy và mốc thời gian bắt đầu. |
| 🌟 **`rare_pet`** | Tùy chọn | Báo khi bắt được thú hiếm theo danh sách `pet_ranks` tự chọn: `S` (Special), `L` (Legendary), `F` (Fabled), `H` (Hidden), `d` (Distorted), `B` (Bot). |
| 🚨 **`captcha` & `captcha_solved`** | Tùy chọn | Cảnh báo ngay lập tức khi có captcha, cho phép tách riêng bật/tắt ping ở Bot Captcha (`ping_on_bot_captcha`) và HuntBot Captcha (`ping_on_huntbot_captcha`), đồng thời gửi thông báo xác nhận ngay khi giải xong. |
| 📅 **`daily`** | Tùy chọn | Tổng kết phần thưởng nhận được từ `owo daily` và chuỗi streak. |
| 🐉 **`boss`** | Tùy chọn | Thông báo kết quả tham gia trận Guild Boss và vật phẩm nhận được. |
| 🎁 **`rare_boxes`** | Tùy chọn | Báo khi rơi Fabled Lootbox, Boss Crate, Weapon Crate hoặc Lootbox. |
| 🗳️ **`vote`** | Tùy chọn | Xác nhận bình chọn Top.gg thành công và hẹn mốc vote kế tiếp. |

---

<a id="cai-dat"></a>
## 🚀 Hướng dẫn cài đặt & khởi chạy nhanh

### 📋 Yêu cầu tối thiểu
- **Python 3.10 trở lên** (đã tích hợp sẵn danh sách thư viện trong `requirements.txt`).
- **Tesseract OCR** *(tùy chọn, khuyến khích)*: Để đọc trực tiếp ảnh PNG của bảng `owo quest` / `owo cl`. Hệ thống tự tìm ở thư mục hệ thống hoặc `third_party/tesseract/`; nếu chưa cài, Zelda System vẫn tự đọc qua văn bản/embed V2 bình thường.

### ⚡ Cài đặt nhanh trong 4 bước

**Bước 1 — Chạy trình cài đặt tự động:**

```powershell
# Trên Windows (mở PowerShell hoặc CMD ngay trong thư mục Zelda-System)
.\install_zelda.bat
```

```bash
# Trên Linux / macOS / Android Termux (bên trong thư mục Zelda-System)
chmod +x install_zelda.sh
./install_zelda.sh
```

> 💡 **Ghi chú:** Cả `install_zelda.bat` và `install_zelda.sh` đều ưu tiên cài đặt trực tiếp từ thư mục hiện tại. Chỉ đặt biến môi trường `ZELDA_REPO_URL` khi bạn muốn kéo mã nguồn từ kho Git từ xa.

**Bước 2 — Thêm tài khoản & Proxy qua Wizard (hoặc chỉnh JSON thủ công):**

```bash
python zelda_setup.py
```

Tại menu cài đặt, bạn có thể:
1. Thêm/kiểm tra token tài khoản, gán kênh farm chính (`channels`).
2. Nhập hàng loạt proxy (`SOCKS5` / `SOCKS4` / `HTTP`), kiểm tra sống/chết và tự động gán đều cho từng tài khoản.
3. Đổi mật khẩu Web Dashboard mặc định để bảo vệ quyền truy cập từ xa.

**Bước 3 — Kiểm tra cấu hình vận hành tại `config/`:**
- Mở `config/global_settings.json` để bật/tắt các tính năng chung (`eco_automation.preset`, `webhook.url`, `security.captcha_solver`, `auto_vote`, `commands.*`).
- Nếu muốn một tài khoản dùng cấu hình riêng (ví dụ: tắt `hunt`, đổi kênh `help_channel_id`), bật `settings_mode: "per_account"` cho tài khoản đó trong `config/accounts.json` hoặc chỉnh trực tiếp trên tab **Configuration** của Web Dashboard (hệ thống tự lưu các khóa khác biệt vào `config/<user_id>_settings.json`).

**Bước 4 — Khởi chạy hệ thống:**

```bash
# Chạy toàn bộ đội hình + Web Dashboard (mặc định cổng 8000)
python zelda.py

# Hoặc khởi động ở chế độ Standby (chưa farm ngay, điều khiển bật từng nick trên Web)
python zelda.py --standby

# Hoặc chỉ mở Web Dashboard để sửa cấu hình an toàn (không đăng nhập Discord)
python run_dashboard.py --open
```

---

<a id="cau-hinh"></a>
## ⚙️ Giải thích cấu hình chi tiết

### 📂 Các tệp cấu hình trong thư mục `config/`

| Tệp cấu hình | Vai trò |
| :--- | :--- |
| `config/accounts.json` | Danh sách tài khoản, danh sách ID kênh chạy chính, `proxy_id` gắn kèm, trạng thái `enabled` và `settings_mode` (`shared` hoặc `per_account`). |
| `config/proxies.json` | Kho proxy dùng chung (`socks5`, `socks4`, `http`) để gán riêng cho từng tài khoản hoặc làm nguồn xoay dự phòng. |
| `config/global_settings.json` | Cấu hình gốc dùng chung cho toàn đội hình (đồng bộ lược đồ chuẩn với `core/defaults.py`). |
| `config/<user_id>_settings.json` | Tệp ghi đè rút gọn (chỉ lưu những mục khác với `global_settings.json`, tự động gộp qua `build_effective_config`). |
| `config/auth.json` | Lưu tên đăng nhập, mật khẩu và `secret_key` của Web Dashboard. |

### 📝 Mẫu cấu hình `config/global_settings.json` chuẩn (trích lược các nhóm chính)

> ⚠️ Tuyệt đối giữ trống các trường nhạy cảm (`url`, `api_key`, `user_id` cá nhân) khi chia sẻ hoặc sao lưu công khai.

```json
{
  "log_owo_responses": true,
  "owo_response_timeout_seconds": 12.0,
  "max_response_retries": 2,
  "stall_recovery_seconds": 90.0,
  "core": {
    "prefix": "owo ",
    "monitor_bot_id": "408785106942164992",
    "user_id": ""
  },
  "multi_account": {
    "wave_size": 10,
    "wave_delay": [3.0, 6.0],
    "stagger_delay": [1.5, 3.5],
    "first_send_stagger_step": 4.0,
    "first_send_stagger_cap": 120.0,
    "start_idle": false,
    "session_cycle": {
      "enabled": false,
      "after_minutes": 0,
      "rest_minutes": [30, 90]
    }
  },
  "eco_automation": {
    "preset": "custom",
    "lootbox_threshold": 100,
    "anti_flap_minutes": 30,
    "eco_lootbox_quota": 3,
    "eco_crate_quota": 3,
    "gem_dormancy_enabled": true
  },
  "webhook": {
    "enabled": true,
    "url": "",
    "ping_on_bot_captcha": true,
    "ping_on_huntbot_captcha": false,
    "ping_user_id": "",
    "pet_ranks": ["S", "L", "F", "H", "d", "B"],
    "events": {
      "rare_pet": true,
      "captcha": true,
      "captcha_solved": true,
      "daily": true,
      "boss": true,
      "rare_boxes": true,
      "vote": true
    }
  },
  "commands": {
    "checklist": {
      "enabled": true,
      "check_interval_minutes": 30,
      "auto_claim": true,
      "use_shortform": true
    },
    "quest": {
      "enabled": true,
      "interval_h": 6,
      "auto_claim": true,
      "auto_reroll": false,
      "use_alt_account": true,
      "help_channel_id": "",
      "reroll_blocked_hours": 3,
      "reroll_stuck_hours": 6
    },
    "boss": {
      "enabled": true,
      "coordinate_fleet": true,
      "stale_refresh_minutes": 10
    },
    "cash_transfer": {
      "enabled": false,
      "warehouse_user_id": "",
      "reserve": 50000,
      "min_give": 10000
    },
    "weapon": {
      "enabled": false,
      "shop_buy": false,
      "crate_buys": 15,
      "interval_seconds": 3600
    },
    "team_builder": {
      "enabled": false,
      "b2": true,
      "template": "boss"
    }
  }
}
```

---

<a id="dashboard"></a>
## 📱 Điều khiển Web Dashboard & Điện thoại

Sau khi chạy `python zelda.py` hoặc `python run_dashboard.py`, mở trình duyệt tại:
- Máy tính cục bộ: `http://127.0.0.1:8000`
- Điện thoại / thiết bị cùng mạng LAN: `http://<DIA_CHI_IP_MAY_CHU>:8000`

### 🧭 Các màn hình chính trên Web Dashboard
- 👥 **Accounts (Fleet Roster):** Bật/tắt từng tài khoản, chuyển nhanh chế độ cấu hình, gán proxy, đồng bộ số dư Cowoncy và lọc nhanh theo trạng thái (`All` / `Farming` / `Held` / `Captcha`).
- 📊 **Fleet Overview:** Xem tổng hợp Cowoncy toàn đội, biểu đồ hiệu suất theo phiên, trạng thái Eco/Farm, tiến độ Drop Quota `3/3`, và bảng nhiệm vụ 3-tab (`Quests`, `Daily`, `Weekly`).
- 🎛️ **Configuration:** Chỉnh trực quan 100% thiết lập cho `Global` hoặc từng `Account` (`per_account` chỉ lưu các khóa khác biệt, kèm thanh `Floating Save Bar` chống quên lưu).
- 🌐 **Proxies:** Nhập hàng loạt, kiểm tra độ trễ và tự động phân bổ proxy cho tài khoản.
- 🛡️ **Security:** Xem cảnh báo captcha đang chờ, giải captcha thủ công ngay trên web, kiểm tra số dư API giải captcha và xuất gói sao lưu mã hóa.
- 🕒 **History & 💻 Terminal:** Tra cứu lịch sử giao dịch/hunt/vote và theo dõi dòng log thời gian thực.

---

<a id="bao-mat"></a>
## 🛡️ Bảo mật & Sao lưu dữ liệu

- 🔐 **Sao lưu mã hóa AES-256-GCM:** Hỗ trợ đóng gói toàn bộ `config/` và `data/` thành tệp sao lưu mã hóa có mật khẩu bảo vệ ngay từ Dashboard (`/api/backup/export`) hoặc qua CLI `zelda_setup.py`.
- 🧼 **Tự động ẩn bí mật trong Log (`Logs/DD_MM_YYYY/HHMMSS/`):** Mọi nhật ký chạy (`run.log`, `events.jsonl`, `errors.jsonl`) đều đi qua bộ lọc `redact_secrets()` để che toàn bộ Discord token, URL webhook, mật khẩu proxy trước khi ghi xuống đĩa hoặc in ra terminal.
- 🛡️ **Chống tấn công Brute-Force đăng nhập:** Tự động khóa IP tạm thời sau `5` lần nhập sai mật khẩu liên tiếp (`BLOCK_DURATION = 300s`) và buộc làm mới phiên nếu mật khẩu trong `config/auth.json` bị thay đổi.

### 🏗️ Cấu trúc thư mục dự án

```text
Zelda-System/
├── zelda.py                     # Điểm khởi chạy chính của đội hình & Web Dashboard
├── run_dashboard.py             # Trình mở riêng Web Dashboard (chế độ Standby an toàn)
├── zelda_setup.py               # Trình cài đặt CLI, quản lý tài khoản & proxy
├── core/                        # Lõi ZeldaBot, defaults, presets, Eco, Watchdogs, MoneyFlow
├── cogs/                        # Các module lệnh (quest, boss, weapon, team_builder, auto_vote...)
├── component_v2_zelda/          # Bộ phân tích & tương tác nút Component V2 đi qua proxy riêng
├── zelda_engines/               # Bộ xử lý QuestEngine & SetupEngine
├── modules/                     # Giải ONNX/Web Captcha, HuntBot solver, Webhook Sky-Blue, logging
├── utils/                       # OCR 2-pass (quest_ocr), lịch sử SQLite WAL, atomic I/O, proxy
├── dashboard/                   # Flask/Waitress Web UI, giao diện Obsidian/Sky-Blue & hình ảnh
├── config/                      # Cấu hình accounts, proxies, global_settings & <uid>_settings
├── Logs/                        # Nhật ký theo ngày/giờ chạy (Logs/DD_MM_YYYY/HHMMSS/)
└── tests/                       # Bộ kiểm thử tự động backend & UI
```

### 🧪 Lệnh kiểm thử dành cho lập trình viên

```bash
# Chạy bộ kiểm thử tự động backend
python -B -m pytest tests -k "not giveaway" -q

# Kiểm tra cú pháp toàn bộ mã JavaScript của Dashboard
node --check dashboard/static/js/core.js
```

---

<a id="hoi-dap"></a>
## ❓ Câu hỏi thường gặp

<details>
<summary><strong>1. Không cài Tesseract OCR thì tính năng Quest & <code>owo cl</code> có chạy được không?</strong></summary>

Có. Khi thiếu Tesseract, Zelda System ghi một cảnh báo nhẹ và tự động chuyển sang đọc trực tiếp nội dung text/embed của Component V2. Tuy nhiên, cài thêm Tesseract OCR sẽ giúp đọc chính xác ảnh PNG của bảng `owo quest` và `owo cl` trong mọi tình huống.
</details>

<details>
<summary><strong>2. Chế độ <code>shared</code> và <code>per_account</code> trong <code>config/accounts.json</code> khác nhau thế nào?</strong></summary>

- `shared`: Tài khoản dùng toàn bộ cấu hình từ `config/global_settings.json`.
- `per_account`: Tài khoản kế thừa `config/global_settings.json` và chỉ ghi đè những khóa bạn thay đổi riêng trong `config/<user_id>_settings.json`. Khi bạn đổi thiết lập chung ở Global, các mục chưa ghi đè vẫn tự động cập nhật theo.
</details>

<details>
<summary><strong>3. Nên chọn Preset nào trong <code>eco_automation.preset</code> để an toàn nhất?</strong></summary>

Nếu muốn chạy cân bằng lâu dài, bạn có thể chọn **`eco_farm_auto`** (hoặc **`eco_farm_auto_huntbot`** nếu dùng thêm HuntBot). Hệ thống sẽ ưu tiên hoàn thành Drop Quota `3/3` và Quest trước rồi mới chuyển pha Farm, đồng thời tự khóa chống đảo pha liên tục (`anti_flap_minutes`).
</details>

<details>
<summary><strong>4. Làm sao chỉnh cấu hình mà không cần kết nối tài khoản lên Discord?</strong></summary>

Chạy `python run_dashboard.py --open`. Dashboard sẽ mở ở trạng thái **Standby (Dashboard-Only Mode)** để bạn xem trạng thái, sửa toàn bộ thiết lập hoặc gán proxy mà không gửi bất kỳ gói tin đăng nhập Discord nào.
</details>

---

## 📄 Giấy phép

Phần mềm được phát hành theo giấy phép **GNU General Public License (GPL-3.0)**. Xem chi tiết tại tệp [LICENSE](LICENSE).
