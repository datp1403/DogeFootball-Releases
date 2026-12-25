<div align="center">

<br />

<img src="assets/logo/doge_logo.png" alt="Logo chính thức DogeFootball" width="320" />

<h1>DOGEFOOTBALL</h1>

<h3><strong>Bóng đá của bạn. Màn hình của bạn.</strong></h3>

<p>
  Ứng dụng xem bóng đá Android TV hoàn toàn native, tối ưu cho điều khiển remote D-pad.
</p>

<p>
  <a href="https://github.com/datp1403/DogeFootball-Releases/releases"><img src="https://img.shields.io/badge/N%E1%BB%81n%20t%E1%BA%A3ng-Android%20TV-16A34A?style=for-the-badge&logo=android&logoColor=white" alt="Android TV" /></a>
  <a href="#t%C6%B0%C6%A1ng-th%C3%ADch"><img src="https://img.shields.io/badge/Android-6.0%2B%20(API%2023)-1F2937?style=for-the-badge&logo=android&logoColor=22C55E" alt="Android 6.0+" /></a>
  <a href="#t%E1%BA%A3i-xu%E1%BB%91ng-dogefootball"><img src="https://img.shields.io/badge/ABI-ARM32%20%2F%20armeabi--v7a-15803D?style=for-the-badge" alt="ARM32 / armeabi-v7a" /></a>
  <a href="https://github.com/datp1403/DogeFootball-Releases/releases/tag/v1.6"><img src="https://img.shields.io/badge/B%E1%BA%A3n%20m%E1%BB%9Bi-v1.6-16A34A?style=for-the-badge" alt="Bản v1.6" /></a>
  <a href="https://github.com/datp1403/DogeFootball-Releases/releases"><img src="https://img.shields.io/github/v/release/datp1403/DogeFootball-Releases?style=for-the-badge&label=GitHub%20Releases&color=22C55E" alt="GitHub Releases" /></a>
</p>

<p>
  <a href="https://github.com/datp1403/DogeFootball-Releases/releases/download/v1.6/DogeFootball-v1.6-arm32-release.apk"><img src="https://img.shields.io/badge/%E2%AC%87%20T%E1%BA%A2I%20APK-v1.6%20(ARM32)-22C55E?style=for-the-badge" alt="Tải DogeFootball APK" /></a>
  &nbsp;
  <a href="#h%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-c%C3%A0i-%C4%91%E1%BA%B7t--k%C3%ADch-ho%E1%BA%A1t"><img src="https://img.shields.io/badge/%F0%9F%93%96%20H%C6%AF%E1%BB%9ANG%20D%E1%BA%AAN-C%C3%A0i%20%26%20Gh%C3%A9p%20n%E1%BB%91i-1F2937?style=for-the-badge" alt="Hướng dẫn cài đặt" /></a>
  &nbsp;
  <a href="#%E1%BA%A3nh-ch%E1%BB%A5p-m%C3%A0n-h%C3%ACnh"><img src="https://img.shields.io/badge/%F0%9F%96%BC%20%E1%BA%A2NH%20CH%E1%BB%A4P-7%20M%C3%A0n%20h%C3%ACnh-1F2937?style=for-the-badge" alt="Ảnh chụp màn hình" /></a>
</p>
</div>

## Tổng quan

**DogeFootball** là ứng dụng Android TV nhẹ, **100% native** (Kotlin + Android Views + AndroidX Media3 ExoPlayer), thiết kế riêng cho **remote D-pad** ở màn hình **1080p** phòng khách. Ứng dụng vận hành mượt ngay cả trên các dòng TV **Android 6.0 (API 23)** ARM32 cấu hình hạn chế nhờ loại bỏ hoàn toàn WebView.

