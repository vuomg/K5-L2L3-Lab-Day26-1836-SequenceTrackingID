# Phân công nhóm 6 người — Day 26

## Bảng phân công

| STT | Thành viên | Khúc frame | Vai trò | Kiểm chéo khúc của |
|---:|---|---|---|---|
| 1 | Ngo Tri Anh | 0–3 | Trưởng nhóm | STT 2 (frame 3–6) |
| 2 | Nguyễn Quốc Vương | 3–6 | Giữ sổ ID, ghép tệp, viết báo cáo nhóm | STT 3 (frame 6–9) |
| 3 | Dũng Nguyễn | 6–9 | Giữ guideline | STT 4 (frame 9–12) |
| 4 | Trần Khánh Chi | 9–12 | QC | STT 5 (frame 12–17) |
| 5 | Kiều Xuân Bắc | 12–17 | Kiểm hướng và kích thước | STT 6 (frame 17–24) |
| 6 | Nguyễn Thái Dương | 17–24 | Kiểm chỗ nối sau khi ghép | STT 1 (frame 0–3) |

`STT` cũng là tên tệp của mỗi người: `1.json` đến `6.json`.

## Việc theo vai

| Thành viên | Việc riêng của vai |
|---|---|
| Anh | Quản lý repo và `TEAM.md`, push, nộp form Phase 1 |
| Vương | Giữ `SO_ID.csv` (`gid`, lớp, mô tả, frame đầu, frame cuối, người cấp); chạy `tools/ghep.py` và `tools/kiem_tra.py`; viết `report/team/group_report.md` |
| Dũng | Ghi các điểm nhóm đã chốt vào `QUYET_DINH.md` |
| Chi | Giữ `KIEM_CHEO.md`, rà cột "Đã sửa" (mỗi người tự ghi lỗi mình tìm được) |
| Bắc | Rà hướng và kích thước ở frame gối và trong `khac_biet*.csv` |
| Dương | Mở bản ghép, bật **Color by → Instance**, tua 25 frame và báo chỗ đổi màu hoặc mất vật |

## Việc ai cũng làm

| Phút | Việc |
|---|---|
| 0–20 | Chấp nhận lời mời GitHub, clone repo, tạo task `P1` |
| 20–40 | Tự gán frame 0 và 12, so với cả nhóm |
| 40–110 | Phase 1: gán cuboid khúc của mình, lưu `nop_bai/p1/<STT>.json` và `nop_bai/p1/goc/<STT>.json` |
| 110–130 | Kiểm chéo, sửa lỗi khúc của mình; push `Phase 1` trước phút 130 |
| 140–200 | Phase 2: nối Track, điền `gid`, lưu `nop_bai/p2/<STT>.json` và `nop_bai/p2/goc/<STT>.json` |
| 200–225 | Sửa lỗi ở chỗ nối sau khi ghép |
| 225–240 | Viết `report/team/<MSSV>_<HoTen>.md`, tự nộp link repo lên LMS |

## Lưu ý

- **Không sửa tệp trong `goc/`** sau khi đã lưu. Điểm cá nhân chấm trên bản này.
- **Frame gối 3, 6, 9, 12, 17:** hai người cạnh nhau so từng vật. Bản ghép lấy khối của người có STT nhỏ hơn.
- **Cấp `gid` ở Phase 2:** làm lần lượt từ STT 1 đến STT 6. Người sau lấy `gid` của vật ở frame gối rồi mới cấp số mới.

Chi tiết thao tác xem [HUONG_DAN.md](HUONG_DAN.md), quy tắc gán xem [GUIDELINE.md](GUIDELINE.md).
