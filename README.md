# Lab3D — Mô phỏng phản ứng đá vôi và HCl

## Chạy trong VS Code
1. Giải nén thư mục dự án (nếu tải ZIP) và mở thư mục bằng VS Code.
2. Cần có kết nối Internet vì Three.js được tải từ jsDelivr CDN.
3. Cài extension **Live Server** trong VS Code.
4. Nhấn chuột phải `index.html` → **Open with Live Server**.
5. Dùng Chrome/Edge/Opera mới; kéo chuột để xoay cốc, cuộn để zoom.

## Chức năng
- Cảnh 3D cốc thủy tinh, bàn thí nghiệm, chất lỏng và đá vôi.
- Điều chỉnh khối lượng CaCO3, nồng độ HCl, thể tích dung dịch, nhiệt độ và dạng đá.
- Bọt CO2 sinh từ bề mặt đá, nổi lên và tạo gợn khi chạm mặt thoáng.
- Khối đá co dần; bảng telemetry và đồ thị CO2.
- Chạy / tạm dừng / reset.

## Lưu ý khoa học
Đây là bản prototype trình diễn. Hằng số tốc độ và hệ số Arrhenius được chọn để minh họa xu hướng, không phải dữ liệu hiệu chuẩn thực nghiệm. pH được thể hiện bằng màu minh họa chứ chưa giải cân bằng hóa học đầy đủ.
