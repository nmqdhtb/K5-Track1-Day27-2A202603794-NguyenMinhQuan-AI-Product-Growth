# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Trích xuất Khối 1 từ repo Day 24 (`CS9_Workshop.xlsx`) và đối chiếu 6 chỉ số B2B (slide 37 deck Day 27) ở Trạm 1 | AI tổng hợp, tôi rà soát và chốt mô hình B2B | Đối chiếu từng ô trong sheet 1, 2, 3, 5, 7 của Day 24 (`tom_tat.py`) và kiểm tra đủ 6 dòng slide 37; tự đánh dấu `Chưa biết cách đo` cho tỷ lệ hợp đồng chết ở khâu duyệt an toàn/mua hàng thay vì đánh tất cả đo được. |
| Thiết kế 8 chỉ số & thẻ đèn ở Trạm 2 (`2-metrics.csv`) | Tôi chốt khung, AI phản biện 5 điểm | AI gợi ý thêm chỉ số NPS và DAU hằng ngày; **từ chối** cả hai vì tuyển dụng SME chạy theo chu kỳ tuần/tháng (không phải nhịp ngày) và NPS không viết được cột `predicts` rõ độ trễ. |
| Suy ngược 6 ngưỡng TỰ TÍNH ở Trạm 3 (`3-thresholds.md`) | AI đề xuất phép tính, tôi tự bấm máy tính kiểm lại | Tự tính lại `4.981 × 0,40 = 1.992 đ/CV` (làm tròn `1.990 đ/CV`), `4.981 × 0,526 = 2.620 đ/CV`, `1 ÷ 0,30 = 3,33 lần`; **từ chối** gợi ý giữ quy ước tròn `3 lần` cho L3 và **từ chối** đặt mốc ngành không có nguồn cho O2 (chuyển O2 sang `TỰ ĐO`). |
| Red-team 5 luật xử lý (`4-rules.md`) và rà 3 cổng 90 ngày (`5-dashboard.md`) ở Trạm 4–5 | AI phản biện false positive/gameability, tôi viết lại | Thêm điều kiện mẫu `VÀ` để tránh báo động giả khi mẫu nhỏ, viết vế `KHÔNG THÌ` cấm đưa liên hệ chưa demo vào phễu để làm đẹp L3, và kiểm tra cổng Ngày 30 là cổng học (không đặt doanh thu), không lặp `FIX` hai lần. |
