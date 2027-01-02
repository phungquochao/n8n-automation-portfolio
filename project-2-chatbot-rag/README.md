# Project 2 – Chatbot CSKH trả lời theo chính sách cửa hàng (RAG)

## Bài toán
Khách hỏi lặp đi lặp lại về đổi trả, bảo hành, phí giao hàng, giờ làm việc. Nhân viên phải tra tài liệu và trả lời thủ công. Chatbot AI thông thường lại trả lời theo kiến thức chung trên mạng, không theo chính sách riêng của cửa hàng.

## Giải pháp
Chatbot dùng **RAG**: tìm thông tin trong tài liệu chính sách trước, rồi mới trả lời.
1. **Nạp tài liệu:** Form tải PDF → chia đoạn → Embeddings (Gemini) → Simple Vector Store
2. **Hỏi đáp:** Chat → AI Agent → tool tra cứu Vector Store → trả lời dựa trên tài liệu

Xây dựa trên template RAG Starter của n8n; đã thay OpenAI bằng Gemini, viết lại System Message và kiểm thử với tài liệu của cửa hàng.

![Workflow](workflow.jpg)
![Tài liệu chính sách](tai-lieu.png)

## Công cụ
Form Trigger · Chat Trigger · AI Agent · Google Gemini (Chat Model + Embeddings) · Simple Vector Store

## Kết quả
- Kiểm thử 10 câu hỏi: **10/10 đúng**
- Hiểu câu hỏi diễn đạt khác tài liệu ("Chủ nhật có làm không?" → suy ra từ "thứ 2 đến thứ 7")
- Câu hỏi không có trong tài liệu (trả góp, COD, giao quốc tế) → trả lời "chưa có thông tin", không bịa

**Trước RAG** – trả lời chung chung theo Shopee/Lazada:
![Trước RAG](truoc-rag.webp)

**Sau RAG** – trả lời đúng chính sách, câu không có trong tài liệu thì nói chưa có thông tin:
![Sau RAG](sau-rag.webp)

## Khó khăn & bài học
- **Bot trả lời "không có thông tin" cho mọi câu** → kho dữ liệu trống do chạy sai trigger. Bài học: kiểm tra dữ liệu đã nạp trước khi sửa prompt.
- **Nạp và tra cứu phải dùng cùng một model embedding**, nếu không sẽ không tìm thấy gì mà cũng không báo lỗi.
- **Tài liệu ghi "chỉ đổi trả sau 7 ngày"** dễ hiểu nhầm → sửa thành "trong vòng 7 ngày" và nạp lại (Clear Store).
- **Tài liệu mơ hồ** ("30.000đ mỗi 100km cho tỉnh lân cận") → AI tự suy diễn áp dụng cho Hà Nội. Cách sửa: viết tài liệu rõ ràng và yêu cầu AI không suy diễn ngoài tài liệu.
- **Gemini miễn phí hay quá tải giờ cao điểm** → cần model dự phòng khi chạy thật.

## Hướng cải thiện
- Dùng vector store lưu lâu dài (Simple Vector Store mất dữ liệu khi n8n khởi động lại)
- Gắn chatbot vào Facebook Messenger / Zalo
