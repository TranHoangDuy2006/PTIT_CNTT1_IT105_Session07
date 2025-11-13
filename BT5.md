# Thiết kế hệ thống blog cá nhân

## Chức năng mô tả nghiệp vụ

### 1. Viết bài

- Người dùng có thể tạo, chỉnh sửa và đăng bài viết lên blog.

### 2. Đọc bài

- Người dùng có thể xem các bài viết đã đăng trên blog.

### 3. Quản lý bình luận

- Người dùng có thể thêm, chỉnh sửa và xóa bình luận cho mỗi bài viết.

### 4. Quản lý người dùng

- Hệ thống quản lý thông tin người dùng như đăng ký, đăng nhập, và phân quyền.

## Kiến trúc 3 tầng

### 1. Presentation Tier (Tầng giao diện)

- **Mô tả**: Tầng giao diện, nơi người dùng tương tác với hệ thống.

- **Chức năng chính**:

  - Hiển thị giao diện viết bài, đọc bài, quản lý bình luận và người dùng.
  - Nhận đầu vào từ người dùng và gửi yêu cầu đến tầng Business Logic.

- **Công nghệ phổ biến**:

  - Web: React, Angular, Vue.js.
  - Mobile: Flutter, React Native.

### 2. Business Logic Tier (Tầng xử lý logic nghiệp vụ)

- **Mô tả**: Tầng xử lý các logic nghiệp vụ của hệ thống.

- **Chức năng chính**:

  - Xử lý yêu cầu viết bài, đọc bài, quản lý bình luận và người dùng.
  - Kiểm tra tính hợp lệ của dữ liệu.
  - Gửi và nhận dữ liệu từ tầng Data Access.

- **Công nghệ phổ biến**:

  - Node.js, Java (Spring Boot), Python (Django/Flask), .NET Core.

### 3. Data Access Tier (Tầng truy cập và lưu trữ dữ liệu)

- **Mô tả**: Tầng quản lý và lưu trữ dữ liệu của hệ thống.

- **Chức năng chính**:

  - Lưu trữ thông tin bài viết, bình luận và người dùng.
  - Đảm bảo tính toàn vẹn và bảo mật dữ liệu.
  - Cung cấp dữ liệu cho tầng Business Logic khi có yêu cầu.

- **Công nghệ phổ biến**:

  - Cơ sở dữ liệu quan hệ: PostgreSQL, MySQL.
  - ORM: Sequelize, Hibernate, Entity Framework.

## Sơ đồ các module chính và vai trò

### 1. Module Viết bài

- **Vai trò**: Quản lý chức năng tạo, chỉnh sửa và đăng bài viết.

- **Thành phần chính**:

  - Giao diện viết bài (Frontend).
  - API xử lý bài viết (Backend).
  - Cơ sở dữ liệu lưu trữ bài viết (Database).

### 2. Module Đọc bài

- **Vai trò**: Hiển thị danh sách bài viết và nội dung chi tiết.

- **Thành phần chính**:

  - Giao diện đọc bài (Frontend).
  - API lấy dữ liệu bài viết (Backend).
  - Cơ sở dữ liệu lưu trữ bài viết (Database).

### 3. Module Quản lý bình luận

- **Vai trò**: Quản lý thêm, sửa, xóa bình luận cho bài viết.

- **Thành phần chính**:

  - Giao diện bình luận (Frontend).
  - API xử lý bình luận (Backend).
  - Cơ sở dữ liệu lưu trữ bình luận (Database).

### 4. Module Quản lý người dùng

- **Vai trò**: Quản lý thông tin người dùng, đăng ký, đăng nhập và phân quyền.

- **Thành phần chính**:

  - Giao diện người dùng (Frontend).
  - API xử lý người dùng (Backend).
  - Cơ sở dữ liệu lưu trữ thông tin người dùng (Database).

## Tổng kết

Hệ thống blog cá nhân được thiết kế theo kiến trúc 3 tầng giúp tách biệt rõ ràng giữa giao diện, logic nghiệp vụ và truy cập dữ liệu. Điều này giúp hệ thống dễ bảo trì, mở rộng và nâng cấp trong tương lai.
