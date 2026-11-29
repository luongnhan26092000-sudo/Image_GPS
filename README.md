# Tra cứu bản đồ giao hàng theo tọa độ

- Bản đồ mặc định là bản đồ đường phố, gần giống giao diện bản đồ Google Maps mẫu.
- Lăn chuột để phóng to/thu nhỏ; kéo chuột trái để di chuyển.
- Có thể chuyển qua lại giữa Bản đồ đường phố và Ảnh vệ tinh ở nút lớp bản đồ góc trên bên phải bản đồ.
- Danh sách dùng chữ nhỏ hơn, tự xuống dòng; không còn thanh cuộn ngang.
- Có sẵn 36 tọa độ từ Excel ban đầu; có thể nạp file Excel mới có cột `Tọa độ` dạng `vĩ độ, kinh độ`.

## Đưa lên GitHub Pages
Upload `index.html` và `README.md` vào thư mục gốc của repository, sau đó bật Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

Bản đồ dùng Leaflet, OpenStreetMap và lớp ảnh vệ tinh Esri; cần Internet để tải thư viện và các ô bản đồ.
\n\n## Bản V3\nNền đường phố dùng CARTO Voyager, có nhãn đường và địa điểm; cuộn chuột để zoom và kéo bản đồ để di chuyển. Cần Internet để tải bản đồ. Nếu nền trống, thử Ctrl+F5 hoặc kiểm tra mạng có chặn basemaps.cartocdn.com không.\n