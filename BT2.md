# Thiết kế kiến trúc 3 tầng cho hệ thống quản lý kho

## Chức năng mô tả nghiệp vụ

### 1. Quản lý sản phẩm

- **Chức năng**:

  - Thêm, sửa, xóa thông tin sản phẩm.
  - Hiển thị danh sách sản phẩm.
  - Tìm kiếm sản phẩm theo tên, mã sản phẩm.

### 2. Quản lý nhà cung cấp

- **Chức năng**:

  - Lưu trữ thông tin nhà cung cấp (tên, địa chỉ, số điện thoại, email).
  - Theo dõi các đơn hàng từ nhà cung cấp.

### 3. Nhập – Xuất kho

- **Chức năng**:

  - Theo dõi số lượng sản phẩm nhập vào và xuất ra từ kho.
  - Ghi nhận lịch sử nhập – xuất kho.
  - Tính toán tồn kho hiện tại.

## Kiến trúc 3 tầng

### 1. Presentation Tier (Tầng giao diện)

- **Mô tả**: Tầng giao diện, nơi người dùng tương tác với hệ thống.

- **Chức năng chính**:

  - Hiển thị giao diện quản lý sản phẩm, nhà cung cấp, nhập – xuất kho.
  - Nhận đầu vào từ người dùng và gửi yêu cầu đến tầng Business Logic.

- **Công nghệ phổ biến**:

  - Web: React, Angular, Vue.js.
  - Mobile: Flutter, React Native.

### 2. Business Logic Tier (Tầng xử lý logic nghiệp vụ)

- **Mô tả**: Tầng xử lý các logic nghiệp vụ của hệ thống.

- **Chức năng chính**:

  - Xử lý yêu cầu từ tầng Presentation (thêm/sửa/xóa sản phẩm, nhà cung cấp, nhập – xuất kho).
  - Tính toán tồn kho, kiểm tra số lượng sản phẩm.
  - Gửi và nhận dữ liệu từ tầng Data Access.

- **Công nghệ phổ biến**:

  - Node.js, Java (Spring Boot), Python (Django/Flask), .NET Core.

### 3. Data Access Tier (Tầng truy cập và lưu trữ dữ liệu)

- **Mô tả**: Tầng quản lý và lưu trữ dữ liệu của hệ thống.

- **Chức năng chính**:

  - Lưu trữ thông tin sản phẩm, nhà cung cấp, lịch sử nhập – xuất kho.
  - Đảm bảo tính toàn vẹn và bảo mật dữ liệu.
  - Cung cấp dữ liệu cho tầng Business Logic khi có yêu cầu.

- **Công nghệ phổ biến**:

  - Cơ sở dữ liệu quan hệ: PostgreSQL, MySQL.
  - ORM: Sequelize, Hibernate, Entity Framework.

## Tổng kết

Hệ thống quản lý kho được thiết kế theo kiến trúc 3 tầng giúp tách biệt rõ ràng giữa giao diện, logic nghiệp vụ và truy cập dữ liệu. Điều này giúp hệ thống dễ bảo trì, mở rộng và nâng cấp trong tương lai.
