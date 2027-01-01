# Lane-map — dữ liệu phân luồng giao thông cho Lane

Kho này đăng tệp overlay phân luồng giao thông đường bộ Việt Nam, cập nhật mỗi sáng.
Muse trích từ thông báo chính thức và báo lớn, kiểm bằng chứng nguyên văn, gắn đoạn đường vào dữ liệu OpenStreetMap, xếp mức áp dụng, rồi đăng ở đây. Kho chỉ chứa tệp tĩnh — không có máy chủ nào chạy trong kho này.

## Cập nhật lần cuối

- 2027-01-02: gỡ Nguyễn Bỉnh Khiêm ROAD_CLOSED hết hạn 31/12/2026 khỏi main+shadow (retired.json end_passed); cầu vượt Giảng Võ–Láng Hạ thông xe kỹ thuật sáng 1/1/2027 xác nhận 2 way Vành đai 1 HARD hiện có (cập nhật last_seen + nguồn vov.vn, OSM vẫn construction nên giữ bản ghi); 3 ứng viên REJECT (cầu Nguyễn Tri Phương Đà Nẵng cấm tải trên 3,5 tấn từ 12h 2/1 nguồn A nhưng OSM không chung node Võ Chí Công, cầu gỗ Phú Kiểng Khánh Hòa ngừng 2–3/1 thiếu đầu giao cắt, La Sơn–Hòa Liên đủ 2 nguồn B vẫn xuyên tỉnh vượt mô hình) ghi pending.md; cao tốc Biên Hòa–Vũng Tàu lỡ mốc khai thác chính thức 31/12, nút Tân Hiệp và Vành đai 2,5 Vũ Phạm Hàm–Trần Duy Hưng chưa xác nhận thông xe; quét sâu Hà Nội, Hải Phòng, Hồ Chí Minh, Khánh Hòa; OSM 2026-12-31.
- 2026-12-31: cổng tuần NEW_ROAD_OPEN — ĐT 823D chỉ có thông xe kỹ thuật nên giữ SOFT ở shadow, không gộp main (cổng sau 7/1/2027); thêm 1 SOFT Lê Thị Hồng (Gò Vấp) một chiều Nguyễn Oanh → hẻm 136 Nguyễn Oanh từ 31/12 ở shadow; cấm rẽ trái hẻm 11 Phạm Ngũ Lão, QL28 Lâm Đồng (Km) và La Sơn–Hòa Liên (xuyên tỉnh) REJECT ghi pending.md; quét sâu Tuyên Quang, Cần Thơ, Gia Lai, Huế; OSM 2026-12-29.
- 2026-12-30: cụm ngã sáu Máy Tơ Hải Phòng (TB 891/TB-SXD, từ 29/12/2026) thêm 3 SOFT ở shadow (Máy Tơ một chiều ô tô, 2 cấm rẽ trái giờ cao điểm Điện Biên Phủ/Đà Nẵng; Võ Thị Sáu/Trần Khánh Dư REJECT chờ nguồn/nút giao, xem pending.md); Vành đai 3 TP.HCM 17 km trên cao đã khai thác 28/12 nhưng OSM đã là motorway đúng hạn chế giai đoạn 1 nên không lập bản vá; quét sâu Hưng Yên, Lạng Sơn, Ninh Bình, Sơn La; OSM 2026-12-28.
- 2026-12-28 (nghi vấn thông xe thứ Hai): danh sách nghi vấn chưa tạo lại (262 mục, bản 19/12), 0 mục mới/0 mục đến hạn kiểm lại; OSM đã mở Phố Dương Đình Nghệ kéo dài (way 771909991) nên gỡ bản ghi NEW_ROAD_OPEN khỏi main+shadow, ghi retired.json; OSM 2026-12-26.
- 2026-12-28: đồng bộ bản ghi đèo Khánh Lê (QL27C, HARD cấm mọi phương tiện 18:00–05:00) chủ dự án thêm trên main 27/12 vào shadow; Lĩnh Nam TB 2045 đóng cả hai chiều Nam Dư → ngõ 419A chưa đăng vì OSM không có ngõ 419A (pending.md); quét sâu An Giang, Cao Bằng, Cà Mau, Hà Tĩnh không bản ghi mới; Vành đai 3 TP.HCM thông xe 9h 28/12 kiểm lại lượt sau; OSM 2026-12-26.
- 2026-12-26: Quán Sứ (Hà Nội) TB 2035/TB-SXD một chiều mọi phương tiện Trần Hưng Đạo → Lý Thường Kiệt từ 25/12/2026, cập nhật bản ghi HARD trên main + shadow; QL1A nút giao Olympic rào chắn theo Km từ 26/12 chưa đăng chờ mô hình đoạn Km (pending.md); quét sâu Nghệ An, Bắc Ninh, Tây Ninh, Đồng Tháp không bản ghi mới; OSM 2026-12-24.
- 2026-12-25: quét backlog toàn quốc 34 tỉnh/thành; áp luật mới của chủ dự án (lệnh cấm HARD lên main đúng ngày hiệu lực, NEW_ROAD_OPEN qua cổng hằng tuần, lệnh cấm không ngày kết thúc không tự gỡ); sửa via TURN_BAN đúng node OSM chung + cổng tự kiểm via/sources/published trước đăng; gỡ Vành đai 2,5 Vũ Phạm Hàm–Trần Duy Hưng và Ngụy Như Kon Tum–Nguyễn Trãi chưa xác nhận lưu thông; bảng quét sâu 34 tỉnh ở province-scan.md; khôi phục turn/geometry Dân Chủ, sửa làn cuối Lê Lai, thêm cổng tự kiểm vòng xoay/chiều làn và 5 HARD Bảy Hiền/Phan Đăng Lưu/Nguyễn Thị Minh Khai chủ dự án đưa lại main a6ed63b và đồng bộ shadow; HARD đang hiệu lực nghi sai nét vẽ giữ main + pending, gỡ ghi retired.json kèm lý do. Tuần chạy bóng đầu tiên đã xong từ 2026-11-26.

