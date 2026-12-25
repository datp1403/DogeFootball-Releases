# Lịch sử thay đổi (Changelog)

Tất cả các thay đổi hướng tới người dùng của **DogeFootball (Android TV)** được ghi nhận tại đây.

> **Lưu ý:** Toàn bộ các bản APK cũ trước `v1.5` (`v1.0`–`v1.4`) chưa có cơ chế ghép nối thiết bị đã bị gỡ bỏ khỏi GitHub Releases và không còn được phép cài đặt. Các mục dưới đây được lưu lại để tham khảo lịch sử phát triển.

---

### [`v1.6`](https://github.com/datp1403/DogeFootball-Releases/releases/tag/v1.6) — 2026-12-25

Android TV ARM32 · `versionCode 31`

- **Popup thông báo từ Admin:** Hiển thị thông báo native ngay trên TV khi mở ứng dụng, hỗ trợ phân loại mức độ (**Thông tin / Bảo trì / Quan trọng**), chế độ hiện **1 lần** hoặc **mỗi lần mở app**, gửi đồng loạt toàn bộ TV hoặc chọn từng thiết bị cụ thể, có hạn tự động ẩn và hỗ trợ cuộn D-pad với nội dung dài.
- **Cập nhật khung thông tin trong Cài đặt:** Hiển thị trực tiếp **Thông báo gần nhất từ Admin** (kèm nhãn mức độ và thời điểm cập nhật) ở phía trên và **Thông tin liên hệ Admin** (`Telegram: @skibidigodz`) ở phía dưới.
- **Hiển thị ID thiết bị khi hết hạn / thu hồi:** Popup **Giấy phép hết hạn** và **Thiết bị đã bị thu hồi** nay hiển thị đầy đủ **ID thiết bị** rõ nét để người dùng gửi cho Admin gia hạn hoặc kích hoạt lại nhanh chóng.
- **Kiểm tra cập nhật nhanh hơn:** Giảm chu kỳ kiểm tra bản cập nhật mới từ `24 giờ` xuống còn **`4 giờ`** (vẫn chỉ kiểm tra khi mở app, không polling nền, không tự tải ngầm).

### [`v1.5`](https://github.com/datp1403/DogeFootball-Releases/releases/tag/v1.5) — 2026-12-23

Android TV ARM32 · `versionCode 30`

- **Kích hoạt bảo mật theo từng thiết bị TV:** Định danh thiết bị bằng Android Keystore ECDSA P-256, cấp mã ghép nối `DF-XXXXXX` (hạn 24 giờ), xác minh chữ ký số phía máy chủ, thu hồi/gia hạn từ xa và hỗ trợ chạy offline tối đa **6 giờ**.
- **Cập nhật APK an toàn trong ứng dụng:** Tự kiểm tra bản mới mỗi 24 giờ (không tự tải ngầm), tải streaming trực tiếp qua HTTPS khi người dùng xác nhận, xác minh dung lượng, `SHA-256`, `ABI`, `versionCode` và chứng chỉ ký trước khi mở trình cài đặt chuẩn (`FileProvider` trên Android 7+, `PackageInstaller Session` trên Android 6).
- **Quản trị phát hành trên Cloudflare Admin:** Bổ sung tab **Bản phát hành** hỗ trợ kiểm tra metadata từ GitHub Releases (kèm cơ chế fallback web khi `api.github.com` giới hạn tốc độ), công bố/tạm ngừng bản cập nhật và nhật ký quản trị tiếng Việt.
- **Tối ưu bộ nhớ & vòng đời:** Xác nhận không rò rỉ bộ nhớ trên Home, Chi tiết, Player và dialog kích hoạt/cập nhật; toàn bộ dữ liệu và giấy phép được giữ nguyên khi nâng cấp cùng khóa ký.
- **Chính sách phát hành:** Gỡ bỏ toàn bộ các bản APK cũ trước `v1.5` chưa có cơ chế ghép nối thiết bị.

