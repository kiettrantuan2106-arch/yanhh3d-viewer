# YanHH3D Viewer (Android Kotlin + WebView)

Ứng dụng Android gọn nhẹ đóng gói trang web `yanhh3d.you` thành app riêng, tập trung vào trải nghiệm xem phim và quản lý tiến độ cá nhân.

## Tính năng có sẵn
1. **Xem toàn màn hình & xoay ngang tự động**: Hỗ trợ `onShowCustomView` chuyển sang chế độ ngang (`SENSOR_LANDSCAPE`) và ẩn thanh điều hướng khi phóng to video.
2. **Lưu phim yêu thích & số tập đang xem**: Nhấn biểu tượng ngôi sao ở góc trên để lưu phim kèm số tập. Trong mục **Yêu thích**, bạn có thể tăng/giảm số tập (`-` / `+`), mở lại nhanh hoặc xóa. Dữ liệu lưu cục bộ bằng `SharedPreferences`.
3. **Đổi tên miền nhanh**: Nhấn vào tên miền ở góc trên hoặc nút **Đổi domain** để cập nhật địa chỉ mới nếu trang web đổi domain hoặc bị chặn.
4. **Lịch chiếu & bộ lọc thể loại**: Thanh chọn nhanh **Mới nhất / 3D / 2D / 4K / AI / Hoàn thành** ở đầu màn hình và nút **Lịch phim** ở thanh dưới.
5. **Chặn tự chuyển hướng sang domain lạ**: Chỉ giữ điều hướng trong tên miền đã cấu hình.

## Cách build ra file APK bằng Android Studio
1. Giải nén file `YanHH3D_Android.zip`.
2. Mở **Android Studio** -> **Open** -> chọn thư mục `YanHH3DApp`.
3. Đợi Android Studio đồng bộ Gradle (cần mạng lần đầu để tải thư viện AndroidX/Material).
   - *Lưu ý:* Nếu Android Studio hỏi cập nhật Gradle wrapper, chọn đồng ý để tự sinh `gradlew`.
4. Cắm điện thoại Android (đã bật USB Debugging) hoặc chọn máy ảo -> nhấn **Run** để cài trực tiếp.
5. Để xuất file cài `.apk`: vào **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.

## Lưu ý đường dẫn bộ lọc
Một số slug đường dẫn bộ lọc (`hoat-hinh-3d`, `hoat-hinh-2d`, `hoat-hinh-4k`, `hoat-hinh-ai`, `hoan-thanh`, `lich-chieu`) được cấu hình trong `MainActivity.kt`. Nếu website đổi cấu trúc URL, bạn chỉ cần sửa lại chuỗi slug trong `setupControls()` và `showScheduleDialog()`.

## Build APK tự động bằng GitHub Actions (không cần cài Android Studio)
1. Tạo 1 repository mới trên GitHub (ví dụ `yanhh3d-viewer`).
2. Giải nén `YanHH3D_Android.zip`, đẩy **toàn bộ nội dung bên trong thư mục `YanHH3DApp`** (bao gồm cả thư mục ẩn `.github/workflows/build.yml`) lên nhánh `main`.
   - *Mẹo:* Nếu tải lên bằng trình duyệt GitHub (không dùng `git`), trình duyệt có thể bỏ sót thư mục ẩn `.github`. Khi đó bạn chỉ cần bấm **Add file → Create new file**, đặt tên `.github/workflows/build.yml` và dán nội dung file đó vào.
3. Vào tab **Actions** trên GitHub -> chọn workflow **Build Android APK** -> đợi chạy xong (khoảng 2–4 phút).
4. Kéo xuống mục **Artifacts** -> tải **YanHH3D-debug-apk** về, giải nén ra là có `app-debug.apk` để cài lên điện thoại Android.
