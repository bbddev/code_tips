# 📝 CHEAT SHEET - Navigation LearnX

## 🚀 TÓM TẮT SIÊU NHANH

### ✅ Quy tắc đơn giản:

```
Thấy MaterialPageRoute → Thay bằng context.push...()
```

## 📖 Bảng chuyển đổi

| Cũ (Dài)                                                                                             | Mới (Ngắn)                         | Khi nào dùng      |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------- | ----------------- |
| `Navigator.push(context, MaterialPageRoute(builder: (context) => LoginScreen()))`                    | `context.pushLogin()`              | Bấm nút đăng nhập |
| `Navigator.push(context, MaterialPageRoute(builder: (context) => CartPage()))`                       | `context.pushCart()`               | Bấm icon giỏ hàng |
| `Navigator.push(context, MaterialPageRoute(builder: (context) => CourseDetailPage(course: course)))` | `context.pushCourseDetail(course)` | Bấm vào khóa học  |
| `Navigator.push(context, MaterialPageRoute(builder: (context) => ProfileScreen()))`                  | `context.pushProfile()`            | Bấm ảnh đại diện  |
| `Navigator.pop(context)`                                                                             | `context.pop()`                    | Nút quay lại      |

## 🎯 Các lệnh thông dụng

```dart
// Điều hướng cơ bản
context.pushLogin();           // → Trang đăng nhập
context.pushRegister();        // → Trang đăng ký
context.pushCart();            // → Giỏ hàng
context.pushProfile();         // → Trang cá nhân
context.pushSettings();        // → Cài đặt
context.pop();                 // ← Quay lại

// Điều hướng với dữ liệu
context.pushCourseDetail(course);  // Truyền thông tin khóa học
```

## ⚡ Copy-paste nhanh

### Import cần thiết:

```dart
import '../config/app_routes.dart';
```

### Thay thế trong onTap:

```dart
onTap: () {
  context.pushLogin();  // Thay tên trang tương ứng
},
```

### Thay thế trong onPressed:

```dart
onPressed: () {
  context.pushCart();  // Thay tên trang tương ứng
},
```

## 🔍 Files cần tìm và sửa

```
Tìm kiếm: "MaterialPageRoute"
Trong files: *.dart
Thay bằng: context.push...()
```

## ✅ Checklist nhanh

- [ ] Tìm `MaterialPageRoute`
- [ ] Xác định trang đích
- [ ] Thay bằng `context.pushTenTrang()`
- [ ] Xóa import thừa
- [ ] Test chạy thử

## 🆘 Lỗi thường gặp

**Lỗi:** `'pushLogin' isn't defined`
**Fix:** Thêm `import '../config/app_routes.dart';`

**Lỗi:** Trang không mở
**Fix:** Kiểm tra tên method có đúng không (phân biệt chữ hoa/thường)

## 🏁 Mục tiêu

**Từ:**

```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => SomePage(),
  ),
);
```

**Thành:**

```dart
context.pushSomePage();
```

**🎉 XONG! Đơn giản vậy thôi!**
