# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## 1. Nội Dung Prompt Gỡ Lỗi (Debugging Prompt) Thiết Kế Cho AI

Dưới đây là prompt gỡ lỗi chi tiết được xây dựng để cung cấp thông tin mã nguồn, Stack Trace, đóng vai trò chuyên gia, và đặt ra các ràng buộc tối ưu an toàn:

```text
Bạn hãy đóng vai là một chuyên gia Java Debugger kiêm Database Specialist. Tôi đang gặp một lỗi nghiêm trọng khi chạy thử nghiệm phương thức lưu giao dịch vào cơ sở dữ liệu H2 của SecureBank. Hệ thống ném ra ngoại lệ dữ liệu dẫn đến sập ứng dụng.

Dưới đây là mã nguồn của class gây lỗi và vết lỗi (Stack Trace) tương ứng thu được từ console:

1. MÃ NGUỒN GÂY LỖI (Java):
```java
import java.sql.Connection;
import java.sql.PreparedStatement;

public class TransactionRepository {
    private Connection connection;

    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        // Lỗi logic: Không kiểm tra xem userId có tồn tại trong bảng Users hay không
        // Dẫn đến lỗi vi phạm khóa ngoại (Foreign Key Constraint Violation) dưới CSDL
        String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        PreparedStatement ps = connection.prepareStatement(sql);
        ps.setString(1, transactionId);
        ps.setLong(2, userId);
        ps.setDouble(3, amount);
        ps.executeUpdate();
    }
}
```

2. STACK TRACE TỪ CONSOLE:
```text
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"; SQL statement:
 INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?) [23506-214] 
 at org.h2.message.DbException.getJdbcSQLException(DbException.java:502)
 at TransactionRepository.saveTransaction(TransactionRepository.java:13) 
 at Main.main(Main.java:10)
```

NHIỆM VỤ CỦA BẠN:
1. Giải nghĩa chi tiết thông báo lỗi trên và chỉ rõ nguyên nhân gốc rễ (Root Cause) của sự cố. Giải thích cụ thể ý nghĩa của con số "(99)" trong thông báo lỗi.
2. Tối ưu lại mã nguồn cho class `TransactionRepository` ở trên theo các ràng buộc sau:
   - Thêm logic kiểm tra (validation query) xem `userId` có tồn tại trong bảng `users` hay không trước khi thực hiện câu lệnh INSERT.
   - Nếu `userId` không tồn tại, hãy ném ra một ngoại lệ tùy chỉnh có tên là `UserNotFoundException` (hãy định nghĩa cả class exception này trong mã nguồn phản hồi).
   - Đảm bảo giải phóng tài nguyên cơ sở dữ liệu đúng cách bằng cách áp dụng cú pháp `try-with-resources` cho `PreparedStatement` và `ResultSet` để tránh rò rỉ tài nguyên (resource leak).
   - Giữ nguyên thiết kế JDBC thô nhưng viết lại chuẩn hóa, an toàn hơn.
```

---

## 2. Minh Chứng Chạy Thực Tế (Phản Hồi Của AI)

Dưới đây là toàn bộ text log phản hồi chi tiết từ AI (bao gồm giải nghĩa lỗi, nguyên nhân gốc rễ và mã nguồn an toàn đã được cấu trúc lại):

***

### [AI Response Log]

#### A. Giải Nghĩa Thông Báo Lỗi & Nguyên Nhân Gốc Rễ (Root Cause Analysis)

Chào bạn, tôi là Java Debugger chuyên nghiệp. Dưới đây là phân tích chi tiết của tôi về lỗi bạn gặp phải:

1. **Giải nghĩa thông báo lỗi**:
   - Ngoại lệ `org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException` cho biết cơ sở dữ liệu H2 đã phát hiện một sự vi phạm ràng buộc toàn vẹn dữ liệu (Integrity Constraint Violation).
   - Cụ thể hơn là lỗi vi phạm ràng buộc tham chiếu / khóa ngoại: `Referential integrity constraint violation`.
   - Tên của ràng buộc khóa ngoại bị vi phạm là `CONSTRAINT_FOREIGN_KEY_USER`. Ràng buộc này chỉ định rằng: cột `USER_ID` trong bảng `PUBLIC.TRANSACTIONS` đóng vai trò là một khóa ngoại (Foreign Key) tham chiếu trực tiếp đến cột khóa chính `ID` trong bảng `PUBLIC.USERS`.
   - Con số **`(99)`** trong thông báo lỗi chính là giá trị của trường khóa ngoại `user_id` mà ứng dụng đang cố gắng ghi vào cơ sở dữ liệu tại thời điểm xảy ra lỗi. 

