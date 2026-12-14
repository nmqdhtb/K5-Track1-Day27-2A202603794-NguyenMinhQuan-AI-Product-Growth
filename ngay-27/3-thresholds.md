# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

## Số liệu Khối 1 từ Day 24 (bài D)

Nguồn truy xuất: [CS9_Workshop.xlsx (Day 24)](https://github.com/nmqdhtb/K5-Track1-Day24-2A202603794-NguyenMinhQuan-AI-Product-Economics/blob/main/ngay-24/CS9_Workshop.xlsx).

- Giá gói kết hợp: `1.800.000 đ/tháng` (gồm `400 CV`) + phí vượt `5.000 đ/CV` (giá sàn `4.898 đ/CV` = `3 × 1.633 đ/CV`).
- Chi phí mỗi việc cơ sở: `1.633 đ/CV` (`283 đ` gọi AI & 8% gọi lại + `900 đ` HR duyệt `15% × 4 phút × 90.000 đ/giờ` + `450 đ` hạ tầng, đánh giá, tuân thủ).
- Cơ cấu khách cơ sở: `75%` khách thường (`350 CV/tháng`, trả `1.800.000 đ`), `25%` khách dùng nhiều (`1.600 CV/tháng`, trả `7.800.000 đ`) → bình quân `662,5 CV/tháng`, doanh thu bình quân `3.300.000 đ/SME/tháng` (≈ `4.981 đ/CV`), chi phí AI bình quân `1.081.621 đ/SME/tháng`, biên gộp `67,2%`.
- Kinh tế & tăng trưởng cơ sở: CAC `5.000.000 đ/SME` (gồm demo & ~2 ngày công cài khung năng lực), tỷ lệ chia đối tác `0%`, khách mới tháng 1 = `14 SME` (2 nhân sự kinh doanh), churn `4%/tháng` (25 tháng), LTV `55,46 triệu đ`, hoàn vốn CAC `2,3 tháng`, định phí `160 triệu đ/tháng`, tiền mặt `2,2 tỷ đ`, kịch bản xấu hết tiền tháng `9`.
- Mức hòa vốn NPV = 0 (Sheet 5, dòng 72–77): ARPU tối thiểu `2.644.610 đ`, biên gộp tối thiểu `47,4%`, CAC tối đa `9.899.153 đ`, khách mới tháng đầu tối thiểu `8,1 SME`.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Thời gian tới giá trị đầu tiên (Time-to-first-value) | ≤ 14 ngày | 15–30 ngày | > 30 ngày | TỰ TÍNH: xem phép tính L1 | Chỉ khi cài khung năng lực và xử lý xong đợt 50 CV đầu trong ≤ 14 ngày thì khách mới kịp thấy giá trị ở chu kỳ tuyển đầu, còn vượt > 30 ngày sẽ không kịp giữ lại ít nhất 60 ngày dùng thật trong đợt thử nghiệm 90 ngày. |
| L2 | Chi phí AI mỗi hồ sơ CV (gồm gọi AI/duyệt HR/hạ tầng) | ≤ 1.990 đ/CV | 1.991–2.620 đ/CV | > 2.620 đ/CV | TỰ TÍNH: xem phép tính L2 | Neo từ giá thu bình quân 4.981 đ/CV ở Day 24: vượt 1.990 đ/CV làm biên gộp tụt dưới mục tiêu 60%, còn vượt 2.620 đ/CV làm biên tụt dưới mức hòa vốn NPV 47,4%. |
| L3 | Tỷ lệ phủ phễu cơ hội quý (Pipeline coverage) | ≥ 3,3 lần | 1,9–3,2 lần | < 1,9 lần | TỰ TÍNH: xem phép tính L3 | Tính theo công thức 1 ÷ tỷ lệ chốt 30% thay cho quy ước 3 lần (slide 37): dưới 1,9 lần sẽ kéo số khách mới xuống dưới mức hòa vốn NPV 8,1 SME/tháng. |
| O1 | Tỷ lệ SME chạy thử chuyển sang ký trả phí | > 50% | 35%–50% | < 35% | NGÀNH: ICONIQ 2026 (slide 37 deck Day 27: chạy thử sang ký thật ~50%, tăng từ 36% năm 2025) · kiểm tra 14/12/2026 | Mức trên 50% khớp trung vị B2B AI 2026 của ICONIQ, còn rơi xuống dưới 35% (thấp hơn cả mức năm 2025) sẽ đẩy CAC tăng trên 1,5 lần về vùng kịch bản xấu. |
| O2 | Tỷ lệ SME có tài khoản HR thật sự dùng hằng tháng | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Sản phẩm mới bước vào giai đoạn thử nghiệm nên chưa có lịch sử nhịp tuyển tự nhiên của tệp SME, cần đo 2 chu kỳ 30 ngày liên tiếp để lập mốc nội bộ thay vì đoán cảm tính. |
| O3 | Tỷ trọng doanh thu từ một khách hàng lớn nhất | < 17% | 17%–25% | > 25% | TỰ TÍNH: xem phép tính O3 | Ở quy mô cơ sở 14 SME tháng đầu, một khách tuyển nhiều (7,8 triệu/tháng) chiếm 16,9% doanh thu; nếu vượt 25% thì rủi ro mất 1 khách đó sẽ làm doanh thu hụt sâu hơn biên an toàn -19,9% của NPV. |
| G1 | Doanh thu bình quân mỗi SME mỗi tháng (ARPU) | ≥ 2.950.000 đ | 2.650.000–2.949.000 đ | < 2.650.000 đ | TỰ TÍNH: xem phép tính G1 | Biến nguy hiểm nhất ở Day 24 có mức hòa vốn NPV = 2.644.610 đ/SME/tháng nên dưới 2.650.000 đ là vùng âm NPV, còn ≥ 2.950.000 đ giữ đệm an toàn giữa cơ sở và hòa vốn. |
| G2 | Biên lợi nhuận gộp bình quân | ≥ 60,0% | 47,4%–59,9% | < 47,4% | TỰ TÍNH: xem phép tính G2 | Day 24 chốt biên gộp ≥ 60,0% để hoàn vốn CAC trong 2,3 tháng, còn rơi dưới 47,4% là thủng mức hòa vốn NPV 24 tháng. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### L1

- Thời gian cài khung năng lực ban đầu (Khối 1, Sheet 3 ghi chú CAC) ≈ 2 ngày công
- Nhịp tuyển bình quân của khách thường (Khối 1, Sheet 2): 350 CV/tháng ÷ 30 ngày ≈ 11,7 CV/ngày; tính riêng 1 vị trí chính (~4,2 CV/ngày) để gom đợt đầu 50 CV: 50 ÷ 4,2 ≈ 12 ngày
- Mốc Xanh = 2 + 12 = 14 ngày (≤ 14 ngày)
- Thời hạn đợt chạy thử nghiệm (Khối 1, Sheet 7 câu 1) = 90 ngày; thời gian chạy thật tối thiểu cần để quan sát 2 chu kỳ tuyển (slide 38: > 60 ngày chưa thấy giá trị thì không gia hạn) = 60 ngày
- Trần Đỏ = 90 − 60 = 30 ngày (> 30 ngày là Đỏ; từ 15–30 ngày là Vàng)

### L2

- Số việc bình quân / SME / tháng (Khối 1, Sheet 2): 0,75 × 350 + 0,25 × 1.600 = 262,5 + 400 = 662,5 CV/tháng
- Doanh thu bình quân / SME / tháng (Khối 1, Sheet 2): 0,75 × 1.800.000 + 0,25 × 7.800.000 = 1.350.000 + 1.950.000 = 3.300.000 đ/tháng
- Doanh thu bình quân mỗi CV = 3.300.000 ÷ 662,5 ≈ 4.981 đ/CV
- Trần Xanh (biên lợi nhuận gộp mục tiêu ≥ 60,0%, Sheet 7 dòng 6): 4.981 × (1 − 0,60) = 4.981 × 0,40 = 1.992,4 đ/CV ≈ 1.990 đ/CV (tương ứng ~21% HR duyệt: 283 + 0,21 × 6.000 + 450 = 1.993 đ)
- Trần Đỏ (biên lợi nhuận gộp hòa vốn NPV ≥ 47,4%, Sheet 5 dòng 73): 4.981 × (1 − 0,474) = 4.981 × 0,526 = 2.620,0 đ/CV = 2.620 đ/CV (tương ứng ~31,5% HR duyệt: 283 + 0,315 × 6.000 + 450 = 2.623 đ)

### L3

- Chỉ tiêu doanh thu mới quý (cơ sở Khối 1, Sheet 3): 14 SME/tháng × 3.300.000 đ × 3 tháng = 138.600.000 đ
- Tỷ lệ chuyển đổi gộp từ cơ hội đã demo đến ký thật = 60% đồng ý chạy thử × 50% ký thật sau pilot (ICONIQ 2026) = 0,60 × 0,50 = 0,30 (30%)
- Mức Xanh theo hướng dẫn slide 37 (1 ÷ tỷ lệ chốt): 1 ÷ 0,30 ≈ 3,33 lần ≈ 3,3 lần
- Tỷ lệ khách mới tối thiểu để hòa vốn NPV (Khối 1, Sheet 5 dòng 75): 8,1 ÷ 14 ≈ 0,579 (57,9%)
- Mức Đỏ = 3,33 × 0,579 ≈ 1,93 lần ≈ 1,9 lần (kiểm tra ngược: 1,9 × 138.600.000 × 0,30 ÷ 9.900.000 ≈ 8,0 SME/tháng; dưới 1,9 lần là Đỏ, 1,9–3,2 lần là Vàng)

### O3

- Tổng doanh thu tháng 1 ở quy mô cơ sở 14 SME (Khối 1, Sheet 3): 14 × 3.300.000 = 46.200.000 đ/tháng
- Doanh thu 1 khách dùng nhiều 1.600 CV/tháng (Khối 1, Sheet 2): 1.800.000 + (1.600 − 400) × 5.000 = 1.800.000 + 6.000.000 = 7.800.000 đ/tháng
- Tỷ trọng của 1 khách dùng nhiều ở tháng 1 = 7.800.000 ÷ 46.200.000 ≈ 0,1688 = 16,9% → đặt ngưỡng Xanh < 17%
- Biên sụt giảm doanh thu tối đa trước khi NPV âm (Khối 1, Sheet 5 dòng 72): 1 − (2.644.610 ÷ 3.300.000) = 0,1986 ≈ 19,9%; trên 25% nghĩa là mất 1 khách lớn lập tức đẩy doanh thu hụt sâu hơn vùng an toàn -19,9% (Đỏ > 25%, Vàng 17%–25%)

### G1

- Doanh thu bình quân cơ sở (Khối 1, Sheet 2): 3.300.000 đ/SME/tháng
- Doanh thu bình quân tối thiểu hòa vốn NPV = 0 (Khối 1, Sheet 5 dòng 72): 2.644.610 đ/SME/tháng → làm tròn thành ngưỡng Đỏ < 2.650.000 đ (trùng mức luật Sheet 7 câu 4)
- Mức cảnh báo sớm Vàng/Xanh (Khối 1, Sheet 7 câu 5): (3.300.000 + 2.644.610) ÷ 2 = 2.972.305 đ ≈ 2.950.000 đ → đặt Xanh ≥ 2.950.000 đ, Vàng 2.650.000–2.949.000 đ

### G2

- Biên lợi nhuận gộp bình quân cơ sở (Khối 1, Sheet 2 & Sheet 4): (3.300.000 − 1.081.621) ÷ 3.300.000 = 2.218.379 ÷ 3.300.000 ≈ 0,6722 = 67,2%
- Ngưỡng Xanh theo mục tiêu kinh tế đơn vị (Khối 1, Sheet 1 dòng 27 & Sheet 7 dòng 6): ≥ 60,0%
- Ngưỡng Đỏ theo mức hòa vốn NPV = 0 (Khối 1, Sheet 5 dòng 73): < 47,4% (Vàng từ 47,4% đến 59,9%)
