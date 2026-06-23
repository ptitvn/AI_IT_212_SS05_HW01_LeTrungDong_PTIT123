# BÁO CÁO PHÂN TÍCH & LỰA CHỌN PROMPT TỐI ƯU
## Kỹ thuật Prompt Suy luận theo các bước (Chain-of-Thought)

---

## 1. Đáp án lựa chọn

> **Phương án tối ưu nhất: PHƯƠNG ÁN B**

---

## 2. Phân tích lý do lựa chọn Phương án B (Sức mạnh của CoT và Cấu trúc Prompt)

Phương án B là một prompt xuất sắc, áp dụng hoàn hảo kỹ thuật **Chain-of-thought (CoT - Suy luận theo từng bước)** và cấu trúc chặt chẽ giúp định hình tư duy của AI trước khi viết mã nguồn.

### Áp dụng nguyên tắc Chain-of-Thought (CoT)
* **Ngăn chặn AI "vội vã" sinh code:** Ràng buộc `Đừng viết code ngay. Hãy phân tích và suy luận từng bước...` buộc AI phải kích hoạt khả năng lập luận tuần tự trong mạng thần kinh trước khi sinh văn bản cuối cùng. 
* **Từng bước giải quyết logic phức tạp:** Việc bắt AI phân tích cách trừ giảm trừ (Bước 1), liệt kê công thức từng bậc (Bước 2), rồi đến bước quan trọng nhất là **Dry-run (chạy thử bằng tay với số liệu cụ thể)** (Bước 3) giúp AI tự kiểm tra tính đúng đắn của thuật toán trước khi đổ thành mã nguồn. Điều này làm giảm tối đa tỷ lệ sai sót ở các vùng ranh giới giữa các bậc thuế (edge cases).

### Cấu trúc 5 thành phần cốt lõi của một Prompt chuyên nghiệp
Phương án B đáp ứng trọn vẹn mô hình cấu trúc prompt nâng cao:
1.  **Vai trò (Role):** `Java Developer chuyên nghiệp kiêm chuyên gia tài chính` → Định hình ngữ cảnh chuyên môn cao cả về kỹ thuật lẫn nghiệp vụ kế toán.
2.  **Nhiệm vụ (Task):** `Viết một class Java tính thuế thu nhập cá nhân (TNCN) lũy tiến dựa trên thu nhập chịu thuế...` → Mục tiêu hành động rõ ràng.
3.  **Bối cảnh & Dữ liệu đầu vào (Context/Data):** Cung cấp chi tiết các mức giảm trừ (11M, 4.4M, 10.5%) và bảng biểu thuế lũy tiến giả định từ bậc 1 đến bậc 7.
4.  **Ràng buộc (Constraints):** `Sử dụng Java 17`, và đặc biệt là `kiểu dữ liệu BigDecimal` → Đây là chi tiết cực kỳ quan trọng vì đối với tiền tệ, dùng `double` hay `float` sẽ gây ra lỗi làm tròn dấu phẩy động (floating-point rounding error), làm sai lệch sổ sách kế toán.
5.  **Định dạng/Quy trình đầu ra (Output Format/Workflow):** Quy định rõ ràng 4 bước thực hiện, yêu cầu hiển thị phần suy luận trước, mã nguồn sau.

---

## 3. Phân tích lý do loại trừ các phương án còn lại

### Phương án A: Thuộc dạng Zero-shot quá mơ hồ
* **Nhược điểm:** Quá ngắn gọn và thiếu thông tin. Cụm từ "theo biểu thuế Việt Nam hiện hành" bắt AI phải tự lục lọi trí nhớ dữ liệu tập huấn (có thể dữ liệu đã cũ hoặc nhầm lẫn giữa các năm). Cụm từ "Hãy tối ưu nhất" mang tính cảm tính, không có tiêu chí kỹ thuật cụ thể.
* **Nguy cơ lỗi:** AI rất dễ dùng kiểu dữ liệu `double` gây sai số tiền tệ. AI sẽ sinh code ngay lập tức mà không phân tích, dẫn đến việc tính toán sai lệch tại các điểm ranh giới (ví dụ: thu nhập đúng bằng 5 triệu, 10 triệu...).

