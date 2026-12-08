# GreenSmart Remote Themes (Lịch Sự Kiện Tự Động 2026–2027)

Kho điều khiển giao diện lễ từ xa cho hệ thống **GreenSmart POS**.

## Lịch sự kiện dương lịch thực tế (Không trùng lặp)
| Sự kiện | Gói ảnh | 2026 | 2027 |
|---|---|---|---|
| Tết Nguyên Đán (Đinh Mùi: Mùng 1 = 06/02/2027) | `packs/tet.zip` | — | `25/01/2027 – 15/02/2027` |
| Đại lễ 30/4 – 1/5 | `packs/vietnam_holiday.zip` | `26/04/2026 – 03/05/2026` | `26/04/2027 – 03/05/2027` |
| Quốc Khánh 2/9 | `packs/vietnam_holiday.zip` | `29/08/2026 – 04/09/2026` | `29/08/2027 – 04/09/2027` |
| Tết Trung Thu (Rằm 25/09/2026 · 15/09/2027) | `packs/trungthu.zip` | `18/09/2026 – 27/09/2026` | `08/09/2027 – 17/09/2027` |
| Halloween (31/10) | `packs/halloween.zip` | `24/10/2026 – 01/11/2026` | `24/10/2027 – 01/11/2027` |
| Giáng Sinh (25/12) | `packs/noel_2026.zip` | `01/12/2026 – 27/12/2026` | `01/12/2027 – 27/12/2027` |
| Chào Năm Mới (01/01/2027) | `packs/newyear.zip` | `28/12/2026 – 03/01/2027` | — |

## Điều khiển đồng loạt
- **Tắt toàn bộ sự kiện ngay lập tức:** đổi `"active": false` hoặc xóa `active.json`.
- **Tự động chuyển lễ:** giữ `"active": true`, app ở các cửa hàng tự chọn đúng gói khớp ngày dương lịch hiện tại và tự quay về giao diện chuẩn vào các ngày thường.