### `v1.4` — 2026-12-21 *(Đã ngừng phân phối APK)*

Android TV ARM32 · `versionCode 29`

- **Mở/thoát màn Chi tiết tức thì (`DetailOverlayHost`):** Giữ nguyên `RenderNode` của Home khi mở màn Chi tiết đồng thời bỏ qua các lượt vẽ ẩn của Home, loại bỏ overdraw ẩn và giảm mạnh độ trễ khi nhấn Back trên Sony BRAVIA 4K UR3 (`uiMax 7.58 → 1.23 ms`, `drwMax 6.89 → 0.63 ms`, `P95 26 → 19 ms`, `P99 29 → 19 ms`).
- **Làm mới lịch thi đấu khi đang xem LIVE:** Trình phát native Media3 tiếp tục cập nhật lịch định kỳ mỗi `5 phút` (giãn `2,5×` so với chu kỳ thường `2 phút`) trên lane mạng metadata cô lập, tự hủy khi thoát và đồng bộ dữ liệu mới ngay về Home (kiểm chứng phát HLS liên tục `675 giây` không khựng đệm).
- **Thanh `TopNavBar` kính mờ mờ dần & tối ưu độ mượt:** Thay nền đen cứng và đường kẻ đáy bằng hiệu ứng kính mờ mềm mại kèm `BackdropRefreshPolicy` giúp giảm `61%–75%` `uiP95` khi cuộn dọc và giảm jank hỗn hợp `16.87% → 12.92%`.
- **Nâng cấp độ sắc nét logo, banner launcher & icon:** Tạo bộ tài nguyên Lanczos-3 khớp đúng mật độ (`mdpi` → `xxxhdpi`), bật lọc mipmap/bilinear, banner TV chuẩn `320×180` (`xhdpi`), icon `144×144` (`xhdpi`) và banner màn Cài đặt `ARGB_8888` (`672×378`).
- **Sửa rò rỉ bộ nhớ & chuẩn hóa vòng đời:** Khắc phục lỗi giữ tham chiếu `FrameLayout.mMatchParentChildren` ở màn Chi tiết, siết dọn dẹp View/Drawable/Dialog/RecyclerPool, xác minh qua HPROF (`MainActivity: 1`), soak 45 phút trên Sony, `502/502` unit test và `21/21` instrumentation test trên API 23/36.

### `v1.3` — 2026-12-20 *(Đã ngừng phân phối APK)*

Android TV ARM32 · `versionCode 28`

- **Banner Hero tràn viền & chuyển cảnh đồng bộ:** Thiết kế lại Home với banner Hero full-bleed, thanh `TopNavBar` nổi an toàn (cuộn lên không cắt tiêu đề hàng hay thẻ đang focus), cụm nút Tìm kiếm/Tải lại/Cài đặt nền trắng trong suốt và hiệu ứng chuyển đồng bộ `300 ms` cho ảnh nền, chữ, nhãn trạng thái, CTA và logo đội.
- **Tỉ số trực tiếp & phút thi đấu:** Hiển thị tỉ số và hiệp/phút đấu trực tiếp từ cả hai nguồn native trên Home, thẻ Trực tiếp, dòng Lịch thi đấu, banner Hero và bảng tỉ số lớn cân đối trong Chi tiết trận đấu (giữ chu kỳ làm mới 2 phút).
- **Tùy chỉnh URL nguồn & làm gọn Cài đặt:** Bỏ tùy chọn HTTPS JSON Feed cũ, cho phép đổi URL HTTPS (và đặt lại mặc định 1 chạm) cho cả hai nguồn phát native.
- **Ẩn nhanh thanh điều khiển Player:** Nhấn phím **Lên (`DPAD_UP`)** khi đang xem LIVE để ẩn ngay thanh điều khiển Media3.
- **Mở rộng thẻ giải đấu sắc nét & sửa gán nhầm ảnh:** Siết quy tắc nhận diện giải để các giải phụ không bị gán nhầm ảnh Ligue 1/Bundesliga; bổ sung thẻ `960×540` khử răng cưa `ARGB_8888` cho **Coupe de France**, **Bundesliga 2**, **Thai League 1**, **Turkish Super League** và **Netherlands Eredivisie**.
- **Điều hướng mượt hơn:** Cải thiện cuộn dọc Home, tốc độ Back từ Chi tiết về Home, khôi phục tự xoay banner Hero sau khi thoát Player và sửa lỗi nhảy focus khi Back từ thẻ thứ 5 trở đi.

