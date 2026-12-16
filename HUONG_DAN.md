# Quét Chữ AI – đóng gói APK

## Cách 1: Build tự động bằng GitHub (không cần cài gì)
1. Tạo repo mới trên github.com (để Private cũng được), upload TOÀN BỘ thư mục này lên
   (nhớ cả thư mục ẩn `.github`; tốt nhất dùng "git push" hoặc kéo-thả cả thư mục).
2. Vào tab **Actions** → chạy workflow **Build APK** (tự chạy sau khi push).
3. Khi xong (~5 phút), mở lần chạy đó → mục **Artifacts** → tải `QuetChu-OCR-apk`
   → giải nén ra `app-debug.apk` → chép vào điện thoại và cài
   (bật "Cho phép cài ứng dụng từ nguồn không xác định").

## Cách 2: Build bằng Android Studio
1. `npm install` → `npx cap sync android` → `npx cap open android`
2. Build > Build APK(s).

## Sửa giao diện sau này
Sửa `www/index.html`, rồi `npx cap sync android` và build lại.
Nếu thêm class Tailwind mới: `npx tailwindcss -i in.css -o www/tailwind.css --minify`
(với in.css chứa 3 dòng @tailwind base/components/utilities).
