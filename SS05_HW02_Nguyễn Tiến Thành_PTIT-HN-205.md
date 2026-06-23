## BÀI 2: Tối ưu Prompt (Kỹ thuật Multiple Options, Trade-offs và Phân tích Giả định)

### 1. Ý tưởng/Yêu cầu thiết kế prompt:

Thiết kế một prompt đặt AI vào vai trò System Architect, nạp đầy đủ thông số tải thực tế của doanh nghiệp (1 triệu người
dùng), ép AI phải phân tích kiến trúc qua 3 chiều: Đưa ra 3 phương án công nghệ khác nhau $\rightarrow$ Lập bảng so sánh
Trade-off định lượng $\rightarrow$ Đưa kịch bản khắc nghiệt (Stress test máy chủ) để tìm giải pháp Fallback chịu lỗi.

* **Nội dung Prompt sau khi tối ưu:**

> "Hãy đóng vai trò là một Kiến trúc sư hệ thống xử lý dữ liệu lớn (Senior System Architect). Tôi đang thiết kế hệ thống
> gửi thông báo (Notification Service) qua Email và SMS cho tập khách hàng quy mô 1 triệu người dùng mỗi khi có chiến dịch
> khuyến mãi lớn. Nếu xử lý đồng bộ, hệ thống chắc chắn gặp lỗi nghẽn cổ chai và Timeout.
>
> Nhiệm vụ của bạn là tư vấn giải pháp bất đồng bộ (Asynchronous) theo các yêu cầu sau:
> 1. (Multiple Options): Đề xuất chính xác 3 phương án kiến trúc khác nhau trong hệ sinh thái Java/Spring Boot (Ví dụ:
     Dùng @Async, dùng Message Queue, dùng Spring Batch).
> 2. (Trade-offs): Lập một bảng so sánh chi tiết 3 phương án trên theo các tiêu chí cụ thể: Độ phức tạp khi triển khai,
     Khả năng chịu tải đột biến (Scalability), Nguy cơ mất mát dữ liệu khi sập nguồn (Data Persistence), và Khả năng
     quản lý hàng đợi.
> 3. (What-if Scenario): Hãy phân tích giả định tình huống: Chuyện gì sẽ xảy ra với từng phương án nếu có 500,000 yêu
     cầu bắn vào API trong cùng 1 giây? Nếu hệ thống gặp sự cố quá tải hoặc mất mạng bên thứ 3 (Email/SMS API), hãy viết
     một đoạn mã Java phác thảo cơ chế xử lý hàng đợi lỗi (Dead Letter Queue hoặc Retry Policy) an toàn.
>
> Định dạng đầu ra: Trình bày rõ ràng bảng so sánh Trade-off và khối mã nguồn Java xử lý an toàn."

---

### 2. Minh chứng lịch sử trò chuyện (Text Block):

