# Báo cáo cá nhân — Đào Duy Hiếu - 2A202603235

## 1. Thông tin thành viên

- Họ tên: Đào Duy Hiếu
- MSSV: 2A202603235
- Email: duyh2934@gmail.com
- Git: DaoDuyHieu
- STT trong nhóm (khớp `<số>.json`): 3 (`3.json`)
- Khúc phụ trách (frame): `9–15` (gối frame 9 với STT 2, gối frame 15 với STT 4)
- Vai trò trong nhóm: Giữ sổ ID; cập nhật `SO_ID.csv`

## 2. Phần việc phụ trách

- Quản lý sổ định danh `SO_ID.csv`, theo dõi việc bàn giao `gid` từ STT 2 tại frame 9, cấp `gid` mới cho các đối tượng xuất hiện trong khúc `9–15` và bàn giao tiếp cho STT 4 tại frame 15.
- Thực hiện gán nhãn Phase 1 (cuboid) và Phase 2 (tracking & `gid`) cho khúc frame `9–15`.
- Kiểm chéo khúc `15–24` của STT 4 (Nguyễn Hồng Sơn) ở cả Phase 1 và Phase 2.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và frame 12 (trong đó frame 12 nằm trực tiếp trong khúc phụ trách), cùng nhóm chốt cách nhận diện `Cyclist` (`gid=5`) khi sắp rời khỏi khung ở frame 13 và phân biệt 3 người đi bộ ngược chiều trên vỉa hè phải (`gid=14, 15, 16`).
- **Phase 1 (cuboid):** Hoàn thành 85 cuboid ở bản gốc `nop_bai/p1/goc/3.json` và 90 cuboid sau khi kiểm chéo ở `nop_bai/p1/3.json`, xử lý kịp thời các vật rời khung giữa đoạn (`gid=2` hết ở f12, `gid=5` hết ở f13, `gid=6` hết ở f11, `gid=11` hết ở f15).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `15–24` của Sơn, phát hiện 2 người đi bộ ở xa (`x≈50 m`) tại frame 15 để hai bên đối chiếu camera và thống nhất giữ đồng bộ; ở Phase 2 phát hiện thiếu cầu nối `Occluded` cho `gid=18` ở frame 15–17 và lỗi tụt cao độ `z` của `gid=1` (Truck) ở frame 18 và 21. Đồng thời tiếp nhận góp ý của Sơn để sửa lỗi đảo trục dài/rộng ở bản đầu và bổ sung đủ vật tại frame gối 15.
- **Phase 2 (tracking & `gid`):** Tiếp nhận `gid` `1..18` tại frame 9 (gồm 4 `CUBOID SHAPE` 1-frame `gid=7..10` tại frame 9), cấp mới `gid=19` và `gid=20` cho 2 người đi bộ xuất hiện từ frame 14, bật `Occluded` cho `gid=11` tại frame 11 và nội suy `Occluded` xuyên suốt frame `10–15` cho `gid=18`; hoàn thiện đầy đủ 20 dòng chuẩn trong `SO_ID.csv`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Quản lý tốt việc cấp mới và bàn giao `gid` tại hai đầu khúc gối (`frame 9` và `frame 15`), giữ `SO_ID.csv` khớp chính xác 100% với `nop_bai/p2/nhom.json`.
- Rút kinh nghiệm cần kiểm tra kỹ hệ trục dài/rộng (`dx`/`dy`) và `yaw` trên hình chiếu Top trước khi xuất JSON, đồng thời duy trì Track `Occluded` ngay cả khi vật biến mất xuyên qua toàn bộ khúc của mình (`gid=18` ở f10–15).