### `v1.2` — 2026-12-19 *(Đã ngừng phân phối APK)*

- **Giao diện TV & chuyển cảnh mượt hơn:** Loại bỏ vẽ alpha toàn màn hình khi chuyển tab và mở Chi tiết trận đấu, giảm mạnh tụt khung hình và bộ nhớ Graphics trên TV.
- **Mở Chi tiết trận đấu nhanh hơn:** Bỏ bước vẽ nền dự phòng thừa phía sau banner trận đã cache mà vẫn giữ nguyên độ sắc nét gốc.
- **Focus D-pad ổn định & cập nhật Home tại chỗ:** Khi làm mới lịch, các hàng trên Home cập nhật tại chỗ thay vì dựng lại cả màn — giữ nguyên focus trên thẻ/Hero, giữ focus lựa chọn trong Cài đặt khi đổi nguồn và kẹp chặt phím Trái/Phải nhanh trong biên hàng.
- **Chất lượng & đối xứng Hero:** Giữ nguyên ảnh Hero `1760×504 ARGB_8888` dựng nền ngoài main thread, hiệu ứng mờ chéo `300 ms` và cuộn Trái/Phải đối xứng.
- **Bộ nhớ & độ ổn định:** Đã kiểm chứng soak 20 phút thực tế trên Sony BRAVIA 4K UR3 và bộ hồi quy API 23 (`15/15`) / API 36 (`15/15`).

### `v1.1` — 2026-12-17 *(Đã ngừng phân phối APK)*

- Nhấn giữ Trái/Phải trên thanh trên để di chuyển giữa các nút; focus dừng gọn ở Trang chủ hoặc Cài đặt (kể cả khi ẩn nút Tải lại) và nhấn Xuống để vào trang.
- Home xoay tối đa 8 đề xuất mỗi `6,5 giây`, ưu tiên trận hôm nay và ngày mai theo giờ Việt Nam; khi quay về Home tiếp tục từ đúng vị trí đang xem.
- Gà Vàng 24h có thể hiển thị nhãn **LIVE** từ `20 phút` trước giờ bóng lăn (bỏ qua trận hoãn/kết thúc; nhãn này không đảm bảo chắc chắn đã có luồng phát).
- Cải thiện nhận diện biến thể tên giải đấu để gán artwork và xếp hạng chính xác hơn.

### `v1.0` — 2026-12-17 *(Đã ngừng phân phối APK)*

Android TV ARM32 · `versionCode 25`

- **Bản phát hành chính thức đầu tiên:** Phát hành công khai bản ARM32 Android TV (`versionCode 25`).
- **100% Native:** Loại bỏ hoàn toàn WebView và cài đặt web cũ; tối giản Cài đặt còn nguồn native và chất lượng Media3.
- **Tinh chỉnh UI & D-pad:** Cải thiện quyền sở hữu focus giữa các tab, căn lề Chi tiết trận đấu, sửa nút Back từ thẻ giải đấu ở Home (quay về Home thay vì nhảy sang tab Giải đấu) và cân đối ảnh sân bóng mặc định.
- **Tối ưu bộ nhớ & phát video:** Giảm áp lực bitmap/decoder trên TV Android 6.0 RAM thấp, áp giới hạn cache ảnh và tăng độ bền TLS/mạng LAN.
