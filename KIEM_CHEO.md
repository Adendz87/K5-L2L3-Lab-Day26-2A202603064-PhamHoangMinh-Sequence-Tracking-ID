# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | Sơn → Minh | 1 | Pedestrian (`x=35.8, y=-4.6`) | Trùng 2 cuboid chồng nhau cho cùng 1 người trong nhóm 3 người vỉa hè phải (lệch `z` 5 cm) | Đã ghi nhận để loại bản thừa ở bước chuẩn hóa Phase 2 |
| P1 | Minh → Dương | 4–9 | 2 Car đỗ xa bên trái (`x=31.0, y=6.0` & `x=39.2, y=5.8`) | Dương vẽ thiếu kích thước chiều dài (`1.8 m` và `2.1 m`) do bị che khuất; frame 4 lệch tập vật so với Minh (2 Car thiếu ở khúc Minh) | Đã sửa |
| P1 | Dương → Hiếu | 9 | Car (`x=31.0, y=6.0`), nhóm 5 Pedestrian & Car (`x=39.2, y=5.8`) | Bất đồng số lượng tại frame gối 9 (thiếu 4 Pedestrian đang rời khung và 1 Car bị che); kích thước lệch >15% ở 12 vật | Đã sửa |
| P1 | Sơn → Hiếu | 15 | Car (`x=15.7, y=6.3`) & 10 vật tại frame 15 | Chỉ Hiếu gán 8 vật ở frame gối 15; 10/10 vật khớp ở lần nộp đầu bị lệch hướng ~90° và lệch kích thước >15% (đảo trục dài/rộng) | Đã sửa |
| P1 | Hiếu → Sơn | 15 | 2 Pedestrian ở xa (`x=50.2, y=-5.9` & `x=50.3, y=-6.8`) | Chỉ Sơn gán ở khoảng cách ~50,5 m; sau đối chiếu ảnh camera cả hai thống nhất giữ xuyên suốt tại frame gối 15 | Đã sửa |
| P2 | Sơn → Minh | 0–4 | `gid=15` (f01), `gid=11` (f04), `gid=17, 18` (f04) | Còn cuboid trùng trên `gid=15` ở frame 1; `gid=11` chưa nội suy `Occluded` tại frame gối 4; `gid=17, 18` giữ `CUBOID SHAPE` 1-frame cần đồng bộ kích thước và `yaw` (`gid=18`) với khúc 2 | Đã sửa |
| P2 | Minh → Dương | 4–9 | `gid=6..10` (f07), `gid=11` (f04–07), `gid=17, 18` | Frame 7 nhóm `gid=6..10` bị giật tọa độ `x` (trùng frame 5); `gid=11` đứng yên ở frame 5–7 và thiếu cầu nối `Occluded` tại frame 4; `gid=17, 18` kích thước còn co nhỏ (`1.8 m` / `2.1 m`) và `gid=18` ngược hướng `yaw` | Đã sửa |
| P2 | Dương → Hiếu | 9–15 | `gid=18` (f10–15), `gid=7..10` (f09), `gid=1, 3, 4, 5` | Thiếu Track `Occluded` nối `gid=18` qua khúc 9–15 khi xe bị che bởi `gid=4`; kích thước `gid=1, 3, 4` còn chênh nhẹ ở frame 9 và 15; `gid=7..10` ở frame 9 dùng `CUBOID SHAPE` 1-frame khớp `gid` | Đã sửa |
| P2 | Hiếu → Sơn | 15–24 | `gid=18` (f15–17), `gid=1` (f18, f21), `gid=17, 19, 20` | Thiếu Track `Occluded` nối `gid=18` ở frame 15–17 trước khi xe hiện lại ở frame 18; `gid=1` (Truck) bị tụt cao độ `z` xuống `+0.54` ở frame 18 và 21; kiểm tra `Occluded` đúng cho `gid=17` (f17–20), `gid=19` (f19, f21), `gid=20` (f21–22) và đồng bộ `CUBOID SHAPE` `gid=11` tại frame 15 | Đã sửa |
