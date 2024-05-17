## Laravel
### Laravel là gì?
Laravel là một framework web mã nguồn mở được viết bằng ngôn ngữ PHP. Laravel cung cấp một kiến trúc MVC (Model-View-Controller) cho phép phát triển ứng dụng web dễ dàng hơn và có tính bảo mật cao hơn.

Laravel cũng cung cấp nhiều tính năng mạnh mẽ: 
- hệ thống định tuyến (routing)
- tạo truy vấn cơ sở dữ liệu (query builder)
- hỗ trợ giao diện dòng lệnh (command line interface)

Laravel được sử dụng rộng rãi trong phát triển ứng dụng web, từ các ứng dụng đơn giản đến các hệ thống phức tạp và lớn. Nó là một trong những framework PHP phổ biến nhất hiện nay và được đánh giá là có hiệu suất tốt và dễ dàng sử dụng.
### Tại sao nên sử dụng Laravel?
- Kiến trúc MVC: Laravel cung cấp một kiến trúc MVC (Model-View-Controller) cho phép phân tách code logic, dữ liệu và giao diện người dùng, dễ dàng bảo trì và phát triển ứng dụng web.
- Hiệu suất cao: Laravel được thiết kế để tối ưu hóa hiệu suất và tốc độ, cho phép xử lý nhanh hơn và giảm thời gian phản hồi của ứng dụng web.
- Tính bảo mật cao: Laravel có tính bảo mật cao và cung cấp các tính năng bảo vệ như xác thực, mã hóa mật khẩu và chống tấn công CSRF.
- Hệ thống định tuyến mạnh mẽ: Laravel cung cấp hệ thống định tuyến mạnh mẽ và linh hoạt, cho phép xử lý các yêu cầu đến từ nhiều phương thức HTTP khác nhau.
- Truy vấn cơ sở dữ liệu: Laravel cung cấp một cách tiếp cận đơn giản và hiệu quả để truy vấn cơ sở dữ liệu, cho phép truy vấn thông qua cú pháp đơn giản hoặc sử dụng một bộ lọc mạnh mẽ.
- Hỗ trợ tốt cho giao diện dòng lệnh: Laravel có thể được sử dụng để tạo và quản lý các tác vụ liên quan đến dòng lệnh như tạo migration, seed database hoặc tạo test.
- Cộng đồng phát triển mạnh mẽ
### Cài đặt Laravel
Để cài đặt trang Web sử dụng Laravel cần cài đặt: 
- Xampp hoặc máy chủ web Apache: [Download](https://www.apachefriends.org/download.html)
- PHP (>=8.1)
- Hệ quản trị cơ sở dữ liệu 
- Composer: [Download](https://getcomposer.org/download/)
### Tạo Project Laravel
Để khởi tạo một dự án Laravel, sử dụng terminal chạy câu lệnh

**composer create-project laravel/laravel [tên project]**
- Câu lệnh trên thực hiện tải và lưu dự án Laravel tại thư mục Terminal đang trỏ tới
![image](https://github.com/nguyencong1227/vscode-remote-try-php/assets/100331906/5ff87713-0411-47d2-bd94-cc1113b2f9e7)

Đối với dự án được tải từ Github, cần cài đặt các package cho dự án bằng câu lệnh sau: **composer install**
- Câu lệnh trên thực hiện tải các package cần thiết của dự án Laravel là lưu tại thư mục vendor
- Các package tải về được cấu hình bên trong file composer.json
- Để cập nhập lại các package của dự án cần chạy lệnh sau: **composer update**

Chạy project: truy cập vào thư mục chứa project và chạy lệnh: **php artisan serve**
- Câu lệnh thực hiện khởi động máy chủ web với PORT là 8000, địa chỉ truy cập là: **locallhost:8000**

![image](https://github.com/nguyencong1227/vscode-remote-try-php/assets/100331906/30b48205-4256-4dc2-92c3-399c39cc10fe)

- Để thay đổi PORT khởi động máy chủ, ta thêm phía sau câu lệnh "--port <port cần thay>. 

Ví dụ: php artisan serve --host 0.0.0.0 --port 8080

Mở trình duyệt: http://localhost:8000
### MVC trong Laravel
![image](https://github.com/nguyencong1227/vscode-remote-try-php/assets/100331906/2f541cc8-dacd-4b5c-848f-6c5dd28bfce1)
- Models: Chứa các class biểu diễn dữ liệu, truy cập CSDL (làm việc với CSDL)
- Controllers: Chứa các class xử lý các yêu cầu HTTP từ người dùng
- Views: Chứa các file giao diện của web (hiển thị dữ liệu) 
- Routes: Chứa các file định tuyến URL của trang web
## WordPress
### WordPress là gì?
WordPress là một mã nguồn web mở để quản trị nội dung (CMS – Content Management System ) và cũng là một nền tảng blog (Blog Platform) được viết trên ngôn ngữ PHP sử dụng hệ quản trị cơ sở dữ liệu MySQL
### Cài đặt WordPress bằng trình cài đặt tự động
Với trình cài đặt tự động của Host, bạn không cần tìm hiểu cách cài đặt WordPress nữa. Quá trình cài đặt nhanh gọn, hoàn toàn tự động sẽ giúp bạn tạo website WordPress ngay:

1. Truy cập vào control panel của Host và chọn icon Auto Installer.
2. Điền WordPress trong chỗ tìm kiếm. Bạn sẽ thấy phiên bản mới nhất của WordPress hiện ra. Click vào nó.

![image](https://github.com/nguyencong1227/vscode-remote-try-php/assets/76642260/b7ed95d1-5b53-4fa6-8863-2aa9186f7fca)


3. Điền các thông tin cần thiết:
* URL – Đường dẫn của trang WordPress. Nếu bạn muốn cài vào thư gốc hãy để trống
* Language – Chọn ngôn ngữ WordPress.
* Administrator Username – Bạn phải sử dụng tên này để đăng nhập vào dashboard của WordPress.
* Administrator Password – Mật khẩu bạn dùng để đăng nhập vào dashboard của WordPress.
* Administrator Email – Email address của bạn. Chúng tôi khuyên sử dụng email công việc của bạn tại đây, nó sẽ được dùng để nhận thông báo và đổi mật khẩu.
* Website Title – Tiêu đề Website của bạn.
* Website Tagline – Slogan của Website của bạn, dùng để miêu tả website của bạn dùng để làm gì
4. Nhấn nút Install.

### Cài đặt WordPress thủ công
Nếu vì lý do nào đó mà trình cài đặt tự động WordPress không hoạt động được hoặc chỉ đơn giản là bạn tìm hiểu CMS hoạt động như thế nào. Hướng dẫn cài đặt WordPress thủ công bên dưới sẽ đi qua từng bước cụ thể để giúp bạn tự cài đặt WordPress:
1. [Tải file](https://wordpress.org/download/) cài đặt WordPress mới nhất và giải nén ra
2. Tải toàn bộ file WordPress đó lên thư mục public_html bằng File Manager hoặc bằng [FTP client](https://www.hostinger.vn/huong-dan/lam-the-nao-de-cau-hinh-filezilla-client/) như [FileZilla](https://filezilla-project.org/)

3. Tạo MySQL database và user cho WordPress trong trang quản trị Hosting:

![image](https://github.com/nguyencong1227/vscode-remote-try-php/assets/76642260/bb825019-b8f6-4799-8262-23b81ea55cf7)

4. Hoàn tất bằng wizard cài đặt WordPress