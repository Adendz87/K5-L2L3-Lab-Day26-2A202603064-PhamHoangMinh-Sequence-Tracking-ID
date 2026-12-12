# Báo cáo cá nhân — Phạm Hoàng Minh - 2A202603064

## 1. Thông tin thành viên

- Họ tên: Phạm Hoàng Minh
- MSSV: 2A202603064
- Email: hminhvnc@gmail.com
- Git: AdenDz87
- STT trong nhóm (khớp `<số>.json`): 1 (`1.json`)
- Khúc phụ trách (frame): `0–4` (gối frame 4 với STT 2)
- Vai trò trong nhóm: Trưởng nhóm; ghép bài, quản lý repo

## 2. Phần việc phụ trách

- Fork repo public theo đúng mẫu tên `K5-L2L3-DAY26-2A202603064-PhamHoangMinh-Sequence-Tracking-ID`, mời 3 thành viên làm collaborator, sao chép bộ sổ từ `mau/` ra thư mục gốc và khởi tạo `TEAM.md`.
- Thực hiện gán nhãn độc lập Phase 1 (cuboid) và Phase 2 (tracking & cấp `gid`) cho khúc frame `0–4`.
- Thực hiện kiểm chéo cho khúc của STT 2 (Phạm Vũ Tùng Dương, frame `4–9`).
- Chạy `tools/ghep.py` và `tools/kiem_tra.py` cho cả Phase 1 và Phase 2, phối hợp xử lý hết các dòng bất đồng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` để xuất `nop_bai/p1/nhom.json` và `nop_bai/p2/nhom.json`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và 12 trên CVAT 2.81.0, cùng nhóm đối chiếu cách đặt lớp cho xe Volkswagen T4 (`Car`) và xe buýt/thùng trắng (`Truck`), chốt nguyên tắc bám sát khung thân xe và không gán gương chiếu hậu.
- **Phase 1 (cuboid):** Hoàn thành 80 cuboid ban đầu ở `nop_bai/p1/goc/1.json` (16–17 vật/frame từ frame 0–4) và 82 cuboid sau hiệu chỉnh ở `nop_bai/p1/1.json`, bổ sung đủ 2 xe đỗ xa bên trái (`gid=17, 18`) tại frame gối 4 để khớp 100% với khúc của Dương.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc 4–9 của Dương, phát hiện kích thước bị co nhỏ của 2 xe đỗ `gid=17, 18`, hiện tượng giật tọa độ ở frame 7 và thiếu cầu nối `Occluded` trên `gid=11`. Đồng thời tiếp nhận góp ý của Sơn để loại bỏ cuboid trùng lặp ở frame 1 (`gid=15`) khi chuẩn hóa Phase 2.
- **Phase 2 (tracking & `gid`):** Khởi tạo và cấp 18 `gid` đầu tiên (`gid` `1..18`) cho toàn bộ vật xuất hiện trong khúc `0–4`, xử lý `CUBOID SHAPE` 1-frame gắn `gid` cho `gid=17, 18` tại frame 4 và nội suy `Occluded` cho `gid=11` tại frame 4 để nối liền mạch sang khúc của Dương; chạy ghép tổng hợp đạt 20 Track liên tục và `0` lỗi trên `tools/kiem_tra.py`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Bản ghép nhóm: `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`
- Ghi nhận khác: `TEAM.md`, `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Hoàn thành đầy đủ vai trò điều phối kỹ thuật và gán nhãn đúng tiến độ cho cả hai phase.
- Rút kinh nghiệm rõ tầm quan trọng của việc thống nhất kích thước chuẩn ngay từ bước hiệu chỉnh phút 20–40 và sử dụng `CUBOID SHAPE` gắn `gid` cho các vật chỉ xuất hiện ở đúng 1 frame biên (`frame 4`) để công cụ `ghep.py --track` ghép tự động không bị lỗi.
