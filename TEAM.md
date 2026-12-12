# Team

## Thông tin nhóm

- Tên nhóm: Nhóm Phạm Hoàng Minh
- Lớp / Level: K5 - L2L3
- Repo nhóm: `K5-L2L3-Lab-Day26-2A202603064-PhamHoangMinh-Sequence-Tracking-ID` (`https://github.com/Adendz87/K5-L2L3-Lab-Day26-2A202603064-PhamHoangMinh-Sequence-Tracking-ID`)

## Thành viên

Số thứ tự (`STT`) trong bảng này phải khớp với tên tệp cá nhân `1.json`, `2.json`... và khúc frame theo [PHOI_HOP.md](PHOI_HOP.md).

| STT | Họ tên | MSSV | Email | Git | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | --- | ------------ | ------- |
|   1 | Phạm Hoàng Minh | 2A202603064 | hminhvnc@gmail.com | AdenDz87 | 0–4 | Trưởng nhóm; ghép bài, quản lý repo |
|   2 | Phạm Vũ Tùng Dương | 2A202603319 | markettb89@gmail.com | Poseidon | 4–9 | Giữ guideline; ghi quyết định vào `QUYET_DINH.md` |
|   3 | Đào Duy Hiếu | 2A202603235 | duyh2934@gmail.com | DaoDuyHieu | 9–15 | Giữ sổ ID; cập nhật `SO_ID.csv` |
|   4 | Nguyễn Hồng Sơn | 2A202603098 | 0917077890son@gmail.com | NguyenHongSon | 15–24 | QC; kiểm hướng/kích thước, ghi `KIEM_CHEO.md`, tổng hợp báo cáo nhóm |

## Phân công thực hiện

- **Cả 4 người đều phải labeling:** trong phút 20–40, mỗi người tự gán thử frame 0 và 12 để cả nhóm thống nhất cách làm. Sau đó, mỗi người tự labeling toàn bộ vật trong khúc frame được giao ở **cả Phase 1 (cuboid) và Phase 2 (tracking/gid)**; hai đầu khúc có 1 frame chồng lấp để đối chiếu.
- **Minh (STT 1, frame 0–4):** phụ trách repo và khung nộp. Trong phút 0–20, fork repo public đúng tên, mời thành viên, chép các mẫu sổ ra thư mục gốc, điền thông tin nhóm, commit khung ban đầu và gửi URL HTTPS để mọi người clone. Hướng dẫn từng thành viên tự tạo task CVAT `P1` từ backup trên máy mình; xác nhận đúng 25 frame, 5 lớp và task chưa có khối. Sau Phase 1, điều phối để từng người tạo task `P2` riêng trên CVAT của mình từ backup bản ghép.
- **Minh — ghép và chốt bài:** nhận các tệp cá nhân; chạy `tools/ghep.py`, xử lý toàn bộ dòng trong `khac_biet_p1.csv`/`khac_biet_p2.csv`, tạo và chép đúng tên `nop_bai/p1/nhom.json`/`nop_bai/p2/nhom.json`. Chạy `tools/kiem_tra.py` cho từng phase; push commit `Phase 1` và không sửa `nop_bai/p1/` sau khi chốt. Trước khi push cuối, kiểm tra `git status --short`, đủ tệp và repo public.
- **Dương (STT 2, frame 4–9):** thống nhất cách nhận diện/lớp/hướng/kích thước; ghi các điểm cả nhóm đã chốt và ví dụ frame vào `QUYET_DINH.md`.
- **Hiếu (STT 3, frame 9–15):** theo dõi `gid` được cấp trong quá trình tracking; giữ `SO_ID.csv` nhất quán, phối hợp bàn giao `gid` tại frame gối.
- **Sơn (STT 4, frame 15–24):** phụ trách QC; theo dõi lỗi và trạng thái sửa trong `KIEM_CHEO.md`, rà hướng/kích thước ở frame gối. Sau khi ghép Phase 2, mở bản ghép trong CVAT, chọn `Color by → Instance`, rà đủ 25 frame (ưu tiên frame gối), kiểm tra Track/`gid` liên tục và trạng thái `Occluded`/`Outside`, rồi xác nhận lỗi đã được sửa. Tổng hợp `report/team/group_report.md`.
- **Kiểm chéo theo vòng:** Minh kiểm khúc Dương; Dương kiểm khúc Hiếu; Hiếu kiểm khúc Sơn; Sơn kiểm khúc Minh. Người phụ trách khúc tự sửa lỗi được ghi nhận. Mỗi người lưu bản xuất ban đầu vào `nop_bai/p1/goc/1.json`–`4.json` và `nop_bai/p2/goc/1.json`–`4.json` trước khi áp dụng sửa đổi kiểm chéo.
- **Bàn giao tệp cá nhân:** mỗi người nộp bản gốc trước kiểm chéo vào `nop_bai/p1/goc/` và `nop_bai/p2/goc/`, sau đó nộp bản đã sửa vào `nop_bai/p1/` và `nop_bai/p2/`. Không chỉnh sửa các tệp trong `goc/` sau khi lưu.
- **Cả nhóm:** Sơn tổng hợp báo cáo nhóm, gồm kết quả kiểm chéo và số liệu bất đồng trước/sau; mỗi người tạo báo cáo cá nhân trong `report/team/`. Từng thành viên tự kiểm tra repo public và nộp link repo nhóm trên LMS trước hạn.

