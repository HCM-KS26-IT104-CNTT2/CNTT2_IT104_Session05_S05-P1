# P1. Đoán màu chữ trên bảng tin nhà sinh hoạt cộng đồng

## Bảng (ý 1 và 2)

| Phần chữ | Dự đoán màu | Quy tắc thắng, điểm (nội tuyến, id, lớp, thẻ) | Đo được | Đúng/Sai |
|---|---|---|---|---|
| 1. Liên kết "Lịch tuần này" | `#1d4e89` | `nav a`, (0, 0, 0, 2) | `rgb(29, 78, 137)` | Đúng |
| 2. Tên nhà sinh hoạt | `#1d4e89` | `p`, (0, 0, 0, 1) | `rgb(29, 78, 137)` | Đúng |
| 3. "Bảng tin tuần 50" | `#7a3b00` | `h1, h2, a`, (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |
| 4. "Thứ Ba..." | `#2f5d34` | `section p`, (0, 0, 0, 2) | `rgb(47, 93, 52)` | Đúng |
| 5. "Thứ Năm..." | `#a1341b` | `.note`, (0, 0, 1, 0) | `rgb(161, 52, 27)` | Đúng |
| 6. "Chủ nhật cắt điện..." | `#6a1b9a` | `#cat-dien`, (0, 1, 0, 0) | `rgb(106, 27, 154)` | Đúng |
| 7. Chữ "sơ đồ lối vào" | `#7a3b00` | `h1, h2, a`, (0, 0, 0, 1) | `rgb(122, 59, 0)` | Đúng |
| 8. "Liên hệ trực ban..." | `#4a4a4a` | nội tuyến `style="color: #4a4a4a;"`, (1, 0, 0, 0) | `rgb(74, 74, 74)` | Đúng |
| 9. Phần chữ còn lại của đoạn có "sơ đồ lối vào" | `#2f5d34` | `section p`, (0, 0, 0, 2) | `rgb(47, 93, 52)` | Đúng |

Ghi chú các chỗ dễ đoán sai:

- **Dòng 3:** dễ nghĩ `h1 { color: #1f4e7; }` ở cuối tệp thắng vì đứng sau, nhưng khai báo đó bị bỏ qua (ý 3), nên `h1, h2, a` thắng.
- **Dòng 5:** dễ nghĩ `section p` thắng vì đoạn nằm trong `<section>`, nhưng `.note` (0, 0, 1, 0) lớn hơn (0, 0, 0, 2) vì cột lớp xét trước cột thẻ.
- **Dòng 7:** liên kết có quy tắc riêng `h1, h2, a` nên không lấy màu kế thừa từ đoạn văn.
- **Dòng 8:** đoạn có lớp `note` nhưng thuộc tính `style` nội tuyến thắng mọi bộ chọn trong tệp CSS.
- **Dòng 9:** chữ ngoài thẻ `a` trong cùng đoạn nhận `section p`.

## Ý 3: khai báo bị bỏ qua

- **Dòng:** dòng 33 của `css/style.css`, `color: #1f4e7;` trong quy tắc `h1`.
- **Lý do:** `#1f4e7` có 5 chữ số, trong khi mã HEX hợp lệ chỉ có 3, 4, 6 hoặc 8 chữ số. Trình duyệt bỏ khai báo này khi phân tích cú pháp nên nó không tham gia xếp chồng. Vì vậy quy tắc `h1` ở cuối tệp không đè được `h1, h2, a`, và sửa màu ở dòng 33 thì tiêu đề không đổi. Muốn đổi màu `h1` phải sửa dòng 24.
- **Ngăn Styles:** khai báo hiện bị gạch ngang, kèm biểu tượng cảnh báo vàng; di chuột vào thấy "Invalid property value". Ngăn Computed không dùng giá trị này.

## Ý 4: mọi dòng có lớp `note` cùng màu `#a1341b`, không dùng `!important`

**Cách sửa ít dòng nhất:**

1. Trong `bang-tin.html`, bỏ thuộc tính `style="color: #4a4a4a;"` ở thẻ `<p class="note">` của footer (cũng vi phạm quy ước không CSS nội tuyến).
2. Trong `css/style.css`, xóa quy tắc `#cat-dien { ... }` (dòng 17 đến 19).

Sau đó `.note` (0, 0, 1, 0) lớn hơn `p` (0, 0, 0, 1) và `section p` (0, 0, 0, 2), không còn gì đè được, nên cả ba dòng có lớp `note` ra `#a1341b`.

**Vì sao đổi thứ tự các quy tắc không đủ:**

Thứ tự chỉ phân xử khi các quy tắc bằng nhau về độ ưu tiên, còn ở đây thì không bằng nhau:

- `#cat-dien` (0, 1, 0, 0) lớn hơn `.note` (0, 0, 1, 0), vì cột id xét trước cột lớp. Dù đưa `.note` xuống cuối tệp, dòng Chủ nhật vẫn tím.
- Thuộc tính `style` nội tuyến (1, 0, 0, 0) thắng mọi bộ chọn trong tệp CSS, nên không thể thắng nó bằng thứ tự; chỉ có thể gỡ nó đi.