## P1. Đoán màu chữ trên bảng tin nhà sinh hoạt cộng đồng

- Mức: Phân tích (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: xếp chồng (Lesson 01); mã màu sai bị bỏ qua, kế thừa (Lesson 02); độ ưu tiên (Lesson 03)

**Bối cảnh.** Bảng tin của nhà sinh hoạt cộng đồng khu Ngõ Gạch do ba người lần lượt thêm CSS. Giờ không ai biết vì sao dòng cắt điện màu tím trong khi các dòng lưu ý khác màu nâu đỏ, và vì sao sửa màu tiêu đề trong tệp mà tiêu đề không đổi.

**Yêu cầu.** Đọc `bang-tin.html` và `css/style.css`, chưa mở trình duyệt:

1. Với 9 phần chữ ở bảng dưới, dự đoán màu chữ (mã HEX) và quy tắc thắng; ghi điểm độ ưu tiên bốn cột của quy tắc thắng.
2. Mở trang, đo bằng ngăn Computed và ngăn Styles; ghi màu đo được, đánh dấu dự đoán sai và giải thích chỗ sai.
3. Một khai báo trong tệp bị trình duyệt bỏ qua: chỉ ra dòng, lý do, và ngăn Styles hiện nó ra sao.
4. Ban quản lý muốn mọi dòng có lớp `note` cùng màu `#a1341b`, không dùng `!important`. Nêu cách sửa ít dòng nhất và giải thích vì sao đổi thứ tự các quy tắc không đủ.

Tệp phát: `P1.zip` (link sẽ gắn trên LMS).

**Đầu vào.** `bang-tin.html`, `css/style.css`.

**Đầu ra.** `tra_loi.md` gồm bảng (dòng 1 đã điền làm mẫu) và câu trả lời ý 3, 4.

| Phần chữ | Dự đoán màu | Quy tắc thắng, điểm (nội tuyến, id, lớp, thẻ) | Đo được | Đúng/Sai |
|---|---|---|---|---|
| 1. Liên kết "Lịch tuần này" | `#1d4e89` | `nav a`, (0, 0, 0, 2) | `rgb(29, 78, 137)` | Đúng |
| 2. Tên nhà sinh hoạt; 3. "Bảng tin tuần 50"; 4. "Thứ Ba..."; 5. "Thứ Năm..."; 6. "Chủ nhật cắt điện..."; 7. chữ "sơ đồ lối vào"; 8. "Liên hệ trực ban..."; 9. phần chữ còn lại của đoạn có "sơ đồ lối vào" | ... | ... | ... | ... |
