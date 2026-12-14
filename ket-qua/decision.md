# Quyết định bàn giao Camera–LiDAR của nhóm N73

**Bàn giao trọn sequence 02.** Với bốn sequence còn lại, chỉ giữ lại những camera, đoạn thời gian và nhãn có tên dưới đây. Giao các phần độc lập đã đạt kiểm tra. Khi một đầu ra cần cả ảnh lẫn nhãn, cả hai phần phải đạt trước khi giao.

## 1. Camera và đồng bộ

| Sequence | Phạm vi | Quyết định | Bằng chứng | Điều kiện bàn giao |
| --- | --- | --- | --- | --- |
| 01 | cam03, frame 8–19 | Rework · SNS | Sai số quy đổi 1.10°. Xe đỗ và xe chạy lệch 18.71 và 20.53 px. | Hiệu chuẩn lại từ frame 8. Kiểm cả 12 frame, từng frame phải ≤ 0.50° và hai nhóm xe khớp ảnh. |
| 02 | Cả 3 camera, frame 0–19 | Release | 0 cờ, góc lớn nhất 0.237°. Hai mẫu kiểm lệch 1.50 và 2.27 px. | Giao bản đã kiểm. Đánh giá lại nếu đổi calibration, thời gian hoặc nhãn. |
| 03 | cam05, frame 0–9 | Rework · SNS | Xe đỗ 1.93 px, xe chạy 12.48 px. Chênh lệch theo frame vượt 6 px ở 10/10 frame. | Đồng bộ lại thời điểm chụp và LiDAR. Xác nhận đúng cặp thời gian và không còn 3 frame liên tiếp chênh trên 6 px. Nếu lỗi ở bước ghép dữ liệu, chuyển mã sang PRC. |
| 03 | cam05, frame 10–19 | Hold · PRC | Tại frame 15, ID 6 và 8 cùng ghép vào một hộp 2D, sai số 3.01 và 118.51 px. | Kiểm timestamp, loại ghép trùng và xử lý xe ra khỏi ảnh. Chỉ giao khi xác nhận được thời gian và chênh lệch không còn vượt ngưỡng trong 3 frame liên tiếp. |
| 05 | cam01, frame 12–19 | Rework · SNS | Góc quy đổi 0.75°. Cả 8 frame đều vượt 0.50°. | Sửa ngoại tham số từ frame 12. Xác nhận ≤ 0.50° ở cả 8 frame và đối chiếu xe đỗ ID 2 với xe chạy ID 7 trên bản sửa. |

Các đoạn cam03 của 01 trước frame 8 và cam01 của 05 trước frame 12 có góc quy đổi cao nhất lần lượt là 0.175° và 0.166°. Cho phép giao hai đoạn này. Những camera còn lại không cần sửa hiệu chuẩn theo bằng chứng hiện có.

## 2. Nhãn 3D dùng chung cho các camera

| Sequence | Track và frame cần sửa | Quyết định | Bằng chứng | Điều kiện bàn giao |
| --- | --- | --- | --- | --- |
| 01 | ID 3, frame 10–19 | Rework · LBL | Chiều dài từ 4.35 lên 5.44 m, tăng 25%. | Đo lại theo cụm điểm. Mỗi kích thước phải khớp xe và lệch không quá 10% so với trung vị 3 frame đầu. |
| 03 | ID 2, frame 6–9 | Rework · LBL | Yaw đảo 180° khi tâm xe dịch tối đa 0.111 m trên đoạn 5–10. | Khôi phục hướng −180° theo frame 5 và 10. Kiểm tra các bước yaw không vượt 90°. Bản thử đã loại đúng cờ này. |
| 03 | ID 4 và 6 từ frame 12 đến 19 | Rework · LBL | Tại bước 11–12, giữ ID cho 84.46 và 84.44 m/s. Ghép chéo còn 0.099 và 0.061 m. | Nối đúng hai xe qua mốc 12. Duy trì kích thước từng xe và kiểm tra mọi bước ≤ 30 m/s. |
| 04 | ID 5, frame 0–19 | Rework · LBL | Chiều dài 9.50 m vượt trần xe con 6 m. | Đo lại hộp theo LiDAR và kiểm lớp xe. Nếu là xe con, chiều dài phải trong 3–6 m. |
| 04 | ID 90, frame 4–11 | Rework · LBL | 0 điểm hỗ trợ ở 8/8 frame, P1 ghi nhận hộp trống trên CVAT. | Loại hộp ma sau khi xác minh không có vật. Kiểm tra không còn nhãn rỗng hay đoạn track mồ côi. |
| 05 | ID 3 và 8 từ frame 15 đến 19 | Rework · LBL | Bước 14–15 đạt 94.59 và 90.89 m/s. Ghép chéo còn 0.038 và 0.654 m. | Nối lại xe đỗ và xe chạy theo vị trí, kiểm kích thước liên tục và mọi bước ≤ 30 m/s trên bản sửa. |

## 3. Cách đọc Phiếu QC 6

[Phiếu QC 6](qc6.csv) có 15 dòng. Mỗi cờ được tính một lần. Cờ camera thuộc camera phát hiện lỗi. Cờ nhãn 3D được ghi ở camera dùng làm bằng chứng chính trong nhật ký, nhưng việc sửa nhãn áp dụng cho mọi góc nhìn. Với ID 3 và 8 của 05, hai dòng cam03 và cam05 cùng mô tả một lần tráo ID.

Có 7 dòng Release và 8 dòng Rework. Khi một dòng gồm nhiều đoạn, phiếu ghi quyết định ưu tiên xử lý trước. Dòng 03 cam05 ghi Rework cho frame 0–9 và nêu điều kiện giữ riêng frame 10–19. Trạng thái Hold ở bảng trên không tạo thêm cờ. Cột `sync_signature` chỉ biểu thị dấu hiệu lệch thời gian, tách biệt với cột `calib_step_frame`.

[Nhật ký](audit_log.csv) và [báo cáo kiểm tra](check_report.md) lưu bằng chứng. Các điều kiện sau sửa là tiêu chí nghiệm thu cho phiên bản dữ liệu mới. Giữ nguyên kết quả holdout gốc.
