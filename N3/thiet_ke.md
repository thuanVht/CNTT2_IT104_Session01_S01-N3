# Thiết kế bảng lịch tập N3

## Mục đích

Trình bày lịch tập cầu lông để thành viên dễ xem ngày tập, giờ tập, sân tập và người phụ trách.

## Bố cục

Bảng có bốn cột theo thứ tự:

1. Buổi
2. Giờ
3. Sân
4. Người phụ trách

Bảng gồm ba phần:

- Phần đầu bảng (`<thead>`): một hàng tiêu đề cột.
- Phần thân bảng (`<tbody>`): ba hàng lịch tập.
- Phần chân bảng (`<tfoot>`): một hàng ghi chú.

## Quy tắc gộp ô

- `rowspan="2"`: ô Sân số 2 dùng chung cho hai buổi Thứ Ba và Thứ Năm.
- `colspan="4"`: ô “Nghỉ tập khi nhà thi đấu có giải.” chiếm toàn bộ bốn cột.

## Kiểm tra số cột

- Hàng Thứ Ba: 4 cột, trong đó ô Sân số 2 bắt đầu tại hàng này.
- Hàng Thứ Năm: 3 ô được viết trực tiếp và 1 cột được chiếm bởi ô Sân số 2 kéo dài từ hàng trên, tổng cộng 4 cột.
- Hàng Thứ Bảy: 4 cột.
- Hàng ghi chú: 1 ô trải rộng 4 cột.

Không sử dụng CSS hoặc JavaScript; trang hiển thị theo kiểu mặc định của trình duyệt.
