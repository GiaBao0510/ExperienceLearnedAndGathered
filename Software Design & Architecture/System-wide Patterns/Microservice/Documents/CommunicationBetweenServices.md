# Microservices: Giao tiếp giữa các services

Một trong những khó khăn lớn nhất khi chuyển hệ thống từ **monolithic** (nguyên khối) sang **microservices** có lẽ là sự thay đổi cách thức giao tiếp.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTjsypBFyEoVJwGiBR9WlvRgqpGqDWuVC9UM1JvfdYA6g9HayNMNgGR-jQ&s=10)

**Sau bài này bạn sẽ:**

- Hiểu vì sao không thể "bê nguyên" cách giao tiếp của monolithic sang microservices.
- Phân biệt được giao tiếp **đồng bộ** và **bất đồng bộ**, ưu nhược điểm của từng loại.
- Biết ba kiểu giao tiếp chính (RPI, Messaging, Domain-specific protocol) và khi nào chọn kiểu nào.

---

## 1. Vì sao giao tiếp trong microservices khác monolithic?

- **Monolithic:** các module nằm trong *cùng một process* (tiến trình), gọi nhau bằng **lời gọi hàm** thông thường. Rất nhanh và gần như không bao giờ "mất kết nối".
- **Microservices:** mỗi service là một hoặc nhiều process riêng, có thể chạy trên nhiều server hoặc host khác nhau. Gọi nhau phải đi qua **mạng**, nên có thêm độ trễ (latency), có thể mất kết nối, và service được gọi có thể đang bận hoặc đã sập.

Vì vậy, chúng ta không thể áp dụng trực tiếp cách làm của monolithic sang microservices: nó sẽ kém hiệu quả và dễ lỗi trong một **distributed system** (hệ thống phân tán – nhiều máy cùng phối hợp để hoạt động như một hệ thống).

Giải pháp giao tiếp cho microservices phải giữ nguyên được các đặc tính vốn có của kiến trúc này, chủ yếu là tính **độc lập** (mỗi service triển khai, sửa và mở rộng riêng).

Vì mỗi service instance (một bản chạy của service) là một process riêng, các service muốn trao đổi dữ liệu phải dùng **inter-process communication (IPC – giao tiếp liên tiến trình)** thông qua các giao thức như:

- **HTTP**: giao thức web phổ biến.
- **AMQP** (Advanced Message Queuing Protocol): giao thức nhắn tin dùng với message broker như RabbitMQ.
- **TCP** hoặc các giao thức nhị phân (binary protocol – dữ liệu truyền dạng byte thay vì chữ).

Giao thức nào phù hợp tùy vào tính chất của từng service.

---

## 2. Hai kiểu giao tiếp: đồng bộ và bất đồng bộ

Hiện nay có hai loại giao thức được dùng phổ biến:

| | Synchronous (Đồng bộ) | Asynchronous (Bất đồng bộ) |
|---|---|---|
| Cách hoạt động | Gửi request rồi **chờ** response | Gửi message rồi **đi làm việc khác**, không chờ |
| Thường dùng cho | Truy vấn dữ liệu (query) | Cập nhật, thông báo cho nhiều service (ví dụ: phát một *event* – sự kiện) |
| Ví dụ điển hình | HTTP request/response với REST, gRPC | Messaging qua Kafka, RabbitMQ |

**Ví dụ đời thường:**

- Đồng bộ giống *gọi điện thoại*: bạn phải chờ người kia nghe máy và trả lời ngay.
- Bất đồng bộ giống *gửi thư/nhắn tin*: bạn gửi xong là làm việc khác, người nhận trả lời khi rảnh.

---

## 3. Giao tiếp đồng bộ (Synchronous Communication)

Dựa trên mô hình request/response, đây là cách đơn giản và phổ biến nhất trong microservices.

### 3.1. Ưu điểm

- **Đơn giản, triển khai nhanh**, không cần thêm message broker.
- **Nhận kết quả ngay (real-time):** khi service nhận xử lý xong thì trả lời, service yêu cầu nhận được ngay.

### 3.2. Nhược điểm

- **Thời gian phản hồi tăng:** phải chờ response. Nếu một service phải gọi nhiều service khác nối tiếp nhau (A → B → C → D) thì thời gian cộng dồn lại.
- **Phụ thuộc vào tính sẵn sàng (availability):** khi service A gọi service B, B phải đang hoạt động trong suốt quá trình trao đổi. Điều này khiến các service bị **tightly coupled** (phụ thuộc chặt vào nhau). Nếu B chậm hoặc sập, A cũng bị chậm hoặc lỗi theo (lỗi lan truyền dây chuyền, gọi là *cascading failure*).
- Thường chỉ hỗ trợ request/reply, không hỗ trợ trực tiếp notification, publish/subscribe...

