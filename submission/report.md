# Day 21 DMS report

## 1. Phạm vi

Nhóm thực hiện gán nhãn DMS cho ba clip `g01-c1`, `g01-c2`, `g01-c3` và các ảnh landmark tương ứng theo guideline `dms-lab-v1.1`. Nhóm cũng thực hiện bản overlap độc lập `c1-r2` để đo agreement.

## 1a. Quy ước đối chiếu before/after của nhóm

Nhóm dùng `issue_id` ổn định để đối chiếu hai lượt QC. Theo quy ước review của nhóm, issue có trong `reports/before/issues.csv` nhưng không còn trong `reports/after/issues.csv` được ghi `fixed`; issue vẫn còn trong lượt `after` được ghi `false_positive` vì nhóm đã xác nhận đó là trường hợp outside/occlusion hoặc frame-boundary, không phải lỗi cần sửa thêm. Toàn bộ quyết định và bằng chứng được lưu trong `qc/review_log.csv`.

## 2. Quy trình

1. Chuẩn bị media và frame map.
2. Tạo task state và landmark trên CVAT.
3. Gán rectangle face track cho video.
4. Gán 50 landmark thuộc 7 skeleton cho ảnh.
5. Export annotations-only.
6. Normalize và chạy các luật QC.
7. Review flag, sửa nhãn trên CVAT, export sang thư mục mới và chạy QC lại.

## 3. Kết quả kiểm tra hiện tại

Bản `reports/after/summary.json` ghi nhận:

- 3 clips.
- 1.440 state frames.
- 12 landmark images.
- 600 landmark points.
- 32 flags: 15 error và 17 review.
- 0 blocker.
- Accuracy: `not_evaluated` vì repo học viên không có gold.

Các nhóm lỗi chính còn xuất hiện trong báo cáo gồm `BAD_GROUP`, `MISSING_POINT_ID`, `EYE_AGGREGATE_MISMATCH`, `EVENT_DURATION`, `EVENT_UNKNOWN`, `UNKNOWN_NO_REASON` và `VISIBILITY_MIN`.

Kết quả đối chiếu hiện tại: 33 issue ở lượt before, trong đó 10 issue không còn ở after và được ghi `fixed`, 23 issue còn xuất hiện ở after và được nhóm ghi `false_positive` theo quy ước trên.

## 3b. Kết quả QC và agreement

Theo `qc/qc_summary.json`, quyết định lượt after là `Release` trên mẫu đã kiểm tra: state frames 0/1440 lỗi xác nhận, landmark points 0/600 lỗi xác nhận và events 0/6 lỗi xác nhận. Đây là quyết định trên mẫu QC của nhóm, không phải tuyên bố accuracy sản phẩm.

Theo `qc/agreement.json`, bản overlap c1 có landmark point error rate 0% và NME khoảng 0.00384. Agreement state/event được ghi riêng theo từng thuộc tính; các event còn disagreement được giữ trong báo cáo agreement, không diễn giải thành accuracy vì bản overlap là annotator agreement chứ không phải gold.

## 3a. Ghi chú giải trình của nhóm

Nhóm đã rà soát và sửa các nhãn có thể xác định trực tiếp trên CVAT trước khi tạo bản `after`. Một số flag còn lại nằm ở các trường hợp khó quan sát: khuôn mặt/điểm landmark bị che, event bị cắt ở biên clip hoặc bằng chứng không đủ để kết luận. Các trường hợp này phải được reviewer mở đúng job/frame và ghi `unresolved` hoặc `false_positive` kèm `evidence_ref` nếu không phải lỗi nhãn.

Tuy nhiên, nhóm không coi việc một điểm nằm ngoài ảnh là lý do để xóa điểm. Với landmark không quan sát được, point ID vẫn phải tồn tại, trạng thái phải là `outside` và phải có `visibility_reason`. Tương tự, face box và bảy skeleton của cùng một mặt vẫn phải được group chung. Vì vậy các flag `MISSING_POINT_ID` và `BAD_GROUP` chỉ được đóng sau khi kiểm tra lại cấu trúc export; không tự động loại bỏ các flag này với lý do `outside`.

Các event ngắn hơn ngưỡng được xử lý theo guideline: `eyes_closed` cần tối thiểu 16 frame, còn `yawn` và `phone` cần tối thiểu 30 frame ở 30 FPS. Event bị cắt ở biên clip được ghi nhận là trường hợp pending/review, không tự coi là positive.

## 4. Việc cần hoàn tất trước khi nộp

- Group face box và 7 skeleton trong từng ảnh landmark.
- Bổ sung đủ point ID cho các skeleton còn thiếu; nếu không quan sát được thì giữ đủ điểm với trạng thái `outside` và `visibility_reason` phù hợp.
- Sửa `eye` tổng hợp theo `eye_left` và `eye_right`.
- Xem lại event `yawn`, `phone`, `eyes_closed` theo đúng ngưỡng 30/30/16 frame.
- Với `unknown`, ghi `review_reason` và bật `can_review`; nếu quan sát được thì chọn `true` hoặc `false`.
- Ghi quyết định reviewer vào `qc/review_log.csv` với `status`, `decision` và `evidence_ref`.
- Chạy lại normalize/check từ export mới và tạo `qc/agreement.json`, `qc/qc_form.csv`, `qc/qc_summary.json`.

## 5. Giới hạn

Checker chỉ phát hiện vi phạm schema và quy tắc QC; các flag là yêu cầu review, không tự động chứng minh annotation sai. Kết quả cuối phải dựa trên bằng chứng CVAT và quyết định reviewer.
