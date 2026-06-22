# BÀI 2: Tối ưu Prompt (Kỹ thuật Multiple Options, Trade-offs và Phân tích Giả định)

**Sinh viên:** Nguyễn Đăng Dương  
**Mã SV:** PTIT-HN-092  
**Lớp:** SS05

---

## 1. Prompt thô ban đầu (Zero-shot)

```
Tôi muốn viết hàm gửi email bất đồng bộ trong Spring Boot, viết code cho tôi.
```

**Vấn đề của prompt thô:**
- Ép AI viết code ngay bằng một công nghệ bất kỳ (thường là `@Async` của Spring Boot)
- Bỏ qua đánh giá kiến trúc hệ thống
- Không xem xét khả năng chịu tải thực tế (1 triệu người dùng)
- Thiếu phân tích rủi ro khi tải cao

---

## 2. Prompt sau khi tối ưu

````
Bạn là System Architect chuyên về hệ thống high-throughput. 
Tôi đang xây dựng Notification Service cho 1 triệu người dùng, cần gửi email và SMS khi có sự kiện khuyến mãi.

## Yêu cầu:
Hãy thực hiện 3 nhiệm vụ sau:

### Nhiệm vụ 1: Đề xuất ít nhất 3 phương án kiến trúc (Multiple Options)
Đề xuất các phương án xử lý bất đồng bộ cho Notification Service trong Spring Boot.
Ví dụ: @Async + ThreadPool, Message Queue (RabbitMQ/Kafka), Reactive Programming (WebFlux), v.v.

### Nhiệm vụ 2: So sánh ưu/nhược điểm (Trade-offs Analysis)
Lập bảng so sánh chi tiết các phương án theo các tiêu chí:
- Độ phức tạp triển khai
- Khả năng chịu tải (throughput)
- Độ tin cậy (reliability) — khả năng không mất message khi crash
- Khả năng mở rộng (scalability)
- Chi phí vận hành
- Khả năng retry khi gửi thất bại

### Nhiệm vụ 3: Phân tích giả định (What-if Scenarios)
Với mỗi phương án, hãy phân tích ít nhất 2 kịch bản rủi ro:
1. "What if" lượng request đột biến gấp 10 lần bình thường (10M notifications trong 1 giờ)?
2. "What if" dịch vụ gửi email/SMS bên thứ ba bị sập trong 30 phút?
3. "What if" server bị restart/tắt đột ngột khi đang có 50,000 notification trong hàng đợi?

Với mỗi kịch bản: mô tả hậu quả và giải pháp giảm thiểu rủi ro.

### Định dạng đầu ra:
- Bảng so sánh (dạng Markdown table)
- Mỗi phương án kèm mã giả hoặc sơ đồ luồng (text-based)
- Không cần code hoàn chỉnh, chỉ cần thiết kế kiến trúc và các thành phần chính
````

---

## 3. Kết quả đầu ra từ AI (minh họa)

### 3.1. Ba phương án kiến trúc

#### Phương án 1: `@Async` + ThreadPoolExecutor (Đơn giản nhất)

```
[Client] --> [Controller] --> [Service @Async] --> [ThreadPool] --> [Email/SMS Provider]
```

#### Phương án 2: Message Queue (RabbitMQ/Kafka) — Chuyên nghiệp

```
[Client] --> [Producer] --> [Queue/RabbitMQ] --> [Consumer(s)] --> [Email/SMS Provider]
                                    |
                              [Dead Letter Queue] --> [Retry Handler]
```

#### Phương án 3: Event-Driven với Kafka + Spring Cloud Stream

```
[Client] --> [Kafka Producer] --> [Kafka Topic: notification] --> [Stream Processor]
                                                                          |
                                                    [Email Sink] <-- [Fan-out]
                                                    [SMS Sink]   <-- [Fan-out]
```

### 3.2. Bảng so sánh Trade-offs

