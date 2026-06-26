# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)


## 1. Prompt sau khi tối ưu (áp dụng cấu trúc 5 thành phần)

```
[Vai trò (Role)]
Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger) với hơn 10 năm kinh nghiệm xử lý lỗi trong các hệ thống thanh toán doanh nghiệp.

[Ngữ cảnh (Context)]
Tôi đang phát triển dự án Spring Boot cho hệ thống thanh toán. Khi chạy thử nghiệm lớp PaymentProcessor, chương trình bị sập với lỗi NullPointerException. Dưới đây là mã nguồn gây lỗi và Stack Trace thực tế:

Mã nguồn Java:

import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
        return amount * rate;
    }
}

Stack Trace:

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)

[Mục tiêu (Goal)]
1. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi NullPointerException dựa trên Stack Trace.
2. Đề xuất cách sửa chữa an toàn nhất cho lớp PaymentProcessor.

[Ràng buộc (Constraint)]
- Khởi tạo map exchangeRates bằng ConcurrentHashMap ngay tại khai báo trường (field initialization).
- Không được phá vỡ tính bao đóng (Encapsulation) của OOP: trường exchangeRates phải giữ access modifier là private, không dùng public field.
- Cung cấp phương thức public để thêm tỷ giá từ bên ngoài thay vì truy cập trực tiếp vào map.
- Xử lý trường hợp currency không tồn tại trong map (tránh NullPointerException thứ cấp khi unboxing).

[Định dạng đầu ra (Output Format)]
- Phần 1: Giải thích nguyên nhân gốc rễ (Root Cause Analysis) bằng văn bản.
- Phần 2: Mã nguồn Java đã sửa hoàn chỉnh trong khối code.
- Phần 3: Giải thích từng thay đổi so với code gốc.
```

---

## 2. Kết quả chạy thử với AI

### Prompt gửi cho AI:

```
Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger) với hơn 10 năm kinh nghiệm xử lý lỗi trong các hệ thống thanh toán doanh nghiệp.

Tôi đang phát triển dự án Spring Boot cho hệ thống thanh toán. Khi chạy thử nghiệm lớp PaymentProcessor, chương trình bị sập với lỗi NullPointerException. Dưới đây là mã nguồn gây lỗi và Stack Trace thực tế:

Mã nguồn Java:

import java.util.Map;

public class PaymentProcessor {
    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
        return amount * rate;
    }
}

Stack Trace:

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)

Yêu cầu:
1. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi NullPointerException dựa trên Stack Trace.
2. Đề xuất cách sửa chữa an toàn nhất cho lớp PaymentProcessor.

Ràng buộc:
- Khởi tạo map exchangeRates bằng ConcurrentHashMap ngay tại khai báo trường.
- Không được phá vỡ tính bao đóng (Encapsulation) của OOP: trường exchangeRates phải giữ là private.
- Cung cấp phương thức public để thêm tỷ giá từ bên ngoài thay vì truy cập trực tiếp vào map.
- Xử lý trường hợp currency không tồn tại trong map (tránh NullPointerException thứ cấp khi unboxing).

Định dạng đầu ra:
- Phần 1: Giải thích nguyên nhân gốc rễ (Root Cause Analysis).
- Phần 2: Mã nguồn Java đã sửa hoàn chỉnh.
- Phần 3: Giải thích từng thay đổi so với code gốc.
```

### Phản hồi của AI:

