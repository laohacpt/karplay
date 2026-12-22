# KarPlay Plo — Kho Sileo công khai

Bốn phiên bản dùng chung package ID `com.mrhac.karplayplo`, kiến trúc `iphoneos-arm64`, dành cho iOS 15.7 rootless (Dopamine).

| Phiên bản | Debian |
| --- | --- |
| Unified Menu 1.0 | 1.0-3 |
| Thermal Optimization 1.1 | 1.1 |
| Adaptive UI & Thermal Optimization 1.2 | 1.2 |
| Gapless UI & Thermal Optimization 1.2.1 | 1.2.1 |

## Xuất bản trên GitHub Pages

Đặt tất cả các tập tin, bao gồm `.nojekyll`, trực tiếp tại thư mục gốc nhánh `main`.
Settings → Pages → Deploy from a branch → main → /(root) → Save.
Sau khi GitHub báo site đã hoạt động, thêm URL HTTPS được hiển thị vào Sources trong Sileo.

Kho có cấu trúc APT phẳng, gồm Packages (không nén, gzip, bzip2, xz), Release và bốn DEB nguyên vẹn. Release hiện chưa ký GPG. Không tắt các kiểm tra bảo mật của hệ thống để cài đặt. Các bản tùy biến đã kiểm tra tĩnh, chưa xác minh chạy thực tế trên tất cả màn hình CarPlay. Sao lưu trước khi cập nhật, cài và cấu hình khi xe đang đỗ.

Ghi công: tùy biến giao diện Mr Hạc; HoBang Developer (HoBang); WynHUD và các tác giả upstream theo thông báo được giữ trong các DEB.
