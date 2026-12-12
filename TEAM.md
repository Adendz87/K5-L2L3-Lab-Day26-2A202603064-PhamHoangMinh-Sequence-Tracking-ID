# Team

## Thông tin nhóm

- Tên nhóm:
- Lớp / Level:
- Repo nhóm: `K5-<Level>-DAY26-<TenNhom>-SequenceTrackingID`

## Thành viên

Số thứ tự (`STT`) trong bảng này phải khớp với tên tệp cá nhân `1.json`, `2.json`... và khúc frame theo [PHOI_HOP.md](PHOI_HOP.md).

| STT | Họ tên | MSSV | Email | Khúc (frame) | Vai trò |
| --: | ------ | ---- | ----- | ------------ | ------- |
|   1 | Minh   | Bổ sung | Bổ sung | 0–4       | Trưởng nhóm; ghép bài, quản lý repo |
|   2 | Phạm Vũ Tùng Dương | 2A202603319 | markettb89@gmail.com | 4–9       | Giữ guideline; ghi quyết định vào `QUYET_DINH.md` |
|   3 | Đào Duy Hiếu | 2A202603235 | duyh2934@gmail.com | 9–15      | Giữ sổ ID; cập nhật `SO_ID.csv` |
|   4 | Sơn    | 2A202603098 | 0917077890son@gmail.com | 15–24     | QC; kiểm hướng/kích thước, ghi `KIEM_CHEO.md`, tổng hợp báo cáo nhóm |

*(Nếu nhóm 5 hoặc 6 người, thêm dòng 5, 6 và cập nhật cột `Khúc (frame)` đúng theo bảng chia khúc trong `PHOI_HOP.md`.)*

## Phân công thực hiện

- **Cả 4 người đều phải labeling:** trong phút 20–40, mỗi người tự gán thử frame 0 và 12 để cả nhóm thống nhất cách làm. Sau đó, mỗi người tự labeling toàn bộ vật trong khúc frame được giao ở **cả Phase 1 (cuboid) và Phase 2 (tracking/gid)**; hai đầu khúc có 1 frame chồng lấp để đối chiếu.
- **Minh (STT 1, frame 0–4):** phụ trách repo và khung nộp. Trong phút 0–20, fork repo public đúng tên, mời thành viên, chép các mẫu sổ ra thư mục gốc, điền thông tin nhóm, commit khung ban đầu và gửi URL HTTPS để mọi người clone. Hướng dẫn từng thành viên tự tạo task CVAT `P1` từ backup trên máy mình; xác nhận đúng 25 frame, 5 lớp và task chưa có khối. Sau Phase 1, điều phối để từng người tạo task `P2` riêng trên CVAT của mình từ backup bản ghép.
- **Minh — ghép và chốt bài:** nhận các tệp cá nhân; chạy `tools/ghep.py`, xử lý toàn bộ dòng trong `khac_biet_p1.csv`/`khac_biet_p2.csv`, tạo và chép đúng tên `nop_bai/p1/nhom.json`/`nop_bai/p2/nhom.json`. Chạy `tools/kiem_tra.py` cho từng phase; push commit `Phase 1` trước phút 130 và không sửa `nop_bai/p1/` sau mốc đó. Trước khi push cuối, kiểm tra `git status --short`, đủ tệp và repo public.
- **Dương (STT 2, frame 4–9):** thống nhất cách nhận diện/lớp/hướng/kích thước; ghi các điểm cả nhóm đã chốt và ví dụ frame vào `QUYET_DINH.md`.
- **Hiếu (STT 3, frame 9–15):** theo dõi `gid` được cấp trong quá trình tracking; giữ `SO_ID.csv` nhất quán, phối hợp bàn giao `gid` tại frame gối.
- **Sơn (STT 4, frame 15–24):** phụ trách QC; theo dõi lỗi và trạng thái sửa trong `KIEM_CHEO.md`, rà hướng/kích thước ở frame gối. Sau khi ghép Phase 2, mở bản ghép trong CVAT, chọn `Color by → Instance`, rà đủ 25 frame (ưu tiên frame gối), kiểm tra Track/`gid` liên tục và trạng thái `Occluded`/`Outside`, rồi xác nhận lỗi đã được sửa. Tổng hợp `report/team/group_report.md`.
- **Kiểm chéo theo vòng:** Minh kiểm khúc Dương; Dương kiểm khúc Hiếu; Hiếu kiểm khúc Sơn; Sơn kiểm khúc Minh. Người phụ trách khúc tự sửa lỗi được ghi nhận. Mỗi người lưu bản xuất ban đầu vào `nop_bai/p1/goc/<STT>.json` và `nop_bai/p2/goc/<STT>.json` trước khi áp dụng sửa đổi kiểm chéo.
- **Bàn giao tệp cá nhân:** mỗi người nộp bản gốc trước kiểm chéo vào `nop_bai/p1/goc/<STT>.json` và `nop_bai/p2/goc/<STT>.json`, sau đó nộp bản đã sửa vào `nop_bai/p1/<STT>.json` và `nop_bai/p2/<STT>.json`. Không chỉnh sửa các tệp trong `goc/` sau khi lưu.
- **Cả nhóm:** Sơn tổng hợp báo cáo nhóm, gồm kết quả kiểm chéo và số liệu bất đồng trước/sau; mỗi người tạo `report/team/<MSSV>_<HoTen>.md`. Từng thành viên tự kiểm tra repo public và nộp link repo nhóm trên LMS trước hạn.

## Thông tin cần hoàn tất trước khi nộp

- Điền tên nhóm, Level, URL repo, MSSV và email của cả 4 người; giữ STT khớp với tên tệp `1.json`–`4.json`.
- Bảo đảm có đủ sổ ở thư mục gốc (`QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`), sản phẩm Phase 1/2, báo cáo nhóm và 4 báo cáo cá nhân.
- Dùng `tools/kiem_tra.py --phase 1 --so-nguoi 4` trước mốc Phase 1 và `tools/kiem_tra.py --phase 2 --so-nguoi 4` trước khi nộp cuối; chỉ push khi kiểm tra đạt `0 lỗi`.
- Không commit tệp backup/ghép `.zip`, dữ liệu giải nén CVAT, mật khẩu, token hoặc `.env`.

## Cá nhân

Mỗi thành viên đồng thời tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/<MSSV>_<HoTen>.md
```

Ví dụ: `report/team/20241234_NguyenVanAn.md`.

### <HoVaTen>-<MSSV>

- **STT & khúc phụ trách:** ...
- **Vai trò & phần việc cụ thể:** ...
- **Bằng chứng:** `nop_bai/p1/goc/<số>.json`, `nop_bai/p2/goc/<số>.json`, các dòng đã ghi trong `QUYET_DINH.md` / `KIEM_CHEO.md` / `SO_ID.csv`.