## Tệp Lane / VPS đọc

`active.json` ở nhánh `main` — địa chỉ cố định:

```
https://raw.githubusercontent.com/ngnhan1399/Lane-map/main/active.json
```

- `active.json` chỉ chứa các bản ghi đang hiệu lực hôm nay, mức `HARD` và `SOFT`.
- Lệnh cấm (`ONEWAY`, `TURN_BAN`, `ROAD_CLOSED`, `VEHICLE_BAN`) mức HARD đã qua kiểm hướng được đăng lên `main` đúng ngày hiệu lực. `NEW_ROAD_OPEN` ở nhánh `shadow` tới cổng đánh giá hằng tuần.
- Lệnh cấm không có ngày kết thúc không tự gỡ theo thời gian; chỉ gỡ khi có tin bãi bỏ, đường mở lại mức HARD, hoặc OpenStreetMap đã cập nhật đúng. `NEW_ROAD_OPEN` giữ tới khi OpenStreetMap đã mở đường đó.

## Cấu trúc

| Đường dẫn | Nhánh | Nội dung |
|---|---|---|
| `active.json` | `main` + `shadow` | Tập bản ghi đang hiệu lực (khuôn version 1) |
| `days/YYYY-MM-DD.json` | `shadow` | Ảnh chụp `active.json` từng ngày, để quay về |
| `inbox/YYYY-MM-DD.json` | `shadow` | Bản ghi thô Muse trích trong ngày |
| `matched/YYYY-MM-DD.json` | `shadow` | Kết quả kiểm bằng chứng + gắn bản đồ, kèm lý do loại |
| `logs/YYYY-MM-DD.md` | `shadow` | Nhật ký ngày |
| `pending.md` | `main` + `shadow` | Danh sách chờ chủ dự án quyết, mỗi mục một dòng |
| `province-scan.md` | `main` + `shadow` | Bảng tỉnh/thành và ngày quét sâu gần nhất (34 tỉnh/thành) |

## Khuôn bản ghi (tóm tắt)

Mỗi bản ghi gồm: `id`, `city`, `type` (`ONEWAY | ROAD_CLOSED | TURN_BAN | VEHICLE_BAN | NEW_ROAD_OPEN | ROAD_REOPENED`), `level` (`HARD | SOFT`), `vehicles`, `start`, `end`, `daily_hours`, `street`, `from_cross`, `to_cross`, `geometry` (đường gấp khúc `[lat, lon]` từ `from_cross` sang `to_cross`, điểm cách nhau ≤ 30 m), `banned` (`forward | backward | both | null`), `turn` (chỉ với `TURN_BAN`), `osm_knows`, `first_seen`, `last_seen`, `source` (nguồn chính) và `sources` (mảng đủ các nguồn làm căn cứ xếp mức).

## Ghi công và giấy phép

- Hình học đường: © OpenStreetMap contributors, giấy phép ODbL.
- Quy định giao thông: theo nguồn ghi trong từng bản ghi (thông báo của cơ quan quản lý và báo chí Việt Nam).
- Không dùng Google Maps hay ứng dụng bản đồ nào làm nguồn. Không ghi gì lên OpenStreetMap công cộng.
