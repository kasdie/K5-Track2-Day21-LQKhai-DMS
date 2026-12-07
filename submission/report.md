# Báo cáo Day 21 · DMS — nhóm g03

Dữ liệu: 3 clip tổng hợp 16 s, 30 fps, 480 frame mỗi clip: c1 `fatigue` (synthetic_rgb), c2 `distraction`
(simulated_gray, không phải NIR), c3 `occlusion` (synthetic_rgb). Có 12 ảnh landmark: 3 ảnh tổng hợp cho mỗi clip
và 3 ảnh LaPa (c1r mặt nghiêng, c2r bị kính râm che, c3r biểu cảm mạnh). Guideline dms-lab-v1.1. Mọi chỉ số là
**đồng thuận giữa người gán hoặc lỗi đã xác nhận qua review**, không phải accuracy so với gold.

## 1. Số liệu trước / sau

`check` (flag tự động, không phải lỗi đã xác nhận):

| Lượt | Blocker | Error | Review |
|---|---:|---:|---:|
| before (`qc/before/`) | 0 | 1 (EVENT_STATE_CONFLICT c3) | 4 |
| after (`qc/after/`) | 0 | 0 | 4 (đã xử lý trong `review_log.csv`, đều là `false_positive`) |

Lỗi **đã xác nhận** theo tầng. Mỗi tầng có mẫu số riêng, không cộng chung. Số lỗi đếm từ chênh lệch giữa
`work/before` và `work/after`:

| Tầng | Mẫu số | Before | After |
|---|---:|---|---|
| A · frame state | 1440 | 11 (0,8 %): c2 frame 53–63 | 0 |
| A · điểm landmark | 600 | 10 (1,7 %): visibility_reason lông mày c2r | 0 |
| B · event | 5 | 1 (20 %): sót yawn c3 55–84 | 0 |
| **Quyết định** (`qc_summary.json`) | | **Rework (batch)**: tầng event > 10 % | **Release**: mọi tầng ≤ 5 %, review xong |

Ngoài ra, trong lúc tự kiểm (trước lượt export before chính thức), nhóm đã sửa một track thừa ở c1 frame 156
(MULTIPLE_DRIVER). Lỗi này không có trong số liệu before.

## 2. Ca khó và cách xử lý

1. **Ngưỡng event sát biên.** c3 có đoạn nhắm mắt 125–139 dài 15 frame, nên event là `false` (cần ≥ 16). c3 có
   đoạn ngáp 55–84 dài đúng 30 frame, nên event là `true`. c1 có đoạn `mouth=yawn` 126–154 dài 29 frame, nên event
   là `false`. Lệch một frame là đổi kết quả, nên ranh giới được xem từng frame.
2. **Đoạn chạm biên clip.** Ở c1 466–479 (14 frame) và c3 472–479 (8 frame), mắt nhắm tới frame cuối. Nhóm gán
   `true` + `review_reason=partial_event`; toolkit ghi `pending`, không tính positive.
3. **Hai mắt khác nhau.** c1 188–193 có một mắt nhắm, một mắt mở, nên gán `eye=unknown` + `asymmetric`. Trái/phải
   tính theo ảnh, có đối chiếu với landmark của ảnh frame 191.
4. **Bị che (c2, c3).** Trường bị che gán `occluded` + `review_reason=occlusion`. Khi không thấy bằng chứng, event
   gán `unknown` và không nối event qua đoạn bị che (c3 228–254, 296–329, 360–394). Ở c2 frame 53–63, lần 1 có gán
   `gaze=side` trong khi `head=unknown`, tự mâu thuẫn. Sau review, sửa thành `eye`/`mouth`=occluded và
   `head`/`gaze`=unknown.
5. **Gaze khi nhắm mắt.** Guideline không quy định. Nhóm giữ `gaze=road` khi đầu nhìn thẳng và áp dụng thống nhất
   cho 3 clip. Người gán `-r2` chọn `unknown` (thiếu `review_reason`), và đây là nguồn lệch gaze lớn nhất (48 frame).
