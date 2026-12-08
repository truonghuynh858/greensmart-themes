# GreenSmart Remote Themes

Kho điều khiển giao diện lễ từ xa cho hệ thống **GreenSmart POS** (chỉ chứa cấu hình JSON + gói ảnh PNG tĩnh, không chứa mã thực thi).

## Cách bật / tắt đồng loạt cho tất cả cửa hàng
- **Bật giao diện lễ:** giữ file `active.json` với `"active": true` (trong khoảng `startDate` -> `endDate`).
- **Tắt đồng loạt ngay lập tức:** xóa file `active.json` hoặc đổi `"active": false` -> mọi máy cửa hàng tự động gỡ cache và quay về giao diện GreenSmart gốc.
- **Đổi sang dịp lễ khác (Tết, Trung Thu...):** thêm file `packs/tet_2027.zip` (dùng đúng tên khe ảnh `corner_tl.png`, `corner_tr.png`, `bottom_left.png`, `logo_hat.png`, `title_icon.png`, `clock_icon.png`) rồi cập nhật `themeId`, `packUrl`, `sha256` trong `active.json`.