> [!IMPORTANT]
> **Chính sách phiên bản & ghép nối thiết bị:** Từ phiên bản **`v1.5`**, DogeFootball **bắt buộc ghép nối và kích hoạt theo từng thiết bị TV**. Toàn bộ các bản APK cũ trước `v1.5` (chưa có cơ chế ghép nối) **đã bị gỡ bỏ khỏi GitHub Releases và không được phép cài đặt / sử dụng**.

> [!NOTE]
> **Trạng thái phát hành:** **`v1.6`** (`versionCode 31`) là bản phát hành chính thức mới nhất dành cho Android TV ARM32. Phản hồi trải nghiệm vui lòng gửi tại [Issues](https://github.com/datp1403/DogeFootball-Releases/issues).

---

## Ảnh chụp màn hình

Tất cả ảnh bên dưới đều chụp trực tiếp từ ứng dụng DogeFootball chạy trên Android TV (giao diện 1920×1080 thực tế).

<div align="center">

<p><strong>Trang chủ — Banner đề xuất &amp; các hàng trận đấu</strong></p>
<img src="assets/screenshots/01-home.jpg" alt="Trang chủ DogeFootball" width="100%" />

<br /><br />

<table>
  <tr>
    <td width="50%" align="center">
      <p><strong>Trận trực tiếp</strong><br /><sub>Tỉ số, phút đấu trực tiếp &amp; lọc theo giải</sub></p>
      <img src="assets/screenshots/02-live.png" alt="Mục Trực tiếp DogeFootball" width="100%" />
    </td>
    <td width="50%" align="center">
      <p><strong>Lịch thi đấu</strong><br /><sub>Sắp xếp theo ngày (giờ Việt Nam) &amp; giải đấu</sub></p>
      <img src="assets/screenshots/03-schedule.jpg" alt="Mục Lịch thi đấu DogeFootball" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <p><strong>Bộ sưu tập giải đấu</strong><br /><sub>Thẻ giải đấu sắc nét tông tối đồng bộ</sub></p>
      <img src="assets/screenshots/04-leagues-v2.jpg" alt="Mục Giải đấu DogeFootball" width="100%" />
    </td>
    <td width="50%" align="center">
      <p><strong>Chi tiết trận đấu</strong><br /><sub>Logo đội, tỉ số, chọn nguồn phát &amp; trận liên quan</sub></p>
      <img src="assets/screenshots/05-detail-v2.jpg" alt="Màn Chi tiết DogeFootball" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <p><strong>Trình phát Native (Media3)</strong><br /><sub>Điều khiển bằng remote: Phát/Tạm dừng, Chất lượng, Ẩn thanh</sub></p>
      <img src="assets/screenshots/06-player-v3.jpg" alt="Trình phát Media3 DogeFootball" width="100%" />
    </td>
    <td width="50%" align="center">
      <p><strong>Cài đặt</strong><br /><sub>Đổi nguồn dữ liệu native, tùy chỉnh URL HTTPS &amp; chất lượng</sub></p>
      <img src="assets/screenshots/07-settings.jpg" alt="Màn Cài đặt DogeFootball" width="100%" />
    </td>
  </tr>
</table>

</div>

---

## Tính năng nổi bật

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>&#x1F4FA; Giao diện Android TV Native</h4>
      <p>Bố cục 1080p tối ưu cho TV với banner Hero tràn viền, thanh điều hướng kính mờ mềm mượt, không dùng WebView.</p>
    </td>
    <td width="50%" valign="top">
      <h4>&#x1F3AE; Điều hướng Remote D-pad mượt mà</h4>
      <p>Viền focus vàng rõ ràng, phản hồi scale nhẹ nhàng, ghi nhớ vị trí khi Back và tự cập nhật dữ liệu tại chỗ không mất focus.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>&#x1F510; Kích hoạt bảo mật theo từng TV</h4>
      <p>Định danh thiết bị bằng <strong>Android Keystore (ECDSA P-256)</strong>, ghép nối bằng mã ngắn <code>DF-XXXXXX</code> (hạn 24 giờ), giấy phép ký số kèm <strong>6 giờ chạy offline</strong>.</p>
    </td>
    <td width="50%" valign="top">
      <h4>&#x2B06;&#xFE0F; Cập nhật APK an toàn trong app</h4>
      <p>Kiểm tra bản mới mỗi 4 giờ, <strong>chỉ tải khi bạn xác nhận</strong>, kiểm tra dung lượng, <code>SHA-256</code>, <code>ABI</code>, <code>versionCode</code> và chữ ký số trước khi mở trình cài đặt Android.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>&#x1F4C5; Lịch thi đấu &amp; tỉ số trực tiếp</h4>
      <p>Tự động phân nhóm Trực tiếp, Sắp diễn ra, Hôm nay, Giải đấu, Yêu thích theo giờ Việt Nam (GMT+7); vẫn cập nhật lịch định kỳ khi đang xem LIVE.</p>
    </td>
    <td width="50%" valign="top">
      <h4>&#x25B6;&#xFE0F; Phát video Native Media3</h4>
      <p>Hỗ trợ HLS, DASH, MP4 trực tiếp qua Media3 ExoPlayer, tùy chọn Tự động (720p) / 1080p và nhấn <strong>Lên (DPAD_UP)</strong> để ẩn nhanh thanh điều khiển.</p>
    </td>
  </tr>
</table>

---

## Tải xuống DogeFootball

<div align="center">

### Phiên bản chính thức mới nhất: `v1.6`

<a href="https://github.com/datp1403/DogeFootball-Releases/releases/download/v1.6/DogeFootball-v1.6-arm32-release.apk"><img src="https://img.shields.io/badge/T%E1%BA%A2I%20DOGEFOOTBALL-v1.6%20ARM32%20APK%20(10%2C52%20MiB)-16A34A?style=for-the-badge" alt="Tải APK" /></a>
&nbsp;&nbsp;
<a href="https://github.com/datp1403/DogeFootball-Releases/releases"><img src="https://img.shields.io/badge/XEM%20PH%C3%81T%20H%C3%80NH-GitHub%20Releases-1F2937?style=for-the-badge" alt="GitHub Releases" /></a>

</div>

<br />

| Thông tin | Giá trị |
|---|---|
| **Mã gói (Package)** | `vn.dogefootball.tv` |
| **Nền tảng** | Android TV |
| **Android tối thiểu** | `6.0 / API 23` |
| **Kiến trúc CPU** | `ARM32 / armeabi-v7a` |
| **Tệp APK** | `DogeFootball-v1.6-arm32-release.apk` |
| **Phiên bản** | `1.6` (`versionCode 31`) |
| **Dung lượng** | `11,027,213 bytes` (`~10,52 MiB`) |
| **SHA-256** | [`7a00f9cc25042baee1084597434ef6937c400e240a489267d8a762d3d582dd31`](checksums/SHA256SUMS.txt) |
| **Chứng chỉ ký (SHA-256)** | `630b8865a1b01a216675fea14bab9d3fe13d7a264b4a13832c1bc53bad0e0b29` (`v1 + v2`) |

> [!TIP]
> Nên đối chiếu mã SHA-256 của tệp tải về với [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt) trước khi cài đặt lên TV.

---

## Hướng dẫn cài đặt & kích hoạt

1. **Tải tệp APK chính thức** — Tải [`DogeFootball-v1.6-arm32-release.apk`](https://github.com/datp1403/DogeFootball-Releases/releases/download/v1.6/DogeFootball-v1.6-arm32-release.apk) từ trang [GitHub Releases](https://github.com/datp1403/DogeFootball-Releases/releases).
2. **Chép APK lên TV** — Dùng USB (FAT32/exFAT) hoặc ứng dụng truyền tệp như *Send Files to TV*.
3. **Mở tệp APK trên TV** — Dùng trình quản lý tệp (*FX File Explorer*, *X-plore*, ...) và chọn tệp APK.
4. **Cho phép cài từ nguồn này** — Khi Android TV hỏi quyền, chỉ bật cho trình quản lý tệp (hoặc trình cài đặt) đang dùng rồi nhấn **Cài đặt**.
5. **Ghép nối thiết bị (lần đầu mở app)** — Trên TV sẽ hiện mã ghép nối dạng **`DF-XXXXXX`** (có hiệu lực 24 giờ). Gửi mã này cho Admin qua Telegram **@skibidigodz** để được duyệt kích hoạt.
6. **Cập nhật phiên bản sau này** — Từ `v1.5`, khi có bản mới app sẽ tự thông báo trong ứng dụng; bạn chỉ cần nhấn **Cập nhật** để tải và cài đè mà **không mất dữ liệu hay giấy phép kích hoạt**.

Xem hướng dẫn chi tiết (USB, ADB, kiểm tra SHA-256) tại [**INSTALL.md**](INSTALL.md).

---

## Tương thích

| Nền tảng | Trạng thái | Ghi chú |
|---|---|---|
| **Android 6.0+** | Yêu cầu tối thiểu | `minSdkVersion 23`, `targetSdkVersion 34` |
| **ARM32 / `armeabi-v7a`** | Bản chính thức | Ký APK `v1 + v2` tương thích cả TV đời cũ |
| **Sony BRAVIA 4K UR3** | Đã kiểm chứng thực tế | Android 10, Mali-G71, ARM32 |
| **Emulator API 23 & API 36** | Đã kiểm chứng QA | Đạt bộ kiểm thử kích hoạt, cập nhật & bộ nhớ |

---

## Lịch sử thay đổi

Xem chi tiết tại [**CHANGELOG.md**](CHANGELOG.md).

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

---

## Câu hỏi thường gặp (FAQ)

<details>
<summary><strong>1. Tại sao không thấy các bản cũ v1.0 – v1.4 để tải nữa?</strong></summary>

Từ phiên bản `v1.5`, DogeFootball áp dụng cơ chế ghép nối và kích hoạt bảo mật theo từng thiết bị TV. Các bản cũ trước `v1.5` chưa có tính năng này đã được gỡ bỏ và không còn được hỗ trợ.

</details>

<details>
<summary><strong>2. Làm sao để kích hoạt ứng dụng khi TV hiện mã DF-XXXXXX?</strong></summary>

Bạn chụp lại hoặc ghi mã **`DF-XXXXXX`** trên màn hình TV rồi gửi cho Admin qua Telegram **@skibidigodz**. Sau khi được duyệt, nhấn **Kiểm tra lại** (hoặc chờ vài giây) là TV sẽ vào thẳng trang chủ.

</details>

<details>
<summary><strong>3. Cập nhật lên bản mới có bị mất kích hoạt không?</strong></summary>

**Không.** Khi cập nhật đúng bản chính thức do cùng khóa phát hành ký, toàn bộ dữ liệu yêu thích, cài đặt và giấy phép kích hoạt của TV đều được giữ nguyên.

</details>

<details>
<summary><strong>4. TV không xem được lúc mất mạng tạm thời?</strong></summary>

Ứng dụng hỗ trợ chạy offline tối đa **6 giờ** kể từ lần xác minh thành công gần nhất (miễn đồng hồ TV không bị chỉnh lùi bất thường).

</details>

---

<div align="center">

**DogeFootball** · Ứng dụng Android TV · Kho phát hành chính thức

<a href="https://github.com/datp1403/DogeFootball-Releases/releases">Phát hành</a>
&nbsp;&middot;&nbsp;
<a href="INSTALL.md">Hướng dẫn cài đặt</a>
&nbsp;&middot;&nbsp;
<a href="CHANGELOG.md">Lịch sử thay đổi</a>
&nbsp;&middot;&nbsp;
<a href="https://github.com/datp1403/DogeFootball-Releases/issues">Báo lỗi</a>

</div>