6. **Cúi đầu không phải điện thoại.** c2 206–230 gán `head=down`, `gaze=other`. Chỉ đoạn 99–128 thấy rõ đang nhìn
   điện thoại mới gán `phone`, dài 30 frame nên event là `true`.
7. **LaPa bị kính râm che (c2r).** Mắt gán `outside` (không có căn cứ), lông mày gán `occluded` (ước lượng được
   dưới gọng kính), cùng lý do `sunglasses`. Cờ VISIBILITY_MIN được ghi là `false_positive` có lý do. Điểm `outside`
   trên ảnh LaPa bị tính sai vị trí, nhưng nhóm vẫn theo guideline.

## 3. Đồng thuận và phân xử (c1 vs c1-r2, `qc/agreement.json`)

| Tầng | Kết quả |
|---|---|
| State (480 frame) | 18,3 % frame có ít nhất 1 trường lệch; `eye`, `mouth`, `head` khớp 100 %; `eye_left`/`eye_right` khớp 98,75 %; `gaze` khớp 90 % |
| Event | TP 1, FP 2, FN 0 → F1 0,5; cặp khớp 18–33 với 17–34 (tIoU 8/9) |
| Landmark (150 điểm) | 150/150 trong dung sai, NME 0,006 |

Phân xử 6 chỗ lệch (`qc/adjudication.csv`). Cả 6 đều giữ bản c1, căn cứ vào guideline:

- 17–34 so với 18–33: event phải trùng đúng đoạn `closed`.
- 70–87: chỉ có 15 frame `closed`, chưa đủ ngưỡng.
- Yawn 126–154: 29 frame, chưa đủ 30.
- 466–479: đoạn chạm biên gán `partial_event`, không gán `unknown`.
- 188–193: `-r2` gán ngược trái/phải. Landmark frame 191 của **cả hai** người đều cho thấy mắt bên trái ảnh nhắm.
- `gaze` khi nhắm mắt: giữ theo quy ước của nhóm.

Bài học: phần lớn chỗ lệch nằm ở **luật event** (ngưỡng, ranh giới, `partial_event`), không nằm ở việc nhìn
trạng thái. Hai người khớp 100 % ở `eye`, `mouth`, `head`.

## 4. Hạn chế

- **Tính độc lập của overlap không hoàn toàn.** Bản `-r2` đầu tiên là bản chép nhãn c1 (box trùng tới 0,01 px,
  480/480 frame giống nhau). Bản đó bị loại. Bản dùng để đo là track mới vẽ lại, nhưng người gán đã thấy nhãn c1
  trước khi vẽ, nên đồng thuận có thể bị đánh giá cao hơn thực tế.
- **Một người gán cả c1, c2, c3.** Lỗi mang tính thói quen (ví dụ quy ước gaze) sẽ lặp lại ở mọi clip và không bị
  phát hiện qua đồng thuận. Overlap chỉ có ở c1.
- **Mẫu nhỏ.** Tầng event chỉ có 5 event, nên một lỗi đã là 20 %. Tỉ lệ này dao động mạnh.
- **Không có gold.** Release là quyết định trên mẫu đã kiểm, dựa vào lỗi đã xác nhận và phân xử, không phải
  accuracy. Vị trí điểm landmark và ngưỡng mắt (mục A2, A7 trong phiếu QC) do người xem bằng mắt.
- **Dữ liệu tổng hợp.** Mặt hoạt hình đổi trạng thái rất dứt khoát và video không phải NIR, nên kết quả không đại
  diện cho camera DMS thật.
- CVAT 2.74.1 khác bản toolkit đã thử (2.75). Mọi export đọc lại đủ frame, 0 BAD_FRAME_MAP/EXPORT_COVERAGE.
