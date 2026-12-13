---
name: thong-ke-chi-tieu
description: Thống kê và phân tích chi tiêu từ Google Sheet (ThongKe, ChiTieu, Vi) — tổng quan, theo ngày/tuần/tháng, theo danh mục, so sánh tháng trước, ngân sách, số dư các ví. Dùng khi người dùng hỏi "check tiền", "tháng này tiêu bao nhiêu", "thống kê", "báo cáo tháng", "tổng kết tuần", "ăn uống hết bao nhiêu", "còn bao nhiêu ngân sách", "còn bao nhiêu tiền".
---

# Thống kê chi tiêu

Đọc trước: `.claude/skills/_shared/conventions.md`, `.claude/skills/_shared/schema.md`.
Skill này **chỉ đọc**, không ghi dữ liệu (trừ khi người dùng yêu cầu cập nhật ngân sách → sửa `ThongKe!B4` và `config.monthly_budget`).

## 1. Lấy dữ liệu
- Câu hỏi nhanh (tháng này đã chi bao nhiêu, còn bao nhiêu ngân sách) → đọc `ThongKe!A3:J17` là đủ.
- Số dư các ví → `Vi!A3:F9`.
- Phân tích sâu → đọc `ChiTieu!A1:T` rồi tự tính (lọc theo cột `Tháng` hoặc khoảng ngày).
- Khoảng thời gian mặc định: tháng hiện tại. "tuần này" = thứ 2 → hôm nay. "tháng trước", "quý", "năm 2026" theo nghĩa thông thường.

## 2. Các chỉ số
- Tổng chi, số giao dịch, TB/ngày (chia cho số ngày đã qua trong kỳ).
- Theo danh mục: số tiền, % tổng, chênh lệch so với kỳ trước (▲/▼ %).
- Top 5 khoản lớn nhất.
- Khoản cố định (tiền nhà, trả nợ) tách riêng khỏi chi thường ngày.
- Ngân sách: đã dùng %, dự báo cuối tháng = `khoản cố định + TB chi thường ngày × số ngày của tháng`; cảnh báo nếu dự báo vượt ngân sách.

## 3. Trình bày
Ngắn, bảng gọn, số định dạng `1.234.000đ`. Mẫu báo cáo tháng:
```
📊 Tháng 11/2026 (1–14/11)
Tổng chi: 4.120.000đ · 63 giao dịch · TB 294.000đ/ngày
Ngân sách 8.000.000đ → đã dùng 51% · dự báo cuối tháng 8.830.000đ ⚠ vượt 830.000đ

| Danh mục   | Số tiền    | %   | so T10 |
| Ăn uống    | 1.250.000  | 30% | ▲ 12%  |
| Đi chợ     |   890.000  | 22% | ▼ 5%   |
| Di chuyển  |   560.000  | 14% | =      |
...
```
Chỉ đưa 1–3 gợi ý cụ thể, dựa trên số liệu thật; không lên lớp.

## 4. Biểu đồ (khi người dùng muốn xem trực quan)
Dữ liệu đã tính sẵn ở sheet `ThongKe` (khối theo tháng / danh mục) — có thể gợi ý người dùng chèn chart trong Google Sheets từ các khối đó, hoặc dùng skill `dataviz` để vẽ biểu đồ trong chat từ số liệu vừa đọc.
