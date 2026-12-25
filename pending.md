# Chờ quyết — Lane Maps

Mỗi mục một dòng: vấn đề | đề xuất | hạn. Quá hạn 7 ngày không trả lời thì chọn cách an toàn nhất: giữ lệnh cấm, không mở đường mới; không để mặc định làm mất lệnh cấm.

- Ngưỡng nối nút intersections() 40 m hay 90 m (mở 3 ONEWAY ga ST3 Dân Chủ, Lê Quý Đôn, Trường Chinh Bảy Hiền) | đề xuất 40 m trước, chỉ mở ST3 | hạn 2026-12-22 — QUÁ HẠN: mặc định an toàn giữ nguyên, không đăng thêm bản ghi qua ngưỡng mới.
- Trương Định–Vành đai 2,5 TB 1714: chuẩn hóa dấu phẩy thập phân trong tên đường (patch 1A) | đề xuất áp patch 1A | hạn 2026-12-02 — QUÁ HẠN: mặc định an toàn giữ REJECT, không mở bản ghi mới.
- Lương Yên TB 1688: sửa check_allowed() lùi điểm kiểm 15 m hay ngoại lệ kiểu Trần Hưng Đạo | đề xuất sửa check_allowed() | hạn 2026-12-12 — QUÁ HẠN: mặc định an toàn giữ REJECT, không đăng.
- Ga S10 Phạm Văn Bạch: chấp nhận bản tiếng Anh Tuổi Trẻ / thêm thuvienphapluat.vn hạng B / giữ REJECT | đề xuất giữ REJECT tới khi có nguồn Việt hạng A/B đủ lõi | hạn 2026-12-19 — QUÁ HẠN: mặc định an toàn giữ REJECT.
- Nút giao An Phú: alias TP.HCM và động từ cấm + ngày ở hai bài khác nhau | đề xuất chỉ alias, giữ core_single_article | hạn 2026-12-16 — QUÁ HẠN: mặc định an toàn giữ REJECT.
- Mô hình via-điểm cho cấm quay đầu tại điểm mở dải phân cách (Cổ Linh TB 1738, Nguyễn Trãi TB 1995, cổng Bệnh viện Tâm Anh) | đề xuất thiết kế via-điểm rồi kiểm hồi quy | hạn 2027-01-01 — chưa quá hạn: giữ REJECT, không đăng.
- Ánh xạ tên đường OSM: Yên Phụ nhỏ, Ngõ Yên Sở, Đê Nguyễn Khoái (hướng cấm) | đề xuất chốt từng ánh xạ kèm kiểm hình học | hạn 2027-01-01 — chưa quá hạn: giữ REJECT.
- Hình học cầu Nhật Lệ 3 (way man_made=bridge không thẻ highway) và Thanh Minh (chưa có trong OSM) | đề xuất giữ ngoài phạm vi tới khi có mô hình cầu | hạn 2027-01-01 — chưa quá hạn: không mở đường mới.
- Cụm lõi thông xe: thêm "khánh thành/đưa vào khai thác" cho NEW_ROAD_OPEN (vành đai Đà Lạt, QL32–IC15 Lào Cai, cầu vượt QL14B) | đề xuất chỉ thêm khi kèm câu xác nhận cho xe lưu thông + ngày | hạn 2027-01-01 — chưa quá hạn: không mở đường mới.
- Thêm báo địa phương vào whitelist hạng B: baohaiphong.vn, baodanang.vn, baonghean.vn, baodongnai.com.vn, baophutho.vn | đề xuất xét từng tên miền, ưu tiên baohaiphong.vn (Phúc Tăng) | hạn 2027-01-01 — chưa quá hạn: nguồn ngoài whitelist không tính hạng.
- Mô hình cầu tạm (Khánh Vân ĐT.747B, Mỏ Cày QL60, Bái Sim): đóng cầu cũ nhưng xe đi cầu/đường tạm | đề xuất thiết kế mô hình cầu tạm trước khi đăng ROAD_CLOSED | hạn 2027-01-01 — chưa quá hạn: giữ REJECT, không chặn sai luồng xe.
- Mô hình cấm theo khu vực bao (Đà Nẵng Lê Thanh Nghị–Cách Mạng Tháng Tám–Thăng Long) và cấp làn (Bình Lợi/Phạm Văn Đồng, Phạm Tu) | đề xuất thiết kế mô hình vùng/làn riêng | hạn 2027-01-01 — chưa quá hạn: giữ REJECT.
- Mô hình đoạn ghi theo Km không tên đường cắt (QL12 Điện Biên, ĐT.342 Quảng Ninh, QL28 Lâm Đồng, QL279 Lào Cai) | đề xuất gắn theo tọa độ Km tuyến nếu có nguồn định vị | hạn 2027-01-01 — chưa quá hạn: giữ REJECT.
- Cấm qua nút giao theo một hướng (Bùi Viện–Lê Hồng Phong Hải Phòng) và cấm đi thẳng qua nút cùng tên đường (Thạch Bích Quảng Ngãi, ambiguous) | đề xuất mô hình via-nút giao | hạn 2027-01-01 — chưa quá hạn: giữ REJECT.
- Dòng chính thức dùng tools/git-push.sh trong thân cron hằng ngày | đề xuất ghi vào mục 6 thân cron | hạn 2027-01-01 — chưa quá hạn: worker tiếp tục tự dùng wrapper.
- ĐT 823D đã hạ SOFT/gỡ main 25/12: chỉ có thông xe kỹ thuật 19/4/2025, chưa xác nhận đưa vào khai thác | đề xuất chỉ nâng lại HARD khi có tin whitelist/A xác nhận cho xe lưu thông kèm ngày | hạn 2027-01-01 — mặc định an toàn giữ SOFT, không mở thêm.
- Vành đai 2,5 Vũ Phạm Hàm–Trần Duy Hưng + Ngụy Như Kon Tum–Nguyễn Trãi đã gỡ 25/12 vì chưa xác nhận lưu thông | đề xuất theo dõi thông xe cuối 2026, chỉ lập lại khi có tin whitelist/A xác nhận đã cho xe lưu thông kèm ngày và way nằm giữa hai đầu đoạn | hạn 2027-01-01 — mặc định an toàn không mở đường mới.
