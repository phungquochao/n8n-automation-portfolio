# n8n Automation Portfolio – Phùng Quốc Hào

Tôi tự học **AI Automation & AI Agents (no-code)** với n8n trong 28 ngày (12/2026), sau nhiều năm làm nhân viên kinh doanh. Mục tiêu: tự động hóa những việc lặp lại mà tôi từng làm tay – đọc email, ghi chép, báo cáo doanh số.

## Các project

| # | Project | Bài toán | Công cụ |
|---|---|---|---|
| 1 | [Phân loại email tự động](project-1-phan-loai-email/) | Email khách đến lẫn lộn, phải đọc và phân loại tay | Gmail, Gemini, Google Sheets, Telegram, Sub-workflow |
| 2 | [Chatbot CSKH dùng RAG](project-2-chatbot-rag/) | Khách hỏi lặp lại về chính sách đổi trả, phí ship | AI Agent, Gemini, Vector Store, Embeddings |
| 3 | [Báo cáo bán hàng tự động](project-3-bao-cao-ban-hang/) | Tổng hợp doanh số tuần mất thời gian, dễ sai số | Google Sheets, Summarize, Gemini, Gmail, Schedule |

Cả 3 workflow đều gắn **Error Workflow**: khi có lỗi, hệ thống tự báo về Telegram.

## Kỹ năng
- Thiết kế workflow: Trigger, IF/Switch, Merge, Summarize/Aggregate, Sub-workflow
- Xử lý dữ liệu: Expressions, JSON, Google Sheets
- AI: viết prompt (Role – Context – Task – Format), AI Agent + Tools + Memory, RAG
- Vận hành: Publish, lịch chạy (Schedule), xử lý lỗi, bảo mật API key

## Cách dùng
Tải file `workflow.json` trong từng thư mục → n8n → **Import from File** → kết nối lại credential của bạn.

## Liên hệ
- Email: phungquochao2001@gmail.com
