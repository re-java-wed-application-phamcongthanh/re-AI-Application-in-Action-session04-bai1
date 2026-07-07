# BÀI TẬP SESSION 04 - BÀI 1: PHÂN TÍCH & LỰA CHỌN (THỰC HÀNH THIẾT KẾ PROMPT TỐI ƯU HÓA MÃ NGUỒN)

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Công Thanh
- **Mã sinh viên:** N24DTCN079
- **Lớp:** Đảm bảo chất lượng phần mềm - PTIT

---

## 1. Đáp án lựa chọn

**Đáp án đúng nhất là: Phương án B.**

---

## 2. Phân tích chi tiết tại sao Phương án B tối ưu nhất

Phương án B đã áp dụng đầy đủ và chính xác mô hình cấu trúc **5 thành phần cốt lõi của một Prompt kỹ thuật**:

1. **Role (Vai trò):** 
   - *Chi tiết:* "Hãy đóng vai trò là một Java Senior Developer."
   - *Vai trò:* Định vị tư duy chuyên môn cho AI, hướng nó đến việc sinh mã nguồn chuẩn mực, tối ưu và tuân thủ các nguyên tắc thiết kế như Clean Code, KISS và SOLID.

2. **Goal (Mục tiêu):**
   - *Chi tiết:* "Nhiệm vụ của bạn là tái cấu trúc (refactor) logic rẽ nhánh lồng nhau phức tạp của class DiscountService trên thành các câu lệnh điều kiện bảo vệ (guard clauses / return sớm)."
   - *Vai trò:* Định rõ hành động cụ thể cần làm (refactor) và phương pháp kỹ thuật rõ ràng cần áp dụng (`guard clauses`/`return` sớm) để giải quyết vấn đề lồng nhau của `if-else`.

3. **Context (Ngữ cảnh):**
   - *Chi tiết:* Cung cấp đoạn mã cũ của lớp `DiscountService` cùng với thông tin "sử dụng Java 11".
   - *Vai trò:* Định hình nền tảng công nghệ, giúp AI viết code tương thích với đúng phiên bản Java yêu cầu.

4. **Constraint (Ràng buộc):**
   - *Chi tiết:* "Ràng buộc: Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu, không thay đổi kiểu dữ liệu đầu vào/đầu ra."
   - *Vai trò:* Đây là chốt chặn an toàn đảm bảo tính toàn vẹn của mã nguồn mới. Nó ngăn chặn AI tự ý chỉnh sửa nghiệp vụ hoặc thay đổi chữ ký hàm (method signature), tránh gây lỗi biên dịch ở các module khác đang gọi hàm này.

5. **Format (Định dạng đầu ra):**
   - *Chi tiết:* "Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích ngắn bằng tiếng Việt."
   - *Vai trò:* Đảm bảo đầu ra dễ đọc, sẵn sàng sử dụng và đi kèm phần giải thích ngắn gọn bằng ngôn ngữ tiếng Việt để dễ theo dõi.

---

## 3. Phân tích lý do loại trừ các phương án còn lại

### Phương án A
*Prompt: "Tái cấu trúc code Java trên để nó đẹp hơn."*
- **Nhược điểm:** Prompt quá mơ hồ, thiếu hoàn toàn 4 trên 5 thành phần (Role, Context, Constraint, Format).
- **Hậu quả:** Khái niệm "đẹp hơn" mang tính chủ quan cao. AI có thể viết lại code theo nhiều cách tùy ý như: sử dụng toán tử ba ngôi phức tạp gây khó đọc hơn, thay đổi kiểu dữ liệu hoặc thay thế bằng một cấu trúc khác hoàn toàn làm sai lệch logic nghiệp vụ ban đầu mà người dùng không thể kiểm soát.

### Phương án C
*Prompt: "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."*
- **Nhược điểm:** Định hướng sai lệch kỹ thuật nghiêm trọng.
- **Hậu quả:** Java Stream API sinh ra để xử lý các tập dữ liệu/danh sách (Collections), không phải để thay thế cấu trúc rẽ nhánh nghiệp vụ đơn lẻ (`if-else` lồng nhau). Nếu cố ép AI sử dụng Stream API cho nghiệp vụ này, code sinh ra sẽ trở nên cực kỳ rườm rà (ví dụ phải bọc tham số vào List hoặc Stream, rồi filter, map phức tạp), gây lãng phí tài nguyên bộ nhớ, làm chậm hiệu năng và làm giảm nghiêm trọng tính dễ đọc của mã nguồn.

---

## 4. Mã nguồn Java sau khi tối ưu hóa bằng Guard Clauses (Return sớm)

Dưới đây là mã nguồn của lớp `DiscountService` sau khi được tái cấu trúc sạch sẽ theo đúng tinh thần của Phương án B:

```java
package session4.bai1;

/**
 * Lớp dịch vụ tính toán chiết khấu hóa đơn đã được refactor sạch đẹp.
 */
public class DiscountService {

    /**
     * Tính toán giá trị chiết khấu dựa trên loại khách hàng, số tiền và ngày lễ.
     * Áp dụng kỹ thuật Guard Clauses (return sớm) để giảm độ sâu của code.
     */
    public double calculateDiscount(String type, double amount, boolean isHoliday) {
        
        // Bảo vệ chống NullPointerException khi so sánh chuỗi
        if (type == null) {
            return 0.0;
        }

        // Nhóm 1: Khách hàng VIP
        if ("VIP".equals(type)) {
            if (amount > 1000) {
                return isHoliday ? amount * 0.25 : amount * 0.20;
            }
            return amount * 0.15;
        }

        // Nhóm 2: Khách hàng thông thường (và các loại khác) có hóa đơn lớn
        if (amount > 500) {
            return isHoliday ? amount * 0.10 : amount * 0.05;
        }

        // Nhóm 3: Mặc định không được chiết khấu
        return 0.0;
    }
}
```

### Giải thích các điểm tối ưu:
1. **Loại bỏ khối else dài:** Bằng cách sử dụng câu lệnh `return` sớm, chúng ta không cần viết các nhánh `else` lớn. Code phẳng hơn và dễ đọc từ trên xuống dưới.
2. **Sử dụng toán tử ba ngôi đơn giản:** Ở các nhánh nhỏ cuối cùng (kiểm tra ngày lễ `isHoliday`), toán tử ba ngôi viết ngắn gọn, trực quan và không làm lồng thêm các block `if-else`.
3. **An toàn chuỗi:** Đảo chuỗi `"VIP".equals(type)` giúp tránh lỗi `NullPointerException` nếu đối số `type` truyền vào bị null.
