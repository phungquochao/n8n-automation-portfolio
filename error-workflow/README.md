# Error Workflow – Báo lỗi tự động qua Telegram

Workflow dùng chung cho cả 3 project: khi bất kỳ workflow nào chạy lỗi, hệ thống tự gửi cảnh báo về Telegram.

## Cách hoạt động
Error Trigger → Telegram. Tin nhắn gồm: tên workflow bị lỗi, node lỗi, nội dung lỗi và link mở lượt chạy đó.

![Telegram](bao-loi-telegram.png)

## Cách gắn
Mở workflow cần theo dõi → ⋯ → Settings → Error Workflow → chọn workflow này.

## Lưu ý
- Chỉ bắt lỗi của lượt chạy thật (đã Publish), không bắt lỗi khi bấm Execute thử.
- Test bằng node Stop and Error: cố tình tạo lỗi, chạy thật, kiểm tra Telegram.
