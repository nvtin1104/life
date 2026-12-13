# Schema Google Sheet — "Chi tiêu"

Một spreadsheet, 3 sheet chính. Tên sheet **không dấu** để tránh lỗi khi viết range A1.

| Sheet | Vai trò | Ai ghi |
|---|---|---|
| `ThongKe` | Tổng quan + thống kê theo danh mục và theo tháng (công thức) | Chỉ tạo 1 lần lúc setup |
| `ChiTieu` | Mỗi dòng = 1 khoản chi (hoặc 1 dòng hàng trong hóa đơn) | Skill `ghi-chi-tieu` |
| `Vi` | Số dư từng ví + sổ nạp / rút | Skill `ghi-chi-tieu` (chỉ sổ nạp / rút) |

Cấu hình (spreadsheet_id, tên sheet, ngân sách...) nằm ở `.claude/skills/_shared/config.json`.

---

## 1. Sheet `ChiTieu`

Claude **chỉ ghi cột A → Q**. Cột R, S, T là ARRAYFORMULA ở hàng tiêu đề — **không bao giờ ghi đè**, nếu không sẽ lỗi `#REF!`.

| Cột | Tiêu đề | Kiểu | Ghi chú |
|---|---|---|---|
| A | ID | text | `CT-YYMMDD-NN` (vd `CT-261114-03`) |
| B | Ngày | date | `yyyy-mm-dd` |
| C | Giờ | text | `HH:mm`, để trống nếu không rõ |
| D | Danh mục | enum | xem danh sách bên dưới |
| E | Mô tả | text | tên món / tên hàng / nội dung chuyển khoản |
| F | Số lượng | number | mặc định 1 |
| G | Đơn vị | text | `kg`, `g`, `lít`, `hộp`, `bó`, `quả`, `phần`, `lần`... |
| H | Đơn giá | number | = I / F (làm tròn đồng) |
| I | Thành tiền | number | số tiền **thực trả** của dòng (đã trừ giảm giá) |
| J | Phương thức | enum | `Tiền mặt` / `Chuyển khoản` / `Thẻ` / `Ví điện tử` / `VTS MoMo (ghi nợ)` — trùng tên ví ở sheet `Vi` |
| K | Nơi mua | text | cửa hàng, quán, app |
| L | Mã hóa đơn | text | `HD-YYMMDD-NN` — gom các dòng cùng 1 hóa đơn; trống nếu chỉ 1 dòng |
| M | Loại phân bổ | — | **không dùng nữa**, để trống |
| N | Đã dùng | — | **không dùng nữa**, để trống |
| O | Bữa ăn liên quan | — | **không dùng nữa**, để trống |
| P | Nguồn | text | `text` / `ảnh: <đường dẫn>` / `sao kê` / `đối soát` |
| Q | Ghi chú | text | |
| R | Còn lại | formula | cũ, giữ nguyên |
| S | Giá trị còn lại | formula | cũ, giữ nguyên |
| T | Tháng | **formula** | `={"Tháng";ARRAYFORMULA(IF(B2:B="",,TEXT(B2:B,"yyyy-mm")))}` |

Cột M, N, O, R, S còn lại từ thời quản lý bữa ăn. Giữ nguyên cột và dữ liệu cũ (xóa cột sẽ làm lệch công thức), không điền cho dòng mới.

### Danh mục (cột D)

| Danh mục | Dùng cho |
|---|---|
| `Ăn uống` | ăn ngoài, đồ uống, đặt đồ ăn, đồ ăn chín mua về |
| `Đi chợ` | thực phẩm/nguyên liệu nấu ăn, gia vị, đồ khô |
| `Di chuyển` | xăng, gửi xe, Grab/Be, vé xe, sửa xe |
| `Nhà ở` | tiền nhà, sửa chữa, đồ gia dụng lớn |
| `Hóa đơn` | điện, nước, internet, điện thoại, phí dịch vụ, trả nợ |
| `Mua sắm` | quần áo, đồ dùng cá nhân, đồ điện tử |
| `Sức khỏe` | thuốc, khám bệnh, gym, thực phẩm chức năng |
| `Giải trí` | phim, du lịch, game, subscription giải trí |
| `Học tập` | sách, khóa học, tài liệu |
| `Gia đình & Quà` | gửi gia đình, quà tặng, hiếu hỉ |
| `Công việc` | công cụ, subscription phục vụ công việc |
| `Khác` | không thuộc nhóm nào |

---

## 2. Sheet `Vi`

