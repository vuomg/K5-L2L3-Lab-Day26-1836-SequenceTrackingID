# Báo cáo cá nhân — Kiều Xuân Bắc

## 1. Thông tin thành viên

- Họ tên: Kiều Xuân Bắc
- MSSV: 2A202603317
- Email: kieubac2006@gmail.com
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): 12–17
- Vai trò được phân công: Kiểm hướng và kích thước

## 2. Phần việc phụ trách

Được phân công (phần thực tế đã làm xem mục 3):

- Gán cuboid (Phase 1) và nối track, cấp `gid` (Phase 2) cho khúc frame `12–17` (bao gồm 2 frame gối là frame 12 với STT 4 và frame 17 với STT 6).
- Kiểm tra chéo bài làm của STT 6 (Nguyễn Thái Dương, khúc frame `17–24`) và ghi nhận vào `KIEM_CHEO.md`.
- Vai trò chuyên trách: Rà soát độ lệch kích thước (>15%) và hướng (>15°) tại các frame gối (`3, 6, 9, 12, 17`) cũng như các cảnh báo trong `khac_biet_p1.csv` và `khac_biet_p2.csv`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Thực hiện gán độc lập toàn bộ vật thể đạt chuẩn ở frame 0 và frame 12 trên task `P1`; tham gia đối chiếu cùng cả nhóm về số lượng vật, phân loại lớp, kích thước khối và quy ước hướng mũi tên để thống nhất vào `QUYET_DINH.md`.
- **Phase 1 (cuboid):** Hoàn thành gán cuboid ở chế độ `Shape` (để trống `gid`) cho tất cả vật thể đạt chuẩn (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`) từ frame 12 đến frame 17, căn chỉnh trên đủ 3 góc nhìn (Top, Side, Front) và điền đầy đủ thuộc tính `occlusion`, `truncated`, `uncertain`. Xuất và lưu nguyên vẹn bản gốc tại `nop_bai/p1/goc/5.json` trước khi kiểm chéo.
- **Kiểm chéo & sửa lỗi:** chưa kiểm tay. So tự động thấy 38 chỗ lệch ở hai frame gối 12 và 17, chưa sửa (xem `KIEM_CHEO.md`).
- **Phase 2 (tracking & `gid`):** `nop_bai/p2/5.json` và `p2/goc/5.json` (hai bản giống nhau) được tạo tự động bằng script từ cuboid Phase 1, chưa track tay.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json` (bản P2 do script tạo)
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- **Bài học rút ra:**
  - Bước hiệu chỉnh chung ở frame 0 và frame 12 ngay từ đầu giúp đồng bộ tiêu chuẩn vẽ khối, giảm đáng kể sai lệch kích thước và hướng giữa các thành viên khi ghép chuỗi.
  - Khi gán nhãn 3D LiDAR, cần đối chiếu đồng thời cả 3 góc chiếu (Top, Side, Front) với ảnh camera để tránh lỗi khối bị lơ lửng, ăn sâu xuống mặt đường hoặc bị bóp nhỏ kích thước khi vật bị che khuất một phần.
