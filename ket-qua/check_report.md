# Bảng đúng/sai của bộ kiểm tra · Day 27 (Nhóm N73 · Nhánh B)

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `cam03`, frame 8–19 (`1.10 deg`). Ghi nhận hỗn hợp trên `cam03` frame 10: `ID8` (xe chạy) lệch sang trái, `ID1` (xe đỗ) lệch nhẹ sang trái gần như khớp, các box khác lệch khác hướng |
| moving_only | sequence_03 | 1 | 0 | 0 | 0 | chua_xem | `cam05`, frame 0–9 (`moving-static 9.7 px`) |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track_id=5`, frame 0–19 (`l=9.50 w=1.77 h=1.50`), cuboid rộng đầu và đuôi, L quá dài |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `track_id=3`, frame 10–19 (`25% vs first frames`), cuboid bị rộng về phía đầu và đuôi |
| yaw_flip | sequence_03 | 1 | 0 | 0 | 0 | chua_xem | `track_id=2`, frame 6–9 (`180 deg`) |
| implied_speed | sequence_03 | 2 | 0 | 0 | 0 | chua_xem | `track_id=4, 6`, frame 11–12 (`84 m/s`, tráo ID) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | `track_id=90` trong `labels.json` (hiển thị track #11 trên CVAT), frame 4–11 (`< 10 pts`, thực tế `0 pts`), hộp trống trơn (box ma / ghost) |
| floating | sequence_01..04 | 0 | 0 | 0 | 0 | 0/0 | Luật Nhánh B (`z_bottom` thực tế `-1.900..-1.705 m`, không vượt `0.3 m`) |
| point_drop | sequence_01..04 | 0 | 0 | 0 | 0 | 0/0 | Luật Nhánh B (không có track tụt điểm đột ngột < 50% trung vị) |

## Sequence sạch và đánh giá ngưỡng
- **`sequence_02`** có `0` cờ báo. Không cần nới hay siết thêm ngưỡng vì toàn bộ chỉ số đều nằm sâu trong vùng an toàn (`calib_deg <= 0.379°`, chênh lệch xe chạy–xe đỗ `0.43–1.46 px`, `size_cv = 0.0`, `max_yaw_jump_deg = 0.0°`, tốc độ bước `<= 14.07 m/s`, số điểm LiDAR `>= 336`).

## Bảng độ lệch trung vị xe đỗ / xe chạy theo từng camera (Nhánh B)

| Sequence | Camera | Trung vị xe đỗ (px) | Trung vị xe chạy (px) | Chênh lệch `moving - static` (px) | Nhận định sơ bộ |
| --- | --- | ---: | ---: | ---: | --- |
| sequence_01 | cam01 | 2.41 | 2.01 | -0.40 | Khớp |
| sequence_01 | cam03 | 15.84 | 13.28 | -2.57 | Lệch cả 2 nhóm (`calib_step` từ frame 8: `1.10 deg`) |
| sequence_01 | cam05 | 2.44 | 2.15 | -0.29 | Khớp |
| sequence_02 | cam01 | 1.70 | 2.31 | +0.61 | Khớp (sạch) |
| sequence_02 | cam03 | 1.60 | 3.06 | +1.46 | Khớp (sạch) |
| sequence_02 | cam05 | 2.07 | 2.50 | +0.43 | Khớp (sạch) |
| sequence_03 | cam01 | 2.19 | 1.71 | -0.48 | Khớp |
| sequence_03 | cam03 | 2.05 | 2.23 | +0.17 | Khớp |
| sequence_03 | cam05 | 2.08 | 9.59 | +7.51 | Xe đỗ khớp, xe chạy lệch (`moving_only` frame 0–9: `9.7 px`) |
| sequence_04 | cam01 | 2.58 | 2.09 | -0.50 | Khớp |
| sequence_04 | cam03 | 1.79 | 2.92 | +1.12 | Khớp |
| sequence_04 | cam05 | 3.08 | 2.31 | -0.78 | Khớp |

## Phân biệt đồng bộ và calibration
- **Calibration (`sequence_01`, `cam03`, frame 8–19):** Xe đỗ lệch trung vị `15.84 px`, xe chạy lệch trung vị `13.28 px` (cả hai nhóm đều lệch ~`1.10°`). Trên CVAT tại frame 10 (`cam03`), P1 ghi nhận `track_id=8` (xe chạy) lệch sang trái, `track_id=1` (xe đỗ) lệch nhẹ sang trái gần như khớp, các box khác lệch khác hướng.
- **Đồng bộ thời gian (`sequence_03`, `cam05`, frame 0–9):** Xe đỗ khớp (`2.08 px`), xe chạy lệch hẳn (`9.59 px`, riêng frame 0–9 chênh `9.7 px`). *(Chờ P3 điền `track_id` cụ thể sau khi xem trên CVAT.)*