2. **Nguyên nhân gốc rễ (Root Cause)**:
   - Khi phương thức `saveTransaction` được gọi với tham số `userId = 99L`, mã nguồn tiến hành chèn trực tiếp giao dịch này vào bảng `transactions` thông qua câu lệnh SQL `INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)`.
   - Hệ quản trị cơ sở dữ liệu (H2) thực hiện kiểm tra ràng buộc khóa ngoại và phát hiện **không có bất kỳ dòng dữ liệu nào trong bảng `USERS` có trường `ID` bằng 99**.
   - Do đó, CSDL từ chối thực hiện câu lệnh chèn này để đảm bảo tính toàn vẹn dữ liệu và ném ra ngoại lệ `JdbcSQLIntegrityConstraintViolationException` làm sập ứng dụng. Lỗi xảy ra tại dòng số 13 trong file `TransactionRepository.java` (`ps.executeUpdate();`).

---

#### B. Giải Pháp Khắc Phục & Tối Ưu Mã Nguồn

Để khắc phục triệt để, chúng ta cần lập trình phòng vệ (Defensive Programming) bằng cách kiểm tra sự tồn tại của `userId` trước khi `INSERT`. Đồng thời, giải phóng tài nguyên đúng chuẩn Java hiện đại (`try-with-resources`).

##### 1. Định nghĩa Ngoại lệ Tùy Chỉnh `UserNotFoundException`

Chúng ta kế thừa từ `Exception` (hoặc `RuntimeException` tùy thuộc vào thiết kế hệ thống của bạn, ở đây tôi chọn Checked Exception phù hợp với chữ ký `throws Exception` hiện tại):

```java
package com.securebank.exception;

/**
 * Ngoại lệ được ném ra khi không tìm thấy thông tin người dùng trong cơ sở dữ liệu.
 */
public class UserNotFoundException extends Exception {
    
    public UserNotFoundException(String message) {
        super(message);
    }
    
    public UserNotFoundException(Long userId) {
        super("User with ID " + userId + " does not exist in the database.");
    }
}
```

##### 2. Mã Nguồn `TransactionRepository` Đã Sửa Đổi An Toàn

Dưới đây là mã nguồn mới sử dụng `try-with-resources` để tự động đóng các `PreparedStatement` và `ResultSet`, kiểm tra sự tồn tại của `userId` trước khi thực hiện ghi dữ liệu:

```java
package com.securebank.repository;

import com.securebank.exception.UserNotFoundException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class TransactionRepository {
    private Connection connection;

    /**
     * Khởi tạo repository với kết nối CSDL hiện có.
     */
    public TransactionRepository(Connection connection) {
        this.connection = connection;
    }

    /**
     * Lưu giao dịch mới sau khi kiểm tra tính tồn tại của người dùng.
     *
     * @param transactionId ID của giao dịch
     * @param userId ID người dùng thực hiện giao dịch
     * @param amount Số tiền giao dịch
     * @throws UserNotFoundException nếu userId không tồn tại trong bảng Users
     * @throws Exception đối với các lỗi SQL hoặc hệ thống khác
     */
    public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
        if (connection == null) {
            throw new IllegalStateException("Database connection is not initialized.");
        }

        // Bước 1: Kiểm tra xem userId có tồn tại trong bảng USERS hay không
        String checkUserSql = "SELECT 1 FROM users WHERE id = ?";
        try (PreparedStatement checkPs = connection.prepareStatement(checkUserSql)) {
            checkPs.setLong(1, userId);
            try (ResultSet rs = checkPs.executeQuery()) {
                if (!rs.next()) {
                    // Nếu ResultSet trống, nghĩa là UserID không tồn tại
                    throw new UserNotFoundException(userId);
                }
            }
        }

        // Bước 2: User tồn tại hợp lệ, tiến hành INSERT giao dịch
        String insertSql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
        try (PreparedStatement insertPs = connection.prepareStatement(insertSql)) {
            insertPs.setString(1, transactionId);
            insertPs.setLong(2, userId);
            insertPs.setDouble(3, amount);
            insertPs.executeUpdate();
        }
    }
}
```

##### Các điểm cải tiến nổi bật trong code:
1. **Kiểm tra an toàn (Validation Check)**: Câu lệnh `SELECT 1 FROM users WHERE id = ?` là một truy vấn gọn nhẹ, nhanh chóng trả về kết quả xem bản ghi đích có tồn tại hay không.
2. **Quản lý Tài nguyên Chuẩn (Try-with-resources)**: Cả `PreparedStatement` và `ResultSet` được tạo ra trong các khối `try(...)` độc lập. Java sẽ tự động gọi phương thức `close()` để giải phóng tài nguyên CSDL ngay cả khi có ngoại lệ xảy ra giữa chừng, loại bỏ hoàn toàn nguy cơ rò rỉ tài nguyên.
3. **Ném lỗi nghiệp vụ rõ ràng**: Thay vì ném ra lỗi hệ thống JDBC khó hiểu cho tầng trên, phương thức ném ra `UserNotFoundException` cụ thể giúp các tầng service/controller dễ dàng bắt lỗi và trả về mã lỗi thích hợp (ví dụ: HTTP 404 Not Found) cho người dùng cuối.

***
