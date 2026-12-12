# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Nhóm Phạm Hoàng Minh (`K5-L2L3-DAY26-2A202603064-PhamHoangMinh-Sequence-Tracking-ID`)
- Số thành viên: 4 thành viên (`STT 1..4`)
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Trong 20 phút đầu, trưởng nhóm (Minh) fork repo public, sao chép bộ sổ mẫu (`QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`) ra thư mục gốc và phân công khúc frame theo bảng nhóm 4 người (`0–4`, `4–9`, `9–15`, `15–24`, gối 1 frame tại các mốc `4`, `9`, `15`). Ở bước hiệu chỉnh (phút 20–40), cả 4 thành viên cùng gán độc lập frame 0 và frame 12 trên CVAT 2.81.0 rồi so sánh trực tiếp kích thước, lớp, hướng và quy tắc che khuất. Nhóm chốt 7 quy ước cốt lõi trong `QUYET_DINH.md`, nổi bật là: phân loại chiếc Volkswagen T4 xanh ngọc là `Car` (MPV chở người), xe buýt/thùng trắng là `Truck` (tiếp tục theo dõi qua ngưỡng 40 m đến frame 24 để không đứt chuỗi), giữ nguyên kích thước thật khi bị che khuất thay vì co hộp theo đám điểm, xử lý `Occluded` khi vật khuất hoàn toàn sau cột đèn/xe đối diện, và dùng `CUBOID SHAPE` gắn `gid` cho các vật chỉ xuất hiện 1 frame tại đầu khúc.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 44 dòng trên bản `goc/` (50 dòng ở bản soát đầu tiên trước khi hoàn tất sửa chéo) | 0 | Lệch kích thước >15% ở frame gối (33 dòng trên `goc/`) và gán thiếu/thừa vật ở hai đầu khúc (9 dòng trên `goc/`) |
| Phase 2 (`khac_biet_p2.csv`) | 1 dòng lỗi trùng ID trong `ghep.py --track` trên bản `goc/` (`một gid cho hai khối` ở `gid=15` frame 1), kèm các đứt đoạn che khuất liên khúc (`gid=11` f04, `gid=18` f10–17) và lệch kích thước/cao độ trước QC | 0 | Trùng cuboid trên cùng `gid` ở frame 1, thiếu cầu nối `Occluded` qua biên đoạn và dao động kích thước/cao độ `z` theo từng khúc |

## 4. Ba ca khó nhất

Nêu 3 trường hợp khó nhất nhóm gặp phải (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do):

1. **Hai xe đỗ thứ 3 và thứ 4 bên trái bị che khuất dài và đảo chiều (`gid=17` và `gid=18`, frame 4–24):** Ở khúc 4–9, xe đỗ thứ 3 (`gid=17`, Mercedes SLK đen) và xe đỗ thứ 4 (`gid=18`, hatchback đen) bị xe VW xanh (`gid=4`) che gần hết khiến người gán ban đầu co kích thước về `1,8 m`–`2,1 m`, thậm chí `gid=18` bị gán ngược hướng đầu xe (`yaw ≈ 180°` ở frame 4–9 nhưng lại là `-6°` ở frame 18–24). Ngoài ra `gid=18` biến mất hoàn toàn suốt 8 frame (`10–17`) xuyên qua hai biên đoạn của Hiếu và Sơn. Nhóm đối chiếu ảnh camera ở frame 18–24 để chốt kích thước thật (`3.85×1.80×1.38` m cho `gid=17`, `3.55×1.70×1.50` m cho `gid=18`), thống nhất hướng `yaw ≈ -0.11 rad` cho `gid=18`, đồng thời nội suy toàn bộ chuỗi `Occluded` (`f17–20` cho `gid=17`; `f10–17` cho `gid=18`) nhằm giữ trọn 1 Track duy nhất.
2. **Xe VW T4 xanh ngọc (`gid=4`, frame 0–22) và xe Truck trắng (`gid=1`, frame 0–24) đi qua địa hình dốc và vượt mốc 40 m:** Ban đầu có ý kiến xếp chiếc VW T4 vào `Van` hoặc cắt bỏ xe Truck sau frame 17 khi vượt 40 m. Nhóm thống nhất theo Guideline §1: VW T4 là MPV chở khách nên gán `Car` xuyên suốt, còn Truck trắng đã theo dõi liên tục từ 26,2 m ở frame 0 nên giữ trọn Track tới frame 24 để không làm đứt ID. Ở đoạn cuối (frame 15–24), mặt đường dốc lên nên điểm LiDAR nâng `z` từ `-0.3` m lên `+2.1` m; khi rà QC phát hiện frame 18 và 21 của Truck bị tụt `z` về `+0.54` m nên đã nội suy mượt lại theo độ dốc thực tế.
3. **Cụm 5 người đi bộ bên vỉa hè phải (`gid=6..10`) và người áo trắng đơn lẻ (`gid=11`) tại frame gối 4 và 9:** Năm người đi sát nhau (`y` từ `-5.0` đến `-8.3` m) dễ bị tráo ID khi gộp tự động ở frame 8–9 và bị lệch vị trí tại frame 7 (`x` lặp lại frame 5). Trong khi đó, `gid=11` bị cột đèn che đúng tại frame gối 4 (chỉ xuất hiện đến f03 ở khúc Minh và hiện lại từ f05 ở khúc Dương) và frame 11 (khúc Hiếu). Nhóm khóa `gid` theo từng dải `y` ổn định từ trái sang phải (`gid=6` đến `gid=10`), làm mượt tọa độ frame 6–7, và bổ sung khung `Occluded` cho `gid=11` tại frame 4 và frame 11 để chuỗi nối liền mạch từ frame 0 đến frame 15.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

- Bổ sung quy tắc **chuẩn hóa kích thước tham chiếu chung ngay ở phút 20–40** cho các xe bị che một phần hoặc nằm ở rìa xa, tránh để mỗi người ước lượng một kích thước dẫn tới >30 dòng lệch quá 15% ở lần ghép đầu.
- Bổ sung mục hướng dẫn **xác định hướng mặt đường dốc (`z`)** ở các frame cuối khi xe ghi hình lên/xuống dốc để người gán bám đáy cuboid vào đám điểm mặt đường từng frame thay vì copy nguyên cao độ `z` từ frame trước.
- Nhắc rõ quy tắc **xử lý `Occluded` ngay tại frame gối** (như `gid=11` ở frame 4 hoặc `gid=18` qua frame 9–17) giữa hai thành viên kề nhau trước khi chạy `tools/ghep.py --track` để không bị đứt Track tại biên đoạn.
