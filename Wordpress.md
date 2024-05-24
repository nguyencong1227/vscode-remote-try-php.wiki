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