# tsanglink — Phần mềm Quản lý & Vận hành Đa Session Telegram (Windows x64)

**tsanglink** là phần mềm chuyên dụng cho **Windows 10 / 11 (64-bit)** giúp quản lý tập trung hàng loạt tài khoản Telegram (`.session`, `.json`, `tdata`), gắn Proxy 1-1 theo từng tài khoản, kiểm tra tình trạng sống/chết & `@SpamBot` tự động, và vận hành các tác vụ nhóm/kênh quy mô lớn trên một giao diện duy nhất.

- 📦 **Phiên bản mới nhất**: `v0.8.0`
- ⬇️ **Tải bản cài đặt / chạy trực tiếp (.exe)**: [tsanglink.exe (v0.8.0)](https://github.com/ganhhcrjvn-beep/tsanglink/releases/download/v0.8.0/tsanglink.exe)
- 🔒 **SHA-256 (`tsanglink.exe`)**: `63EFC329E3F5DD91A2729F8302D7B92CE4C112B982C8916C188A31CBB191AE69`

---

## Tính năng nổi bật

### 1. Quản lý đa Session & Nhập/Xuất linh hoạt
- Hỗ trợ nhập nhiều tài khoản cùng lúc từ các định dạng phổ biến: **Telethon `.session` + `.json`**, **Telegram Desktop `tdata`**, hoặc hồ sơ đóng gói `.cfg` / `.zip`.
- Hỗ trợ đăng nhập mới qua **SĐT** hoặc **QR Code**, tự động đồng bộ thông tin tài khoản, 2FA và hồ sơ.
- Sao lưu cấu hình hồ sơ thành file `.zip` an toàn để chuyển máy hoặc lưu trữ.

### 2. Gắn Proxy 1-1 & Kiểm tra GeoIP
- Gán Proxy riêng (`SOCKS5` / `HTTP`) cho từng session hoặc gán hàng loạt theo danh sách.
- Tự động kiểm tra tốc độ, trạng thái sống/chết và **GeoIP** của từng Proxy trước khi chạy tác vụ, đảm bảo mỗi tài khoản luôn đi đúng IP được chỉ định.

### 3. Kiểm tra Live / Die & Kháng `@SpamBot` tự động
- Quét hàng loạt tình trạng tài khoản (`LIVE`, `DIE`, `FREEZE` / đóng băng) kèm đọc phản hồi từ `@SpamBot`.
- Hỗ trợ gửi kháng cáo `@SpamBot` theo kịch bản và tích hợp **trình duyệt xử lý CAPTCHA riêng theo Proxy** của chính tài khoản đó.

### 4. Bộ công cụ Nhóm, Kênh & Seeding tương tác
- **Quản lý hội thoại & nhóm/kênh**: Đồng bộ hội thoại, tham gia nhóm/kênh theo danh sách link, thêm thành viên, rời nhóm/kênh hàng loạt.
- **Seeding tương tác tự nhiên**:
  - Tăng **View** bài viết theo khoảng random tùy chỉnh.
  - Thả **Reaction** theo từng icon hoặc chế độ **Mix cảm xúc** (Positive / Negative) với tổng số lượng ngẫu nhiên.
  - Chạy **kịch bản Comment / Chat** theo từng dòng (`[A]`, `[B]`, hỗ trợ `[reply:N]`) với thời gian giãn cách ngẫu nhiên giữa các phiên.

---

## Yêu cầu hệ thống

- **Hệ điều hành**: Windows 10 hoặc Windows 11 (64-bit).
- **Thành phần đi kèm**: Microsoft Edge WebView2 Runtime (thường đã có sẵn trên Windows 10/11; nếu thiếu có thể tải từ trang chủ Microsoft).
- **Kết nối**: Internet ổn định (khuyến nghị dùng kèm Proxy sạch cho từng tài khoản).

---

## Hướng dẫn sử dụng nhanh

1. Tải file [`tsanglink.exe`](https://github.com/ganhhcrjvn-beep/tsanglink/releases/download/v0.8.0/tsanglink.exe) từ mục **Releases** và đặt vào một thư mục riêng (ví dụ `D:\tsanglink\`).
2. Chạy `tsanglink.exe` và kích hoạt bản quyền theo key được cấp.
3. Vào mục **Quản lý proxy** để nạp danh sách Proxy và kiểm tra kết nối.
4. Vào mục **Quản lý session** để nhập `.session` / `.json` / `tdata` hoặc đăng nhập tài khoản mới, sau đó gắn Proxy 1-1.
5. Sử dụng các tính năng trong **Công cụ Telegram** (Check Live/Spam, Seeding View/Reaction/Comment, Tham gia/Thêm thành viên nhóm).

---

## Lưu ý bảo mật & Bản quyền

- Repository này chỉ phân phối **bộ cài phát hành (`tsanglink.exe`)**, file manifest cập nhật (`latest.json`) và tài liệu hướng dẫn; **không chứa mã nguồn backend hay dữ liệu người dùng**.
- Luôn kiểm tra mã **SHA-256** sau khi tải file thực thi:
  ```powershell
  Get-FileHash .\tsanglink.exe -Algorithm SHA256
  ```
- Người dùng tự chịu trách nhiệm bảo mật file `.session`, `tdata`, mật khẩu 2FA và danh sách Proxy của mình.
