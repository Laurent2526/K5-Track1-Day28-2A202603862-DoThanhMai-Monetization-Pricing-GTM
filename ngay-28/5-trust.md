# Trạm 5 · Vì sao họ tin (ô 4)

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể trả lời sai nếu bảng học phí hoặc lịch khai giảng cũ. Bot chỉ trả lời từ nguồn dữ liệu được trung tâm duyệt; ngoài dữ liệu hoặc khi không chắc thì chuyển người. Nhóm vận hành rà lại 5% hội thoại mỗi tháng. Nếu phát hiện báo nhầm giá, tạm dừng câu trả lời liên quan, báo ngay cho trung tâm để họ chủ động liên hệ phụ huynh, sửa nguồn dữ liệu và rà soát các cuộc hội thoại tương tự.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Tin nhắn và số điện thoại phụ huynh không được dùng để huấn luyện mô hình theo điều khoản nhà cung cấp API đã chọn; hiện nhà cung cấp cụ thể và điều khoản hợp đồng chưa được xác nhận. Trước pilot phải chốt nhà cung cấp, bật chế độ không huấn luyện nếu có, xác nhận nơi lưu log tại Việt Nam và quy định xóa log sau 90 ngày trong hợp đồng.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Log và lead cần được xuất CSV theo trung tâm; hợp đồng pilot sẽ quy định xuất toàn bộ dữ liệu trong 5 ngày làm việc kể từ yêu cầu hoặc thông báo ngừng dịch vụ, rồi xác nhận lịch xóa bản lưu. Đây là điều khoản cần hoàn tất trước khi nhận dữ liệu thật.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline dd/mm/yyyy |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Nhóm sản phẩm: dựng eval theo intent và handoff trước pilot, deadline 31/12/2026 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Nhà sáng lập: chốt ma trận trách nhiệm và quyền dừng bot với trung tâm, deadline 31/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Kỹ sư phụ trách: viết quy trình rollback và kiểm thử dừng bot, deadline 31/12/2026 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Mô hình giả định bài A: chi phí 1.821đ/job hoàn thành, giá 6.000đ, biên gộp 69,7% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Nhóm sản phẩm: lập dashboard containment, handoff, lịch học thử, deadline 31/12/2026 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu dưới đây dùng số giả định bài A; cần thay bằng pilot thực tế |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Hội thoại ngoài giờ được bot tự xử lý | 2.100 cuộc | Phụ huynh được phản hồi khi tư vấn viên nghỉ |
| Lịch học thử đặt qua bot | 180 lịch | Đầu mối tuyển sinh có thể gọi đúng người đã hẹn |
| Học viên đăng ký ước tính và học phí tương ứng | 54 học viên; 324 triệu đồng học phí gộp giả định | Thấy quy mô cơ hội, chưa khẳng định do bot tạo ra |
| Thời gian QA nội bộ ước tính | 7,5 giờ/tháng | Cho biết thời gian cần dành để rà chất lượng |