### 3.3. Hai cách giao tiếp đồng bộ thường gặp

**① REST over HTTP/HTTPS**

Phổ biến nhất và là nền tảng của web hiện nay, dễ triển khai bằng hầu hết mọi ngôn ngữ (PHP, JavaScript, .NET, Go...). REST dùng các **HTTP verb** (phương thức HTTP) như `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS` để biểu diễn hành động trên *tài nguyên* (resource). REST phù hợp nhất cho request **từ client đến các service** (trình duyệt, ứng dụng di động, hệ thống bên ngoài).

Ví dụ gọi REST có đặt timeout (mã giả TypeScript):

```ts
// Order Service gọi Payment Service, chờ tối đa 2 giây
const res = await fetch("http://payment-service/api/payments", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ orderId: "A123", amount: 250000 }),
  signal: AbortSignal.timeout(2000),   // Quá 2 giây thì hủy, tránh chờ vô hạn
});
if (!res.ok) throw new Error("Payment failed");
```

**② gRPC**

Với giao tiếp đồng bộ giữa các service **nội bộ**, gRPC thường là lựa chọn tốt vì hiệu suất cao hơn REST đáng kể. gRPC là framework RPC (Remote Procedure Call – gọi hàm từ xa) mã nguồn mở, hiện đại, chạy được trên nhiều môi trường, dựa trên **HTTP/2** và **Protobuf**:

- **HTTP/2** hỗ trợ *multiplexing* (nhiều request/response chạy song song trên **một** kết nối TCP), giúp truyền nhanh hơn.
- **Protobuf** (Protocol Buffers) là định dạng dữ liệu nhị phân, gọn hơn JSON, giúp giảm kích thước dữ liệu, tiết kiệm băng thông và tăng tốc **serialization/deserialization** (chuyển đối tượng thành dữ liệu để truyền đi và ngược lại).

Ví dụ định nghĩa dịch vụ bằng file `.proto`:

```proto
syntax = "proto3";

service PaymentService {
  rpc Charge (ChargeRequest) returns (ChargeReply);
}

message ChargeRequest { string order_id = 1; int64 amount = 2; }
message ChargeReply   { bool success = 1; }
```

Từ file này, công cụ sẽ sinh mã client/server cho nhiều ngôn ngữ.

**So sánh nhanh:**

| Tiêu chí | REST (JSON/HTTP) | gRPC (Protobuf/HTTP/2) |
|---|---|---|
| Độ phổ biến, dễ học | Rất cao | Thấp hơn |
| Hiệu năng | Tốt | Rất tốt |
| Định dạng dữ liệu | JSON (đọc được bằng mắt) | Nhị phân (khó đọc, cần công cụ) |
| Phù hợp nhất | Client → service, API công khai | Service ↔ service nội bộ |
| Hỗ trợ trực tiếp từ trình duyệt | Có | Hạn chế (cần gRPC-Web) |

### 3.4. Lưu ý khi dùng giao tiếp đồng bộ

- Client nên nhận response trong thời gian ngắn, thường dưới **1–2 giây**.
- Nếu tác vụ cần nhiều thời gian (phản hồi bị trễ), nên chuyển sang giao tiếp **bất đồng bộ**.
- Luôn đặt **timeout**, và cân nhắc **retry** (thử lại) và **circuit breaker** (ngắt mạch, xem mục 8) để tránh lỗi lan truyền.

---

## 4. Giao tiếp bất đồng bộ (Asynchronous Communication)

Ở kiểu này, service yêu cầu **không cần chờ** service nhận xử lý xong. Thường thực hiện bằng **message broker** (hệ thống trung chuyển thông điệp), phổ biến là **Apache Kafka** và **RabbitMQ**.

Cách hoạt động:

1. Các service không gọi trực tiếp nhau mà đi qua message broker.
2. Service muốn gửi thông tin sẽ **publish** (phát) message lên broker. Broker lưu message trong hàng đợi/kênh (RabbitMQ dùng *queue*; Kafka dùng *topic* chia thành các *partition*).
3. Service muốn nhận thông tin sẽ **subscribe** (đăng ký nhận) và broker chuyển message cần thiết cho nó.