### Phương án C: Tối ưu sai mục đích (Premature Optimization)
* **Nhược điểm:** Việc ép buộc sử dụng `Java Stream API song song` (Parallel Stream) cho một bài toán tính biểu thuế lũy tiến tuần tự là một sai lầm nghiêm trọng về kiến trúc. Tính thuế lũy tiến bậc sau phụ thuộc vào phần dư và ranh giới của bậc trước, việc chia nhỏ để chạy song song không những không tăng tốc mà còn làm phức tạp hóa mã nguồn, tốn tài nguyên overhead để quản lý các luồng (threads).
* **Nguy cơ lỗi:** Phá vỡ logic tính toán tuần tự của biểu thuế, dẫn đến tính sai hoàn toàn bản chất lũy tiến từng phần, đồng thời gây giảm hiệu năng hệ thống thay vì tối ưu.

---

## 4. Thực thi: Mô phỏng quy trình suy luận & Mã nguồn hoàn chỉnh từ Prompt B

### [Bước 1 đến 3] Phân tích & Dry-run bằng tay của AI

**1. Phân tích xác định thu nhập tính thuế:**
* Tổng thu nhập = 30.000.000 VND
* Bảo hiểm (0% theo đề bài ví dụ dry-run) = 0 VND
* Giảm trừ bản thân = 11.000.000 VND
* Giảm trừ người phụ thuộc (1 người) = 4.400.000 VND
* Thu nhập tính thuế = 30.000.000 - 0 - 11.000.000 - 4.400.000 = 14.600.000 VND

**2. Liệt kê công thức tính thuế cho từng bậc áp dụng với 14.600.000 VND (Thuộc Bậc 3):**
* Bậc 1 (Đến 5M): 5.000.000 × 5% = 250.000 VND
* Bậc 2 (Trên 5M đến 10M): (10.000.000 - 5.000.000) × 10% = 500.000 VND
* Bậc 3 (Trên 10M đến 14.6M): (14.600.000 - 10.000.000) × 15% = 4.600.000 × 15% = 690.000 VND

**3. Tổng hợp kết quả Dry-run:**
* Tổng thuế TNCN = 250.000 + 500.000 + 690.000 = **1.440.000 VND**

---

### [Bước 4] Mã nguồn Java hoàn chỉnh (Java 17 & BigDecimal)

