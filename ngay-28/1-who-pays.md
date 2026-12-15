# Trạm 1 · Ai trả tiền (ô 1)

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI trên Zalo OA cho trung tâm tiếng Anh | Phần mềm | Chủ trung tâm hoặc IT | Chatbot giá vài trăm nghìn đồng/tháng |
| Câu B · nhận một phần việc đang có người làm | Trợ lý tư vấn tin nhắn 18h–23h và cuối tuần, đặt lịch học thử | Nhân sự | Giám đốc hoặc chủ trung tâm | 2 tư vấn viên ca tối × 9 triệu = 18 triệu đồng/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Khoản nhân sự 18 triệu/tháng lớn hơn nhiều ngân sách phần mềm chatbot vài trăm nghìn; giám đốc trung tâm kiểm chứng và phê duyệt được khoản lương này trực tiếp.

## Lần ngược 4 bước

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn ngoài giờ và đặt lịch học thử |
| 2. Hôm nay ai làm | Hai tư vấn viên trực ca tối và cuối tuần |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18 triệu đồng/tháng; phụ huynh nhắn lúc 22h có thể chờ đến sáng thứ Hai và bỏ lỡ lịch học thử |
| 4. Ai duyệt khoản đó | Giám đốc hoặc chủ trung tâm |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí và lịch khai giảng từ dữ liệu đã duyệt | Sản phẩm nhận | Chỉ trả lời từ bảng thông tin được cập nhật |
| Đặt lịch học thử | Sản phẩm nhận | Ghi nhận lịch và chuyển dữ liệu lịch cho trung tâm |
| Phụ huynh muốn gặp người, xin giảm học phí hoặc khiếu nại | Vẫn để người | Ca chuyển người; 900 cuộc/tháng theo giả định bài A |

## Định nghĩa một job

- Một job là: Một cuộc hội thoại tư vấn kết thúc mà không cần chuyển tư vấn viên và phụ huynh không nhắn hỏi tiếp trong 24 giờ.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: phụ huynh nhận được câu trả lời hoặc hoàn tất đặt lịch mà không phải chờ tư vấn viên. |
| Đếm tự động được không? Đếm bằng gì? | Có: log hội thoại, dấu thời gian tin nhắn cuối và cờ handoff; chờ đủ 24 giờ để chốt trạng thái. |
| Viết thành câu chặt được không? | Có: một hội thoại, không handoff, không tin nhắn hỏi tiếp trong 24 giờ. |