| Tiêu chí | Phương án 1: @Async | Phương án 2: RabbitMQ | Phương án 3: Kafka |
|-----------|---------------------|----------------------|-------------------|
| **Độ phức tạp** | ⭐ Thấp (dễ triển khai) | ⭐⭐⭐ Trung bình | ⭐⭐⭐⭐ Cao |
| **Throughput** | ~1K-5K msg/s | ~10K-50K msg/s | ~100K-1M msg/s |
| **Độ tin cậy** | ❌ Mất message khi crash | ✅ Persistent queue | ✅ Log-based, rất tin cậy |
| **Scalability** | ❌ Theo server (giới hạn) | ✅ Theo queue (ngang) | ✅ Theo partition (ngang) |
| **Chi phí** | Thấp (không cần infra) | Trung bình (cần cluster) | Cao (cần cluster + ZK) |
| **Retry** | ❌ Khó (phải tự code) | ✅ DLQ built-in | ✅ Retry topic |
| **Phù hợp** | Hệ thống nhỏ, POC | Hệ thống doanh nghiệp | Hệ thống siêu lớn, real-time |

### 3.3. Phân tích What-if scenarios

#### What-if 1: Request đột biến ×10 (10M noti/giờ)

| Phương án | Hậu quả | Giải pháp |
|-----------|---------|-----------|
| **@Async** | ThreadPool đầy → reject → mất thông báo. DDoS ngầm. | + Bounded queue + caller-run policy + rate-limit đầu vào. Vẫn không an toàn nếu traffic vượt xa capacity. |
| **RabbitMQ** | Queue dài ra nhưng không mất message. Consumer chậm hơn nhưng không reject. | + Tăng consumer instance. + Auto-scaling dựa trên queue depth. |
| **Kafka** | Partition lưu được hàng GB mà không chậm. Consumer đọc theo offset. | + Tăng partitions + consumer group. Kafka xử lý được hàng trăm MB/s. |

#### What-if 2: Dịch vụ Email/SMS bên thứ ba sập 30 phút

| Phương án | Hậu quả | Giải pháp |
|-----------|---------|-----------|
| **@Async** | ThreadPool chứa toàn bộ request đang gửi. Không retry → mất message khi shutdown. | Circuit Breaker (Resilience4j) + lưu xuống DB tạm. |
| **RabbitMQ** | Consumer fail → message quay lại queue (requeue) hoặc vào DLQ. Không mất message. | DLQ + scheduled retry với exponential backoff. |
| **Kafka** | Consumer commit fail → offset không tăng → đọc lại. Không mất message. | + Dead letter topic. + Sentiment analysis để quyết định retry. |

#### What-if 3: Server restart đột ngột với 50,000 notification trong hàng đợi

| Phương án | Hậu quả | Giải pháp |
|-----------|---------|-----------|
| **@Async** | ❌ **Mất toàn bộ** 50,000 notification. ThreadPool trong memory bị xóa sạch khi JVM tắt. | + Không có cách cứu. Dữ liệu trong queue của ThreadPool là in-memory thuần túy. |
| **RabbitMQ** | ✅ **Không mất** message. Queue là persistent, server restart xong consumer tiếp tục xử lý. | Tự động recovery nhờ publisher confirms + queue durable. |
| **Kafka** | ✅ **Không mất** message. Kafka log là persistent trên disk. Consumer group rebalance tự động. | auto.offset.reset = earliest → đọc lại message chưa commit. |

---

### 3.4. Bảng tổng quan: Khả năng retry và xử lý lỗi

| Tính năng | @Async | RabbitMQ | Kafka |
|-----------|--------|----------|-------|
| Retry tự động | ❌ Không | ✅ DLQ + requeue | ✅ Retry topic |
| Backoff strategy | Phải tự code | ✅ Built-in | ✅ Built-in |
| Circuit Breaker | Phải tự code | Có thể kết hợp | Có thể kết hợp |
| Không mất message | ❌ Rủi ro cao | ✅ Rất an toàn | ✅ Rất an toàn |

---

## 4. Kết luận

**Khuyến nghị:** Với yêu cầu 1 triệu người dùng, phương án **RabbitMQ** là cân bằng nhất giữa độ phức tạp và độ tin cậy. Phương án `@Async` tiềm ẩn rủi ro mất dữ liệu rất lớn (đặc biệt là What-if server crash). Phương án Kafka phù hợp hơn nếu yêu cầu throughput > 100K msg/s.

Prompt tối ưu đã áp dụng cả 3 kỹ thuật:
1. **Multiple Options** → 3 phương án kiến trúc rõ ràng
2. **Trade-offs** → Bảng so sánh 6 tiêu chí
3. **What-if Scenarios** → 3 kịch bản rủi ro, mỗi kịch bản có hậu quả + giải pháp
