# Hướng dẫn cài đặt & kích hoạt DogeFootball (Android TV)

Hướng dẫn này giúp bạn cài đặt **DogeFootball** (`vn.dogefootball.tv`) phiên bản chính thức **`v1.6`** lên Android TV hoặc Google TV.

> **Lưu ý:** Toàn bộ các bản APK cũ trước `v1.5` chưa có cơ chế ghép nối thiết bị đã bị gỡ bỏ. Vui lòng chỉ cài bản chính thức mới nhất từ [GitHub Releases](https://github.com/datp1403/DogeFootball-Releases/releases).

---

## Yêu cầu thiết bị

- **Thiết bị:** Android TV / Google TV / Android TV Box
- **Hệ điều hành:** Android **6.0 (API 23)** trở lên
- **Kiến trúc CPU:** ARM32 (`armeabi-v7a`) hoặc ARM64 có tương thích 32-bit
- **Bộ nhớ trống:** Khuyến nghị tối thiểu **150–200 MB**

---

## Cách 1: Cài đặt qua USB (dễ nhất)

1. Tải tệp **`DogeFootball-v1.6-arm32-release.apk`** từ [GitHub Releases](https://github.com/datp1403/DogeFootball-Releases/releases).
2. *(Khuyến nghị)* Kiểm tra mã SHA-256 khớp với [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt):
   ```powershell
   # Windows PowerShell
   Get-FileHash .\DogeFootball-v1.6-arm32-release.apk -Algorithm SHA256
   ```
   ```bash
   # macOS / Linux
   sha256sum -c checksums/SHA256SUMS.txt
   ```
   Giá trị chuẩn: `7a00f9cc25042baee1084597434ef6937c400e240a489267d8a762d3d582dd31`
3. Chép tệp `.apk` vào USB (FAT32/exFAT) và cắm vào Android TV.
4. Mở trình quản lý tệp trên TV (*FX File Explorer*, *X-plore*, ...), chọn tệp APK.
5. Nếu Android TV yêu cầu quyền cài ứng dụng không rõ nguồn, bật quyền cho trình quản lý tệp rồi nhấn **Cài đặt**.
6. Mở **DogeFootball** từ danh sách ứng dụng trên TV.

---

## Cách 2: Cài đặt qua ADB (dành cho người dùng nâng cao)

```bash
adb connect <IP_CUA_TV>:5555
adb install -r DogeFootball-v1.6-arm32-release.apk
```

---

## Kích hoạt thiết bị lần đầu (bắt buộc từ `v1.5`)

1. Khi mở DogeFootball lần đầu, TV sẽ hiển thị một mã ghép nối dạng **`DF-XXXXXX`** (có hiệu lực **24 giờ**).
2. Gửi mã này cho Admin qua Telegram: **@skibidigodz**.
3. Sau khi Admin duyệt, nhấn **Kiểm tra trạng thái** trên TV để bắt đầu sử dụng.
4. Giấy phép được lưu an toàn trong Android Keystore của TV và hỗ trợ xem offline tối đa **6 giờ**.

---

## Cập nhật phiên bản mới

- Từ **`v1.6`**, ứng dụng tự kiểm tra bản phát hành mới mỗi **4 giờ** khi mở app.
- Khi có bản cập nhật, popup sẽ hiện thông tin phiên bản, dung lượng và nội dung thay đổi — **không bao giờ tự tải ngầm**.
- Nhấn **Cập nhật** để tải APK qua HTTPS, ứng dụng tự xác minh SHA-256 & chữ ký số rồi mở trình cài đặt chuẩn của Android.
- *(Trên Android TV 8.0+, lần đầu có thể cần bật quyền "Cài ứng dụng không rõ nguồn" cho DogeFootball trong Cài đặt TV.)*
- Cập nhật cùng khóa phát hành sẽ giữ nguyên toàn bộ cài đặt, đội yêu thích và giấy phép kích hoạt.

---

## Khắc phục sự cố thường gặp

- **"Ứng dụng chưa được cài đặt":** Kiểm tra bộ nhớ trống tối thiểu 200 MB, kiểm tra lại SHA-256 của tệp APK và đảm bảo TV chạy Android 6.0+.
- **Xung đột chữ ký:** Nếu trên TV đang cài bản thử nghiệm cũ khác chữ ký, hãy gỡ bản cũ trước rồi cài bản chính thức `v1.6`.
- **Không tải được lịch hoặc không kết nối được máy chủ kích hoạt:** Kiểm tra kết nối mạng và **ngày/giờ hệ thống** trên TV (sai năm/ngày sẽ gây lỗi chứng chỉ HTTPS).
