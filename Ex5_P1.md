1. Thiết kế Kiến trúc & Logic
   Sơ đồ luồng hoạt động (Data Flow)
   Client Request: Người dùng gửi yêu cầu kèm tham số (VD: ?lang=ja).

Interceptor (LocaleChangeInterceptor): Spring sẽ "đánh chặn" URL này, tìm kiếm tham số lang.

LocaleResolver (CookieLocaleResolver): Sau khi nhận diện ngôn ngữ mới, bộ giải quyết này sẽ ghi đè ngôn ngữ hiện tại và lưu vào trình duyệt của khách hàng.

MessageSource: Khi Thymeleaf render trang, nó sẽ yêu cầu MessageSource tìm từ vựng trong file .properties tương ứng với ngôn ngữ đang lưu trong Resolver.

Response: Trả về HTML đã được dịch.

Lựa chọn Bộ lưu trữ ngôn ngữ
Quyết định: Sử dụng CookieLocaleResolver.
Lý do: * SessionLocaleResolver chỉ lưu giữ ngôn ngữ trong phiên làm việc hiện tại. Khi khách đóng trình duyệt, dữ liệu sẽ biến mất (vi phạm yêu cầu số 2).

CookieLocaleResolver lưu dữ liệu trực tiếp dưới máy khách. Chúng ta có thể thiết lập thời hạn (Max-Age), giúp web "nhớ" được sở thích của khách ngay cả khi họ quay lại vào ngày hôm sau mà không cần chọn lại.