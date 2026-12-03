# BettaMax Store Builder – Claude Skill

> 🇬🇧 English below · 🇻🇳 [Tiếng Việt ở phía dưới](#-tiếng-việt)

A Claude skill that teaches Claude how to **edit BettaMax online stores** (admin.bettamax.com) the right way. It covers building product pages and home pages with **Custom HTML blocks**, wiring custom buttons to the platform's native cart, and cloning the layout of any reference website with the `/clone` command.

---

## 🇬🇧 English

### What it does

- **`/clone <reference-url>`** rebuilds a reference product page's **layout** (gallery, bundle picker, video carousel, benefits, FAQ, sticky add-to-cart…) using **your own** product, images, prices and buy buttons.
- Explains how the BettaMax theme editor really works: layers, templates, Assign product, Save vs Publish, live theme vs draft themes.
- Gives you the **Custom HTML block rules** that are not obvious:
  - The block's CSS is scoped to the block. Global CSS goes in **Settings → Custom CSS**.
  - The block's script runs **only on the live store** and needs its toggle switched on.
  - HTML comments are stripped when the page is saved.
  - Never place blocks in the Header or Footer, because they are global.
  - Put your block at the **top of Body** so the old UI never flashes on load.
- Uses a **proxy pattern**: a fully custom buy box drives the hidden native bundle, variant and cart buttons, so discounts and checkout keep working without any flicker.
- Includes ready-made patterns:
  - colour picker cards
  - bundle cards with badges
  - an auto-sliding 9:16 video carousel
  - a sticky add-to-cart bar
  - a gallery
- Sets safety rules:
  - Clone the layout, not the content.
  - No fake reviews or counters.
  - No medical claims.
  - Always ask before publishing.

### Requirements

- Claude with skills support (Claude app, or Claude Code).
- Browser access for Claude: **Claude in Chrome** or the built-in browser, signed in to your BettaMax admin.

### Installation

**Claude app (claude.ai / desktop)**
1. Download this repository as a ZIP, or zip the `bettamax-store-builder` folder that contains `SKILL.md`.
2. Open **Settings → Plugins**.
3. Click **Add** (top right), then **Upload plugin**, and select the ZIP.
4. The skill appears under **Your plugins** as *Bettamax store builder · Skills*. Make sure it is turned on.

**Claude Code**
```bash
mkdir -p ~/.claude/skills/bettamax-store-builder
cp SKILL.md ~/.claude/skills/bettamax-store-builder/
```

### Usage

Open your BettaMax theme editor in the browser, then ask Claude, for example:

```
/clone https://example-store.com/products/some-product
```
for my product "My Product Name"

Other examples:
- "Add a video carousel under the buy box."
- "Make the bundle picker look like this screenshot."
- "Clean up the home page and remove the sample sections."

Claude will confirm the theme and template, show a plan for you to approve, build the block, and ask **you** to click **Publish**. It then tests the live page and removes its test items from the cart.

### Repository structure

```
bettamax-store-builder/
├── SKILL.md     # The skill (instructions Claude reads)
└── README.md    # This file
```

### Notes

- BettaMax CSS-module class names can change between themes. The skill tells Claude to re-check selectors on the live page before relying on them.
- This is a community skill. It is not affiliated with BettaMax or Anthropic.

### Author

**Võ Hoàn Hảo** · Telegram: [@haovipscan](https://t.me/haovipscan)

---

## 🇻🇳 Tiếng Việt

### Skill này làm gì

Đây là một skill cho Claude, hướng dẫn Claude **chỉnh sửa store BettaMax** (admin.bettamax.com) đúng cách: dựng trang sản phẩm và trang chủ bằng **block Custom HTML**, nối nút tự làm với giỏ hàng gốc của nền tảng, và sao chép bố cục của một trang mẫu bất kỳ bằng lệnh `/clone`.

- **`/clone <link-trang-mẫu>`** dựng lại **bố cục** của trang mẫu (gallery, chọn bundle, băng chuyền video, lợi ích, FAQ, thanh mua dính đáy…) bằng **sản phẩm, hình ảnh, giá và nút mua của chính bạn**.
- Giải thích cách editor BettaMax thực sự hoạt động: layers, template, Assign product, khác nhau giữa Save và Publish, theme đang chạy và theme nháp.
- Nêu các **quy tắc của block Custom HTML** mà ít ai biết:
  - CSS trong block chỉ có tác dụng bên trong block. CSS dùng cho cả theme phải đặt ở **Settings → Custom CSS**.
  - Script của block **chỉ chạy trên trang thật** và phải bật nút gạt Script.
  - Comment trong HTML bị xóa khi lưu.
  - Không đặt block trong Header hay Footer, vì hai phần này dùng chung cho mọi trang.
  - Đặt block ở **đầu phần Body** để giao diện cũ không hiện lên lúc tải trang.
- Dùng cách **"nút mới bấm hộ nút gốc"**: khung mua hàng tự thiết kế điều khiển bundle, màu và nút giỏ hàng gốc (đã được ẩn đi), nên giá giảm và checkout vẫn chạy đúng mà không bị nháy.
- Có sẵn các mẫu giao diện:
  - ô chọn màu
  - thẻ bundle kèm nhãn
  - băng chuyền video 9:16 tự trượt
  - thanh mua dính đáy
  - gallery ảnh
- Có các quy tắc an toàn:
  - Chép bố cục, không chép nội dung.
  - Không làm review hay số liệu giả.
  - Không viết câu khẳng định y tế.
  - Luôn hỏi trước khi Publish.

### Yêu cầu

- Claude có hỗ trợ skill (ứng dụng Claude hoặc Claude Code).
- Claude truy cập được trình duyệt (**Claude in Chrome** hoặc trình duyệt tích hợp), đã đăng nhập sẵn trang quản trị BettaMax.

### Cài đặt

**Ứng dụng Claude (claude.ai / desktop)**
1. Tải repo này về dạng ZIP, hoặc nén thư mục `bettamax-store-builder` có chứa `SKILL.md`.
2. Vào **Cài đặt → Plugin**.
3. Bấm **Thêm** (góc trên bên phải), chọn **Tải lên plugin**, rồi chọn file ZIP.
4. Skill sẽ hiện trong mục **Plugin của bạn** với tên *Bettamax store builder · Skills*. Kiểm tra xem skill đã được bật chưa.

**Claude Code**
```bash
mkdir -p ~/.claude/skills/bettamax-store-builder
cp SKILL.md ~/.claude/skills/bettamax-store-builder/
```

### Cách dùng

Mở editor theme BettaMax trên trình duyệt, rồi nhắn cho Claude, ví dụ:

```
/clone https://example-store.com/products/some-product
```
cho sản phẩm "Tên sản phẩm của tôi"

Ví dụ khác:
- "Thêm băng chuyền video dưới khung mua hàng."
- "Làm phần chọn bundle giống ảnh này."
- "Dọn trang chủ, bỏ các phần mẫu đi."

Claude sẽ xác nhận theme và template, đưa kế hoạch để bạn duyệt, dựng block, rồi nhờ **bạn** bấm **Publish**. Sau đó Claude thử mua trên trang thật và xóa các món hàng thử khỏi giỏ.

### Cấu trúc repo

```
bettamax-store-builder/
├── SKILL.md     # Nội dung skill (Claude đọc file này)
└── README.md    # File hướng dẫn này
```

### Lưu ý

- Tên class của BettaMax có thể khác nhau giữa các theme. Skill đã dặn Claude kiểm tra lại selector trên trang thật trước khi dùng.
- Đây là skill do cộng đồng viết, không liên kết với BettaMax hay Anthropic.

### Tác giả

**Võ Hoàn Hảo** · Telegram: [@haovipscan](https://t.me/haovipscan)
