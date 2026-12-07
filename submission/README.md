# Day 21 DMS submission

## Thông tin bài

- Group: `g01`
- Guideline: `dms-lab-v1.1`
- Toolkit: `dms_lab 1.1.0`
- Python: `3.12.10`
- CVAT export formats: `CVAT for video 1.1`, `CVAT for images 1.1`

## Thành viên và đóng góp

| Thành viên | MSHV | Vai trò | Đóng góp |
|---|---|---|---|
| Hồ Xuân Hùng (Lead) | `2A202603062` | Annotation lead | Thiết lập môi trường, tạo task, gán nhãn state/landmark và tích hợp kết quả nhóm |
| Nguyễn Xuân Anh | `2A202603117` | Annotator/reviewer | Gán nhãn overlap c1, đối chiếu nhãn và hỗ trợ review |
| Nguyễn Anh Thư | `2A202603084` | Data engineer/QC/report | Gom export, normalize, check, compare, QC và hoàn thiện báo cáo |

## Lệnh đã sử dụng

```powershell
python -m dms_lab preflight --cvat on
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab create-tasks --clips c1,c2 --apply
python -m dms_lab create-tasks --clips c1 --replica 2 --apply
python -m dms_lab export --out exports/before
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
```

## Dữ liệu nộp

Chỉ nộp annotations-only ZIP, normalized CSV/JSON và báo cáo QC. Không nộp video, ảnh gốc, `.env`, token CVAT hoặc dữ liệu LaPa nguyên bản.

Các quyết định review được ghi tại `qc/review_log.csv`. File này đối chiếu `issue_id` giữa lượt `before` và `after`: issue biến mất được ghi `fixed`; issue còn lại được ghi `false_positive` theo quy ước review đã thống nhất của nhóm.

> QC after đã có quyết định `Release` trên mẫu kiểm tra theo `qc/qc_summary.json`; agreement và các giới hạn được ghi riêng trong `qc/agreement.json`. Kết quả này không phải accuracy sản phẩm hoặc tuyên bố Euro NCAP.
