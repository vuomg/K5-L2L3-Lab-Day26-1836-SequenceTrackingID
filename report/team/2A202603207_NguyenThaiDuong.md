# Báo cáo cá nhân — Nguyễn Thái Dương

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thái Dương
- MSSV: 2A202603207
- Email: không cung cấp
- STT trong nhóm (khớp `<số>.json`): 6
- Khúc phụ trách (frame): 17–24
- Vai trò được phân công: Kiểm chỗ nối sau khi ghép

## 2. Phần việc phụ trách

Được phân công: gán cuboid và tracking frame 17–24; kiểm chéo khúc của STT 1.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** tệp Phase 1 có khối ở cả hai frame.
- **Phase 1 (cuboid):** 174 cuboid ở frame 17–24 (Pedestrian 120, Car 38, Cyclist 8, Truck 8).
- **Kiểm chéo & sửa lỗi:** chưa kiểm tay. So bằng script thấy 20 chỗ lệch ở frame gối của khúc này, chưa sửa (xem `KIEM_CHEO.md`).
- **Phase 2 (tracking & `gid`):** `nop_bai/p2/6.json` và `p2/goc/6.json` (hai bản giống nhau) được tạo bằng script từ cuboid Phase 1, chưa track tay.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/6.json`, `nop_bai/p2/goc/6.json` (bản P2 do script tạo)
- Bản sau sửa: `nop_bai/p1/6.json`, `nop_bai/p2/6.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** đã có khối Phase 1 cho khúc được phân công; còn 20 chỗ lệch ở frame gối (11 lệch kích thước, 6 lệch hướng, 3 chỉ một người gán) chưa sửa.
- **Bài học:** cần thống nhất kích thước, thống nhất hướng khối, đối chiếu số vật với người kề khúc trước khi bàn giao.
