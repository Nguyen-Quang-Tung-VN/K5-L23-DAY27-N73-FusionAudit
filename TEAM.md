# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): N73
- Lớp / Level: L23
- Nhánh thực hiện: B
- Repo nhóm: `K5-L23-DAY27-N73-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Nguyễn Quang Tùng | 2A202603080 | nguyenquangtung753@gmail.com | P1 | Nhóm trưởng / Điều phối + Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ giờ, `present.pdf`, `group_report.md`) |
|   2 | Trần Như Thái | 2A202603184 | sonhuongthai@gmail.com | P2 | Trưởng guideline & Trưởng QC (`thresholds.yaml` kèm `# lý do:`, `qc6.csv`, `decision.md`) |
|   3 | Đỗ Quốc Học | 2A202603175 | hocdo2003@gmail.com | P3 | Trưởng nhật ký (`audit_log.csv` giữ quỹ 30 lượt, `check_report.md`) |

Phân công phụ trách sequence trên CVAT:
- `P1` (Nguyễn Quang Tùng): `sequence_01`, `sequence_04`
- `P2` (Trần Như Thái): `sequence_02`
- `P3` (Đỗ Quốc Học): `sequence_03`

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 1 (Car, L=4.23, W=1.90, H=1.56)
- Xe chạy track: 8 (Car, L=4.24, W=1.82, H=1.49)
- Nhân chứng đang bất đồng (nếu có): Có bất đồng ở frame 0 giữa cuboid chiếu và ảnh — ID0 lệch xuống dưới, ID3 lệch lên trên, ID8 và ID9 lệch sang phải (lệch khác hướng theo từng track).

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
