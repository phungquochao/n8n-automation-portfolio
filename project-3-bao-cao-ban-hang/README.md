# Project 3 – Báo cáo bán hàng tự động hàng tuần

## Bài toán
Mỗi tuần phải tổng hợp doanh số từ Google Sheets, so sánh với tuần trước và viết nhận xét gửi quản lý. Làm tay mất thời gian và dễ cộng sai.

## Giải pháp
Workflow tự chạy **8h sáng thứ Hai**:
1. Đọc dữ liệu bán hàng từ Google Sheets
2. **n8n tính số** (Summarize, Aggregate, Edit Fields): tổng doanh thu mỗi tuần, % thay đổi
3. **Gemini chỉ viết nhận xét**: tổng quan, sản phẩm tăng/giảm mạnh nhất, 2 gợi ý hành động
4. Gửi email báo cáo; tiêu đề tự lấy số tuần mới nhất

![Workflow](canvas.png)

## Công cụ
Schedule Trigger · Google Sheets · Summarize · Aggregate · Edit Fields · Google Gemini · Gmail · Error Workflow (báo lỗi Telegram)

## Kết quả
- Báo cáo tự đến hộp thư đúng lịch, không cần thao tác
- Số liệu khớp 100% với tính tay (tuần 51: 20.350.000đ → tuần 52: 24.740.000đ, +21,6%)
- Báo cáo nêu cả tín hiệu xấu: quần jean giảm 50%
- Lúc test đặt lịch chạy 2 phút/lần; khi chạy thật đặt hàng tuần, thứ Hai, 8h.

![Email báo cáo](email.png)

## Khó khăn & cách giải quyết
- **AI có thể tính sai số** → để n8n tính, AI chỉ viết lời.
- **Viết ngắn thì AI bỏ mất tin xấu** → tách thành mục riêng, ghi "bắt buộc phải có".
- **Biểu thức cố định so sánh tuần 51 với 52** → sửa để luôn lấy 2 tuần mới nhất.
- **Email mất xuống dòng** → đổi Email Type từ HTML sang Text.
- **Dấu cách thừa trong tên trường** làm ra `[undefined]` → xóa dấu cách, kiểm tra dòng xem trước.

## Hướng cải thiện
- Để n8n tính luôn doanh thu từng sản phẩm (Summarize theo tuần + sản phẩm)
- Thêm biểu đồ vào email
