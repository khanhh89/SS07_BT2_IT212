# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger) nhiều kinh nghiệm.
Tôi đang chạy thử nghiệm lớp PaymentProcessor trong dự án Spring Boot và gặp lỗi sập chương trình.

[Mã nguồn gây lỗi]
```java
import java.util.Map;

public class PaymentProcessor {
    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
        return amount * rate;
    }
}
```

[Stack Trace tại Console]
```
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null 
at PaymentProcessor.processPayment(PaymentProcessor.java:7) 
at Main.main(Main.java:8)
```

[Yêu cầu thực hiện]
1. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi NullPointerException dựa trên mã nguồn và Stack Trace cung cấp.
2. Đề xuất cách sửa chữa an toàn nhất bằng cách khởi tạo `exchangeRates` sử dụng `ConcurrentHashMap` (để an toàn trong môi trường đa luồng nếu có).
3. Viết lại mã nguồn hoàn chỉnh đã sửa, đảm bảo KHÔNG phá vỡ tính bao đóng (Encapsulation) của lập trình hướng đối tượng (ví dụ: vẫn giữ modifier là private và cung cấp cách thức khởi tạo hoặc thêm dữ liệu hợp lý).
```

## 2. Mã nguồn Java đã sửa hoàn chỉnh và giải thích lỗi do AI sinh ra

### Giải thích nguyên nhân gốc rễ (Root Cause)
Dựa vào Stack Trace `Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null`, lỗi `NullPointerException` xảy ra tại dòng 7 `exchangeRates.get(currency);`. 
Nguyên nhân gốc rễ là do biến instance `exchangeRates` chỉ mới được khai báo (declare) nhưng chưa bao giờ được khởi tạo (initialize) cấp phát bộ nhớ. Theo mặc định trong Java, các object chưa khởi tạo sẽ mang giá trị `null`. Khi phương thức `processPayment` cố gắng gọi phương thức `.get()` trên một đối tượng `null`, chương trình lập tức ném ra ngoại lệ `NullPointerException`.

### Mã nguồn Java đã sửa
Để khắc phục, chúng ta cần khởi tạo bản đồ `exchangeRates`. Theo yêu cầu, chúng ta sử dụng `ConcurrentHashMap` để đảm bảo luồng an toàn (thread-safety). Đồng thời, để bảo vệ tính bao đóng (Encapsulation), chúng ta giữ nguyên `private` cho biến và cung cấp một phương thức để thêm tỷ giá phù hợp.

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    // Khởi tạo ngay lập tức với ConcurrentHashMap để tránh NullPointerException 
    // và an toàn trong môi trường đa luồng (thread-safe)
    private Map<String, Double> exchangeRates = new ConcurrentHashMap<>();

    // Cung cấp phương thức để thêm tỷ giá nhằm bảo vệ tính bao đóng (Encapsulation)
    public void addExchangeRate(String currency, double rate) {
        if (currency != null && rate > 0) {
            this.exchangeRates.put(currency, rate);
        }
    }

    public double processPayment(String currency, double amount) {
        // Kiểm tra an toàn trước khi xử lý
        if (currency == null) {
            throw new IllegalArgumentException("Currency cannot be null");
        }
        
        // Lấy tỷ giá, cung cấp giá trị mặc định (ví dụ 1.0) hoặc ném lỗi nếu không tìm thấy
        Double rate = exchangeRates.get(currency);
        if (rate == null) {
            throw new IllegalArgumentException("Unsupported currency: " + currency);
        }

        return amount * rate;
    }
}
```
