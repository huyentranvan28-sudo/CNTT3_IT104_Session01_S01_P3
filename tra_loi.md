| :---: | :---: | :---: | :---: |
| A | Chỉ máy có tệp ở đúng đường dẫn đó | Hiện trang web: "Đăng ký phòng tự học" | Giao thức file:/// chỉ yêu cầu trình duyệt đọc trực tiếp từ ổ cứng trên chính máy đang mở, không qua mạng -> tới máy chủ |
| B | Bất kỳ ai có kết nối mạng | Hiện trang web: "Đăng ký phòng tự học" | Giao thức https:// gửi yêu cầu qua mạng tới máy chủ kytucxa.example -> máy chủ tìm thấy đúng đường dẫn /phong-tu-hoc/index.html và trả về nội dung trang |
| C | Bất kỳ ai có kết nối mạng | Hiện trang thông báo lỗi | Kết nối tới máy chủ kytucxa.example thành công nhưng tên tệp bị gõ thiếu chữ "e" (indx.html thay vì index.html) -> máy chủ không tìm thấy tài nguyên -> Thông báo lỗi |
| C | Bất kỳ ai có kết nối mạng | Hiện trang thông báo lỗi | Kết nối tới máy chủ kytucxa.example thành công nhưng tên tệp bị gõ thiếu chữ "e" (indx.html thay vì index.html) -> máy chủ không tìm thấy tài nguyên -> Thông báo lỗi "ERR_NOT_FOUND_404" |

# 2. Tách địa chỉ thành 3 phần

<https://kytucxa.example/phong-tu-hoc/index.html>

- Giao thức  — https://: Trình duyệt dùng phần này để biết cách thức giao tiếp và truyền tải dữ liệu với máy chủ (cụ thể là sử dụng giao thức truyền tải siêu văn bản có mã hóa bảo mật HTTPS).
- Tên miền  — kytucxa.example: Trình duyệt gửi tên miền này tới hệ thống phân giải tên miền (DNS) để tìm ra địa chỉ IP chính xác của máy chủ đang lưu trữ trang web trên Internet.
- Đường dẫn  — /phong-tu-hoc/index.html: Sau khi kết nối được với máy chủ, trình duyệt gửi đường dẫn này để yêu cầu máy chủ tìm đúng thư mục phong-tu-hoc và trả về tệp index.html.

# 3. Thông báo lỗi

`ERR_FILE_NOT_FOUND`

# 4. Lựa chọn địa chỉ dán lên bảng tin

- Địa chỉ B: <https://kytucxa.example/phong-tu-hoc/index.html>
- Giải thích: Đây là địa chỉ duy nhất trỏ đúng tới tệp trang web đã được lưu trữ trên máy chủ công cộng với tên tệp chính xác, giúp mọi sinh viên trong ký túc xá đều có thể truy cập từ thiết bị cá nhân qua Internet.
