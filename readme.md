Trace logic thực thi:
- Mở `Session`.
- Lấy `Order` theo `orderId`.
- Gọi `order.setStatus("PAID")` và `session.update(order)`.
- Do không có transaction, khi Hibernate thực hiện flush (có thể xảy ra trước khi query khác hoặc khi close session), thay đổi này có thể đã được ghi xuống database.
- Ngay sau đó, exception được ném ra → luồng chuyển sang `catch`.
- Phần trừ tiền ví không được thực hiện.
- Không có rollback nên trạng thái "PAID" đã ghi trước đó không bị hoàn tác.
  → Kết quả: đơn hàng đã ở trạng thái "PAID" nhưng số dư ví không thay đổi → dữ liệu sai lệch.

Nguyên nhân cốt lõi:
- Không có transaction nên không đảm bảo tính atomic.
- Hibernate có cơ chế auto-flush khiến dữ liệu có thể bị ghi xuống DB ngay cả khi chưa hoàn tất toàn bộ logic.

Vòng đời Transaction đang bị thiếu:
- `beginTransaction()` để bắt đầu transaction.
- `commit()` để xác nhận toàn bộ thay đổi khi mọi thao tác thành công.
- `rollback()` để hoàn tác khi có lỗi xảy ra.

Thiếu ba bước này làm cho:
- Không kiểm soát được thời điểm ghi dữ liệu xuống DB.
- Không có khả năng khôi phục trạng thái ban đầu khi xảy ra exception.