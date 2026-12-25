# Phiếu kết quả kiểm

Họ tên: Lê Đức Anh
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Google Chrome	159.0.8154.113

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 (sau khi thêm đủ CSS Phần 5 và thêm thuộc tính `required` vào ô tìm kiếm trong `index.html`) |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | 0 lỗi, 0 cảnh báo (bạn kiểm tra lại trực tiếp trên W3C Validator để điền chính xác) |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | 0 lỗi (nhớ sửa `- {` ở dòng 4 thành `* {` trước khi kiểm tra) |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng; 2 cột chân trang mỗi dòng; Không phải cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu trắng (`#ffffff`). Vì bộ chọn `.footer-col h2` có độ ưu tiên cao hơn `(0-0-1-1)` so với `h2` trong nhóm `h1, h2, h3` có độ ưu tiên `(0-0-0-1)`, nên dù đặt ở đầu tệp vẫn thắng. |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu xanh mưa (`#1f5f8b`). Vì cả hai quy tắc đều có độ ưu tiên bằng nhau là `(0-0-0-1)`, theo quy tắc thứ tự (cascade) thì quy tắc `h1, h2, h3` viết sau sẽ ghi đè quy tắc viết trước. |
