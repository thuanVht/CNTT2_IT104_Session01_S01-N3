# Trả lời bài N3 – Lịch tập câu lạc bộ cầu lông

## 1. Cấu trúc bảng

Bảng được chia thành ba phần:

- `<thead>`: chứa hàng tên cột gồm Buổi, Giờ, Sân và Người phụ trách.
- `<tbody>`: chứa ba buổi tập Thứ Ba, Thứ Năm và Thứ Bảy.
- `<tfoot>`: chứa hàng ghi chú ở cuối bảng.

## 2. Các ô được gộp

- Ô `Sân số 2` dùng `rowspan="2"` để kéo dài qua hai hàng Thứ Ba và Thứ Năm. Vì vậy, ở hàng Thứ Năm chỉ cần viết ba ô còn lại.
- Ô ghi chú dùng `colspan="4"` để trải rộng hết bốn cột.

## 3. Kết quả

Mỗi hàng của bảng chiếm đúng bốn cột. Bảng có đủ thông tin về buổi tập, giờ tập, sân tập và người phụ trách.
