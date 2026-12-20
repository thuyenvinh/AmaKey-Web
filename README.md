# AmaKey Web

Trang giới thiệu, hướng dẫn, tải AmaKey và thông tin pháp lý tại `amakey.ap.vn`. GitHub Pages phục vụ nhánh `main` từ thư mục gốc.

## Trang và tài nguyên

- `index.html`: trang chủ, giới thiệu ngôn ngữ, nền tảng và tải phiên bản.
- `assets/site.css`: giao diện trang chủ đáp ứng desktop và mobile.
- `assets/amakey-mark.svg`: biểu tượng AmaKey chính thức, dùng làm logo và favicon SVG.
- `assets/amakey-touch-icon.png`: bản biểu tượng AmaKey cho Apple touch và favicon dự phòng.
- `cap-nhat/desktop.json`: danh mục gói tải do trang chủ đọc. Chỉ thêm mục sau khi tệp có thể tải qua HTTPS.
- `ung-dung/`: AmaKey Web được build từ `platforms/shared/desktop` trong repository AmaKey; đây là ứng dụng trình duyệt, không phải bàn phím hệ thống.
- `go-tieng-viet/`, `go-tieng-ede/`, `ban-phim-gia-rai/`, `ban-phim-ba-na/`, `ban-phim-mnong/`, `ban-phim-mong/`, `ban-phim-co-ho/`: trang riêng cho từng ngôn ngữ/hồ sơ, kèm hướng dẫn, trạng thái nền tảng và giới hạn đã xác nhận. Hồ sơ thử nghiệm được ghi rõ; AmaKey Web hiện chỉ hỗ trợ gõ tiếng Việt.
- `ho-tro/`, `chinh-sach-quyen-rieng-tu/`, `dieu-khoan-su-dung/`: trang trợ giúp và pháp lý.
- `robots.txt`, `sitemap.xml`: chỉ dẫn crawler và sitemap cho các trang chính.
- `PRODUCT.md`: phạm vi sản phẩm và các giới hạn đã xác nhận, dùng làm nguồn kiểm tra nội dung trang.

AmaKey do người Việt phát triển, đặt mục tiêu hỗ trợ người dùng của đủ 54 dân tộc Việt Nam. Trang chủ phân biệt hồ sơ đã triển khai với hồ sơ thử nghiệm. Tiếng Êđê có trong ứng dụng desktop/mobile; AmaKey Web hiện chưa hỗ trợ gõ Êđê. Các hồ sơ Ba Na, Gia Rai, Mnông, Mông và Cơ Ho vẫn cần hoàn thiện và thẩm định theo từng nền tảng.

## Build và phát hành AmaKey Web

Workflow `.github/workflows/dong-go-amakey-web.yml` dựng WebAssembly từ repository `thuyenvinh/AmaKey` rồi cập nhật thư mục `ung-dung/`. Nó cần secret `AMAKEY_SOURCE_READ_TOKEN` có quyền đọc repository AmaKey.

Từ repository AmaKey, lệnh build là:

```sh
dx bundle --platform web --release --features web --out-dir /tmp/amakey-web-release
```

`platforms/shared/desktop/Dioxus.toml` phải đặt `web.app.base_path = "ung-dung"` để tài nguyên được tải đúng từ GitHub Pages. Sau khi cập nhật bản Web, kiểm tra trang chủ, `/ung-dung/`, liên kết chính sách và danh mục tải trên `https://amakey.ap.vn/`.

## Tải desktop và Android

Workflow `.github/workflows/phat-hanh-nen-tang.yml` build macOS, Windows, Linux và APK Android thử nghiệm, rồi cập nhật gói tải cùng `cap-nhat/desktop.json`. APK công khai hiện ký debug; nó không thể cập nhật đè bản Google Play đã ký phát hành.

## Nguyên tắc nội dung

Giữ tên thương hiệu là **AmaKey**, dùng email `thuyenvinh@gmail.com`, ghi đúng trạng thái theo nền tảng và không khẳng định ngôn ngữ/kiểu gõ đã hoàn thiện nếu chưa có bằng chứng kiểm thử tương ứng.

## Giao diện và nội dung

Dùng màu trắng và đen làm nền chính, vàng kem làm điểm nhấn trên trang chủ, trang hỗ trợ và trang pháp lý. Nội dung cần nêu rõ tiếng Việt và Êđê, phân biệt AmaKey Web với bàn phím hệ thống, và ghi trạng thái thử nghiệm theo đúng phạm vi nền tảng.
