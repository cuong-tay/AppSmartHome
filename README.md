# AppSmartHome

Ứng dụng Smart Home cho phép người dùng quản lý và điều khiển các thiết bị thông minh trong nhà từ xa thông qua điện thoại Android.

## 📱 Tính năng chính

### Cho người dùng (User):
- 🏠 **Quản lý nhà**: Xem danh sách các ngôi nhà được phân quyền
- 🚪 **Quản lý phòng**: Xem và quản lý các phòng trong nhà
- 💡 **Điều khiển thiết bị**: Bật/tắt và điều khiển các thiết bị IoT
- 🔔 **Nhận thông báo**: Push notification thông qua Firebase Cloud Messaging
- 👤 **Quản lý tài khoản**: Đăng nhập, đăng xuất, cập nhật thông tin cá nhân

### Cho quản trị viên (Admin):
- 👥 **Quản lý người dùng**: Xem, thêm, sửa, xóa người dùng
- 🏡 **Quản lý nhà**: Thêm, sửa, xóa nhà
- 🚪 **Quản lý phòng**: Thêm, sửa, xóa phòng
- 🔌 **Quản lý thiết bị**: Thêm, sửa, xóa thiết bị IoT
- ⚙️ **Dashboard quản trị**: Giao diện tổng quan cho admin

## 🛠️ Công nghệ sử dụng

- **Ngôn ngữ**: Java
- **Platform**: Android
- **Build tool**: Gradle
- **Thư viện chính**:
  - Retrofit 2: HTTP client để gọi API
  - Firebase Cloud Messaging: Push notification
  - Material Design Components: UI/UX
  - RecyclerView: Hiển thị danh sách
  - SharedPreferences: Lưu trữ local

## 🏗️ Kiến trúc dự án

```
app/src/main/java/com/example/smarthomeui/smarthome/
├── model/          # Các model class (User, House, Room, Device, etc.)
├── network/        # API client, interfaces, và requests/responses
├── ui/
│   ├── activity/   # Các Activity screens
│   ├── adapter/    # RecyclerView adapters
│   └── fragment/   # Fragments (nếu có)
├── utils/          # Utility classes (UserManager, SessionManager, etc.)
└── service/        # Firebase messaging service
```

## 📋 Yêu cầu hệ thống

- Android SDK 24 (Android 7.0) trở lên
- Kết nối Internet
- Tài khoản Google để sử dụng Firebase

## 🚀 Cài đặt và chạy

### 1. Clone repository

```bash
git clone https://github.com/cuong-tay/AppSmartHome.git
cd AppSmartHome
```

### 2. Cấu hình Firebase

1. Tạo project trên [Firebase Console](https://console.firebase.google.com/)
2. Thêm Android app vào Firebase project
3. Download file `google-services.json`
4. Đặt file vào thư mục `app/`

### 3. Cấu hình Backend API

Cập nhật URL của backend API trong file `ApiClient.java`:

```java
private static final String BASE_URL = "http://your-backend-url.com/";
```

### 4. Build và chạy

```bash
# Sử dụng Gradle wrapper
./gradlew assembleDebug

# Hoặc mở project trong Android Studio và nhấn Run
```

## 🔐 Xác thực

Ứng dụng sử dụng JWT (JSON Web Token) để xác thực:
- Token được lưu trong SharedPreferences sau khi đăng nhập thành công
- Mọi API request đều gửi kèm token trong header: `Authorization: Bearer <token>`
- Token tự động được thêm vào request thông qua Interceptor

## 📱 Screenshots

<!-- Thêm screenshots của ứng dụng tại đây -->

## 🔔 Push Notification

Ứng dụng tích hợp Firebase Cloud Messaging để nhận thông báo:
- Tự động lấy FCM token khi khởi động
- Gửi token lên backend để lưu trữ
- Nhận và hiển thị notification

## 🤝 Đóng góp

Mọi đóng góp đều được chào đón! Vui lòng:

1. Fork repository
2. Tạo branch mới (`git checkout -b feature/AmazingFeature`)
3. Commit thay đổi (`git commit -m 'Add some AmazingFeature'`)
4. Push lên branch (`git push origin feature/AmazingFeature`)
5. Tạo Pull Request

## 📝 License

Dự án này được phát hành dưới giấy phép MIT - xem file [LICENSE](LICENSE) để biết thêm chi tiết.

## 👨‍💻 Tác giả

**Cuong Tay**

- GitHub: [@cuong-tay](https://github.com/cuong-tay)

## 📞 Liên hệ

Nếu có bất kỳ câu hỏi nào, vui lòng tạo issue hoặc liên hệ qua email.

---

⭐ Nếu dự án hữu ích, hãy cho một star nhé!

