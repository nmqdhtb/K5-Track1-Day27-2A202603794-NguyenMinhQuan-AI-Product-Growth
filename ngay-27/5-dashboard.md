# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Trợ lý AI sàng lọc CV và tạo câu hỏi phỏng vấn sơ bộ cho SME
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Thời gian tới giá trị đầu tiên · hiện 34 ngày (Giả định) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Thời gian tới giá trị đầu tiên | Giả định: 34 ngày (trung vị 3 SME đầu) | ≤ 14 / 15–30 / > 30 ngày | TỰ TÍNH | O1, G1 | ĐỎ |
| BÁO SỚM | L2 | Chi phí AI mỗi hồ sơ CV | Giả định: 2.380 đ (310 + 27%×6.000 + 450) | ≤ 1.990 / 1.991–2.620 / > 2.620 đ | TỰ TÍNH | G2 | VÀNG |
| BÁO SỚM | L3 | Tỷ lệ phủ phễu cơ hội quý | Giả định: 3,5 lần (485 ÷ 138,6 triệu) | ≥ 3,3 / 1,9–3,2 / < 1,9 lần | TỰ TÍNH | O1 | XANH |
| VẬN HÀNH | O1 | Tỷ lệ SME pilot ký trả phí | Giả định: chưa có số (đang tháng 1/3 pilot) | > 50% / 35%–50% / < 35% | NGÀNH | G1 | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ SME có HR dùng hằng tháng | Giả định: chưa có mốc (đo chu kỳ 1/2: 8/12 SME) | chưa có mốc | TỰ ĐO | G1 | XÁM |
| VẬN HÀNH | O3 | Tỷ trọng doanh thu khách lớn nhất | Giả định: 19,9% (7,0 ÷ 35,2 triệu) | < 17% / 17%–25% / > 25% | TỰ TÍNH | G1 | VÀNG |
| KẾT QUẢ | G1 | Doanh thu bình quân / SME / tháng | Giả định: 2.933.333 đ (35,2 triệu ÷ 12 SME) | ≥ 2,95 / 2,65–2,949 / < 2,65 triệu | TỰ TÍNH | — | VÀNG |
| KẾT QUẢ | G2 | Biên lợi nhuận gộp bình quân | Giả định: 52,2% ((35,2 − 16,83) ÷ 35,2 triệu) | ≥ 60,0% / 47,4%–59,9% / < 47,4% | TỰ TÍNH | — | VÀNG |

## 5 luật (⏹ = luật ngừng)

1. NẾU L1 > 30 ngày TRONG 3 SME triển khai gần nhất VÀ khách đã bàn giao đủ khung năng lực từ tuần 1 THÌ dừng nhận thêm SME chạy thử mới trong 2 tuần, cắt phạm vi xuống 1 vị trí ≥ 50 CV và cử 1 kỹ sư hỗ trợ cài khung năng lực KHÔNG THÌ không tuyển thêm nhân sự bán hàng hay chạy thêm quảng cáo B2B để kéo hợp đồng vào phễu đang tắc. ⏹
2. NẾU L2 > 2.620 đ/CV TRONG 2 tuần liên tiếp VÀ tổng khối lượng ≥ 500 CV/tuần THÌ đóng băng mở rộng khách mới, rà 50 hồ sơ lỗi/duyệt lại để nén prompt và hạ tỷ lệ HR duyệt về ≤ 15% KHÔNG THÌ không tắt lớp ẩn danh PII hay bỏ kiểm tra ngẫu nhiên 5%. ⏹
3. NẾU L3 < 1,9 lần TRONG 3 tuần liên tiếp THÌ chuyển 50% thời gian của 2 sales sang gọi trực tiếp 30 SME tuyển ≥ 5 vị trí/tháng và demo bằng 20 CV thật của khách KHÔNG THÌ không đưa liên hệ chưa demo vào phễu để làm đẹp L3 và không giảm giá gói nền 1.800.000 đ/tháng.
4. NẾU O1 < 35% TRONG 2 đợt chạy thử liên tiếp VÀ có ≥ 6 SME hoàn thành pilot THÌ gọi phỏng vấn 100% trưởng phòng HR không ký trong 5 ngày, sửa báo cáo giá trị và hoàn thiện bộ bằng chứng PII/thiên vị KHÔNG THÌ không giảm giá gói nền 1.800.000 đ/tháng hay tặng thêm dùng thử miễn phí quá 30 ngày.
5. NẾU G1 < 2.650.000 đ TRONG 2 tháng liên tiếp VÀ đang có ≥ 10 SME trả phí THÌ ngừng tuyển thêm 2 vị trí, cắt 50% chi phí bán hàng để hạ định phí từ 160 triệu xuống 110 triệu đ/tháng và tập trung SME chuỗi tuyển ≥ 800 CV/tháng KHÔNG THÌ không mở gói không giới hạn CV và không hạ phí vượt dưới giá sàn 4.898 đ/CV. ⏹

