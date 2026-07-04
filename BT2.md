# BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

## 1. Nội dung Prompt sau khi tối ưu

> "Hãy viết cho tôi class `VNPayPaymentService` bằng Java để thực hiện thanh toán trực tuyến qua VNPay.
> 
> **Yêu cầu bảo mật và thiết kế (Rất quan trọng):**
> 1. **Tuyệt đối không hardcode** API Key, HASH SECRET hay bất kỳ thông tin bí mật nào trực tiếp trong mã nguồn (dù là ở file cấu hình hay class xử lý).
> 2. **Sử dụng biến môi trường (Environment Variable):** Hãy nạp khóa bí mật thông qua hàm `System.getenv("VNPAY_HASH_SECRET")`. URL thanh toán (ví dụ: `https://sandbox.vnpayment.vn/paymentv2/vpcpay.html`) là thông tin công khai nên có thể khai báo là hằng số bình thường.
> 3. **Validation nghiêm ngặt:** Hãy viết thêm logic kiểm tra ngay trong constructor của class. Nếu biến môi trường `VNPAY_HASH_SECRET` bị thiếu (có giá trị `null` hoặc chuỗi rỗng), hệ thống phải lập tức ném ra ngoại lệ (ví dụ: `IllegalStateException`) kèm thông báo rõ ràng để đảm bảo an toàn. Ứng dụng tuyệt đối không được phép tiếp tục chạy và thực hiện giao dịch khi thiếu cấu hình bảo mật này."

---

## 2. Đoạn mã nguồn Java hoàn chỉnh, an toàn do AI sinh ra

Dựa trên Prompt tối ưu, dưới đây là đoạn mã Java được sinh ra đảm bảo tính an toàn cao, không rò rỉ khóa bí mật và có cơ chế phòng thủ (Fail-fast) khi thiếu cấu hình.

```java
import java.util.logging.Logger;

public class VNPayPaymentService {
    
    private static final Logger logger = Logger.getLogger(VNPayPaymentService.class.getName());

    // URL là thông tin công khai, có thể hardcode dưới dạng hằng số an toàn
    private static final String VNP_URL = "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";
    
    // Biến lưu trữ khóa bí mật trong bộ nhớ đối tượng, nạp từ biến môi trường
    private final String hashSecret;

    public VNPayPaymentService() {
        // 1. Nạp khóa bí mật một cách an toàn từ biến môi trường của hệ điều hành
        this.hashSecret = System.getenv("VNPAY_HASH_SECRET");
        
        // 2. Logic kiểm tra (Fail-fast validation): Ngăn chặn khởi tạo nếu thiếu thông tin nhạy cảm
        if (this.hashSecret == null || this.hashSecret.trim().isEmpty()) {
            logger.severe("Lỗi bảo mật nghiêm trọng: Không tìm thấy biến môi trường 'VNPAY_HASH_SECRET'.");
            throw new IllegalStateException("LỖI BẢO MẬT: Biến môi trường 'VNPAY_HASH_SECRET' chưa được cấu hình. Hệ thống từ chối khởi tạo dịch vụ thanh toán.");
        }
    }

    /**
     * Phương thức tạo URL thanh toán VNPay
     */
    public String createPaymentUrl(long amount, String orderInfo) {
        // Thực hiện các bước tạo tham số, sắp xếp và mã hóa bằng thuật toán HMAC SHA512
        // Sử dụng this.hashSecret một cách an toàn để tạo mã băm (Secure Hash)
        
        // Khối mã dưới đây mang tính chất minh họa (Mock) cách sử dụng hashSecret
        String secureHash = generateHmacSHA512(this.hashSecret, amount + orderInfo); 
        
        return VNP_URL + "?amount=" + amount + "&orderInfo=" + orderInfo + "&vnp_SecureHash=" + secureHash;
    }

    /**
     * Hàm giả lập mã hóa (trong thực tế sẽ sử dụng thư viện mã hóa chuẩn của Java)
     */
    private String generateHmacSHA512(String secret, String data) {
        // Thực thi thuật toán băm với secret key
        return "mock_secure_hash_value";
    }
}
```
