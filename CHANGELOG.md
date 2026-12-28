# Changelog

## v0.1.1 — 2026-12-28

Tạo ảnh mới hàng loạt từ ảnh, và quản lý lượt video của từng tài khoản.

**Mới**
- Ảnh → Ảnh: chọn một thư mục ảnh, nhập một prompt chung, mỗi ảnh gốc cho ra 1 đến 10 ảnh mới.
- So sánh ảnh gốc với ảnh mới: xem cạnh nhau hoặc kéo thanh giữa.
- Tự đánh dấu tài khoản đã hết lượt tạo video 7 ngày và không giao video cho tài khoản đó nữa. Tài khoản này vẫn tạo ảnh được. Muốn vẫn thử tạo video thì tích cột "Chạy".
- Trang Tài khoản có bộ lọc: tạo được video, tạo được ảnh, hết lượt video, cần đặt lại, lỗi...
- Nút phát cạnh mỗi video đã xong.
- Nút "Xoá hết hàng chờ" luôn hiện khi còn job chờ.

**Lưu ý**
- Dấu hết lượt video tự bỏ sau 7 ngày, hoặc sớm hơn nếu tài khoản tạo được video trở lại.
- Ảnh → Ảnh là tính năng mới, nên thử với một vài ảnh trước khi chạy cả thư mục.

## v0.1.0 — 2026-12-27

Mu Video có giao diện mới và tạo được video hàng loạt từ ảnh.

**Mới**
- Ảnh → Video: chọn một thư mục ảnh, nhập một prompt chung, mỗi ảnh thành một video. Video mang tên của ảnh, chạy lại thì bỏ qua ảnh đã có video.
- Tỉ lệ video có thể tự chọn theo từng ảnh.
- Giao diện mới, có nền sáng và tối.
- Cập nhật ngay trong app, ở trang Cài đặt.

**Lưu ý khi nâng cấp từ bản 0.0.x**
- Tài khoản, hàng đợi, cài đặt và license được giữ nguyên, không phải nhập lại key.
- Bản mới cài riêng, không ghi đè bản cũ. Hãy đóng bản cũ trước khi mở bản mới, sau đó có thể gỡ bản cũ.
- Tài khoản phải chạy bằng trình duyệt chưa gửi được ảnh, app sẽ chuyển ảnh sang tài khoản khác.
