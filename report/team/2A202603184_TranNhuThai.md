# Báo cáo cá nhân · Trần Như Thái · Day 27

**MSSV 2A202603184** · sonhuongthai@gmail.com · N73 · L23 · Nhánh B

## 1. Vai trò và kết quả

P2 phụ trách rà ngưỡng, kiểm tra sequence 02, lập phiếu QC và xác định điều kiện bàn giao.

**Ngưỡng đề xuất.** Dùng 2 m/s để chia nhóm xe. Trong 41 track, nhóm 25 xe có tốc độ trung vị từ 0 đến 0.75 m/s, 16 xe còn lại từ 6.77 đến 13.36 m/s. Với hai nhóm này, giữ ngưỡng chênh lệch 6 px trong ít nhất 3 frame. Sequence 02 đạt tối đa 4.48 px, còn 03 cam05 ở frame 0–9 đạt ít nhất 6.28 px.

**Mẫu kiểm và cờ đối chứng.** Sequence 02 không có cờ ở cấu hình chính thức. Hai ảnh ngẫu nhiên trên CVAT được đối chiếu bằng mã. ID 2 trên cam03, frame 15 lệch 2.27 px và có 376 điểm. ID 10 trên cam01, frame 8 lệch 1.50 px và có 370 điểm. Ở cấu hình thử 8 m/s, ID 10 bị gắn cờ tốc độ tại bước 7–8. Tốc độ 8.62 m/s sát trung vị 8.64 m/s của xe, chiều dài giữ ở 4.48 m. Đây là cờ sai của phép thử.

**Điều chỉnh nhận định.** Việc 02 không có cờ có thể khiến nhóm muốn hạ ngưỡng. Thử 8 m/s tạo 72 cờ tốc độ, trong đó có trường hợp xe chạy đều vừa nêu. Các bước thông thường đạt tới 14.07 m/s trên 01–04 và hai bước tráo ID vượt 84 m/s. Vì vậy đề xuất giữ 30 m/s. Phép thử không thay đổi cấu hình chính thức.

**Tiêu chí phân biệt lỗi.** So cả xe đỗ và xe chạy ở cùng mốc thời gian. Ví dụ 05 cam01 từ frame 12, xe đỗ lệch 13.40 px và xe chạy lệch 12.41 px. Cả hai cùng tăng nên cần hiệu chuẩn lại. Nếu xe đỗ vẫn khớp trong khi xe chạy lệch liên tục, ưu tiên kiểm tra đồng bộ.

## 2. Bằng chứng

- [Ngưỡng](../../ket-qua/thresholds.yaml), [cờ 02](../../ket-qua/flags_02.csv) và [nhật ký dòng 14–15](../../ket-qua/audit_log.csv) là căn cứ đề xuất giao sequence 02.
- [Phiếu QC 6](../../ket-qua/qc6.csv) ghi đủ 15 cặp camera và sequence. [Quyết định](../../ket-qua/decision.md) tách lỗi camera khỏi nhãn dùng chung.
- Với 03 cam05, đoạn 0–9 cần đồng bộ lại. Đoạn 10–19 còn nghi vấn ghép trùng. Ở frame 15, cùng một hộp 2D được ghép cho cả ID 6 và 8. Mở lại đoạn này sau khi đối chiếu timestamp và ghép một-một.

## 3. Exit ticket

### 1. Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px

Khả năng cao là lỗi đồng bộ. Xe chạy tiếp tục đổi vị trí trong thời gian chênh giữa hai lần ghi. Dùng mã SNS nếu cảm biến lệch giờ, PRC nếu quy trình chọn sai cặp ảnh và điểm. Cần thêm các frame liên tiếp trước khi yêu cầu sửa cả đoạn.

### 2. Vì sao phải khóa ngưỡng?

Cần tách dữ liệu dùng chọn ngưỡng khỏi dữ liệu đánh giá. Tag cho phép đối chiếu đúng cấu hình tại thời điểm chốt. Chỉ chạy một lần giúp tránh việc chọn kết quả thuận lợi nhất trong nhiều lần thử.

### 3. Phân biệt hai nguyên nhân của cờ 80 m/s

Hai khả năng là tráo ID hoặc sai khoảng thời gian giữa hai frame. Trước khi mở ảnh, tính lại khoảng cách và chênh lệch timestamp. Mở một ảnh tại frame nhận ID rồi đối chiếu vị trí, kích thước hai xe với bảng của frame trước. Nếu ghép chéo khôi phục cả hai xe thì nghi tráo ID. Nếu các xe vẫn liên tục nhưng nhiều tốc độ cùng tăng do khoảng thời gian quá ngắn, kiểm tra timestamp.