```text
[BẠN]:
(Đã gửi nội dung câu Prompt tối ưu ở trên)

[AI]:
Chào bạn, với vai trò là một Senior System Architect, tôi xin đưa ra giải pháp tư vấn phân tích đa chiều cho hệ thống Notification Service của bạn như sau:

PHẦN 1: ĐỀ XUẤT 3 PHƯƠNG ÁN KIẾN TRÚC (MULTIPLE OPTIONS)
- Phương án 1: Xử lý bất đồng bộ nội bộ bằng `@Async` kết hợp ThreadPoolTaskExecutor của Spring Boot.
- Phương án 2: Sử dụng Message Queue hướng sự kiện chuyên dụng (Spring Boot + Apache Kafka hoặc RabbitMQ).
- Phương án 3: Sử dụng Spring Batch cho các chiến dịch gửi thông báo định kỳ theo lô dữ liệu lớn (Batch Processing).

---

PHẦN 2: BẢNG SO SÁNH ĐÁNH ĐỔI KIẾN TRÚC (TRADE-OFFS ANALYSIS)

| Tiêu chí | Phương án 1: Spring @Async | Phương án 2: Message Queue (Kafka/Rabbit) | Phương án 3: Spring Batch |
| :--- | :--- | :--- | :--- |
| **Độ phức tạp triển khai** | Rất thấp (Chỉ cần bật Annotation có sẵn). | Trung bình - Cao (Cần cài đặt và vận hành cụm Middleware bên ngoài). | Trung bình (Cần cấu hình Job, Step, Reader, Writer). |
| **Chịu tải đột biến** | Kém (Phụ thuộc hoàn toàn vào tài nguyên RAM/CPU của máy chủ hiện tại). | Xuất sắc (Hàng đợi lưu giữ các tin nhắn, Worker tiêu thụ dần dần mà không làm sập app). | Tốt (Xử lý tuần tự theo từng cụm dữ liệu nhỏ đã phân mảnh - Chunks). |
| **An toàn dữ liệu** | Rất nguy hiểm (Tin nhắn lưu trên RAM, nếu server sập nguồn hoặc restart là mất sạch). | Tuyệt đối (Dữ liệu được ghi vết cứng vào đĩa của Queue - Persistence). | Tốt (Có cơ chế đánh dấu điểm dừng checkpoint để chạy lại khi lỗi). |
| **Khả năng quản lý** | Không có cơ chế giám sát hàng đợi, khó Retry khi lỗi API đối tác. | Rất mạnh (Hỗ trợ cấu hình Dead Letter Queue, cơ chế Retry Policy tinh tế). | Rất mạnh (Quản lý trạng thái thông qua Metadata Repository trong DB). |

---

PHẦN 3: PHÂN TÍCH GIẢ ĐỊNH (WHAT-IF SCENARIO) & GIẢI PHÁP MÃ NGUỒN

Kịch bản giả định: Khách hàng bắn 500,000 yêu cầu trong 1 giây:
- Đối với @Async: Ứng dụng sẽ ném ra lỗi `OutOfMemoryError` hoặc tràn Task Queue của Thread Pool, dẫn đến sập ứng dụng (System Crash) ngay lập tức vì RAM bị chiếm dụng để giữ 500k object chờ xử lý.
- Đối với Spring Batch: Không phù hợp cho luồng kích hoạt thời gian thực (Real-time trigger) từ API người dùng.
- Đối với Message Queue (RabbitMQ): Đây là giải pháp cứu cánh. API của bạn chỉ làm duy nhất một nhiệm vụ là đẩy 500k thông điệp vào Queue (mất chưa đầy 0.5 giây), sau đó trả về mã 202 Accepted cho client. Hệ thống của bạn hoàn toàn an toàn.

Dưới đây là đoạn mã Java phác thảo cơ chế cấu hình xử lý bất đồng bộ an toàn bằng RabbitMQ có thiết lập hàng đợi lỗi (Dead Letter Queue) và chính sách Retry Policy khi API gửi Email/SMS của bên thứ ba bị mất kết nối:

import org.springframework.amqp.core.*;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RabbitNotificationConfig {

    public static final String MAIN_QUEUE = "notification.main.queue";
    public static final String DLQ_QUEUE = "notification.deadletter.queue";
    public static final String EXCHANGE = "notification.exchange";
    public static final String DLQ_EXCHANGE = "notification.dlq.exchange";

    // 1. Cấu hình Hàng đợi lỗi (Dead Letter Queue) - Nơi chứa các tin nhắn lỗi sau khi đã Retry thất bại
    @Bean
    public Queue deadLetterQueue() {
        return new Queue(DLQ_QUEUE, true);
    }

    @Bean
    public DirectExchange dlqExchange() {
        return new DirectExchange(DLQ_EXCHANGE);
    }

    @Bean
    public Binding dlqBinding() {
        return BindingBuilder.bind(deadLetterQueue()).to(dlqExchange()).with("deadLetterRoutingKey");
    }

    // 2. Cấu hình Hàng đợi chính có gắn ranh giới bảo vệ DLQ
    @Bean
    public Queue mainQueue() {
        return QueueBuilder.durable(MAIN_QUEUE)
                .withArgument("x-dead-letter-exchange", DLQ_EXCHANGE) // Đẩy sang DLQ nếu xử lý lỗi hoàn toàn
                .withArgument("x-dead-letter-routing-key", "deadLetterRoutingKey")
                .build();
    }

    @Bean
    public DirectExchange mainExchange() {
        return new DirectExchange(EXCHANGE);
    }

    @Bean
    public Binding mainBinding() {
        return BindingBuilder.bind(mainQueue()).to(mainExchange()).with("notificationRoutingKey");
    }
}

--- Tầng Tiêu thụ tin nhắn (Worker) có cơ chế chịu lỗi ---

import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Service;
import java.io.IOException;

@Service
public class NotificationConsumer {

    @RabbitListener(queues = RabbitNotificationConfig.MAIN_QUEUE)
    public void consumeNotification(String message) throws IOException {
        try {
            // GIẢ ĐỊNH: Gọi API bên thứ 3 (Ví dụ: Twilio, SendGrid) để gửi tin nhắn
            boolean isSuccess = callThirdPartyNotificationAPI(message);
            
            if (!isSuccess) {
                // Nếu API đối tác lỗi tạm thời, ném ra lỗi để kích hoạt Spring AMQP Retry tự động
                throw new RuntimeException("API đối tác không phản hồi. Kích hoạt Retry Policy nội bộ...");
            }
        } catch (Exception e) {
            // Ghi log báo động đỏ hệ thống
            System.err.println("Xử lý tin nhắn thất bại: " + e.getMessage());
            throw e; // Ném ngược lại để RabbitMQ tự động tính toán số lần thử lại, quá giới hạn sẽ đẩy xuống DLQ
        }
    }

    private boolean callThirdPartyNotificationAPI(String msg) {
        // Logic giả lập kết nối mạng ngoại vi
        return false; // Giả định mạng lỗi
    }
}