## Cá nhân

### Phạm Hoàng Minh - 2A202603064

- **STT & khúc phụ trách:** STT 1 — Frame `0–4` (gối frame 4 với STT 2).
- **Vai trò & phần việc cụ thể:** Trưởng nhóm; thiết lập repo public, điều phối hiệu chỉnh frame 0 & 12, gán nhãn Phase 1 và Phase 2 (cấp `gid` 1–18), kiểm chéo khúc STT 2, chạy `tools/ghep.py` và `tools/kiem_tra.py`.
- **Bằng chứng:** `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `KIEM_CHEO.md`, `report/team/2A202603064_PhamHoangMinh.md`.

### Phạm Vũ Tùng Dương - 2A202603319

- **STT & khúc phụ trách:** STT 2 — Frame `4–9` (gối frame 4 với STT 1, frame 9 với STT 3).
- **Vai trò & phần việc cụ thể:** Giữ guideline; tổng hợp các ca khó và quy ước nhóm vào `QUYET_DINH.md`, gán nhãn Phase 1 và Phase 2 (tiếp nhận `gid` 1–18), kiểm chéo khúc STT 3.
- **Bằng chứng:** `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`, `QUYET_DINH.md`, `KIEM_CHEO.md`, `report/team/2A202603319_PhamVuTungDuong.md`.

### Đào Duy Hiếu - 2A202603235

- **STT & khúc phụ trách:** STT 3 — Frame `9–15` (gối frame 9 với STT 2, frame 15 với STT 4).
- **Vai trò & phần việc cụ thể:** Giữ sổ ID; quản lý và cập nhật `SO_ID.csv` (tiếp nhận `gid` 1–18, cấp mới `gid` 19–20), gán nhãn Phase 1 và Phase 2, kiểm chéo khúc STT 4.
- **Bằng chứng:** `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`, `SO_ID.csv`, `KIEM_CHEO.md`, `report/team/2A202603235_DaoDuyHieu.md`.

### Nguyễn Hồng Sơn - 2A202603098

- **STT & khúc phụ trách:** STT 4 — Frame `15–24` (gối frame 15 với STT 3).
- **Vai trò & phần việc cụ thể:** QC; kiểm tra hướng/kích thước và ghi nhận kiểm chéo vào `KIEM_CHEO.md`, gán nhãn Phase 1 và Phase 2 (xử lý các Track dài và bị che ở đoạn cuối), kiểm chéo khúc STT 1, tổng hợp `report/team/group_report.md`.
- **Bằng chứng:** `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`, `KIEM_CHEO.md`, `report/team/group_report.md`, `report/team/2A202603098_NguyenHongSon.md`.
