# CarPlayPro — Kho Sileo

30 phiên bản dùng chung package ID `com.mrhac.karplayplo`, kiến trúc `iphoneos-arm64`, dành cho iOS 15.7 rootless (Dopamine).

| Phiên bản | Debian |
| --- | --- |
| Unified Menu 1.0 | 1.0-3 |
| Thermal Optimization 1.1 | 1.1 |
| Adaptive UI & Thermal Optimization 1.2 | 1.2 |
| Gapless UI & Thermal Optimization 1.2.1 | 1.2.1 |
| Preview & Gapless UI 1.2.2 | 1.2.2 |
| Branding Standardization 1.2.3 | 1.2.3 |
| Trip Report 1.2.4 | 1.2.4 |
| Smart Thermal & Code Optimization 1.2.5 | 1.2.5 |
| Compact Menu 1.2.6 | 1.2.6 |
| CarPlayPro — GPS Recovery & Branding | 1.2.7 |
| CarPlayPro — SidePlay2 HUD Companion | 1.2.8 |
| CarPlayPro — Native Speed HUD | 1.2.9 |
| CarPlayPro — Smart Traffic HUD | 1.3.0 |
| CarPlayPro — Google Maps HUD | 1.3.1 |
| CarPlayPro — Menu Cleanup TEST | 1.3.2 |
| CarPlayPro — Lề HUD TEST | 1.3.3 |
| CarPlayPro — Unified Branding | 1.3.4 |
| CarPlayPro — Auto Fill | 1.3.5 |
| CarPlayPro — Clean Bubble UI | 1.3.6 |
| CarPlayPro — Source Checkbox | 1.3.7 |
| CarPlayPro — Smart Defaults | 1.3.8 |
| CarPlayPro — AI Maps Trip GPS | 1.3.9 |
| CarPlayPro — AI Maps HUD | 1.4.0 |
| CarPlayPro — Independent AI Maps HUD | 1.4.1 |
| CarPlayPro — Sileo Metadata | 1.4.1-1 |
| CarPlayPro — Independent OSM HUD | 1.4.2 |
| CarPlayPro — Stable Trip Recovery | 1.4.3 |
| CarPlayPro — HUD Recovery & Per-Trip Delete | 1.4.4 |
| CarPlayPro — Adaptive HUD & Smart Recovery (BETA) | 1.5.0 |
| CarPlayPro — Adaptive HUD & Trip History (BETA) | 1.5.1 |

## Bản cập nhật mới nhất 1.5.1 (BETA)

- Checkbox chọn nhiều chuyến, chọn tất cả / bỏ chọn tất cả, xác nhận xóa không cần PIN.
- Lưu lịch sử 1/3/6/12 tháng hoặc vĩnh viễn (mặc định); không giới hạn cứng 50 chuyến.
- Giữ HUD GPS iPhone/Waze từ 1.5.0, không có mô-đun Lề trong hai gói mới nhất. Chuyến đang ghi nhận không bị xóa.
- Giữ nguyên 28 DEB cũ và bổ sung 1.5.0, 1.5.1. Không tự động xóa nhật ký khi nâng cấp.
- Đây là bản BETA, đã build/kiểm tra tĩnh, chưa kiểm thử trên iPhone và xe thật.

## Xuất bản trên GitHub Pages

Đặt tất cả các tập tin NẰM TRONG thư mục `karplay-plo`, bao gồm `.nojekyll`, trực tiếp tại thư mục gốc nhánh `main` của repo `laohacpt/karplay-plo`. Không tạo thêm thư mục `karplay-plo` lồng bên trong. Commit các thay đổi cùng lúc, đợi GitHub Pages triển khai thành công. Trong Sileo mở Sources và làm mới kho; nếu đã cài cùng Package ID bản thấp hơn, Sileo sẽ nhận 1.5.1 là bản nâng cấp.
Settings → Pages → Deploy from a branch → main → /(root) → Save.
Sau khi GitHub báo site đã hoạt động, thêm URL HTTPS được hiển thị vào Sources trong Sileo.

Kho có cấu trúc APT phẳng, gồm Packages (không nén, gzip, bzip2, xz), Release và 30 DEB. Release hiện chưa ký GPG. Không tắt các kiểm tra bảo mật của hệ thống để cài đặt. Các bản tùy biến đã kiểm tra tĩnh, chưa xác minh chạy thực tế trên tất cả màn hình CarPlay. Sao lưu trước khi cập nhật, cài và cấu hình khi xe đang đỗ.

Ghi công: tùy biến giao diện Mr Hạc; HoBang Developer (HoBang); WynHUD và các tác giả upstream theo thông báo được giữ trong các DEB.

