# Lịch sử thay đổi (Changelog)

Tất cả các thay đổi hướng tới người dùng của **DogeFootball (Android TV)** được ghi nhận tại đây.

> **Lưu ý:** Toàn bộ các bản APK cũ trước `v1.5` (`v1.0`–`v1.4`) chưa có cơ chế ghép nối thiết bị đã bị gỡ bỏ khỏi GitHub Releases và không còn được phép cài đặt.

---

## [`v1.5`](https://github.com/datp1403/DogeFootball-Releases/releases/tag/v1.5) — 2026-12-23

Android TV ARM32 · `versionCode 30`

- **Kích hoạt bảo mật theo từng thiết bị TV:** Định danh thiết bị bằng Android Keystore ECDSA P-256, cấp mã ghép nối `DF-XXXXXX` (hạn 24 giờ), xác minh chữ ký số phía máy chủ, thu hồi/gia hạn từ xa và hỗ trợ chạy offline tối đa **6 giờ**.
- **Cập nhật APK an toàn trong ứng dụng:** Tự kiểm tra bản mới mỗi 24 giờ (không tự tải ngầm), tải streaming trực tiếp qua HTTPS khi người dùng xác nhận, xác minh dung lượng, `SHA-256`, `ABI`, `versionCode` và chứng chỉ ký trước khi mở trình cài đặt chuẩn (`FileProvider` trên Android 7+, `PackageInstaller Session` trên Android 6).
- **Quản trị phát hành trên Cloudflare Admin:** Bổ sung tab **Bản phát hành** hỗ trợ kiểm tra metadata từ GitHub Releases (kèm cơ chế fallback web khi `api.github.com` giới hạn tốc độ), công bố/tạm ngừng bản cập nhật và nhật ký quản trị tiếng Việt.
- **Tối ưu bộ nhớ & vòng đời:** Xác nhận không rò rỉ bộ nhớ trên Home, Chi tiết, Player và dialog kích hoạt/cập nhật; toàn bộ các dữ liệu và giấy phép được giữ nguyên khi nâng cấp cùng khóa ký.
- **Chính sách phát hành:** Gỡ bỏ toàn bộ các bản APK cũ trước `v1.5` chưa có cơ chế ghép nối thiết bị.
