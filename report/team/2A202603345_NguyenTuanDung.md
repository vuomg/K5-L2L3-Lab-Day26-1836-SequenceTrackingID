# Báo cáo cá nhân — Nguyễn Tuấn Dũng

## 1. Thông tin thành viên

- Họ tên: Nguyễn Tuấn Dũng
- MSSV: 2A202603345
- Email: không cung cấp
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 6–9
- Vai trò được phân công: Giữ guideline

## 2. Phần việc phụ trách

Được phân công: gán cuboid và tracking frame 6–9; kiểm chéo khúc của STT 4.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** tệp Phase 1 có khối ở cả hai frame.
- **Phase 1 (cuboid):** 35 cuboid ở frame 6–9 (Pedestrian 15, Car 12, Truck 4, Cyclist 4).
- **Kiểm chéo & sửa lỗi:** chưa kiểm tay. So bằng script thấy 23 chỗ lệch ở frame gối của khúc này, chưa sửa (xem `KIEM_CHEO.md`).
- **Phase 2 (tracking & `gid`):** `nop_bai/p2/3.json` và `p2/goc/3.json` (hai bản giống nhau) được tạo bằng script từ cuboid Phase 1, chưa track tay.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json` (bản P2 do script tạo)
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác (nếu có): `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- **Tự đánh giá:** đã có khối Phase 1 cho khúc được phân công; còn 23 chỗ lệch ở frame gối (14 lệch kích thước, 9 chỉ một người gán) chưa sửa.
- **Bài học:** cần thống nhất kích thước, đối chiếu số vật với người kề khúc trước khi bàn giao.
