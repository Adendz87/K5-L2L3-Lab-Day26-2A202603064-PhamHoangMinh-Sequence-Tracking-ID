# Báo cáo cá nhân — Nguyễn Hồng Sơn - 2A202603098

## 1. Thông tin thành viên

- Họ tên: Nguyễn Hồng Sơn
- MSSV: 2A202603098
- Email: 0917077890son@gmail.com
- Git: NguyenHongSon
- STT trong nhóm (khớp `<số>.json`): 4 (`4.json`)
- Khúc phụ trách (frame): `15–24` (gối frame 15 với STT 3)
- Vai trò trong nhóm: QC; kiểm hướng/kích thước, ghi `KIEM_CHEO.md`, tổng hợp báo cáo nhóm

## 2. Phần việc phụ trách

- Phụ trách kiểm soát chất lượng (QC) toàn chuỗi, theo dõi lỗi và trạng thái khắc phục trong `KIEM_CHEO.md`, rà soát độ ổn định kích thước/hướng và trạng thái `Occluded`/`Outside` qua bản ghép `Color by → Instance`.
- Thực hiện gán nhãn Phase 1 (cuboid) và Phase 2 (tracking & `gid`) cho khúc frame `15–24`.
- Kiểm chéo khúc `0–4` của STT 1 (Phạm Hoàng Minh) ở cả Phase 1 và Phase 2.
- Tổng hợp báo cáo nhóm `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và 12, đóng góp quy ước nhận diện độ dốc mặt đường ở đoạn cuối và cách đặt `Occluded` khi vật khuất sau cột biển báo hoặc xe đối diện.
- **Phase 1 (cuboid):** Hoàn thành 91 cuboid trong khúc `15–24` (`nop_bai/p1/goc/4.json` và `nop_bai/p1/4.json`), bám theo độ dốc tăng dần của mặt đường (`z` từ `-0.1` lên `+2.1` m) ở các vật di chuyển xa (`gid=1, 14, 15, 16, 19, 20`).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc của Minh (phát hiện 2 cuboid chồng nhau trên `gid=15` ở frame 1) và hỗ trợ rà lỗi lệch trục/hướng ở frame 15 với Hiếu. Tiếp nhận phản hồi từ Hiếu để bổ sung cầu nối `Occluded` cho `gid=18` ở frame `15–17` trước khi xe xuất hiện lại ở frame 18, đồng thời sửa 2 frame bị tụt cao độ `z` của `gid=1` (Truck) ở frame 18 và frame 21.
- **Phase 2 (tracking & `gid`):** Tiếp nhận toàn bộ `gid` từ Hiếu tại frame 15 (bao gồm `CUBOID SHAPE` 1-frame cho `gid=11`), xử lý trọn vẹn 3 cụm che khuất dài trong khúc `15–24`: `gid=17` (`Occluded` f17–20), `gid=18` (`Occluded` f15–17), `gid=19` (`Occluded` f19, f21) và `gid=20` (`Occluded` f21–22); rà toàn bộ 20 Track sau ghép và tổng hợp `report/team/group_report.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `KIEM_CHEO.md`, `report/team/group_report.md`

## 5. Tự đánh giá và bài học rút ra

- Hoàn thành tốt vai trò QC và khúc cuối có nhiều trường hợp khuất hoàn toàn lẫn thay đổi độ cao `z`.
- Rút ra bài học cần kiểm tra mặt cắt Side/Front ở các frame cuối khi mặt đường dốc để tránh rơi cao độ cục bộ tại từng frame đơn lẻ (`f18`, `f21`), và rà lại toàn bộ chuỗi bằng chế độ `Color by → Instance` sau mỗi lần ghép.