- GUARDRAIL: Khi đẩy tự động hóa để hạ L2 ≤ 1.990 đ/CV hoặc rút ngắn L1 ≤ 14 ngày, độ đồng thuận AI–HR không được dưới 95%, tỷ lệ lọt PII phải giữ = 0% và tỷ lệ từ chối nhầm đạt chuẩn không được vượt 0,3% (cổng Mức 2 Day 23); vi phạm thì phải lùi về Mức 1 trong 15 phút.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì số giả định tháng đầu L1 = 34 ngày đã vượt ngưỡng đỏ > 30 ngày trên 3 SME triển khai gần nhất dù khách đã gửi đủ khung năng lực từ tuần 1 (các chỉ số vàng như L2, O3, G1, G2 chưa chạm ngưỡng đỏ).

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Thời gian tới giá trị đầu tiên | ≤ 14 ngày trên ít nhất 3 SME thí điểm | Nhật ký hệ thống ghi nhận dấu thời gian ký đến xuất báo cáo ≥ 50 CV và biên bản xác nhận của 3 trưởng phòng HR | FIX: ở lại 30 ngày, thu hẹp phạm vi xuống 1 vị trí chuẩn hóa và cài mẫu khung năng lực sẵn (dùng FIX tối đa 1 lần cho L1) |
| Ngày 60 | L2 · Chi phí AI mỗi hồ sơ CV | ≤ 1.990 đ/CV trên ≥ 500 CV thật (tỷ lệ HR duyệt ≤ 15%) | Hóa đơn API mô hình, nhật ký hàng chờ duyệt HR trên ≥ 500 CV và biên bản kiểm định bộ đề chuẩn (0% lọt PII) | PIVOT: chuyển từ tự động Mức 2 sang công cụ hỗ trợ lọc tiêu chí cứng bán kèm dịch vụ cài đặt hoặc thu hẹp về nhóm vị trí phổ thông chuẩn hóa |
| Ngày 90 | O1 · Tỷ lệ SME pilot ký trả phí | ≥ 50% (ít nhất 5/10 SME ký trả phí) | Hợp đồng trả phí có dấu doanh nghiệp và sao kê thu tiền tháng đầu trên tài khoản công ty | KILL: nếu < 35% (< 4/10 SME ký) sau khi đã sửa L1 và L2 thì dừng thương mại hóa; nếu 35%–49% thì PIVOT sang phân phối qua nền tảng ATS (B2B2C) |

- KILL CRITERIA: Dừng hẳn dự án vào ngày 14/03/2027 (Ngày 90) nếu tỷ lệ SME chạy thử ký trả phí O1 < 35% (< 4/10 doanh nghiệp) hoặc chi phí AI mỗi CV L2 vẫn > 2.620 đ/CV sau 1 vòng FIX, nhằm bảo toàn tiền mặt trước mốc hết tiền tháng 9 của kịch bản xấu.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| O1 · Tỷ lệ SME pilot ký trả phí | Hoàn tất đủ chu kỳ chạy thử 90 ngày trên 10 SME và đối chiếu hợp đồng ký trả phí sau 30 ngày | 14/03/2027 |
| O2 · Tỷ lệ SME có HR dùng hằng tháng | Bật sự kiện theo dõi đăng nhập cùng xử lý ≥ 50 CV thật theo từng tài khoản HR và đo đủ 2 chu kỳ 30 ngày liên tiếp | 14/02/2027 |
| % hợp đồng chết ở khâu duyệt an toàn, phòng mua hàng | Bổ sung trường lý do mất deal trên CRM và quy trình gọi phỏng vấn 5 phút với SME từ chối để tách lý do lo ngại PII/pháp lý AI | 14/01/2027 |
