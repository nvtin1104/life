---
name: thiet-lap-sheet
description: Khởi tạo (hoặc kiểm tra/sửa) Google Sheet theo dõi chi tiêu gồm 3 sheet ThongKe, ChiTieu, Vi qua Google Sheets MCP — tạo tiêu đề, công thức thống kê, định dạng, rồi lưu spreadsheet_id vào config. Dùng khi người dùng nói "thiết lập sheet", "tạo file chi tiêu", "kết nối google sheet", "setup sheet", khi config chưa có spreadsheet_id, hoặc khi sheet bị lỗi công thức/thiếu cột.
---

# Thiết lập Google Sheet chi tiêu

Đọc trước: `.claude/skills/_shared/schema.md` (cột, công thức) và `.claude/skills/_shared/conventions.md` (tool MCP, quy trình ghi).

## Bước 0 — Kiểm tra MCP
- Tìm các tool Google Sheets (vd `create_spreadsheet`, `update_cells`, `get_sheet_data`). Nếu tool bị ẩn, dùng `ToolSearch` với từ khóa `sheet`.
- Không có → dừng, hướng dẫn người dùng cấu hình theo `.claude/skills/README.md` (mục "Cài Google Sheets MCP").

## Bước 1 — Chọn spreadsheet
- Connector Google Sheets chính thức **không tạo được file mới**. Nếu không có Google Drive `create_file`: nhờ người dùng mở https://sheets.new và gửi link, hoặc mở sheets.new bằng Claude in Chrome rồi lấy ID từ URL.
- Người dùng đưa link/ID có sẵn → lấy ID (đoạn giữa `/d/` và `/edit`). Đọc `list_sheets` để xem đã có gì, **không xóa/ghi đè dữ liệu cũ** — chỉ bổ sung sheet/cột còn thiếu.
- Chưa có → `create_spreadsheet` với tiêu đề `config.spreadsheet_title`.
- Nếu tạo được bằng raw API: đặt `locale = en_US`, `timeZone = Asia/Ho_Chi_Minh` (xem "Lưu ý locale").

## Bước 2 — Tạo 3 sheet theo thứ tự
`ThongKe` (đổi tên từ "Sheet1" nếu có), `ChiTieu`, `Vi`.

## Bước 3 — Ghi tiêu đề + công thức

**ChiTieu!A1:Q1**
```
ID | Ngày | Giờ | Danh mục | Mô tả | Số lượng | Đơn vị | Đơn giá | Thành tiền | Phương thức | Nơi mua | Mã hóa đơn | Loại phân bổ | Đã dùng | Bữa ăn liên quan | Nguồn | Ghi chú
```
(3 cột `Loại phân bổ`, `Đã dùng`, `Bữa ăn liên quan` không dùng nữa nhưng vẫn giữ để cột khớp công thức.)

**ChiTieu!T1** — công thức `Tháng` ở mục 1 của schema.md.

**Vi** — tiêu đề, 5 ví, công thức theo mục 2 của schema.md. Hỏi người dùng số dư đầu từng ví.

**ThongKe** — ghi đúng các ô ở mục 3 của schema.md; `B4` = `config.monthly_budget`.

Ghi bằng kiểu USER_ENTERED để công thức được tính.

## Bước 4 — Định dạng (tùy chọn, nếu MCP có `batch_update` raw request)
- Cố định hàng 1 ở `ChiTieu` (`updateSheetProperties` → `gridProperties.frozenRowCount = 1`); in đậm hàng tiêu đề.
- Định dạng số `#,##0` cho: `ChiTieu!H:I`, `Vi!B4:F9`, `Vi!C13:C`, `ThongKe!B4`, `ThongKe!B6:B9`, `ThongKe!E5:E17`, `ThongKe!G5:I17`.
- Định dạng ngày `yyyy-mm-dd` cho `ChiTieu!B:B`, `Vi!A13:A`.
- Data validation dạng danh sách (`ONE_OF_LIST`, không strict):
  - `ChiTieu!D2:D` — 12 danh mục trong schema.md
  - `ChiTieu!J2:J`, `Vi!B13:B` — Tiền mặt, Chuyển khoản, Thẻ, Ví điện tử, VTS MoMo (ghi nợ)

Không có tool định dạng → bỏ qua, báo người dùng có thể tự định dạng sau; dữ liệu và công thức vẫn chạy đúng.

## Bước 5 — Lưu config & kiểm tra
1. Ghi `spreadsheet_id`, `spreadsheet_url` vào `.claude/skills/_shared/config.json`.
2. Đọc lại `ThongKe!A1:J17` — công thức phải ra số (0) hoặc trống, **không** có `#ERROR!` / `#NAME?` / `#REF!`.
3. Báo người dùng: link sheet + nhắc chia sẻ quyền Editor cho email service account (nếu MCP dùng service account).

## Lưu ý locale
Spreadsheet locale Việt Nam (`vi_VN`) dùng dấu `;` ngăn cách tham số công thức. Nếu sau khi ghi thấy `#ERROR!` (lỗi phân tích công thức):
- Cách 1 (khuyên dùng): đổi locale sang `en_US` (File → Settings, hoặc `updateSpreadsheetProperties`) rồi ghi lại công thức.
- Cách 2: giữ locale, thay dấu `,` **ngăn cách tham số hàm** thành `;`. Không đổi dấu `,` nằm trong chuỗi (vd câu QUERY `"select T, sum(I) ..."`), và dấu `;` trong mảng `{"Tháng";...}` giữ nguyên (đó là ngăn cách hàng).

## Sửa sheet đã có
Khi người dùng báo lỗi thống kê: đọc hàng tiêu đề của cả 3 sheet + các ô công thức, so với schema.md, chỉ ghi lại phần lệch. Không đụng vào dữ liệu người dùng.
