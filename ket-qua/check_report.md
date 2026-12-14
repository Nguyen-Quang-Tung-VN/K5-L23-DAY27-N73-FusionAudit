# Kiểm định Camera–LiDAR · N73 · Nhánh B

**Nhóm xác nhận 8/8 cờ trên các sequence 01–04.** P1 ghi nhận 4 cờ trên CVAT. P3 kiểm tra 4 cờ còn lại qua API CVAT local, sau đó đối chiếu lại bằng mắt. Hai cờ tốc độ của ID 4 và 6 cùng xuất phát từ một lần tráo ID. Precision tính theo số dòng cờ. Do không có nhãn chuẩn, nhóm chưa thể xác định số lỗi bị bỏ sót.

## 1. Kết quả theo luật

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Bằng chứng |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| `calib_step` | 01 | 1 | 1 | 1 | 0 | 1/1 | `cam03`, frame 8–19. Độ lệch quy đổi 1.10°, ngưỡng 0.50°. |
| `moving_only` | 03 | 1 | 1 | 1 | 0 | 1/1 | `cam05`, frame 0–9. Chênh lệch trung vị theo frame 9.7 px, vượt 6 px ở cả 10 frame. |
| `size_plausible` | 04 | 1 | 1 | 1 | 0 | 1/1 | ID 5, frame 0–19. Xe dài 9.50 m, vượt giới hạn 6.00 m. P1 ghi nhận hộp dư ở hai đầu. |
| `size_drift` | 01 | 1 | 1 | 1 | 0 | 1/1 | ID 3, frame 10–19. Chiều dài tăng 25% so với mốc 3 frame đầu. |
| `yaw_flip` | 03 | 1 | 1 | 1 | 0 | 1/1 | ID 2, frame 6–9. Hướng nhãn đảo 180° rồi trở về ở frame 10. |
| `implied_speed` | 03 | 2 | 2 | 2 | 0 | 2/2 | Frame 11→12. ID 4 đạt 84.46 m/s, ID 6 đạt 84.44 m/s. Kích thước hai xe khớp khi ghép chéo ID. |
| `no_support` | 04 | 1 | 1 | 1 | 0 | 1/1 | ID 90 trong dữ liệu, hiển thị #11 trên CVAT của P1. Hộp không có điểm hỗ trợ suốt 8 frame 4–11. |
| `floating` | 01–04 | 0 | 0 | 0 | 0 | 0/0 | Đáy hộp từ −1.900 đến −1.705 m, cách mặt đất giả định −1.80 m dưới 0.30 m. |
| `point_drop` | 01–04 | 0 | 0 | 0 | 0 | 0/0 | Trong các track đủ điểm, tỉ lệ thấp nhất bằng 66.35% trung vị của track, cao hơn ngưỡng 50%. |
| **Tổng** | **01–04** | **8** | **8** | **8** | **0** | **8/8** | Mỗi luật có dưới 3 cờ nên đã kiểm hết các cờ phát sinh. |

`0/0` nghĩa là luật không phát cờ nên chưa tính được precision. Nguồn đối chiếu gồm [cờ 01](flags_01.csv), [cờ 02](flags_02.csv), [cờ 03](flags_03.csv), [cờ 04](flags_04.csv) và [nhật ký](audit_log.csv).

## 2. Phân biệt lệch hiệu chuẩn và lệch đồng bộ

Độ lệch là khoảng cách giữa tâm hình chiếu cuboid và tâm detection 2D mô phỏng gần nhất trong phạm vi 120 px. Nhóm tách xe chạy theo tốc độ trung vị trên 2 m/s. Trong 41 track có 25 track ở mức 0–0.75 m/s và 16 track ở mức 6.77–13.36 m/s.

| Sequence và camera | Frame | Xe đỗ (px) | Xe chạy (px) | Kết quả theo từng đoạn |
| --- | --- | ---: | ---: | --- |
| 01 · cam03 | 0–7 | 1.37 | 2.89 | Hình chiếu của cả hai nhóm đều lệch dưới 3 px theo trung vị. |
| 01 · cam03 | 8–19 | 18.71 | 20.53 | Cả hai tăng từ frame 8, phù hợp lỗi hiệu chuẩn (`SNS`). |
| 03 · cam05 | 0–9 | 1.93 | 12.48 | Xe chạy lệch rõ trong khi xe đỗ vẫn khớp, phù hợp lỗi đồng bộ (`SNS` hoặc `PRC`). |
| 03 · cam05 | 10–19 | 2.13 | 4.98 | Chênh lệch từng frame dưới ngưỡng. Cần kiểm thêm từng xe trước khi bàn giao. |

