
---

# BÀI LÀM: TỐI ƯU PROMPT GỠ LỖI STACK TRACE

## 1. Nội dung Prompt sau khi tối ưu (Áp dụng cấu trúc 5 thành phần)

> **[VAI TRÒ]** > Hãy đóng vai trò là một Chuyên gia gỡ lỗi Java (Java Debugger Expert) có nhiều năm kinh nghiệm trong việc xử lý các lỗi runtime và tối ưu hóa mã nguồn theo chuẩn OOP.
> **[NGỮ CẢNH]**
> Tôi đang chạy thử nghiệm một ứng dụng Java quản lý người dùng và gặp lỗi sập chương trình. Dưới đây là mã nguồn của lớp `UserManager` và dấu vết lỗi (Stack Trace) thu được từ Console:
> *Mã nguồn Java:*
> ```java
> import java.util.List;
>  
> public class UserManager {
>     private List<String> users; 
>    
>     public void addUser(String user) {
>         users.add(user); 
>     }
> }
> 
> ```
>
>
> *Stack Trace từ Console:*
> ```text
> Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
> 	at UserManager.addUser(UserManager.java:7)
> 	at Main.main(Main.java:6)
> 
> ```
>
>
> **[MỤC TIÊU & RÀNG BUỘC]**
> Nhiệm vụ của bạn là:
> 1. Giải thích nguyên nhân gốc rễ (Root Cause) dẫn đến lỗi `NullPointerException` dựa trên Stack Trace và mã nguồn được cung cấp.
> 2. Đề xuất cách sửa chữa an toàn nhất bằng cách khởi tạo danh sách bằng `ArrayList`.
> 3. **Ràng buộc quan trọng:** Giải pháp sửa lỗi phải bảo toàn tính bao đóng (Encapsulation) của lập trình hướng đối tượng (OOP) – không bộc lộ trực tiếp biến `users` ra ngoài hoặc cho phép gán đè danh sách từ bên ngoài một cách tùy tiện.
>
>
> **[ĐỊNH DẠNG ĐẦU RA]**
> Trình bày câu trả lời gồm 2 phần: Phần 1 giải thích ngắn gọn nguyên nhân gốc rễ; Phần 2 cung cấp đoạn mã nguồn Java hoàn chỉnh, sạch đẹp sau khi sửa lỗi nằm trong khối code markdown.

---

## 2. Đoạn mã nguồn Java hoàn chỉnh và an toàn (Kết quả từ Prompt)

Dưới đây là đoạn mã nguồn của lớp `UserManager` sau khi được sửa lỗi theo đúng các ràng buộc về kỹ thuật và tư duy OOP:

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

/**
 * Lớp UserManager quản lý danh sách người dùng.
 * Mã nguồn đã được sửa lỗi NullPointerException và đảm bảo tính bao đóng (Encapsulation).
 */
public class UserManager {
    // Đảm bảo tính bao đóng bằng cách giữ private và khởi tạo ngay để tránh NullPointerException
    private final List<String> users; 

    // Constructor mặc định khởi tạo ArrayList nội bộ
    public UserManager() {
        this.users = new ArrayList<>();
    }

    /**
     * Thêm một người dùng mới vào hệ thống.
     * @param user Tên người dùng cần thêm
     */
    public void addUser(String user) {
        // Kiểm tra bổ sung (Defensive Programming) để tránh thêm dữ liệu null vào list
        if (user != null && !user.trim().isEmpty()) {
            this.users.add(user);
        }
    }

    /**
     * Lấy ra danh sách người dùng dưới dạng Read-Only để bảo toàn tính bao đóng.
     * Ngăn chặn việc bên ngoài tự ý dùng clear(), add(), remove() làm thay đổi trạng thái nội bộ.
     */
    public List<String> getUsers() {
        return Collections.unmodifiableList(this.users);
    }
}

```

###  Giải thích ngắn gọn về giải pháp:

1. **Nguyên nhân gốc rễ:** Biến `users` (kiểu `List<String>`) mới chỉ được khai báo làm thuộc tính (property) của class chứ chưa được cấp phát vùng nhớ (chỉ giá trị `null`). Khi hàm `addUser` gọi phương thức `.add()`, JVM không tìm thấy đối tượng thực tế nào trên bộ nhớ Heap để thực thi lệnh nên đã ném ra `NullPointerException`.
2. **Tính bao đóng (Encapsulation):** Biến `users` được đánh dấu là `final` và khởi tạo trực tiếp thông qua Constructor bằng `new ArrayList<>()`. Đồng thời, nếu sau này có nhu cầu lấy danh sách ra, hàm `getUsers()` sẽ trả về một `unmodifiableList` (danh sách chỉ đọc), ngăn chặn hoàn toàn việc các lớp khác can thiệp sâu vào cấu trúc dữ liệu nội bộ của `UserManager`.