# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Doanh nghiệp SME (Giám đốc hoặc Trưởng phòng nhân sự ký hợp đồng gói kết hợp 1.800.000 đ/tháng gồm 400 CV và phí vượt 5.000 đ/CV, trích từ ngân sách nhân sự; hiện bán trực tiếp B2B với tỷ lệ chia đối tác 0%).
- Ai dùng: Chuyên viên tuyển dụng/nhân sự (HR) của doanh nghiệp SME thao tác hằng tuần hoặc hằng tháng theo đợt tuyển để tải CV, xem bảng điểm khung năng lực và duyệt 15% ca AI chuyển lên; khác người ký hợp đồng ở phần lớn SME.
- Chạm người dùng cuối: Không có trung gian (bán trực tiếp B2B cho phòng nhân sự SME, chưa qua đại lý hay nền tảng trung gian; ứng viên nộp CV cho SME chỉ nhận thông báo có dùng AI hỗ trợ chứ không tương tác trực tiếp với sản phẩm của chúng tôi).

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến từ doanh nghiệp SME (ký gói thuê bao hằng tháng theo khung năng lực riêng), người dùng thật là chuyên viên nhân sự của doanh nghiệp đó, và chúng tôi bán trực tiếp không qua trung gian (tỷ lệ chia đối tác 0%, không trực tiếp phục vụ người dùng cuối là ứng viên).

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Ký xong bao nhiêu ngày thì khách thấy kết quả đo được (Time-to-first-value) | Chưa đo được, làm được trong 2 tuần | Cần gắn dấu thời gian từ ngày ký pilot/hợp đồng đến lúc HR xuất báo cáo bảng điểm đợt CV thật đầu tiên (≥ 50 CV) trên nhật ký hệ thống |
| Tổng cơ hội đang có ÷ chỉ tiêu doanh thu quý | Đo được hôm nay | Bảng theo dõi cơ hội bán hàng B2B (CRM) của 2 nhân sự kinh doanh chia cho chỉ tiêu 14 SME mới/tháng từ Khối 1 (Day 24, sheet 3) |
| % hợp đồng chết ở khâu duyệt an toàn, phòng mua hàng | Chưa biết cách đo | SME Việt Nam ít có phòng mua hàng hoặc bộ phận an ninh thông tin tách bạch và thường im lặng khi từ chối; hiện chưa biết cách tách chính xác deal chết do lo ngại PII/pháp lý AI với lý do giá hay thiếu nhu cầu |
| % khách chạy thử rồi ký thật | Chưa đo được, làm được trong 2 tuần | Cần theo dõi danh sách 10 SME trong đợt chạy thử 90 ngày và ghi nhận tỷ lệ ký hợp đồng trả phí trong vòng 30 ngày sau khi kết thúc pilot |
| % người được cấp tài khoản thật sự dùng | Chưa đo được, làm được trong 2 tuần | Cần bật sự kiện đăng nhập và hoàn tất chấm/duyệt ít nhất 50 CV thật theo từng tài khoản HR trên nhật ký sản phẩm |
| Một khách chiếm bao nhiêu % doanh thu | Đo được hôm nay | Sổ hóa đơn thuê bao hằng tháng (phí nền 1.800.000 đ + phí vượt 5.000 đ/CV của khách lớn nhất chia cho tổng doanh thu tháng) |
