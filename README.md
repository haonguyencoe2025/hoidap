# Hỏi đáp nghiệp vụ QLTT

Trang hỏi đáp dùng Firebase Authentication (đăng nhập bằng số Zalo) và Cloud Firestore (lưu câu hỏi, trả lời). Giao diện là một file `index.html`, chạy trên GitHub Pages.

## 1. Tạo project Firebase

1. Vào https://console.firebase.google.com, tạo project mới (ví dụ `qltt-hoidap`).
2. **Authentication** → Get started → Sign-in method → bật **Email/Password**.
3. **Firestore Database** → Create database → chọn region gần nhất (asia-southeast1) → chạy ở chế độ production.
4. **Project settings** (bánh răng) → Your apps → biểu tượng `</>` (Web) → đăng ký app → sao chép đoạn `firebaseConfig`.
5. Mở `index.html`, thay các giá trị `YOUR_...` trong `FIREBASE_CONFIG` bằng giá trị vừa sao chép.

## 2. Triển khai quy tắc bảo mật

Cách nhanh nhất: Firestore → tab **Rules** → dán toàn bộ nội dung `firestore.rules` → **Publish**.

Hoặc dùng Firebase CLI:

```bash
npm i -g firebase-tools
firebase login
firebase init firestore   # chọn project, giữ firestore.rules
firebase deploy --only firestore:rules
```

## 3. Đưa lên GitHub

```bash
git init
git add index.html firestore.rules README.md
git commit -m "Hỏi đáp nghiệp vụ QLTT"
git branch -M main
git remote add origin https://github.com/<tên-bạn>/<tên-repo>.git
git push -u origin main
```

Sau đó vào repo trên GitHub → **Settings** → **Pages** → Source: `Deploy from a branch`, branch `main`, thư mục `/ (root)` → Save. Địa chỉ sẽ có dạng `https://<tên-bạn>.github.io/<tên-repo>/`.

Quan trọng: vào Firebase → **Authentication** → **Settings** → **Authorized domains** → thêm `<tên-bạn>.github.io`. Nếu thiếu bước này, đăng nhập sẽ báo lỗi.

## 4. Quản trị viên

Số `0913294532` là quản trị viên. Tài khoản này đăng ký bằng số đó trên trang, rồi có thể đánh dấu đáp án chính thức và xuất dữ liệu. Muốn đổi số, sửa hai chỗ: `ADMIN_PHONE` trong `index.html` và điều kiện `isAdmin()` trong `firestore.rules`.

## Lưu ý

- Mật khẩu và dữ liệu được Firebase quản lý, không còn lưu trong trình duyệt.
- Đăng nhập được giữ lại giữa các lần mở trang.
- Thông báo Zalo khi có trả lời mới chưa có. Cần Zalo Official Account và API của Zalo, làm riêng sau.
- Email nội bộ dạng `<số>@qltt.vn` chỉ là tên đăng nhập kỹ thuật. Hệ thống không gửi email nào.
- Firebase Auth không cho đổi số điện thoại sau khi đăng ký. Nếu người dùng đổi số, cần quản trị viên xử lý thủ công.