```
## Phần 1: Phân tích nguyên nhân gốc rễ (Root Cause Analysis)

Dựa trên Stack Trace:

    Exception in thread "main" java.lang.NullPointerException:
    Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
        at PaymentProcessor.processPayment(PaymentProcessor.java:7)

Nguyên nhân gốc rễ nằm ở dòng 7 của PaymentProcessor.java:

    double rate = exchangeRates.get(currency);

Tại đây, phương thức processPayment() gọi exchangeRates.get(currency), nhưng trường
exchangeRates chưa bao giờ được khởi tạo. Trong Java, khi một biến instance kiểu
đối tượng (Object) không được gán giá trị trong constructor hoặc tại khai báo, nó
sẽ mang giá trị mặc định là null. Khi gọi phương thức .get() trên một tham chiếu
null, JVM ném ra NullPointerException.

Ngoài ra, code gốc còn tiềm ẩn lỗi thứ cấp: nếu exchangeRates được khởi tạo nhưng
currency không tồn tại trong map, phương thức get() trả về null (kiểu Double wrapper).
Khi gán vào biến kiểu double (primitive), Java thực hiện auto-unboxing từ Double sang
double, gây ra NullPointerException lần thứ hai.

Tóm lại có 2 lỗi:
1. Lỗi chính: exchangeRates chưa được khởi tạo → null → NPE khi gọi .get()
2. Lỗi tiềm ẩn: currency không tồn tại trong map → get() trả về null → NPE khi unboxing

---

## Phần 2: Mã nguồn Java đã sửa hoàn chỉnh

import java.util.concurrent.ConcurrentHashMap;
import java.util.Map;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates = new ConcurrentHashMap<>();

    public void addExchangeRate(String currency, double rate) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("Mã tiền tệ không được null hoặc rỗng.");
        }
        if (rate <= 0) {
            throw new IllegalArgumentException("Tỷ giá phải lớn hơn 0, nhận được: " + rate);
        }
        exchangeRates.put(currency, rate);
    }

    public double processPayment(String currency, double amount) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("Mã tiền tệ không được null hoặc rỗng.");
        }
        if (amount <= 0) {
            throw new IllegalArgumentException("Số tiền phải lớn hơn 0, nhận được: " + amount);
        }

        Double rate = exchangeRates.get(currency);
        if (rate == null) {
            throw new IllegalArgumentException(
                "Không tìm thấy tỷ giá cho mã tiền tệ: '" + currency + "'."
            );
        }

        return amount * rate;
    }
}

---

## Phần 3: Giải thích từng thay đổi so với code gốc

1. Khởi tạo exchangeRates ngay tại khai báo:
   - Trước: private Map<String, Double> exchangeRates; (null)
   - Sau:   private final Map<String, Double> exchangeRates = new ConcurrentHashMap<>();
   - Lý do: Loại bỏ hoàn toàn nguyên nhân gốc rễ NullPointerException. Sử dụng
     ConcurrentHashMap đảm bảo an toàn khi có nhiều luồng truy cập đồng thời (thread-safe).
     Thêm từ khóa final để ngăn việc gán lại tham chiếu map sau khi khởi tạo.

2. Thêm phương thức addExchangeRate():
   - Cung cấp phương thức public duy nhất để thêm tỷ giá từ bên ngoài.
   - Giữ nguyên tính bao đóng (Encapsulation): bên ngoài không truy cập trực tiếp vào
     trường exchangeRates, chỉ tương tác qua phương thức công khai.
   - Validate đầu vào: kiểm tra currency không null/rỗng, rate phải > 0.

3. Xử lý NullPointerException thứ cấp trong processPayment():
   - Trước: double rate = exchangeRates.get(currency); (auto-unboxing có thể gây NPE)
   - Sau:   Double rate = exchangeRates.get(currency); + kiểm tra null trước khi sử dụng.
   - Lý do: Nếu currency không có trong map, get() trả về null. Dùng kiểu wrapper Double
     để nhận giá trị, kiểm tra null rồi mới sử dụng — tránh lỗi unboxing.

4. Thêm validate đầu vào cho processPayment():
   - Kiểm tra currency không null/rỗng và amount > 0 trước khi xử lý.
   - Ném IllegalArgumentException với thông báo rõ ràng thay vì để NPE xảy ra.
```

---

*File: SS07_HW02_NguyenQuangHuy_PTIT022.md*
