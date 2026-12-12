# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---:|---|---|---|---|
| 1 | Frame 0 và 12, toàn bộ vật | Khi nào gán vật? | Chỉ gán vật nhìn thấy trong ảnh camera, cách cảm biến không quá 40 m và có ít nhất 10 điểm LiDAR. | Cả nhóm |
| 2 | Tất cả frame, xe và người | Vẽ cuboid thế nào? | Cuboid ôm sát thân vật, đáy chạm mặt đường; hướng mũi xe hoặc hướng mặt người; không co khối theo phần bị che. | Cả nhóm |
| 3 | Frame 15, 2 Pedestrian ở khoảng 50,5 m | Có giữ vật chỉ thấy trong point cloud nhưng vượt 40 m không? | Không gán vì vượt phạm vi 40 m theo guideline. | Cả nhóm |
| 4 | Frame 15, các vật ở frame gối | Xử lý bất đồng giữa hai người thế nào? | Đối chiếu ảnh camera và point cloud; người phụ trách khúc sửa file làm việc, giữ bản gốc trong `goc/`. | Cả nhóm |
