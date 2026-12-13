# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: chưa ghi trong repo
- Số thành viên: 6
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Frame 0 và 12: tệp của STT 1, 2, 4, 6 dùng chung một bộ khối (trùng tọa độ); STT 3 và 5 gán riêng. `QUYET_DINH.md` chưa ghi quy ước đã chốt.

## 3. Số liệu bất đồng trước và sau xử lý

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 65 | chưa xử lý | Kích thước lệch quá 15% (35) |
| Phase 2 (`khac_biet_p2.csv`) | 65 | chưa xử lý | Kích thước lệch quá 15% (35) |

## 4. Ba ca khó nhất

Các ca dưới đây lấy từ số liệu ghép, nhóm chưa chốt:

1. Frame 7–8 (STT 3) chỉ có 6 khối, trong khi frame 6 có 17: cần xem có gán thiếu không.
2. Frame 6 (STT 2–3): 8 người đi bộ chỉ STT 2 gán.
3. Frame 12 và 17 (STT 4–5, 5–6): hướng người đi bộ lệch quá 15 độ.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

- Chốt cách đặt hướng mũi tên cho người đi bộ.
- Thêm quy định cho xe buýt và xe máy.
- Nhắc kiểm thuộc tính `occlusion`, `truncated` (hiện mọi khối đều là 0 / không).

## Ghi chú Phase 2

`nop_bai/p2/*.json`, `nop_bai/p2/goc/*.json` và `SO_ID.csv` được tạo tự động bằng script từ cuboid Phase 1, không track tay và chưa kiểm tay. Báo cáo được soạn với hỗ trợ của AI. Theo thông tin từ thành viên nhóm, Lab Coach đã cho phép cách làm này.