Bản 1.2.2: mở biểu tượng KarPlay Plo trên iPhone > Xem trước & chọn ứng dụng. Bản xem trước mô phỏng tên, icon và vị trí; không phải video trực tiếp của app. Bấm Áp dụng mới lưu cấu hình.

Bản 1.2.3: đổi tên bộ nạp và bundle cài đặt thành KarPlayPlo; giữ định danh nội bộ, cấu hình, chức năng và ghi công gốc.

Bản 1.2.4: ghi nhận thời gian kết nối, quãng đường GPS ước tính, banner sau ngắt kết nối trên iPhone đã mở khóa và lịch sử tối đa 50 chuyến. Chưa thử trên xe thật; dữ liệu GPS không đủ sẽ được đánh dấu.

Bản 1.2.5: giới hạn trạng thái UNKNOWN, ngắt GPS khi mất xác nhận, tránh cộng đoạn khi bật lại GPS và nhiễu đứng yên, cache cấu hình và icon. Đã kiểm thử logic/build, chưa đo nhiệt hoặc thử CarPlay thật.

Bản 1.2.6: bỏ mô tả tại menu ứng dụng iPhone, preview, footer cài đặt. Giữ tên, công tắc, giá trị và trạng thái quan trọng. Không sửa binary lõi/WynHUD.

Bản 1.2.7: tên hiển thị CarPlayPro, đổi thư viện/bundle/app và giữ ID gói tương thích, giữ nguyên chín DEB cũ tên KarPlay Plo. Nhận mẫu GPS trực tiếp, GPS iPhone tùy chọn khi người dùng cấp quyền, và chẩn đoán. Mở CarPlayPro khi đã kết nối, bật GPS chuyến đi, cho phép Khi dùng ứng dụng và Vị trí chính xác; không đóng cưỡng bức app. Các chuyến cũ thiếu mẫu không thể khôi phục số km. Chưa thử trên iPhone thật.

Kho URL cũ: https://laohacpt.github.io/karplay-plo/ (không đổi URL hoặc mã gói). Tệp ZIP này là bản sẵn sàng để tải lên GitHub, không đồng nghĩa đã xuất bản.

Bản 1.2.8: bỏ toàn bộ WynHUD trong payload, mở SidePlay2 cài độc lập để cấu hình bong bóng tốc độ từ VietMap Live/GOFA/Waze. Không tích hợp binary SidePlay2; hai tweak chưa kiểm chứng đồng thời. Xem README_BUILD.md trong source để kiểm tra khi xe đỗ. Các DEB cũ không thay đổi.

Bản 1.2.9: HUD tốc độ GPS độc lập (vị trí 4 góc, 3 kích thước, nền, ngưỡng cá nhân) chỉnh trực tiếp từ CarPlayPro, không dùng SidePlay2/WynHUD. Không lấy giới hạn đường/camera từ các app dẫn đường. Tích hợp GPS chuyến đi và nguồn GPS iPhone có cấp quyền. Chưa xác minh chạy trên iPhone/xe thật. Các DEB cũ giữ nguyên.

Bản 1.3.0: GOFA 4.2.3 Native ưu tiên thử nghiệm (dictionary/getter ObjC, chưa đọc Swift thuần); GPS dự phòng, Goong API tùy chọn. VIETMAP chưa kết nối. Chưa xác minh trên iPhone/xe thật. Chỉ cài và cấu hình khi đỗ xe.



Bản 1.3.1: GOFA, Google Maps thử nghiệm (tốc độ CoreLocation, không có giới hạn), GPS. Không API key. Chưa kiểm thử iPhone thật.

## Bản 1.3.4
Tên kho, tên gói hiển thị: CarPlayPro. Giữ package ID cũ để cập nhật; miền cấu hình mới com.carplaypro.app.prefs, chỉ sao chép nếu tệp mới chưa có. Ghi công Lề 0.2.7: bechou. Bản 1.3.2–1.3.4 chưa thử trực tiếp trên thiết bị, nên sao lưu trước khi cài; Google Maps chỉ đang thử nghiệm đọc tốc độ trong chẩn đoán. Kho ZIP được bàn giao riêng, cần xác nhận quyền phân phối Lề trước khi đưa lên GitHub công khai. Không lập thêm stanza 1.3.1 Lề TEST vì trùng số phiên bản. Các bản cũ không bị đổi.

## Bản 1.3.5 — Auto Fill
Bỏ lề ngoài vùng làm việc, đồng bộ lại scene theo ô thực tế khi đổi 1–2 ô, giữ lại Dock, tiêu đề từng ô, tỷ lệ chia, tùy chọn tỷ lệ chữ và Lề 0.2.7. Bản thử nghiệm ARM64 rootless iOS 15.7; chưa kiểm thử trực tiếp trên xe. Kho ZIP riêng: chỉ xuất bản các thành phần có quyền phân phối; giữ ghi công.