| Vùng | Nội dung |
|---|---|
| `A3:F3` | `Ví`, `Số dư đầu`, `Tổng chi (ChiTieu)`, `Nạp / Thu vào`, `Rút / Chuyển ra`, `Số dư hiện tại` |
| `A4:F8` | 5 ví: `Tiền mặt`, `Chuyển khoản`, `Thẻ`, `Ví điện tử`, `VTS MoMo (ghi nợ)` |
| `A9:F9` | Tổng |
| `A11` | tiêu đề sổ nạp / rút |
| `A12:D12` | `Ngày`, `Ví`, `Số tiền`, `Ghi chú` |
| `A13:D` | dữ liệu sổ: số dương = tiền vào ví, số âm = tiền ra; chuyển giữa 2 ví thì ghi 2 dòng |

Công thức dòng ví (dòng 4, các dòng sau tương tự):
- `C4`: `=SUMIFS(ChiTieu!$I:$I,ChiTieu!$J:$J,$A4)`
- `D4`: `=SUMIFS($C$13:$C,$B$13:$B,$A4,$C$13:$C,">0")`
- `E4`: `=-SUMIFS($C$13:$C,$B$13:$B,$A4,$C$13:$C,"<0")`
- `F4`: `=B4-C4+D4-E4`

Khoản chi chỉ ghi ở `ChiTieu` (không ghi lại vào sổ nạp / rút, tránh trừ hai lần).

---

## 3. Sheet `ThongKe`

Toàn bộ là công thức, trừ ô ngân sách `B4`.

### Khối A:B — Tổng quan

| Ô | Nhãn (cột A) | Công thức (cột B) |
|---|---|---|
| A1 | `THỐNG KÊ CHI TIÊU` | |
| A3 | `TỔNG QUAN` | |
| 4 | Ngân sách tháng | *(số, lấy từ config `monthly_budget`)* |
| 5 | Tháng hiện tại | `=TEXT(TODAY(),"yyyy-mm")` |
| 6 | Đã chi tháng này | `=SUMIFS(ChiTieu!I:I,ChiTieu!T:T,B5)` |
| 7 | Còn lại ngân sách | `=IF(B4>0,B4-B6,"")` |
| 8 | Chi ăn uống + đi chợ tháng này | `=SUMIFS(ChiTieu!I:I,ChiTieu!T:T,B5,ChiTieu!D:D,"Ăn uống")+SUMIFS(ChiTieu!I:I,ChiTieu!T:T,B5,ChiTieu!D:D,"Đi chợ")` |
| 9 | Tổng chi tiêu (toàn bộ) | `=SUM(ChiTieu!I2:I)` |
| 10 | Số giao dịch tháng này | `=COUNTIFS(ChiTieu!T:T,B5)` |
| 11 | Tháng trước | `=TEXT(EDATE(DATEVALUE(B5&"-01"),-1),"yyyy-mm")` |

### Khối D:J — Chi tiêu theo danh mục
- `D3`: `CHI TIÊU THEO DANH MỤC`
- `D4:J4`: `Danh mục`, `Tháng này`, `% tháng này`, `Tháng trước`, `Chênh lệch`, `Toàn bộ`, `Số GD tháng này`
- `D5:D16`: 12 danh mục ở mục 1; dòng 17 là `Tổng`
- Dòng 5 (các dòng sau tương tự):
  - `E5`: `=SUMIFS(ChiTieu!$I:$I,ChiTieu!$T:$T,$B$5,ChiTieu!$D:$D,$D5)`
  - `F5`: `=IFERROR(E5/$E$17,0)`
  - `G5`: `=SUMIFS(ChiTieu!$I:$I,ChiTieu!$T:$T,$B$11,ChiTieu!$D:$D,$D5)`
  - `H5`: `=E5-G5`
  - `I5`: `=SUMIFS(ChiTieu!$I:$I,ChiTieu!$D:$D,$D5)`
  - `J5`: `=COUNTIFS(ChiTieu!$T:$T,$B$5,ChiTieu!$D:$D,$D5)`

### Khối theo tháng
- `D57`: `CHI TIÊU THEO THÁNG`; `D58`:
  ```
  =IFERROR(QUERY(ChiTieu!A1:T,"select T, sum(I), count(A) where T is not null group by T order by T desc label T 'Tháng', sum(I) 'Tổng chi', count(A) 'Số dòng'",1),"Chưa có dữ liệu")
  ```
- `O57`: `DANH MỤC × THÁNG`; `O58`:
  ```
  =IFERROR(QUERY(ChiTieu!A1:T,"select T, sum(I) where T is not null group by T pivot D order by T desc",1),"Chưa có dữ liệu")
  ```
