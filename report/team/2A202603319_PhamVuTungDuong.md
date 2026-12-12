# Báo cáo cá nhân — Phạm Vũ Tùng Dương - 2A202603319

## 1. Thông tin thành viên

- Họ tên: Phạm Vũ Tùng Dương
- MSSV: 2A202603319
- Email: markettb89@gmail.com
- Git: Poseidon
- STT trong nhóm (khớp `<số>.json`): 2 (`2.json`)
- Khúc phụ trách (frame): `4–9` (gối frame 4 với STT 1, gối frame 9 với STT 3)
- Vai trò trong nhóm: Giữ guideline; ghi quyết định vào `QUYET_DINH.md`

## 2. Phần việc phụ trách

- Theo dõi guideline, tổng hợp các câu hỏi phát sinh trong quá trình hiệu chỉnh và kiểm chéo để ghi nhận thống nhất vào `QUYET_DINH.md`.
- Thực hiện gán nhãn cuboid (Phase 1) và tracking/`gid` (Phase 2) cho khúc frame `4–9`, gồm 2 đầu frame gối quan trọng (`4` và `9`).
- Kiểm chéo khúc `9–15` của STT 3 (Đào Duy Hiếu) ở cả Phase 1 và Phase 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia gán độc lập frame 0 và 12, đối chiếu với Minh, Hiếu, Sơn và ghi 7 quyết định chốt vào `QUYET_DINH.md` (phân loại `Car` cho VW T4, `Truck` cho xe buýt trắng, giữ kích thước thật khi bị che khuất, quy tắc `Occluded` và xử lý độ dốc mặt đường).
- **Phase 1 (cuboid):** Hoàn thành 107 cuboid trong khúc `4–9` (`nop_bai/p1/goc/2.json` và `nop_bai/p1/2.json`), bao phủ 5 `Car`, 1 `Truck`, 1 `Cyclist` và 10–11 `Pedestrian` mỗi frame.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc của Hiếu ở frame 9–15 (phát hiện bất đồng 4 `Pedestrian` rời khung ở frame 9, 1 `Car` bị che và thiếu cầu nối `Occluded` cho `gid=18` ở `f10–15`). Tiếp nhận kiểm chéo từ Minh để sửa kích thước thật cho 2 xe đỗ `gid=17, 18` (`3.85×1.80×1.38` m và `3.55×1.70×1.50` m), chỉnh lại `yaw` của `gid=18` theo chiều đầu xe và làm mượt tọa độ bị giật ở frame 6–7 cho nhóm `gid=6..11`.
- **Phase 2 (tracking & `gid`):** Tiếp nhận toàn bộ `gid` `1..18` từ Minh tại frame gối 4, nối liên tục các Track qua khúc `4–9` và bàn giao đầy đủ sang khúc của Hiếu tại frame gối 9; đảm bảo cầu nối `Occluded` cho `gid=11` tại frame 4.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Đảm bảo tính nhất quán guideline cho cả nhóm, đặc biệt ở các ca che khuất dài (`gid=17, 18`) và phân loại xe MPV (`gid=4`).
- Rút ra kinh nghiệm không được vẽ kích thước cuboid co theo số điểm LiDAR quan sát được khi vật bị xe khác che một phần, mà phải dựa vào frame nhìn rõ nhất và giữ kích thước ổn định xuyên suốt Track.
