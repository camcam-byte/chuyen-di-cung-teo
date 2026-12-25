# Một chuyến đi Giáng Sinh cùng Tèo 🎄

Website tương tác mini dành cho Tèo và Trúc. Đây là website tĩnh, không cần cài đặt thư viện hay chạy máy chủ.

## Mở website trên máy

1. Tải file `index.html`.
2. Mở file bằng Chrome, Edge, Safari hoặc Firefox.
3. Trên điện thoại, có thể mở file bằng trình duyệt (một số điện thoại cần tải file về trước).

## Đưa website lên GitHub Pages miễn phí

1. Đăng nhập GitHub và tạo một repository mới, ví dụ `chuyen-di-cung-teo`.
2. Chọn **Add file → Upload files**, tải `index.html` lên repository (giữ đúng tên `index.html`). Có thể tải thêm `README.md`.
3. Mở **Settings → Pages**.
4. Trong **Build and deployment**, chọn **Deploy from a branch**.
5. Chọn branch `main` và folder `/(root)`, sau đó bấm **Save**.
6. Đợi GitHub Pages hoàn tất triển khai; địa chỉ website sẽ xuất hiện trong phần Pages. Đường dẫn thường có dạng `https://TEN-TAI-KHOAN.github.io/TEN-REPOSITORY/`.

## Lưu ý về hộp thư

Tin nhắn trong hộp thư được lưu bằng `localStorage` của trình duyệt trên thiết bị hiện tại. Tin nhắn không tự đồng bộ sang điện thoại hoặc máy tính khác và không được gửi trực tuyến cho Tèo. Nút **Tải tin nhắn** giúp xuất bản sao `.txt`. Muốn hai người cùng xem/gửi tin nhắn từ nhiều thiết bị, cần bổ sung cơ sở dữ liệu và xác thực người dùng.

## Chỉnh sửa

Mở `index.html` bằng VS Code hoặc trình soạn thảo văn bản. Nội dung các chặng đường nằm trong mảng `scenes` ở cuối file; nội dung lá thư nằm trong phần `giftModal`.
