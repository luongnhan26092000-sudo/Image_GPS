# Tra cứu ảnh vệ tinh theo tọa độ

## Cách sử dụng
1. Đưa `index.html` lên GitHub repository.
2. Bật **Settings → Pages → Deploy from a branch → main / root**.
3. Mở đường dẫn GitHub Pages được cấp. File Excel hiện tại đã được nhúng sẵn vào trang.
4. Muốn dùng file Excel khác, bấm **Nạp file Excel**.

## Cấu trúc Excel
Trang đọc sheet đầu tiên, cần cột `Tọa độ` theo định dạng `vĩ độ, kinh độ` (ví dụ `10.792004, 106.555906`). Các cột `DATE`, `LICENSE`, `SHIP ADDRESS`, `Khu vực`, `Route` được hiển thị nếu có.

## Lưu ý
- Trang mở ảnh vệ tinh qua Google Maps Embed/Maps URL; cần có kết nối Internet. Google có thể thay đổi chính sách nhúng hoặc yêu cầu cấu hình API tùy môi trường.
- Nút “Xem tất cả” mở tuyến đường qua các điểm đầu tiên (tối đa 10 điểm) trên Google Maps; không phải ảnh ghép toàn bộ điểm.
- Trang chạy phía trình duyệt, không tải file Excel lên máy chủ.
