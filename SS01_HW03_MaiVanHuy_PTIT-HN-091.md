Prompt mới do bạn thiết kế:
Hãy kiểm tra đoạn code Java dưới đây dưới góc độ nghiệp vụ tính thuế VAT. Đặc biệt phân tích trường hợp biên khi amount <= 0 (số âm hoặc bằng 0). Nếu phát hiện lỗi logic, hãy giải thích ngắn gọn và sửa lại code để chỉ tính VAT khi giá trị hóa đơn lớn hơn 0, đồng thời chặn dữ liệu không hợp lệ.

Code Java đã được AI sửa đổi:

public class TaxCalculator {

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Amount must be greater than 0"
            );
        }

        return amount * 0.1;
    }

}