```java
package com.corehr.salary;

import java.math.BigDecimal;
import java.math.RoundingMode;

/**
 * Chuyên gia tài chính & Java Developer - Module tính thuế TNCN lũy tiến.
 * Sử dụng Java 17 và BigDecimal để đảm bảo độ chính xác tuyệt đối trong tiền tệ.
 */
public class IncomeTaxCalculator {

    // Các hằng số cấu hình mức giảm trừ cố định
    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000");
    private static final BigDecimal DEPENDENT_DEDUCTION_PER_PERSON = new BigDecimal("4400000");
    private static final BigDecimal INSURANCE_RATE = new BigDecimal("0.105"); // 10.5%

    // Định nghĩa cấu trúc các bậc thuế lũy tiến
    private static final BigDecimal[] TAX_BRACKETS = {
        new BigDecimal("5000000"),  // Bậc 1: Đến 5M
        new BigDecimal("10000000"), // Bậc 2: Đến 10M
        new BigDecimal("18000000"), // Bậc 3: Đến 18M
        new BigDecimal("32000000"), // Bậc 4: Đến 32M
        new BigDecimal("52000000"), // Bậc 5: Đến 52M
        new BigDecimal("80000000")  // Bậc 6: Đến 80M
    };

    private static final BigDecimal[] TAX_RATES = {
        new BigDecimal("0.05"), // 5%
        new BigDecimal("0.10"), // 10%
        new BigDecimal("0.15"), // 15%
        new BigDecimal("0.20"), // 20%
        new BigDecimal("0.25"), // 25%
        new BigDecimal("0.30"), // 30%
        new BigDecimal("0.35")  // 35% (Bậc 7)
    };

    /**
     * Hàm tính thuế thu nhập cá nhân lũy tiến từ tổng thu nhập
     * 
     * @param grossIncome Mức tổng thu nhập (chưa trừ bảo hiểm)
     * @param numberOfDependents Số lượng người phụ thuộc
     * @param includeInsurance Có tính đóng bảo hiểm bắt buộc hay không (theo đề bài dry-run có lựa chọn không bảo hiểm)
     * @return Thuế TNCN phải nộp (BigDecimal) đã được làm tròn thành tiền chẵn.
     */
    public static BigDecimal calculatePIT(BigDecimal grossIncome, int numberOfDependents, boolean includeInsurance) {
        if (grossIncome == null || grossIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        // 1. Tính khoản bảo hiểm bắt buộc
        BigDecimal insuranceDeduction = includeInsurance 
                ? grossIncome.multiply(INSURANCE_RATE) 
                : BigDecimal.ZERO;

        // 2. Tính tổng khoản giảm trừ gia cảnh
        BigDecimal dependentDeduction = DEPENDENT_DEDUCTION_PER_PERSON.multiply(BigDecimal.valueOf(numberOfDependents));
        BigDecimal totalDeductions = PERSONAL_DEDUCTION.add(dependentDeduction).add(insuranceDeduction);

        // 3. Xác định thu nhập tính thuế
        BigDecimal taxableIncome = grossIncome.subtract(totalDeductions);

        // Nếu thu nhập tính thuế <= 0 thì không phải nộp thuế
        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO.setScale(0, RoundingMode.HALF_UP);
        }

        // 4. Tính toán thuế lũy tiến từng phần bằng BigDecimal tránh sai số
        BigDecimal totalTax = BigDecimal.ZERO;
        BigDecimal previousBracketLimit = BigDecimal.ZERO;

        for (int i = 0; i < TAX_BRACKETS.length; i++) {
            BigDecimal currentBracketLimit = TAX_BRACKETS[i];

            if (taxableIncome.compareTo(currentBracketLimit) > 0) {
                // Thu nhập vượt quá bậc hiện tại -> Tính trọn vẹn bậc này
                BigDecimal incomeInThisBracket = currentBracketLimit.subtract(previousBracketLimit);
                totalTax = totalTax.add(incomeInThisBracket.multiply(TAX_RATES[i]));
                previousBracketLimit = currentBracketLimit;
            } else {
                // Thu nhập nằm trong bậc hiện tại -> Tính phần dư rồi kết thúc vòng lặp
                BigDecimal incomeInThisBracket = taxableIncome.subtract(previousBracketLimit);
                totalTax = totalTax.add(incomeInThisBracket.multiply(TAX_RATES[i]));
                previousBracketLimit = taxableIncome;
                break;
            }
        }

        // Nếu thu nhập vẫn còn vượt bậc cuối cùng (Bậc 7: trên 80M)
        if (taxableIncome.compareTo(previousBracketLimit) > 0) {
            BigDecimal incomeInLastBracket = taxableIncome.subtract(previousBracketLimit);
            totalTax = totalTax.add(incomeInLastBracket.multiply(TAX_RATES[TAX_RATES.length - 1]));
        }

        // Làm tròn số tiền thuế về phần nguyên gần nhất (HALF_UP) phù hợp với quy chuẩn tiền tệ VND
        return totalTax.setScale(0, RoundingMode.HALF_UP);
    }

    // Hàm Main kiểm thử nhanh với ví dụ Dry-run của Prompt B
    public static void main(String[] args) {
        BigDecimal testGrossIncome = new BigDecimal("30000000"); // 30 Triệu
        int testDependents = 1;
        boolean hasInsurance = false; // Theo ví dụ dry-run không tính bảo hiểm

        BigDecimal pitTax = calculatePIT(testGrossIncome, testDependents, hasInsurance);
        
        System.out.println("--- KẾT QUẢ KIỂM THỬ CHỨC NĂNG TÍNH THUẾ TNCN ---");
        System.out.println("Tổng thu nhập: " + testGrossIncome + " VND");
        System.out.println("Số người phụ thuộc: " + testDependents);
        System.out.println("Thuế TNCN phải nộp thực tế: " + pitTax + " VND");
        System.out.println("Khớp với kết quả Dry-run bằng tay: " + (pitTax.longValue() == 1440000));
    }
}