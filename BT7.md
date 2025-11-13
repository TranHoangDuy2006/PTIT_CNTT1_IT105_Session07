# Hệ thống học trực tuyến

## Chức năng mô tả nghiệp vụ

### Use Cases

1. **Đăng ký tài khoản**
   - Người dùng có thể tạo tài khoản mới để sử dụng hệ thống.

2. **Đăng nhập**
   - Người dùng đăng nhập vào hệ thống để truy cập các chức năng.

3. **Xem khóa học**
   - Người dùng có thể xem danh sách các khóa học có sẵn.

4. **Làm bài quiz**
   - Người dùng thực hiện các bài quiz trong khóa học.

5. **Xem kết quả**
   - Người dùng xem kết quả bài quiz sau khi hoàn thành.

## Mapping Use Case → Module

| Use Case             | Module              |
|----------------------|---------------------|
| Đăng ký tài khoản    | User Management     |
| Đăng nhập            | Authentication      |
| Xem khóa học         | Course Management   |
| Làm bài quiz         | Quiz Management     |
| Xem kết quả          | Result Management   |

## Sơ đồ kiến trúc

### 1. Frontend Layer

- **Mô tả**: Tầng giao diện, nơi người dùng tương tác với hệ thống.

- **Chức năng chính**:

  - Hiển thị danh sách khóa học.
  - Hiển thị giao diện làm bài quiz.
  - Hiển thị kết quả bài quiz.

- **Module liên quan**:

  - Course Management.
  - Quiz Management.
  - Result Management.

### 2. Backend Layer

- **Mô tả**: Tầng xử lý logic nghiệp vụ của hệ thống.

- **Chức năng chính**:

  - Xử lý đăng ký tài khoản và đăng nhập.
  - Xử lý logic liên quan đến khóa học, bài quiz và kết quả.

- **Module liên quan**:

  - User Management.
  - Authentication.
  - Course Management.
  - Quiz Management.
  - Result Management.

### 3. Database Layer

- **Mô tả**: Tầng lưu trữ dữ liệu của hệ thống.

- **Chức năng chính**:

  - Lưu trữ thông tin người dùng, khóa học, bài quiz và kết quả.

- **Module liên quan**:

  - User Management.
  - Course Management.
  - Quiz Management.
  - Result Management.

## Tổng kết

Hệ thống học trực tuyến được thiết kế với các module rõ ràng, mỗi module đảm nhận một chức năng cụ thể. Việc phân bổ các module vào các tầng trong hệ thống giúp đảm bảo tính tách biệt, dễ bảo trì và mở rộng trong tương lai.
