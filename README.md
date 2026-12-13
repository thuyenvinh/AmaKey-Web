# Website AmaKey

Trang giới thiệu, tải ứng dụng và thông tin pháp lý cho `amakey.ap.vn`. GitHub Pages phục vụ nhánh `main` từ thư mục gốc.

- `index.html`: trang giới thiệu và danh mục tải desktop.
- `chinh-sach-quyen-rieng-tu/index.html`: chính sách quyền riêng tư dùng cho App Store và Google Play.
- `dieu-khoan-su-dung/index.html`: điều khoản sử dụng AmaKey.
- `ho-tro/index.html`: hướng dẫn bật bàn phím và liên hệ hỗ trợ.
- `assets/phap-ly.css`: giao diện dùng chung cho các trang pháp lý, tương thích màn hình nhỏ.
- `cap-nhat/desktop.json`: danh mục AmaKey desktop đọc để kiểm tra bản mới. Chỉ thêm mục phát hành sau khi tệp cài tương ứng hoạt động qua HTTPS.
- `ung-dung/`: bản AmaKey Web được biên dịch từ `platforms/shared/desktop` trong repository AmaKey.

## Phát hành

### AmaKey Web

Ứng dụng dùng Dioxus CLI 0.7.10. Cấu hình
`platforms/shared/desktop/Dioxus.toml` phải đặt `web.app.base_path = "ung-dung"` để
WASM được tải từ `/ung-dung/assets/` khi chạy trong thư mục con trên GitHub Pages.
Từ repository AmaKey, dựng bằng:

```sh
dx bundle --platform web --release --features web --out-dir /tmp/amakey-web-release
```

Đưa `public/index.html` và các tệp băm mới trong `public/assets/` vào `ung-dung/`;
gỡ các tệp JS/WASM cũ đã được thay thế để tránh giữ nhầm bản lỗi. Trước khi đẩy `main`,
mở `https://amakey.ap.vn/ung-dung/`, kiểm tra giao diện khởi tạo, nhập `ddaay laf tieenf`
và xác nhận kết quả `đây là tiền`, đồng thời kiểm tra console không có lỗi tải WASM.

### Ứng dụng desktop

Các trang pháp lý phải được triển khai công khai trước khi dán URL vào App Store Connect hoặc Play Console. Sau khi triển khai, kiểm tra từng URL qua HTTPS và xác nhận nội dung truy cập được mà không cần đăng nhập:

- `https://amakey.ap.vn/chinh-sach-quyen-rieng-tu/`
- `https://amakey.ap.vn/dieu-khoan-su-dung/`
- `https://amakey.ap.vn/ho-tro/`
