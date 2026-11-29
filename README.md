# iOS Control X — Android prototype

Dự án Android mẫu giao diện Control Center phong cách iOS tối.

## Build APK bằng GitHub Actions
1. Tải ZIP và giải nén.
2. Tải các file/thư mục bên trong lên repo `ios` bằng GitHub trên trình duyệt.
3. Mở tab **Actions** của repo.
4. Chọn workflow **Build iOS Control X APK** → **Run workflow**.
5. Khi chạy xong, mở lần chạy workflow và tải artifact `iOS-Control-X-debug-apk`.

## Chức năng
- Màn hình Control Center giả lập với các tile.
- Nút nổi X có thể kéo và mở panel.
- Yêu cầu quyền hiển thị trên ứng dụng khác để bật nút nổi.

Các tile Wi‑Fi/Bluetooth/Focus hiện là giao diện minh họa, chưa thay đổi cài đặt hệ thống Android. Đây là bản prototype, không thay thế bảng thông báo/Quick Settings gốc.
