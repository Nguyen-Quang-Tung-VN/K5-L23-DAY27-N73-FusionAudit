# Nhóm N73 · Kiểm định hợp nhất Camera–LiDAR

**Nhóm đề xuất bàn giao toàn bộ sequence 02.** Bốn sequence còn lại có 11 cờ thuộc 9 sự cố. Chỉ sửa đúng các camera và nhãn có lỗi. Riêng cam05 của sequence 03 sau frame 9, cần xác minh cách ghép và thời gian trước khi giao.

## 1. Phạm vi và phân công

Lớp L23, nhánh B. Nhóm kiểm 5 sequence, mỗi sequence có 20 frame ở 10 Hz và ba camera cam01, cam03, cam05. [Danh sách và phân công](../../TEAM.md) ghi vai trò từng thành viên.

| Thành viên | Phạm vi trách nhiệm | Báo cáo |
| --- | --- | --- |
| Nguyễn Quang Tùng | Điều phối, bộ luật, sequence 01 và 04, tổng hợp và trình bày | [P1](2A202603080_NguyenQuangTung.md) |
| Trần Như Thái | Ngưỡng, sequence 02, phiếu QC và điều kiện bàn giao | [P2](2A202603184_TranNhuThai.md) |
| Đỗ Quốc Học | Sequence 03, quỹ mở ảnh, kiểm tra cờ và đối chiếu số liệu cuối | [P3](2A202603175_DoQuocHoc.md) |

## 2. Thiết lập và kiểm chứng bộ luật

Nhóm chốt [ngưỡng](../../ket-qua/thresholds.yaml) tại [lock-d27, commit 6b85f4e](https://github.com/Nguyen-Quang-Tung-VN/K5-L23-DAY27-N73-FusionAudit/tree/lock-d27). Trong 41 track thực hành, 25 track có tốc độ tối đa 0.75 m/s theo trung vị, còn 16 track đạt từ 6.77 m/s. Mốc 2 m/s phân tách hai nhóm.

| Kiểm tra | Ngưỡng | Căn cứ hoặc kết quả |
| --- | --- | --- |
| Hiệu chuẩn | 0.50° trong ít nhất 3 frame | Tiêu chí lô. Cam03 của 01 vượt liên tiếp 12 frame. |
| Đồng bộ | Xe chạy lệch hơn xe đỗ trên 6 px trong ít nhất 3 frame | Mức cao nhất ở 02 là 4.48 px. Đoạn 0–9 của 03 cam05 đạt 6.28–13.79 px. |
| Trôi kích thước | `size_cv = 0.05`, luật báo khi biến động trên 10% so với mốc đầu | 38/41 track có CV gần 0. ID 3 của 01 tăng 25% chiều dài. |
| Hướng và liên kết | Bước yaw trên 90° hoặc tốc độ trên 30 m/s | 40/41 track không đổi hướng. Hai bước tráo ID ở 03 đều trên 84 m/s. |
| Hộp thiếu điểm | Dưới 10 điểm trong ít nhất 3 frame | 800 hộp có ít nhất 336 điểm. ID 90 của 04 có 8 hộp trống. |

Hai luật nhánh B kiểm độ cao đáy hộp so với mặt đất (`floating`) và số điểm so với trung vị của chính track (`point_drop`). Cả hai phát 0 cờ trong 01–04 nên chưa đủ mẫu để tính precision. Thử sửa riêng 4 giá trị yaw trên bản sao 03 làm số cờ giảm từ 4 xuống 3, đúng cờ cần loại. Nhóm giữ nguyên task gốc.

## 3. Kết quả và ngân sách

| Sequence | Cờ đúng/đã kiểm | Dòng nhật ký | Kết luận |
| --- | ---: | ---: | --- |
| 01 | 2/2 | 3 | Cam03 lệch từ frame 8. ID 3 trôi kích thước từ frame 10. |
| 02 | 0/0 | 2 | Không có cờ. Hai mẫu ngẫu nhiên lệch 2.27 và 1.50 px. |
| 03 | 4/4 | 7 | Cam05 lệch đồng bộ, ID 2 lật hướng, ID 4 và 6 tráo nhau. |
| 04 | 2/2 | 2 | ID 5 dài 9.50 m, ID 90 không có điểm hỗ trợ. |
| 05 | 3/3 | 6 | Cam01 lệch từ frame 12, ID 3 và 8 tráo nhau từ frame 15. |
| **Tổng** | **11/11** | **20/30** | **Mỗi cặp ID tráo nhau tạo 2 cờ cho 1 sự cố.** |

Kết quả thực hành là 8/8. Lần kiểm tra độc lập là 3/3. Đây là số cờ có bằng chứng theo đánh giá của nhóm. Không có nhãn chuẩn để suy ra recall. Dòng 0/0 không có mẫu để tính precision. [Nhật ký](../../ket-qua/audit_log.csv) dùng tối đa 7 lượt một sequence và 3 lượt một track. Hai lượt ở 02 và sáu lượt ở 05 dùng phép đo qua API CVAT local. [Báo cáo kiểm tra](../../ket-qua/check_report.md) ghi cách đo, kết quả từng luật và ví dụ cờ sai trong phép thử ngưỡng 8 m/s.

## 4. Kiểm tra trên dữ liệu giữ lại

Nhóm chạy [sequence 05](../../ket-qua/flags_holdout.csv) một lần sau khi đẩy tag. Ở cam01, trung vị xe đỗ và xe chạy tăng từ 2.31 và 2.08 px lên 13.40 và 12.41 px từ frame 12. Góc quy đổi đạt 0.75°. Hai cờ tốc độ ở bước 14–15 có cùng nguyên nhân. Khi ghép chéo ID 3 và 8, khoảng cách từ 9.459 và 9.089 m giảm xuống 0.038 và 0.654 m, đồng thời giữ nguyên kích thước hai xe.

## 5. Kết luận bàn giao

[Phiếu QC 6](../../ket-qua/qc6.csv) có 15 dòng. 7 dòng Release, 8 dòng Rework. Với lỗi nhãn dùng chung, chỉ sửa track và đoạn liên quan, không loại mọi ảnh của camera ghi bằng chứng. Riêng 03 cam05, nhóm yêu cầu sửa đồng bộ ở frame 0–9 và giữ riêng frame 10–19 đến khi kiểm xong ghép trùng và timestamp.

[Quyết định chi tiết](../../ket-qua/decision.md) quy định điều kiện mở lại cho từng lỗi. [Năm slide trình bày](../../ket-qua/present.pdf) tóm tắt ngưỡng, đối chứng, nguyên nhân, holdout và quyết định.
