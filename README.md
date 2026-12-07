# Chạy Nhanh — trang đặt xe ôm công nghệ

Trang web tĩnh dạng **link-in-bio**: hồ sơ thương hiệu ở đầu trang, bốn icon ứng dụng bo góc cho WhatsApp, Zalo, Facebook và điện thoại trên cùng một hàng, cùng tiêu đề và mô tả ngắn về điều khoản/dịch vụ bên dưới. Bố cục dạng thẻ dọc, tối ưu cho mobile và nằm giữa nền mờ trên màn hình lớn. Không cần cài package hay build; mở `book.html` để xem trước.

Khi truy cập, khách chọn **Tiếng Việt** hoặc **English** trên màn hình mở đầu. Nội dung, tiêu đề trang và thông báo liên hệ đều đổi theo ngôn ngữ đã chọn; lựa chọn được lưu trong trình duyệt và vẫn có thể đổi bằng nút ngôn ngữ ở góc trên hồ sơ. Màn hình chọn ngôn ngữ sẽ xuất hiện lại ở mỗi lần truy cập.

## Chỉnh sửa bằng Customizer

Mở `customizer.html` để tùy chỉnh trang. Nếu file `book.html` chưa được nạp tự động, chọn **Mở book.html**. Nhập nội dung Tiếng Việt và English song song, cấu hình các liên kết WhatsApp, Zalo, Facebook, điện thoại, thay ảnh đại diện hoặc ảnh nền, rồi kiểm tra ở khung xem trước. Khi hoàn tất, chọn **Tải xuống book.html**; file gốc không bị ghi đè.

Customizer chạy trực tiếp trên trình duyệt và không gửi dữ liệu lên máy chủ. Ảnh đã chọn được nhúng vào file tải xuống (tối đa 8 MB mỗi ảnh). Nếu chỉ thay ảnh đại diện bằng cách sửa file trực tiếp, ảnh mặc định vẫn nằm ở `assets/profile-avatar.png`.

## Thông tin liên hệ

Nhập liên kết trong mục **Liên kết liên hệ** của `customizer.html`:

- `WhatsApp`: mã quốc gia và số điện thoại, chỉ gồm chữ số (ví dụ `84901234567`).
- `Zalo`: số điện thoại hoặc URL hồ sơ Zalo.
- `Facebook`: URL trang/hồ sơ Facebook.
- `Điện thoại`: số quốc tế, ví dụ `+84901234567`.

Kênh để trống sẽ hiển thị thông báo chưa cấu hình thay vì dẫn tới tài khoản giả. Liên kết đã nhập được lưu trong file `book.html` tải xuống cùng nội dung và ảnh đã tùy chỉnh.

Ảnh đại diện mặc định nằm tại `assets/profile-avatar.png` (PNG 512 × 512, phần ngoài hình tròn trong suốt). Trang sẽ tự cắt ảnh theo khung tròn.

## Đưa lên Cloudflare Pages

### Cách nhanh: tải trực tiếp

1. Đăng nhập Cloudflare, vào **Workers & Pages → Create → Pages → Upload assets**.
2. Đặt tên dự án (chẳng hạn `chay-nhanh`); tên này tạo địa chỉ `chay-nhanh.pages.dev`.
3. Tải `book.html`, `customizer.html` và thư mục `assets/` lên (hoặc nén các mục này thành ZIP rồi tải lên).
4. Chọn **Deploy site**. Không cần build command; thư mục đầu ra là thư mục chứa các file trên. Trang hồ sơ nằm ở `/book.html`, Customizer ở `/customizer.html`.

### Tự động triển khai bằng Git

Đưa `book.html`, `customizer.html` và thư mục `assets/` vào repository, sau đó tại **Workers & Pages → Create → Pages → Connect to Git** chọn repository đó. Chọn **None** cho framework preset, để trống build command và đặt build output directory là `/` (thư mục gốc). Mỗi lần push, Cloudflare Pages sẽ tự triển khai lại.
