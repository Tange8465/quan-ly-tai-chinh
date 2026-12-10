PES - PERSONAL ECONOMIC SYSTEM
Bản sửa kiểm tra chất lượng: 2026-12-10

Thành phần:
- index.html
- manifest.webmanifest
- sw.js
- icon-192.png
- icon-512.png

Thay đổi:
1. Khôi phục nút cập nhật tỷ giá thủ công.
2. Dùng endpoint tỷ giá open.er-api.com, đồng bộ schema phản hồi với module BTC.
3. Tự cập nhật tỷ giá mỗi 60 giây; giữ tỷ giá đã lưu khi mất kết nối.
4. Dùng lại tỷ giá cache của module BTC khi bộ quy đổi chưa có cache riêng.
5. Chặn sửa/xóa trực tiếp giao dịch liên kết; phải thao tác tại module nguồn để tránh lệch sổ.
6. Tăng phiên bản Service Worker cache để thiết bị tải bản mới.

Kiểm tra đã thực hiện:
- Node.js --check: đạt.
- Không phát hiện ID HTML trùng lặp.
- Kiểm tra cấu trúc ZIP: đạt.
- Chưa xác nhận trực tiếp trên Safari/iPhone.
- Chưa kiểm chứng API live trong môi trường phát hành; kiểm thử browser tự động bị môi trường chặn localhost.