**Sequence 01.** Giữa frame 7 và 8, trên `cam03` độ lệch của xe đỗ ID 2 tăng từ 0.79 lên 15.79 px, của xe chạy ID 8 tăng từ 3.84 lên 18.30 px. Ma trận quay trong `calib_log.json` thay đổi khoảng 0.90° tại cùng mốc. Giá trị 1.10° trong tệp cờ là góc quy đổi từ độ lệch hình chiếu. Hai phép đo cùng chỉ ra lỗi ở camera.

P1 ghi nhận các xe lệch khác hướng tại frame 10. Bộ chiếu không tìm được hình chiếu hợp lệ cho ID nguồn 1 trên `cam03` ở frame này. Nhóm giữ nguyên ghi chú của P1 và dựa vào những track ghép được ở hai phía mốc 8 để đánh giá cờ cấp camera.

**Sequence 03.** Trên `cam05` ở frame 0, xe đỗ ID 3 lệch 1.56 px và xe chạy ID 7 lệch 18.36 px. Ở frame 9, ID 3 lệch 0.19 px còn ID 8 lệch 38.35 px. Để kiểm tra trực tiếp trên ảnh CVAT, P3 đo vị trí biên trái qua các hàng 535–589. Mép xe 8 ở x ≈ 15.5 px, trong khi mép hình chiếu ở x ≈ 77.9 px. Với xe đỗ ID 3, hai mép lần lượt ở x ≈ 668.5 và 669.5 px. Đây là phép đo mép xe, khác với khoảng cách hai tâm trong bảng.

Luật `moving_only` lấy trung vị của 10 chênh lệch tính riêng theo frame. Các giá trị này nằm trong khoảng 6.28–13.79 px, trung vị 9.67 px và được ghi làm tròn thành 9.7 px. Sau frame 9, riêng ID 8 vẫn lệch 47.89 px ở frame 10 và 118.51 px ở frame 15. **Mốc cuối của cờ chưa chứng minh camera đã đồng bộ trở lại.**

## 3. Kiểm tra nhãn trên sequence 03

P3 kiểm tra qua API CVAT local v2.85.0, task `D27-N73-seq03` (37), job 38. Toàn bộ 200 cuboid và 60 bộ ma trận camera đọc lại khớp với gói thực hành. Chương trình cục bộ đo trên 7 ảnh đã chọn và 7 đám mây điểm tương ứng. P3 dùng thuộc tính `track_id` để đối chiếu và xác nhận lại bằng mắt kết quả của cả 7 lượt kiểm tra.

**Hướng của ID 2 trên cam03.** Ở frame 5, 6 và 10, yaw lần lượt là −180°, 0° và −180°. Ba hộp có 385, 383 và 359 điểm LiDAR sau khi lọc mặt đường. Trong các frame 5–10, hai vị trí tâm xa nhất chỉ cách nhau 0.111 m. Xoay hộp 180° giữ nguyên đường bao chiếu nên phải đối chiếu hướng 3D theo thời gian. Kết luận là lỗi hướng nhãn (`LBL`) ở frame 6–9.

**Thử sửa nhãn theo yêu cầu nhánh B.** Trên bản sao tạm trong CVAT, P3 đặt yaw của ID 2 ở frame 6–9 bằng yaw của hai frame kề 5 và 10. Sau khi đọc lại nhãn qua API, chỉ 4 giá trị yaw thay đổi trong 200 cuboid. Chạy lại cùng bộ luật và ngưỡng cho 3 cờ thay vì 4. Cờ `yaw_flip` biến mất, còn nguyên `moving_only` và hai cờ `implied_speed`. Task gốc giữ nguyên cả 200 cuboid.

**Tráo ID 4 và 6 trong nhãn 3D.** Trên `cam03`, hai xe bị che một phần nên nhóm đối chiếu thêm tọa độ và số điểm LiDAR trong hộp. Hai cụm điểm vẫn nằm gần vị trí cũ. Khoảng thời gian từ frame 11 sang 12 là 0.1 giây.

| ID | x ở frame 11 (m) | x ở frame 12 (m) | Số điểm 11→12 | Dịch chuyển XY cùng ID | Dịch chuyển XY khi ghép chéo |
| --- | ---: | ---: | ---: | ---: | ---: |
| 4 | 23.03 | 31.48 | 348→375 | 8.446 m | 4→6 còn 0.099 m |
| 6 | 31.54 | 23.09 | 354→365 | 8.444 m | 6→4 còn 0.061 m |

Khi ghép chéo, chiều dài, rộng và cao đều khớp với xe ở frame 11. Hai ID bị tráo từ frame 12 (`LBL`). Cần kiểm tra lại liên kết của cả hai track từ frame 12 đến hết sequence.

