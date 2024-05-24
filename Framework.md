## Câu 1 Laravel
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
<img src="https://github.com/nguyencong1227/vscode-remote-try-php/assets/100331906/5ff87713-0411-47d2-bd94-cc1113b2f9e7" alt="Image" width="640">

Đối với dự án được tải từ Github, cần cài đặt các package cho dự án bằng câu lệnh sau: **composer install**
- Câu lệnh trên thực hiện tải các package cần thiết của dự án Laravel là lưu tại thư mục vendor
- Các package tải về được cấu hình bên trong file composer.json
- Để cập nhập lại các package của dự án cần chạy lệnh sau: **composer update**

Chạy project: truy cập vào thư mục chứa project và chạy lệnh: **php artisan serve**
- Câu lệnh thực hiện khởi động máy chủ web với PORT là 8000, địa chỉ truy cập là: **locallhost:8000**

<img src="https://github.com/nguyencong1227/vscode-remote-try-php/assets/100331906/30b48205-4256-4dc2-92c3-399c39cc10fe" alt="Image" width="640">

- Để thay đổi PORT khởi động máy chủ, ta thêm phía sau câu lệnh "--port <port cần thay>. 

Ví dụ: php artisan serve --host 0.0.0.0 --port 8080

Mở trình duyệt: http://localhost:8000
### MVC trong Laravel
2.	Link github: https://github.com/nguyencong1227/vscode-remote-try-php/tree/main/Mid-term/

Giải thích:


Route: cấu hình các đường dẫn


![image](https://github.com/nguyencong1227/vscode-remote-try-php/assets/76642260/6c7432ea-ee79-4326-81ea-73f196995379)<br>
Controller: xử lý logic


![image](https://github.com/nguyencong1227/vscode-remote-try-php/assets/76642260/79e3c57e-1057-46c7-9c53-de2f9adf353d)<br>
Model: thao tác với dữ liệu


![image](https://github.com/nguyencong1227/vscode-remote-try-php/assets/76642260/d020925d-6d4b-4827-a261-47132e6d985a)<br>


Link website: https://q1-academy.nws-dev.com/

![image](https://github.com/nguyencong1227/vscode-remote-try-php/assets/76642260/c6282be8-6b23-4eae-b2d6-263ef4f5bf1e)
![image](https://github.com/nguyencong1227/vscode-remote-try-php/assets/76642260/a6e4e16b-3072-4dfa-aa88-6a7a65736962)

## Câu 2:
1.	Vấn đề an ninh
Thương mại điện tử (e-commerce) đối mặt với nhiều vấn đề an ninh do tính chất trực tuyến và sự nhạy cảm của thông tin khách hàng. Một số vấn đề an ninh chính bao gồm:
- Tấn công DDoS (Distributed Denial of Service): Tấn công này làm gián đoạn dịch vụ, gây ra tình trạng trang web không thể truy cập.
- Lừa đảo (Phishing): Tấn công lừa đảo nhằm đánh cắp thông tin cá nhân và tài khoản của người dùng.
- Tấn công SQL Injection: Kẻ tấn công lợi dụng các lỗ hổng trong các câu truy vấn SQL để truy cập và thay đổi dữ liệu trong cơ sở dữ liệu.
- Malware (Phần mềm độc hại): Phần mềm độc hại có thể gây ra nhiều thiệt hại, bao gồm đánh cắp thông tin, phá hủy dữ liệu hoặc theo dõi hoạt động của người dùng.
- Man-in-the-Middle Attack (Tấn công trung gian): Kẻ tấn công can thiệp vào giao tiếp giữa hai bên để đánh cắp hoặc thay đổi thông tin.
- Vấn đề xác thực và ủy quyền: Nếu không được quản lý tốt, có thể dẫn đến truy cập trái phép vào hệ thống.
2.	Giải pháp
- Sử dụng HTTPS Mục đích: Bảo mật thông tin truyền tải giữa người dùng và máy chủ. Cách thực hiện: Cài đặt chứng chỉ SSL/TLS cho trang web.
- Xác thực hai yếu tố (Two-Factor Authentication - 2FA) Mục đích: Tăng cường bảo mật bằng cách yêu cầu người dùng xác thực thêm một yếu tố thứ hai ngoài mật khẩu. Cách thực hiện: Tích hợp hệ thống 2FA như Google Authenticator, gửi mã OTP qua SMS hoặc email.
- Sử dụng tường lửa ứng dụng web (WAF) Mục đích: Bảo vệ ứng dụng khỏi các tấn công phổ biến như SQL Injection, XSS. Cách thực hiện: Cài đặt và cấu hình một WAF như ModSecurity, AWS WAF.
- Mã hóa dữ liệu Mục đích: Bảo vệ dữ liệu nhạy cảm, đặc biệt là thông tin cá nhân và tài chính. Cách thực hiện: Sử dụng các thuật toán mã hóa mạnh như AES hoặc RSA để mã hóa dữ liệu trong cơ sở dữ liệu và trong quá trình truyền tải.
- Chính sách mật khẩu mạnh Mục đích: Đảm bảo người dùng sử dụng mật khẩu mạnh, khó đoán. Cách thực hiện: Yêu cầu mật khẩu bao gồm ít nhất 8 ký tự, có chữ hoa, chữ thường, số và ký tự đặc biệt.
- Kiểm tra bảo mật thường xuyên Mục đích: Phát hiện và khắc phục các lỗ hổng bảo mật trước khi chúng bị khai thác. Cách thực hiện: Sử dụng các công cụ như OWASP ZAP, Burp Suite để thực hiện kiểm tra bảo mật định kỳ.

