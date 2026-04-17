3. Kịch bản Test rủi ro (Fallback Logic)
   Khi khách hàng truy cập URL: http://localhost:8080/project/?lang=ar (Tiếng Ả Rập):

Spring Interceptor nhận lệnh đổi ngôn ngữ sang ar.

LocaleResolver cập nhật Locale hiện tại là ar.

Thymeleaf yêu cầu từ khóa site.hello cho ngôn ngữ ar.

MessageSource tìm kiếm file messages_ar.properties. Vì file này không tồn tại, hệ thống sẽ tự động thực hiện cơ chế Fallback:

Tìm trong file gốc: messages.properties.

Thấy từ khóa site.hello=Hello.

Kết quả: Trang web vẫn hiển thị nội dung Tiếng Anh thay vì lỗi "trắng trang" hay ném ra Exception. Đây là cách xử lý an toàn nhất để giữ chân khách hàng.