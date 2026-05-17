### 1. Phân biệt HTTP POST và HTTP PUT

| Đặc điểm       | HTTP POST                                                                                            | HTTP PUT                                                                                                                                      |
|:---------------|:-----------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------|
| **Mục đích**   | Thường dùng để **tạo mới** một tài nguyên con.                                                       | Thường dùng để **cập nhật** một tài nguyên đã biết hoặc thay thế toàn bộ tài nguyên đó.                                                       |
| **Idempotent** | **Không**. Nếu bạn gửi cùng một yêu cầu POST nhiều lần, nó sẽ tạo ra nhiều tài nguyên mới khác nhau. | **Có**. Nếu bạn gửi cùng một yêu cầu PUT nhiều lần với cùng dữ liệu, kết quả cuối cùng trên hệ thống vẫn không thay đổi sau lần gọi đầu tiên. |
| **URL**        | Gửi đến địa chỉ tập hợp (Ví dụ: `/api/customers`).                                                   | Gửi đến địa chỉ cụ thể của tài nguyên (Ví dụ: `/api/customers/1`).                                                                            |

### 2. Tại sao dùng POST cho cả hai lại dễ gây trùng lặp dữ liệu?

Trong đoạn mã nguồn cũ, việc gộp chung tạo mới và cập nhật vào một phương thức `@PostMapping` dẫn đến các rủi ro sau:

*   **Lỗi logic khi không tìm thấy ID:** Như trong ảnh đã chỉ ra, nếu khách hàng gửi một ID nhưng hệ thống không tìm thấy, code lại thực hiện lệnh `customers.add(customer)`. Điều này vô tình tạo ra một bản ghi mới với dữ liệu có thể đã tồn tại trước đó nhưng sai ID, hoặc tạo ra các bản ghi "rác" không kiểm soát.
*   **Mất tính Idempotent:** Vì là POST, nếu đường truyền mạng gặp sự cố và client gửi lại yêu cầu (retry), hệ thống có thể tạo thêm một khách hàng mới hoàn toàn thay vì chỉ cập nhật khách hàng cũ, dẫn đến việc cùng một người dùng nhưng có 2-3 bản ghi trong danh sách.
*   **Khó kiểm soát trạng thái:** Việc dùng POST cho cập nhật khiến API không phân biệt rõ ràng giữa hành động "tạo" và "sửa", gây khó khăn cho việc quản lý log và phân quyền (ví dụ: một nhân viên chỉ có quyền sửa nhưng không có quyền tạo mới).