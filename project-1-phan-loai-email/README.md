# Project 1 – Phân loại email tự động

## Bài toán
Email khách gửi đến lẫn lộn (khiếu nại, hỏi giá, việc khác). Phải đọc từng email, phân loại tay và báo cho người phụ trách – chậm và dễ sót khiếu nại.

## Giải pháp
1. **Gmail Trigger** nhận email mới
2. **Edit Fields** lấy ngày, người gửi, tiêu đề, nội dung
3. **Gemini** tóm tắt và phân loại: Khiếu nại / Hỏi giá / Khác (trả về JSON)
4. **Sub-workflow "Gửi thông báo"**: ghi vào Google Sheets và báo về Telegram

Phần ghi Sheets + gửi Telegram được tách thành sub-workflow riêng để workflow chính gọn và dễ sửa.

![Workflow chính](images/canvas-chinh.png)
![Sub-workflow](images/canvas-sub.png)

## Công cụ
Gmail Trigger · Edit Fields · Google Gemini · Execute Workflow (sub-workflow) · Google Sheets · Telegram · Error Workflow

## Kết quả
- Mỗi email mới được tóm tắt, phân loại và ghi vào Sheets trong vài giây
- Telegram báo ngay kèm loại email

![Telegram](images/telegram.png)
![Google Sheets](images/sheets.png)

## Khó khăn & cách giải quyết
- **Gemini trả về JSON dạng chuỗi chữ** → dùng `JSON.parse()` để lấy từng trường.
- **Sub-workflow thiếu ô phân loại** nên dữ liệu bị mất mà không báo lỗi → thêm input `phan_loai`.
- **Gọi sub-workflow nhầm kiểu Tool** (để AI tự quyết) → đổi sang node Execute Workflow vì luồng này lần nào cũng phải chạy.
- **Dấu cách thừa trong tên trường, ô để Fixed thay vì Expression** → kiểm tra dòng xem trước trước khi chạy.

## Hướng cải thiện
- Chia nhánh: khiếu nại báo Telegram ngay, hỏi giá tự trả lời email mẫu