## Bản 1.3.6 — Clean Bubble UI
Bỏ dòng phiên bản nhà cung cấp và khối logo/khẩu hiệu phía trên trang Cấu hình bong bóng. Giữ các cảnh báo, nút Maps, dữ liệu cấu hình, Auto Fill và các binary runtime 1.3.5. Bản thử nghiệm ARM64 rootless iOS 15.7, chưa chạy trực tiếp trên iPhone. Chỉ công bố những thành phần có quyền phân phối, giữ ghi công.

## Bản 1.3.7 — Source Checkbox
Bỏ mục Chẩn đoán và footer phiên bản, bỏ nút Maps thử nghiệm và observer thử nghiệm CarPlayPro. Giữ các nguồn gốc, đổi biểu tượng chọn nguồn sang checkbox. Trên iOS 15, xác minh Waze đã cài bằng LaunchServices trước khi bỏ trạng thái cảnh báo iOS 16; không sửa bộ đọc dữ liệu Waze, tương thích alert/GPS cần kiểm tra thực tế. Giữ Auto Fill và nhật ký. Bản thử nghiệm ARM64 rootless iOS 15.7 chưa chạy trên iPhone. Chỉ công khai thành phần có quyền phân phối, giữ ghi công.

## Bản 1.3.8 — Smart Defaults
Công tắc nguồn kiểu chung, tỷ lệ 70/30, mặc định hiện tên bài hát, ghim vị trí đỗ xe và GPS iPhone. Chữ chân trang Editor by Hạc với hiệu ứng đỏ-xanh. Không thêm nguồn XMAP giả; chưa có API giới hạn tốc độ được xác minh. Bản ARM64 rootless chưa kiểm thử trên iPhone/xe. Giữ ghi công và quyền phân phối.

## Bản 1.3.9 – AI Maps Trip GPS
Nguồn GPS tùy chọn AI Maps (thử nghiệm) và tốc độ GPS trung bình/tối đa, giữ GPS dự phòng. Không đọc lịch sử riêng hoặc giới hạn tốc độ AI Maps. Chưa chạy trên iPhone.

## Bản 1.4.0 – AI Maps HUD
Bổ sung nguồn AI Maps trên bong bóng hiện có, GPS thử nghiệm, chữ Editor by Hạc di chuyển ngang. Không có giới hạn tốc độ AI Maps khi chưa xác minh nguồn. Chưa thử thực tế trên iPhone.

## Bản 1.4.1 – Independent AI Maps HUD
HUD độc lập dùng tốc độ GPS iPhone; không cần mở AI Maps. API AI Maps chưa được cấp nên không hiển thị giới hạn tốc độ, biển báo hay camera từ AI Maps. Chưa thử trực tiếp trên iPhone/xe.

## Bản 1.4.1-1 – Sileo Metadata
Mô tả, tác giả và người duy trì trong Sileo: Mr Hạc. Chỉ chỉnh metadata; chức năng và payload của 1.4.1 không đổi. Các ghi công đi kèm và gói lịch sử giữ nguyên.

## Bản 1.4.2 — Independent OSM HUD (thử nghiệm)
GPS iPhone + giới hạn tốc độ được ghi rõ trong OpenStreetMap khi khớp đoạn đường và hướng. Không có camera/biển báo chưa xác thực; không dùng API riêng. Nguồn OSM tắt mặc định, chọn máy chủ Overpass HTTPS và đồng ý gửi tọa độ làm tròn; máy chủ công cộng chỉ dành thử nghiệm cá nhân, triển khai rộng cần máy chủ phù hợp. © OpenStreetMap contributors, ODbL: https://www.openstreetmap.org/copyright. Chưa thử trên xe thật.

## Bản 1.4.3 — Stable Trip Recovery (thử nghiệm)
Giảm hook khi kết nối; HUD GPS/OSM độc lập và tự lấp đầy bổ sung tắt mặc định; giữ bố cục lõi và các nguồn cũ. Phân biệt ngắt kết nối đã xác nhận, kết thúc ước tính và chưa xác nhận; công tắc ghi nhật ký, xóa lịch sử qua mật khẩu. Giữ dữ liệu cũ. Chưa xác nhận nguyên nhân crash hay kiểm thử iPhone/xe thật.

## Bản 1.4.4 — HUD Recovery & Per-Trip Delete (thử nghiệm)
Bấm giữ từng chuyến để mở menu xóa có PIN, giữ các chuyến khác. Đồng bộ tệp bố cục HUD khi app Home khác; phát thông báo layout. HUD tốc độ GPS dự phòng tùy chọn chỉ gắn vào cửa sổ CarPlayApp có sẵn, không hook renderer gốc, không sửa guard. Chưa kiểm tra trên xe thật.
