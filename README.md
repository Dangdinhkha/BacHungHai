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

## Công cụ trên bản đồ
- Nút **◎ Định vị** (góc trên trái): hiện vị trí đang đứng (chấm xanh) và vòng sai số GPS, bản đồ tự bám theo khi di chuyển. Bấm lần nữa để về vị trí hiện tại hoặc tắt. Định vị chỉ hoạt động khi mở trang qua địa chỉ `https` (GitHub Pages) và đã cho phép trình duyệt truy cập vị trí; mở tệp trực tiếp trên máy thì không định vị được.
- Nút **📏 Đo khoảng cách**: chạm/bấm lần lượt các điểm trên bản đồ để đo; hiện tổng chiều dài và chiều dài cộng dồn tại từng điểm. Có nút lấy vị trí GPS hiện tại làm điểm đo, lùi 1 điểm, xóa, đóng.
- Trên màn hình điện thoại, bảng lớp và chú giải tự thu gọn khi mở trang.

## Tham số địa chỉ
- `?nen=duong` (mặc định) | `esri` | `s2` | `sdd` | `sang` | `osm` – chọn bản đồ nền khi mở trang
- `?gon=1` – mở trang với bảng lớp bản đồ đã ẩn

## WebGIS kết quả mô hình thủy lực
Thư mục `ketqua/` chứa trang WebGIS kết quả mô hình MIKE 11 – MIKE 21 FM – MIKE FLOOD (46 kịch bản tiêu, 5 kịch bản tưới): mở `ketqua/index.html`.
Cập nhật 23/12/2026: KB55, KB56 (cống Cầu Cất), KB45 (tưới), phân vùng tiêu 76 tiểu vùng, trạm bơm tiêu ra sông ngoài, nạo vét kênh và mặt cắt điển hình, ảnh thực địa.

Người biên tập: TS. Đặng Đình Khá - Trường Đại học Khoa học Tự nhiên
