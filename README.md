# WebGIS hệ thống thủy lợi Bắc Hưng Hải

Trang bản đồ tương tác dạng tĩnh (HTML + JavaScript, thư viện Leaflet kèm sẵn), không cần máy chủ hay cơ sở dữ liệu.

## Nội dung thư mục
- `index.html` – trang bản đồ
- `leaflet.js`, `leaflet.css` – thư viện bản đồ (kèm sẵn, không tải từ mạng)
- `data/data.js` – dữ liệu sông, kênh, cống, trạm bơm, địa giới, giao thông, hướng tiêu
- `img/sdd2025.png` – sử dụng đất năm 2025 (Google Dynamic World V1, 10 m)
- `img/sat2016.jpg` – ảnh Sentinel-2 cloudless 2016 (EOX, CC BY 4.0), dùng khi không có mạng
- `.nojekyll` – để GitHub Pages phát hành nguyên trạng thư mục

## Xem trên máy
Mở trực tiếp `index.html` bằng trình duyệt. Nền "Ảnh vệ tinh (Esri)" và "Bản đồ đường phố" cần kết nối mạng; các nền còn lại chạy ngoại tuyến.

## Đưa lên GitHub Pages
1. Tạo một repository mới trên GitHub (chế độ Public), ví dụ `webgis-bac-hung-hai`.
2. Chọn **Add file → Upload files**, kéo toàn bộ nội dung thư mục này (kể cả `data`, `img` và `.nojekyll`) vào, bấm **Commit changes**.
3. Vào **Settings → Pages**, mục **Build and deployment** chọn *Deploy from a branch*, nhánh `main`, thư mục `/ (root)`, bấm **Save**.
4. Sau 1–2 phút trang có địa chỉ `https://<tên-tài-khoản>.github.io/webgis-bac-hung-hai/`.

## Tham số địa chỉ
- `?nen=duong` (mặc định) | `esri` | `s2` | `sdd` | `sang` | `osm` – chọn bản đồ nền khi mở trang
- `?gon=1` – mở trang với bảng lớp bản đồ đã ẩn

Người biên tập: TS. Đặng Đình Khá - Trường Đại học Khoa học Tự nhiên
