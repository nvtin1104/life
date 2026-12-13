---
name: ghi-chi-tieu
description: Ghi chi tiêu hằng ngày vào Google Sheet (sheet ChiTieu) từ tin nhắn text, ảnh hóa đơn/bill siêu thị, ảnh chụp màn hình chuyển khoản ngân hàng hoặc ví MoMo/ZaloPay. Tự phân danh mục, tách từng dòng hàng trong hóa đơn, ghi nạp/rút giữa các ví vào sheet Vi. Dùng khi người dùng nói "ghi chi tiêu", "vừa mua", "hết 50k", "đi chợ", "đổ xăng", "trả tiền nhà", "rút tiền", "nhận lương", gửi ảnh hóa đơn/bill, hoặc liệt kê các khoản đã tiêu trong ngày; cũng dùng để sửa/xóa một khoản đã ghi.
---

# Ghi chi tiêu theo ngày

Đọc trước: `.claude/skills/_shared/conventions.md` và `.claude/skills/_shared/schema.md` (mục 1 và 2).

Không quản lý bữa ăn: không tạo dòng bữa ăn, không ước lượng dinh dưỡng, không phân bổ nguyên liệu.

## Quy trình

### 1. Thu thập
Xác định nguồn:
- **Text** — có thể nhiều khoản trong 1 tin: "sáng phở 45k, đổ xăng 60k, tối đi chợ 230k". Tách từng khoản.
- **Ảnh** (hóa đơn, bill, chuyển khoản, sao kê) — làm theo `references/doc-anh-chi-tieu.md`.

Với mỗi khoản cần: ngày, số tiền, mô tả. Còn lại suy luận được thì tự điền (danh mục theo bảng trong schema.md, phương thức mặc định `config.default_payment_method`).

### 2. Điền cột
- Thực phẩm sống, rau củ, thịt cá, gạo, gia vị mua trữ → `Đi chợ`. Ăn ở quán, đồ ăn chín, cà phê, trà sữa → `Ăn uống`.
- Hóa đơn nhiều mặt hàng: `Số lượng` + `Đơn vị` theo đơn vị đo thật, `Đơn giá = Thành tiền / Số lượng`.
- Khoản lẻ: `Số lượng = 1`, `Đơn vị = phần` (đồ ăn) hoặc `lần`, `Đơn giá = Thành tiền`.
- Nhiều dòng từ cùng một hóa đơn → chung `Mã hóa đơn` `HD-YYMMDD-NN`.
- Cột `Loại phân bổ`, `Đã dùng`, `Bữa ăn liên quan` để trống.

### 3. Kiểm tra trùng & ghi
1. Đọc `ChiTieu!A:Q` của ngày đó → nếu có dòng trùng (cùng số tiền + nơi mua/mô tả) thì hỏi trước.
2. Xác nhận nếu dữ liệu đến từ ảnh hoặc chưa rõ (xem conventions mục 8) — hiển thị bảng xem trước:
   ```
   | ID | Ngày | Danh mục | Mô tả | SL | ĐV | Thành tiền |
   ```
3. Ghi vào `A{n}:Q{n}` theo quy trình ở conventions mục 3.

### 4. Nạp / rút / thu vào
Rút tiền mặt, nạp ví, nhận lương... không phải khoản chi → ghi vào sổ nạp / rút ở sheet `Vi` (từ dòng 13), số dương = tiền vào, số âm = tiền ra. Chuyển giữa 2 ví → 2 dòng.

### 5. Báo kết quả (ngắn gọn)
```
Đã ghi 3 khoản ngày 14/11 — tổng 335.000đ
• CT-261114-01 Ăn uống   Phở bò    45.000đ
• CT-261114-02 Di chuyển Đổ xăng   60.000đ
• HD-261114-01 Đi chợ    6 món    230.000đ
Hôm nay đã chi: 335.000đ · Tháng 11: 4.120.000đ / ngân sách 8.000.000đ
```
Số "hôm nay" và "tháng này" lấy bằng cách đọc lại `ChiTieu` (hoặc `ThongKe!B6`).

## Sửa / xóa
- "sửa khoản phở thành 50k" → tìm theo ngày + mô tả (hoặc ID), cập nhật `Thành tiền` và `Đơn giá`.
- Xóa: hỏi xác nhận, rồi xóa nội dung `A:Q` của dòng (hoặc xóa hẳn dòng nếu MCP hỗ trợ `deleteDimension`).

## Ví dụ nhanh
- "đi chợ 150k: 300g thịt ba chỉ 45k, 1kg cá basa 70k, rau 20k, 10 quả trứng 35k" → tổng các món 170k ≠ 150k → hỏi lại số nào đúng trước khi ghi.
- "tiền điện tháng 10 hết 520k chuyển khoản" → `Hóa đơn`, `Chuyển khoản`.
- "rút 500k tiền mặt" → sheet `Vi`: `Chuyển khoản` -500.000 và `Tiền mặt` +500.000.
