# 📘 Tài Liệu Hệ Thống Giám Sát & Báo Cáo Tự Động Cho Máy Rửa Xe

*(Car Wash Monitoring System -- Firmware ESP32)*

## 1. Giới thiệu

Firmware này được phát triển dành cho **ESP32**, với mục tiêu giám sát
và ghi nhận hoạt động của hệ thống rửa xe tự động. Thiết bị đảm nhận các
chức năng:

-   Theo dõi trạng thái hoạt động của các bộ phận thông qua
    **contactor**.\
-   Ghi lại nhật ký (log) sự kiện hoạt động.\
-   Chụp ảnh sau mỗi chu kỳ làm việc.\
-   Truyền dữ liệu về **máy chủ CRM trung tâm** để báo cáo và lưu trữ.

Hệ thống vẫn hoạt động ổn định ngay cả khi mất kết nối Internet nhờ cơ
chế **lưu trữ tạm thời (offline queue)**. Ngoài ra, thiết bị còn hỗ trợ
giao diện **cấu hình qua web** (AP Mode), cho phép người dùng dễ dàng
thiết lập Wi-Fi, đặt tên thiết bị và khai báo thông tin camera.

------------------------------------------------------------------------

## 2. Tính năng chính

-   **Giám sát 4 Contactor**: Theo dõi trạng thái bật/tắt của 4 thiết bị
    (ví dụ: bơm, máy phun bọt tuyết, ...).\
-   **Ghi log sự kiện**: Tạo file JSON khi có thay đổi trạng thái (tên
    thiết bị, trạng thái ON/OFF, thời gian).\
-   **Gửi dữ liệu lên API**: Sau mỗi chu kỳ, log sự kiện sẽ được gửi đến
    API CRM trung tâm.\
-   **Chụp ảnh tự động**: Sau khi chu kỳ kết thúc và hệ thống nghỉ 10
    giây, thiết bị tự động chụp ảnh từ camera IP.\
-   **Hỗ trợ Digest Authentication**: Cho phép kết nối với các camera IP
    yêu cầu xác thực bảo mật.\
-   **Tải ảnh lên API**: Ảnh chụp được gửi đến API CDN ở định dạng
    `multipart/form-data`.\
-   **Chế độ cấu hình qua Web (AP Mode)**: Người dùng nhấn giữ nút cấu
    hình 3 giây để vào chế độ cài đặt, truy cập mạng Wi-Fi riêng
    `ESP_Config_AP`, rồi thiết lập thông tin trên giao diện web.\
-   **Cơ chế lưu trữ Offline (Offline Queue)**: Nếu mất Wi-Fi, log và
    ảnh được lưu vào bộ nhớ. Khi có mạng trở lại, dữ liệu sẽ tự động
    đồng bộ.\
-   **Đồng bộ thời gian (SNTP)**: Lấy thời gian chuẩn từ Internet để log
    chính xác.\
-   **Đèn báo trạng thái**: LED hiển thị trạng thái kết nối Wi-Fi.

------------------------------------------------------------------------

## 3. Yêu cầu phần cứng

1.  **ESP32** -- vi điều khiển trung tâm.\
2.  **4 Contactor** -- kết nối GPIO 6, 7, 13, 16.\
3.  **2 nút nhấn**:
    -   Nút cấu hình (GPIO 8).\
    -   Nút quét Wi-Fi (GPIO 9).\
4.  **1 đèn LED** -- báo trạng thái Wi-Fi (GPIO 2).\
5.  **1 Camera IP** -- hỗ trợ snapshot qua HTTP, có thể yêu cầu Digest
    Authentication.

------------------------------------------------------------------------

## 4. Luồng hoạt động

1.  **Khởi động**: Tải cấu hình từ bộ nhớ, kết nối Wi-Fi, đồng bộ thời
    gian.\
2.  **Giám sát**: Theo dõi trạng thái contactor, ghi sự kiện khi có thay
    đổi.\
3.  **Gửi báo cáo**: Khi toàn bộ contactor tắt, log được gửi đến API
    (hoặc lưu tạm nếu mất mạng).\
4.  **Chụp ảnh**: Sau 10 giây nghỉ, hệ thống yêu cầu camera IP chụp và
    gửi ảnh về API.\
5.  **Xử lý dữ liệu offline**: Khi Wi-Fi có lại, dữ liệu log/ảnh trong
    hàng đợi được gửi đi.

------------------------------------------------------------------------

## 5. Cấu hình thiết bị

1.  Nhấn giữ nút cấu hình (GPIO 8) trong 3 giây để vào **AP Mode**.\
2.  Kết nối vào Wi-Fi **ESP_Config_AP** (mật khẩu: `password`).\
3.  Truy cập **http://192.168.4.1** bằng trình duyệt.\
4.  Nhập thông tin cần thiết:
    -   SSID & mật khẩu Wi-Fi.\
    -   Tên 4 thiết bị giám sát.\
    -   Thông tin camera IP.\
5.  Nhấn **Save**, thiết bị sẽ lưu cấu hình và khởi động lại.
