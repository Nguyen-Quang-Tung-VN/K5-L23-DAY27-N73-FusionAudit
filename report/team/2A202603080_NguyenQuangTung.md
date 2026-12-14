# Báo cáo cá nhân · Nguyễn Quang Tùng · Day 27

**MSSV 2A202603080** · nguyenquangtung753@gmail.com · N73 · L23 · Nhánh B

## 1. Vai trò và kết quả

P1 phụ trách điều phối, chạy bộ kiểm tra, kiểm tra sequence 01 và 04, tổng hợp kết quả và trình bày.

**Ngưỡng đề xuất.** Giữ `min_points = 10` và `no_support_frames = 3`. Trong dữ liệu thực hành, 800 hộp thông thường có ít nhất 336 điểm sau khi lọc mặt đường. Tám hộp của ID 90 trong 04 đều có 0 điểm. Dùng ba frame liên tiếp giúp tránh kết luận từ một lần thiếu điểm.

**Một cờ đã kiểm tra.** Tại frame 4 của sequence 04, cam01, hộp #11 hiển thị trên CVAT không chứa điểm hỗ trợ. Thuộc tính nguồn là ID 90. Đo lại từ frame 4 đến 11 cho 0 điểm ở cả 8 frame. Cờ `no_support` đúng. Đề xuất loại riêng đoạn hộp ma sau khi đối chiếu với ảnh.

**Điều chỉnh nhận định.** Tại frame 10 của sequence 01, mức lệch trên các xe ở cam03 không đồng đều. Ghi chú ban đầu đặt nghi vấn về cờ hiệu chuẩn. Khi so hai phía mốc 8, độ lệch ID 2 tăng từ 0.79 lên 15.79 px và ID 8 tăng từ 3.84 lên 18.30 px. Ma trận quay đổi khoảng 0.90° ở cùng mốc. Kết luận cuối là lỗi hiệu chuẩn camera. Ghi chú ID hiển thị ở một frame không đủ để bác kết quả của cả đoạn.

**Phân biệt hai nguyên nhân.** Xe đỗ là mốc so sánh. Trên 01 cam03 ở frame 8–19, cả xe đỗ và xe chạy đều lệch lớn, lần lượt 18.71 và 20.53 px. Trên 03 cam05 ở frame 0–9, xe đỗ chỉ lệch 1.93 px, trong khi xe chạy lệch 12.48 px. Trường hợp thứ hai ưu tiên kiểm tra đồng bộ.

## 2. Bằng chứng

- [Nhật ký dòng 2–6](../../ket-qua/audit_log.csv) ghi 5 lượt kiểm ở sequence 01 và 04. [Cờ 01](../../ket-qua/flags_01.csv) và [cờ 04](../../ket-qua/flags_04.csv) mỗi tệp có 2 cờ đúng.
- [Bộ kiểm tra](../../scripts/fusion_checks_l2.py) có hai luật nhánh B, `floating` và `point_drop`. Cả hai không phát cờ trên bốn sequence thực hành.
- [Báo cáo nhóm](group_report.md) và [bài trình bày](../../ket-qua/present.pdf) tách 8 cờ thực hành khỏi 3 cờ holdout. Hai cờ tốc độ của 05 là một sự cố tráo ID.

## 3. Exit ticket

### 1. Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px

Nghi ảnh và LiDAR lệch thời điểm. Kiểm mốc thu của hai cảm biến. Nếu đồng hồ lệch thì dùng SNS. Nếu mốc thu đúng nhưng khâu ghép lấy nhầm frame thì dùng PRC. So nhiều xe trong cùng đoạn để loại khả năng một hộp sai.

### 2. Vì sao khóa ngưỡng trước sequence 05?

Tag lưu chính xác bộ luật và cấu hình đã chọn trước khi xem dữ liệu mới. Kết quả trên 05 vì thế phản ánh khả năng dùng lại bộ kiểm tra. Nếu chỉnh sau khi thấy lỗi, nhóm sẽ không còn một tập kiểm tra độc lập.

### 3. Xe con có tốc độ suy ra 80 m/s

Có thể nhãn theo nhầm xe, hoặc tâm cuboid bị kéo lệch. Sau 0.1 giây, quãng đường suy ra là 8 m. Lấy tọa độ hai xe ở frame trước từ bảng nhãn rồi mở một ảnh ở frame sau. Nếu hai cụm điểm đều có hộp khớp nhưng ID hoán đổi, kiểm tra nối track. Nếu có một hộp rời khỏi cụm điểm và xe còn lại giữ vị trí, kiểm tra tâm hộp.
