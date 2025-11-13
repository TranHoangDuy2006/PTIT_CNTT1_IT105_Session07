# OrderService và OrderRepository

## OrderService (Business Layer)

### Chức năng của OrderService

1. **createOrder(orderData)**:
   - Xử lý logic tạo đơn hàng.
   - Kiểm tra tính hợp lệ của dữ liệu trước khi lưu vào cơ sở dữ liệu.

2. **getOrderById(orderId)**:
   - Lấy thông tin chi tiết của đơn hàng từ tầng repository.

3. **getAllOrders()**:
   - Lấy danh sách tất cả các đơn hàng.

4. **cancelOrder(orderId)**:
   - Hủy đơn hàng nếu đơn hàng còn trong trạng thái cho phép.

## OrderRepository (Data Layer)

### Chức năng của OrderRepository

1. **save(orderData)**:
   - Thêm đơn hàng vào cơ sở dữ liệu.

2. **findById(orderId)**:
   - Truy xuất đơn hàng theo ID.

3. **findAll()**:
   - Lấy danh sách tất cả các đơn hàng trong cơ sở dữ liệu.

4. **delete(orderId)**:
   - Xóa đơn hàng theo ID.