## 4. Trung vị xe đỗ và xe chạy theo từng camera

Bảng nhánh B gộp tất cả quan sát ghép được trong 20 frame của từng camera. Cột cuối lấy trung vị xe chạy trừ trung vị xe đỗ trước khi làm tròn. Cách gộp này khác phép tính theo từng frame của `moving_only`.

| Sequence | Camera | Số mẫu đỗ / chạy | Xe đỗ (px) | Xe chạy (px) | Chạy − đỗ (px) |
| --- | --- | ---: | ---: | ---: | ---: |
| 01 | cam01 | 120 / 69 | 2.41 | 2.01 | −0.40 |
| 01 | **cam03** | 80 / 69 | **15.84** | **13.28** | −2.57 |
| 01 | cam05 | 100 / 60 | 2.44 | 2.15 | −0.29 |
| 02 | cam01 | 100 / 70 | 1.70 | 2.31 | +0.61 |
| 02 | cam03 | 60 / 71 | 1.60 | 3.06 | +1.46 |
| 02 | cam05 | 80 / 60 | 2.07 | 2.50 | +0.43 |
| 03 | cam01 | 120 / 69 | 2.19 | 1.71 | −0.48 |
| 03 | cam03 | 80 / 69 | 2.05 | 2.23 | +0.17 |
| 03 | **cam05** | 100 / 61 | **2.08** | **9.59** | **+7.51** |
| 04 | cam01 | 120 / 76 | 2.58 | 2.09 | −0.50 |
| 04 | cam03 | 60 / 76 | 1.79 | 2.92 | +1.12 |
| 04 | cam05 | 80 / 63 | 3.08 | 2.31 | −0.78 |

## 5. Sequence không có cờ và quỹ mở ảnh

**Sequence 02 có 0 cờ.** Giữ nguyên [ngưỡng của nhóm](thresholds.yaml). Góc quy đổi lớn nhất là 0.237° so với ngưỡng 0.50°, chênh lệch xe chạy và xe đỗ lớn nhất theo frame là 4.48 px so với 6 px. Vận tốc bước lớn nhất là 13.63 m/s, mỗi hộp có ít nhất 336 điểm.

**Hai lượt kiểm ngẫu nhiên.** Từ 20 frame và 3 camera, nhóm dùng `random.Random(27)` để lấy hai frame rồi lấy hai camera không lặp từ danh sách đã sắp xếp. Task CVAT 39, job 40 có đủ 200 cuboid và 60 bộ ma trận khớp dữ liệu. Nhóm đo biên ảnh, đọc nhãn và đếm điểm qua API CVAT.

| Mẫu | Xe | Lệch tâm | Điểm LiDAR | Kết quả kiểm ảnh |
| --- | --- | ---: | ---: | --- |
| cam03, frame 15 | ID 2, đỗ | 2.27 px | 376 | Biên trái trên ảnh cách biên chiếu khoảng 3.3 px. |
| cam01, frame 8 | ID 10, chạy | 1.50 px | 370 | Biên phải trên ảnh ở x ≈ 908.5 px, biên chiếu ở x ≈ 910.1 px. |

Cả hai mẫu đều phù hợp với kết quả không có cờ. Riêng cam05 được kiểm bằng số liệu toàn chuỗi. Hai mẫu không bảo đảm mọi nhãn đều đúng.

**Ví dụ cờ sai khi thử ngưỡng.** Trên bản cấu hình tạm trong bộ nhớ, hạ ngưỡng tốc độ từ 30 xuống 8 m/s làm sequence 02 phát 72 cờ tốc độ. Với mẫu ID 10, từ frame 7 đến 8 tốc độ là 8.62 m/s, gần trung vị 8.64 m/s của xe này. Xe giữ nguyên chiều dài 4.48 m và hộp vẫn khớp. Nhóm bác cờ thử này và giữ 30 m/s. Phép thử dùng lại ảnh đã mở. Bảng precision chỉ tính cấu hình chính thức.

**Tại mốc khóa ngưỡng**, nhật ký có 14/30 dòng gồm 3 ở sequence 01, 2 ở 02, 7 ở 03 và 2 ở 04. Nhiều nhất là 3 dòng cho ID 2 của sequence 03. Hai dòng P1 cùng frame 10 trên cam03 của sequence 01 ghi hai xe trên cùng ảnh. Nhóm tính cả hai dòng như `labkit` và còn 16 lượt theo cách đếm này.

## 6. Kiểm tra độc lập trên sequence 05

