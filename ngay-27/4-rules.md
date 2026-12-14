# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 > 30 ngày
- TRONG: 3 SME triển khai gần nhất
- VÀ: khách đã bàn giao đủ khung năng lực từ tuần 1
- THÌ: Dừng nhận thêm SME chạy thử mới trong 2 tuần, cắt phạm vi triển khai xuống đúng 1 vị trí tuyển nhiều nhất (≥ 50 CV) và cử 1 kỹ sư hỗ trợ trực tiếp cài khung năng lực để kéo L1 về ≤ 14 ngày.
- KHÔNG THÌ: Không tuyển thêm nhân sự bán hàng hay chạy thêm quảng cáo B2B để kéo thêm hợp đồng vào phễu triển khai đang tắc.

## Luật 2 · L2 ⏹
- NẾU: L2 > 2.620 đ/CV
- TRONG: 2 tuần liên tiếp
- VÀ: tổng khối lượng xử lý ≥ 500 CV/tuần
- THÌ: Đóng băng việc mở rộng khách mới, rà soát 50 hồ sơ phải duyệt lại hoặc gọi lại nhiều nhất để nén prompt, tách bước lọc tiêu chí cứng bằng quy tắc rẻ hơn và hạ tỷ lệ HR duyệt về ≤ 15%.
- KHÔNG THÌ: Không tắt lớp ẩn danh PII hay bỏ bước kiểm tra ngẫu nhiên 5% để ép giảm chi phí AI bằng cách đánh đổi chất lượng và tuân thủ.

## Luật 3 · L3
- NẾU: L3 < 1,9 lần
- TRONG: 3 tuần liên tiếp
- THÌ: Chuyển 50% thời gian của 2 nhân sự kinh doanh sang gọi trực tiếp 30 SME tuyển ≥ 5 vị trí/tháng và tổ chức demo bằng chính 20 CV thật của khách ngay tuần sau.
- KHÔNG THÌ: Không hạ chuẩn cơ hội bằng cách đưa liên hệ chưa demo vào phễu để làm đẹp L3, và không giảm giá gói nền 1.800.000 đ/tháng để câu demo.

## Luật 4 · O1
- NẾU: O1 < 35%
- TRONG: 2 đợt chạy thử liên tiếp
- VÀ: tổng số SME hoàn thành chạy thử ≥ 6 doanh nghiệp
- THÌ: Gọi phỏng vấn trực tiếp 100% trưởng phòng HR không ký trong 5 ngày làm việc, sửa báo cáo giá trị theo số giờ HR tiết kiệm được và hoàn thiện bộ bằng chứng kiểm thử PII/thiên vị trước khi mở đợt pilot tiếp theo.
- KHÔNG THÌ: Không giảm giá gói nền 1.800.000 đ/tháng hay tặng thêm thời gian dùng thử miễn phí quá 30 ngày để giữ khách chưa thấy giá trị.

## Luật 5 · G1 ⏹
- NẾU: G1 < 2.650.000 đ
- TRONG: 2 tháng liên tiếp
- VÀ: đang có ≥ 10 SME trả phí
- THÌ: Ngừng kế hoạch tuyển thêm 2 vị trí, cắt 50% chi phí bán hàng để hạ định phí từ 160 triệu xuống 110 triệu đ/tháng theo phương án Day 24, và chuyển tệp mục tiêu sang SME chuỗi bán lẻ/dịch vụ tuyển ≥ 800 CV/tháng.
- KHÔNG THÌ: Không mở gói không giới hạn CV (lỗ biên -45,1% ở khách dùng nhiều) và không hạ phí vượt hạn mức xuống dưới giá sàn 4.898 đ/CV.

## Guardrail

- Khi đẩy tỷ lệ xử lý tự động để hạ L2 xuống ≤ 1.990 đ/CV hoặc rút ngắn L1 về ≤ 14 ngày, độ đồng thuận AI–HR không được giảm dưới 95%, tỷ lệ lọt PII phải giữ tuyệt đối = 0% và tỷ lệ từ chối nhầm ứng viên đạt chuẩn không được vượt 0,3% (cổng Mức 2 Day 23); vượt bất kỳ mức nào thì thay đổi đó không tính là thắng và phải lùi về Mức 1 trong 15 phút.
