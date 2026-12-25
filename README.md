# Trang Bio TikTok (Zalo + Donate QR)

## 1. Cách chỉnh thông tin của bạn
Mở file `index.html`, kéo xuống phần `const CONFIG = { ... }` và thay:
- `name`, `bio`, `avatarUrl` (nếu có ảnh avatar thì bỏ cùng thư mục và điền `"./avatar.jpg"`).
- `zaloGroupUrl`: dán link nhóm Zalo của bạn.
- `bankId`, `bankFullName`, `accountNumber`, `accountName`, `transferNote`: điền thông tin tài khoản ngân hàng của bạn.

> Bạn có thể bấm đúp mở trực tiếp file `index.html` trên máy để xem trước giao diện ngay.

## 2. Cách đưa lên GitHub Pages (miễn phí, chạy ổn định lâu dài)
1. Tạo tài khoản GitHub (nếu chưa có) → bấm **New repository**, đặt tên bất kỳ (ví dụ `donate` hoặc `<username>.github.io`), để chế độ **Public**.
2. Chọn **Upload files** → kéo thả file `index.html` (và ảnh avatar nếu có) vào rồi bấm **Commit changes**.
3. Vào **Settings → Pages**:
   - Mục **Source**: chọn `Deploy from a branch`.
   - Mục **Branch**: chọn `main` và `/ (root)` → bấm **Save**.
4. Chờ 1–2 phút, GitHub sẽ cấp link dạng `https://<username>.github.io/donate/` (hoặc `https://<username>.github.io/`). Copy link này gắn lên bio TikTok là xong!
