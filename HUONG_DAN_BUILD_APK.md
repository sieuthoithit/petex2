# Hướng dẫn xuất file APK — EX2 Pet (Geely EX2)

Thư mục này đã đóng gói sẵn ứng dụng **EX2 Pet** vào project Android WebView chạy toàn màn hình ngang (`sensorLandscape`), giữ sáng màn hình (`FLAG_KEEP_SCREEN_ON`) và hỗ trợ lưu dữ liệu thú cưng (`localStorage`).

## Cách 1: Xuất APK tự động trên GitHub (không cần cài Android Studio)
1. Tạo một repository mới trên GitHub và tải toàn bộ các file/thư mục trong bản zip này lên (bao gồm cả thư mục ẩn `.github/workflows/build-apk.yml`).
2. Vào tab **Actions** trên GitHub → chọn workflow **Build EX2 Pet APK** → đợi khoảng 2–3 phút chạy xong.
3. Tải file **EX2-Pet-Debug-APK** (`app-debug.apk`) về để cài lên màn hình Geely EX2 (qua USB / ADB tùy cấu hình Flyme Auto).

## Cách 2: Xuất APK bằng Android Studio trên máy tính
1. Mở **Android Studio** → **Open** → chọn thư mục `geely_ex2_pet_android`.
2. Đợi Gradle đồng bộ xong.
3. Vào menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. File APK nằm tại: `app/build/outputs/apk/debug/app-debug.apk`.