Kiểu giao tiếp qua message broker là cốt lõi của kiến trúc **Event-Driven** (hướng sự kiện – hệ thống vận hành dựa trên các sự kiện).

### 4.1. Ưu điểm

- ![▪](https://static.xx.fbcdn.net/images/emoji.php/v9/tcd/2/16/25aa.png) Các service **loosely coupled** hơn (ít phụ thuộc nhau), dễ thay đổi, thêm, sửa service mà không ảnh hưởng toàn hệ thống.
- ![▪](https://static.xx.fbcdn.net/images/emoji.php/v9/tcd/2/16/25aa.png) Mỗi service có thể **scale độc lập**. Message broker hỗ trợ load balancing (cân bằng tải) để mỗi service nhận lượng công việc phù hợp.
- ![▪](https://static.xx.fbcdn.net/images/emoji.php/v9/tcd/2/16/25aa.png) Tăng **độ tin cậy và khả năng chịu lỗi:** broker lưu message, nên nếu một service bị lỗi thì message vẫn được xử lý khi service hoạt động lại.
- ![▪](https://static.xx.fbcdn.net/images/emoji.php/v9/tcd/2/16/25aa.png) Hỗ trợ nhiều kiểu giao tiếp: request/reply, notification, request/async response, publish/subscribe, publish/async response (tùy loại broker).

### 4.2. Nhược điểm

- **Phức tạp hơn nhiều** so với đồng bộ: cần cài đặt, cấu hình và vận hành thêm message broker.
- **Khó debug hơn** vì luồng xử lý không còn là một chuỗi gọi hàm tuần tự.
- Tăng **chi phí** và **thời gian phát triển**.
- Phải xử lý message bị gửi lặp, đến sai thứ tự, hoặc kết quả đến trễ (xem mục 8).

Ví dụ publish/subscribe (mã giả TypeScript):

```ts
// Order Service: phát sự kiện, không chờ ai xử lý
await broker.publish("order.created", { orderId: "A123", amount: 250000 });

// Payment Service: đăng ký nhận sự kiện
broker.subscribe("order.created", async (msg) => {
  if (await alreadyProcessed(msg.id)) return;  // Tránh xử lý trùng
  await chargeCustomer(msg.orderId, msg.amount);
});
```

---

## 5. So sánh và cách chọn

| Tiêu chí | Đồng bộ | Bất đồng bộ |
|---|---|---|
| Độ đơn giản | Cao | Thấp (cần broker) |
| Kết quả trả về | Ngay lập tức | Không đảm bảo ngay |
| Mức độ phụ thuộc giữa service | Chặt | Lỏng |
| Chịu lỗi khi service kia sập | Kém | Tốt |
| Dễ debug | Dễ | Khó hơn |

**Gợi ý chọn:**

- Cần kết quả ngay để trả lời người dùng (ví dụ xem thông tin sản phẩm, đăng nhập) → **đồng bộ**.
- Tác vụ chạy lâu, hoặc cần thông báo cho nhiều service (ví dụ gửi email, cập nhật kho, ghi log) → **bất đồng bộ**.

Một ứng dụng microservices thực tế thường **kết hợp cả hai**: dùng HTTP/HTTPS để gọi API (đặc biệt khi công khai service ra khỏi Docker host hoặc micro-service cluster), và dùng giao tiếp bất đồng bộ cho trao đổi giữa các service.

---

## 6. Ba kiểu giao tiếp chính (Communication Styles)

Tùy tính chất của service, người ta thường dùng 3 kiểu chính:

1. Remote Procedure Invocation (RPI)
2. Messaging
3. Domain-specific protocol

> Về cơ bản, **RPI tương ứng giao tiếp đồng bộ**, còn **Messaging tương ứng giao tiếp bất đồng bộ**. Phần này đi sâu hơn bằng một ví dụ cụ thể: Order Service và Payment Service.

### 6.1. Remote Procedure Invocation (RPI)

Với RPI, client dùng giao thức **request/reply** để gửi yêu cầu đến service.

![](https://images.viblo.asia/c247ce56-e3bd-45fa-95a3-e209d4ba5863.png)

Order Service và Payment Service đều cung cấp (expose) các API để client hoặc service khác gọi. Khi client gọi REST API để đặt hàng, Order Service nhận request, xử lý nghiệp vụ (business logic), rồi gọi API của Payment Service để thanh toán. Đây là mô hình kết nối **point-to-point** (điểm-tới-điểm): các service kết nối **trực tiếp** với nhau qua API endpoint.

**Các công nghệ thường dùng cho RPI:**

- [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)
- [gRPC](https://www.grpc.io/)
- [Apache Thrift](https://thrift.apache.org/)

**Lợi ích:**

- Đơn giản và quen thuộc.
- Request/reply dễ thực hiện.
- Không cần message broker nên hệ thống gọn hơn.

**Hạn chế:**

- Thường chỉ hỗ trợ request/reply, không hỗ trợ notification, request/async response, publish/subscribe, publish/async response.
- Client và service phải **cùng sẵn sàng** trong suốt thời gian tương tác.

### 6.2. Messaging

Với Messaging, các service trao đổi message bất đồng bộ qua các **kênh message** (channel).

Tiếp tục bài toán ở trên:

![](https://images.viblo.asia/562f9b20-4123-407e-bbba-79cc53ca2707.png)

Các microservice **không giao tiếp trực tiếp** mà thông qua hệ thống message queue:

- *Order Service publish một message lên message queue theo một topic nào đó.*
- *Payment Service (và các service khác) subscribe các message theo topic cụ thể. Ví dụ Payment Service subscribe topic "ABC" thì chỉ khi Order Service gửi message "ABC" nó mới nhận.*

**Ví dụ so sánh:** cơ chế này giống gửi thư từ A đến B. A không mang thư đến tận nơi cho B mà gửi qua bưu điện, ghi rõ địa chỉ người nhận. Bưu điện đóng vai trò **message broker** chuyển thư đến đúng người nhận.

**Các công nghệ message broker thường dùng:**

- [Apache Kafka](http://kafka.apache.org/)
- [RabbitMQ](https://www.rabbitmq.com/)

**Lợi ích:**

- Hỗ trợ nhiều kiểu giao tiếp: request/reply, notification, request/async response, publish/subscribe, publish/async response.
- Tách biệt người gửi và người nhận (decoupling); broker lưu message cho đến khi người nhận xử lý được.

**Hạn chế:**

- Hệ thống phức tạp hơn vì cần thêm message broker.

### 6.3. Domain-specific protocol

Trong một số trường hợp đặc biệt, RPI hay Messaging không phù hợp, và ta dùng **giao thức chuyên biệt cho một lĩnh vực** (domain-specific protocol) để giao tiếp.

Ví dụ:

- **Email:** SMTP (gửi), IMAP (đọc thư).
- **Media streaming (truyền phát video/âm thanh):** RTMP, HLS, HDS.

**Chọn khi nào?** Khi bài toán đã có giao thức chuẩn, tối ưu riêng cho nó (ví dụ gửi email thì dùng SMTP, phát video trực tiếp thì dùng RTMP/HLS) thay vì tự thiết kế lại bằng REST hay message.

---

## 7. Các thuật ngữ kỹ thuật

| Thuật ngữ | Giải thích |
|---|---|
| Monolithic | Kiến trúc nguyên khối: toàn bộ chức năng nằm trong một ứng dụng/một process. |
| Microservices | Kiến trúc chia ứng dụng thành nhiều service nhỏ, độc lập, mỗi service đảm nhiệm một nghiệp vụ. |
| Distributed system | Hệ thống phân tán: nhiều máy/process phối hợp qua mạng. |
| IPC | Inter-process communication: giao tiếp giữa các process. |
| Synchronous / Asynchronous | Đồng bộ (gửi rồi chờ) / bất đồng bộ (gửi rồi không chờ). |
| Request/Response | Mô hình gửi yêu cầu và nhận phản hồi. |
| REST | Phong cách thiết kế API trên HTTP, thao tác trên tài nguyên bằng các HTTP verb. |
| gRPC | Framework RPC hiệu năng cao dựa trên HTTP/2 và Protobuf. |
| Protobuf | Định dạng serialize dữ liệu nhị phân, gọn và nhanh. |
| Serialization | Chuyển dữ liệu/đối tượng thành chuỗi (JSON, byte...) để truyền đi; deserialization là chiều ngược lại. |
| Multiplexing | Chạy nhiều luồng dữ liệu song song trên một kết nối. |
| Message Broker | Phần mềm trung gian nhận, lưu và chuyển message giữa các service (Kafka, RabbitMQ). |
| Publish/Subscribe | Bên gửi *publish* message, các bên quan tâm *subscribe* để nhận. |
| Event-Driven | Kiến trúc hệ thống vận hành dựa trên sự kiện. |
| Tightly / Loosely coupled | Phụ thuộc chặt / lỏng giữa các thành phần. |
| Point-to-point | Hai bên kết nối trực tiếp với nhau. |
| Latency | Độ trễ: thời gian từ lúc gửi yêu cầu đến lúc nhận phản hồi. |
| AMQP | Giao thức nhắn tin chuẩn mở, dùng với RabbitMQ. |

---

## 8. Nội dung mở rộng

### 8.1. Các mẫu thiết kế để giao tiếp đồng bộ ổn định hơn

- **Timeout:** luôn giới hạn thời gian chờ.
- **Retry với exponential backoff:** thử lại với khoảng chờ tăng dần (1s, 2s, 4s...). Chỉ retry với thao tác an toàn (idempotent).
- **Circuit Breaker (ngắt mạch):** khi một service lỗi liên tục, tạm ngắt các cuộc gọi đến nó (trả lỗi ngay hoặc dùng giá trị dự phòng) để tránh lỗi lan truyền, sau một thời gian thử lại.
- **API Gateway:** cổng vào duy nhất cho client, định tuyến request đến đúng service (xem thêm tài liệu KrakenD).
- **Service Discovery:** cơ chế để service tìm địa chỉ của service khác khi địa chỉ thay đổi liên tục (ví dụ trong Kubernetes).

### 8.2. Các vấn đề riêng của giao tiếp bất đồng bộ

- **Chất lượng chuyển phát (delivery guarantee):** *at-most-once* (tối đa một lần, có thể mất), *at-least-once* (ít nhất một lần, có thể trùng), *exactly-once* (đúng một lần, khó và tốn kém). Thực tế phổ biến là at-least-once, nên consumer phải **idempotent** (xử lý trùng không gây sai dữ liệu).
- **Dead Letter Queue (DLQ):** hàng đợi chứa message xử lý lỗi nhiều lần để kiểm tra sau.
- **Transactional Outbox:** đảm bảo vừa cập nhật database vừa phát event mà không bị lệch.
- **Saga Pattern:** quản lý giao dịch phân tán xuyên nhiều service khi dùng giao tiếp bất đồng bộ.

### 8.3. Các lựa chọn khác

- **GraphQL:** client tự chọn trường dữ liệu cần lấy, thường đặt ở tầng API cho client.
- **WebSocket / Server-Sent Events:** kênh hai chiều hoặc đẩy dữ liệu từ server xuống client theo thời gian thực.
- **Service Mesh (Istio, Linkerd):** tầng hạ tầng xử lý giao tiếp giữa service (retry, mã hóa, theo dõi) mà không sửa mã nguồn ứng dụng.

### 8.4. Bài tập gợi ý

1. Với hệ thống đặt hàng (Order, Payment, Inventory, Notification), tương tác nào nên đồng bộ, tương tác nào nên bất đồng bộ? Giải thích.
2. Vẽ sơ đồ luồng "Order gọi Payment bằng REST" và "Order publish event, Payment subscribe". Khi Payment sập 5 phút, hai sơ đồ khác nhau thế nào?
3. Viết một file `.proto` cho `InventoryService` với hàm `Reserve`.

---

## Trích dẫn

**Nguồn gốc của bài viết:**

1. https://viblo.asia/p/tim-hieu-ve-microservices-phan-2-giao-tiep-giua-cac-services-maGK74D9Zj2
2. https://viblo.asia/p/giao-tiep-giua-cac-services-trong-mo-hinh-microservices-3P0lPmm45ox

**Tài liệu tham khảo bổ sung:**

3. Richardson, C. (2018). *Microservices Patterns*. Manning Publications (Chương 3: Interprocess communication in a microservice architecture).
4. Richardson, C. *Pattern: Remote Procedure Invocation* và *Pattern: Messaging*, microservices.io: https://microservices.io/patterns/communication-style/messaging.html
5. Newman, S. (2021). *Building Microservices* (2nd ed.). O'Reilly (Chương 5: Implementing Microservice Communication).
6. Microsoft Learn: *Communication in a microservice architecture*: https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/communication-in-microservice-architecture
7. gRPC Documentation: https://grpc.io/docs/
8. Fowler, M. *Circuit Breaker*: https://martinfowler.com/bliki/CircuitBreaker.html
9. Apache Kafka Documentation: https://kafka.apache.org/documentation/
10. RabbitMQ Documentation: https://www.rabbitmq.com/docs
11. IETF RFC 9110: *HTTP Semantics*: https://www.rfc-editor.org/rfc/rfc9110
