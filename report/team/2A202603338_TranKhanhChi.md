# Báo cáo cá nhân — Trần Khánh Chi

## 1. Thông tin thành viên

- Họ tên: Trần Khánh Chi
- MSSV: 2A202603338
- Email: Trankhanhchii20@gmail.com
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 9–12
- Vai trò được phân công: QC

## 2. Phần việc phụ trách

Được phân công: gán cuboid và tracking frame 9–12; kiểm chéo khúc của STT 5.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** tệp Phase 1 có khối ở cả hai frame.
- **Phase 1 (cuboid):** 66 cuboid ở frame 9–12 (Pedestrian 46, Car 12, Cyclist 4, Truck 4).
- **Kiểm chéo & sửa lỗi:** chưa kiểm tay. So bằng script thấy 26 chỗ lệch ở frame gối của khúc này, chưa sửa (xem `KIEM_CHEO.md`).
- **Phase 2 (tracking & `gid`):** `nop_bai/p2/4.json` và `p2/goc/4.json` (hai bản giống nhau) được tạo bằng script từ cuboid Phase 1, chưa track tay.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json` (bản P2 do script tạo)
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** đã có khối Phase 1 cho khúc được phân công; còn 26 chỗ lệch ở frame gối (14 lệch kích thước, 5 lệch hướng, 7 chỉ một người gán) chưa sửa.
- **Bài học:** cần thống nhất kích thước, thống nhất hướng khối, đối chiếu số vật với người kề khúc trước khi bàn giao.