Nhóm đã đẩy tag [lock-d27](https://github.com/Nguyen-Quang-Tung-VN/K5-L23-DAY27-N73-FusionAudit/tree/lock-d27) tại commit `6b85f4e` trước khi giải nén gói 05. Bộ kiểm tra chạy **một lần** với ngưỡng đã khóa. Sau khi đối chiếu, nhóm chỉ điền hai cột `checked` và `correct` trong [kết quả holdout](flags_holdout.csv).

| Luật | Đối tượng | Frame | Giá trị xuất ra | Đúng/đã kiểm |
| --- | --- | --- | --- | --- |
| `calib_step` | cam01 | 12–19 | 0.75° | 1/1 |
| `implied_speed` | ID 3 và 8 | 14–15 | 95 và 91 m/s | 2/2 |

**Hiệu chuẩn cam01.** Cả hai nhóm xe đều lệch nhiều hơn từ frame 12. Ma trận quay thay đổi khoảng 0.70° giữa frame 11 và 12. Giá trị 0.75° là góc quy đổi từ trung vị sai số chiếu. Ở tám frame cuối, góc quy đổi nằm trong khoảng 0.708–0.834°, đều vượt 0.50°.

| Camera | Frame | Trung vị xe đỗ (px) | Trung vị xe chạy (px) |
| --- | --- | ---: | ---: |
| cam01 | 0–11 | 2.31 | 2.08 |
| cam01 | 12–19 | 13.40 | 12.41 |
| cam03 | 0–19 | 2.29 | 2.62 |
| cam05 | 0–19 | 2.18 | 2.09 |

Từ frame 11 đến 12, vị trí biên trái xe đỗ ID 2 trên ảnh gần như giữ nguyên ở x = 289.5 px. Biên trái hình chiếu chuyển từ 292.3 xuống 265.7 px. Cùng lúc, sai số tâm của ID 7 đang chạy tăng từ 2.82 lên 10.87 px. Đến frame 19, xe đỗ ID 2 vẫn lệch 18.30 px và xe chạy ID 7 lệch 9.37 px.

**Hai cờ tốc độ cùng chỉ một lần tráo ID.** So vị trí XY giữa frame 14 và 15 theo hai cách ghép. Khoảng thời gian là 0.1 giây.

| Xe ở frame 14 | Khoảng cách khi giữ ID | Tốc độ | Ghép theo vị trí và kích thước tại frame 15 |
| --- | ---: | ---: | --- |
| ID 3, xe đỗ | 9.459 m | 94.59 m/s | ID 8 cách 0.038 m |
| ID 8, xe chạy | 9.089 m | 90.89 m/s | ID 3 cách 0.654 m |

Cách ghép chéo giữ nguyên ba kích thước của từng xe. Với xe chạy, 0.654 m nằm sát hai bước kề 0.641 m và 0.639 m. Trên cam05, biên trái của xe đỗ vẫn ở x ≈ 670.5 px, nhưng ID đổi từ 3 thành 8. Cam03 xác nhận hộp ID 3 ở vị trí xe chạy có 382 điểm. Tổng cộng 3/3 cờ holdout có bằng chứng phù hợp, tương ứng với 2 sự cố. Đây là đánh giá của nhóm, chưa có nhãn chuẩn để tính recall.

**Phạm vi kiểm tra.** Sáu lượt ở dòng 16–21 của [nhật ký](audit_log.csv) dùng API CVAT local, task 40, job 41. Khi đọc lại, 200 cuboid, 60 bộ ma trận và 6 đám mây điểm khớp dữ liệu nguồn. Các phép đo ảnh thực hiện bằng mã cục bộ. Phần kiểm mới của sequence 02 và 05 chưa có xác nhận bằng mắt riêng.

## 7. Tổng kết quỹ và giới hạn

| Sequence | 01 | 02 | 03 | 04 | 05 | Cộng |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Dòng nhật ký | 3 | 2 | 7 | 2 | 6 | **20/30** |
| Cờ đúng/đã kiểm | 2/2 | 0/0 | 4/4 | 2/2 | 3/3 | **11/11** |

Quỹ còn 10 lượt theo số dòng. Có 19 bộ sequence, frame, camera khác nhau. Không sequence nào vượt 7 lượt và không track nào vượt 3 lượt trong một sequence.

**Lưu ý khi bàn giao sequence 03.** Ở cam05, frame 15, thuật toán chọn cùng một detection 2D cho ID 6 và ID 8. Sai số tương ứng là 3.01 và 118.51 px. Một phần hộp ID 8 đã ra ngoài ảnh. Cần kiểm tra ghép một-một và timestamp cho frame 10–19 trước khi kết luận về đồng bộ ở đoạn này. Xem [quyết định theo từng đoạn](decision.md).
