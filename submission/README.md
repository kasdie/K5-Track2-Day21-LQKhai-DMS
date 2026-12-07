# Day 21 · DMS — bài nộp nhóm g03

Nhóm: LQKhai · lớp `<mã lớp>` · gói đề `day21-g03` (3 clip tổng hợp c1–c3, 12 ảnh landmark gồm 3 ảnh LaPa).

## Phiên bản

CVAT 2.74.1 (Community, chạy cục bộ), dms_lab 1.1.0, guideline dms-lab-v1.1, Python 3.12, FFmpeg 9.1.
CVAT bản 2.74.1 cũ hơn bản toolkit đã thử (2.75); `preflight --cvat on` báo 0 FAIL, 1 WARN về phiên bản.

## Lệnh chạy lại

Chạy từ gốc repo, sau khi giải nén gói đề và điền `.env`:

```powershell
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab create-tasks --clips c2 --apply
python -m dms_lab create-tasks --clips c3 --apply
python -m dms_lab create-tasks --clips c1 --replica 2 --apply

# lần 1 và sau review/sửa (zip đã bỏ <owner>/<assignee>, giữ nguyên tên task, frame và nhãn)
python -m dms_lab export --out exports/raw/before        # sau đó làm sạch → exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab export --out exports/raw/after         # sau đó làm sạch → exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# overlap c1 và quyết định QC
python -m dms_lab export --replica 2 --out exports/raw/overlap   # làm sạch → exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

Từ các ZIP trong `exports/`, chạy lại `normalize`, `check`, `compare` và `qc` sẽ ra đúng các tệp trong thư mục này.

## Nội dung

| Thư mục / tệp | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` của gói g03 |
| `exports/before/`, `exports/after/` | 6 ZIP annotations-only mỗi lượt (3 state + 3 landmark) |
| `exports/overlap/` | 2 ZIP `-r2` (gán độc lập c1) |
| `normalized/` | đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` |
| `qc/review_log.csv` | 5 flag (3 luật khác nhau) có trạng thái, quyết định, bằng chứng |
| `qc/agreement.json`, `qc/adjudication.csv` | đồng thuận c1 vs c1-r2 và phân xử 6 chỗ lệch |
| `qc/qc_input_*.yaml`, `qc/qc_summary.json`, `qc/qc_form.csv` | mẫu số theo tầng, quyết định trước/sau, phiếu QC |
| `report.md` | ca khó, số liệu trước/sau, phân xử, hạn chế |

## Đóng góp

Mỗi thành viên tự điền và commit dòng của mình bằng tài khoản GitHub của mình sau khi làm xong phần việc.

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| Dương Quốc Huy · 2A202603311 · @dqhuy11 | Annotator c1, c2, c3 · data engineer | Gán state + landmark c1, c2, c3 (gồm 3 ảnh LaPa); tự kiểm và sửa (track thừa c1 frame 156, c2 frame 53–63, yawn_event c3); export, làm sạch ZIP, normalize/check before–after; review flag (`review_log.csv`); gom `submission/` |
| Đặng Trung Hiếu · 2A202603248 · @hieugit05 | Annotator độc lập · adjudicator | Gán bản overlap c1-r2 (state + 3 ảnh landmark). `<Hiếu điền khi duyệt xong qc/adjudication.csv>` |
| Nguyễn Đức Anh · 2A202604049 · @codbyducanh | QC reviewer | `<Đức Anh điền khi xem xong 9 mục A2/A7 trong qc/qc_form.csv>` |
| Lê Quang Khải · 2A202603237 · @kasdie | Report · release | `<Khải điền khi duyệt xong report.md/README.md, kiểm quyền riêng tư và gắn tag>` |

Công cụ: dùng Claude Code (coding agent) để chạy pipeline `dms_lab`, làm sạch ZIP và soạn nháp review log, phiếu QC,
README và báo cáo. Nhãn do thành viên gán trên CVAT; quyết định review và phân xử do nhóm duyệt.
