# Microservices: Giao tiếp giữa các services

Môt trong những khó khăn lớn nhất khi chuyển đổi hệ thống từ monolithic qua micro service có lẽ là sự thay đổi cách thức giao tiếp.

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTjsypBFyEoVJwGiBR9WlvRgqpGqDWuVC9UM1JvfdYA6g9HayNMNgGR-jQ&s=10)

Chúng ta sẽ không thể sử dụng cách làm trực tiếp từ mô hình monolithic và apply sang mô hình micro-service, bởi vì cách làm này sẽ ko đem lại hiệu quả trong một mô hình hệ thống phân tán (distributed system)

Để giải quyết vấn đề communication trong micro-service, cần có những giải pháp cụ thể. Những giải pháp này phải đảm bảo khi triển khai vẫn nguyên được các đặc tính của service trong micro-serivce.

Một microservices-based application, về cơ bản, là một hệ thống phân tán chạy mutiple processes hoặc multiple services, thậm chí có thể là mutiple server hoặc host. Mỗi một serivce instance là 1 tượng trưng tiêu biểu cho 1 process. Do đó, các services muốn interact với nhau buộc phải sử dụng inter-process communication protocol chẳng hạn như HTTP, AMQP hoặc là binary protocol như TCP, phụ thuộc vào tính chất của service.

Ở thời điểm hiện tại, có 2 protocols type được sử dụng phổ biến là:
-   **Synchronous protocol** (chủ yếu sử dụng cho việc query data) với ví dụ điển hình là HTTP request/response với REST.
-   **Asynchronous protocol** hay còn được gọi là lightweight asynchronous messaging (sử dụng cho việc update communication cho mutiple service. eg: emit an event)

### Synchnorous protocol và asynchnorous protocol

Client và services có thể giao tiếp với nhau qua nhiều cách khác nhau, phụ thuộc vào tình huống và mục tiêu. Về cơ bản, chúng ta có thể chia ra 2 loại comunication cơ bản:


#### **GIAO TIẾP ĐỒNG BỘ - SYNCHRONOUS COMMUNICATION**

Dựa theo cách giao tiếp request/response, giao tiếp đồng bộ là cách đơn giản và thường dùng trong hệ thống Microservices. Với cách tiếp cận này sẽ có các ưu điểm và nhược điểm riêng.

Về ưu điểm, dễ dàng nhìn thấy nhất đó chính là nó đơn giản, implement dễ dàng và nhanh chóng, nó không yêu cầu hệ thống phải có thêm các message brokers để trao đổi dữ liệu. Ngoài ra, dữ liệu sẽ được nhận real-time, khi service nhận hoàn thành tác vụ, nó sẽ trả lời và service yêu cầu sẽ nhận được ngay.

Tuy nhiên, giao tiếp bất đồng bộ cũng có những khuyết điểm, dễ thấy việc chờ đợi nhận response sẽ làm cho thời gian phản hồi tăng lên đáng kể, chưa tính đến việc một service phải gọi đi nhiều "nơi" để có thể hoàn thành được tác vụ hiện tại. Một nhược điểm khác chính là service availability (có sẵn), khi service A gửi request đến service B, thì service B phải có sẵn trong suốt thời gian trao đổi và ngược lại, điều này làm các service này bị tightly coupled lại với nhau (phụ thuộc vào nhau quá nhiều).

Có hai cách giao tiếp đồng bộ thường gặp:

1. REST HTTP/HTTPS: miễn bàn về độ phổ biến, đây chính là phương pháp nền tảng cho Internet hiện nay. Cách này có thể được triển khai nhanh chóng và đơn giản, có lẽ nó đã trở nên quá quen thuộc với mọi người nên sẽ không quá dài dòng ở đây. Nó sẽ phù hợp hơn với request từ client đến các services do được thiết kế theo chuẩn REST.
2. gRPC: Với việc giao tiếp synchronous ở các services nội bộ bên trong hệ thống Microservices, việc sử dụng gRPC sẽ là một lựa chọn tốt, nó sẽ có hiệu suất tốt hơn nhiều so với REST. gRPC là một framework RPC mã nguồn mở, hiện đại và hiệu năng cao mà có thể chạy trên bất kỳ môi trường nào, nó hoạt động dựa trên HTTP/2 và Protobuf. Nhờ sử dụng HTTP/2, gRPC có thể tận dụng các đặc điểm như multiplexing và có thể truyền tải dữ liệu song song trên một kết nối TCP, giúp tăng tốc quá trình truyền tải. Kết hợp việc sử dụng protobuf giúp giảm kích thước dữ liệu, tiết kiệm băng thông và tăng tốc quá trình serialization/deserialization so với các định dạng như JSON được sử dụng trong REST.


#### **GIAO TIẾP BẤT ĐỒNG BỘ - ASYNCHRONOUS COMMUNICATION**

Như đã nói trên, với kiểu giao tiếp này thì service yêu cầu sẽ không cần phải chờ tác vụ hoàn thành từ service nhận để trả lời lại. Điều này có thể thực hiện bằng cách sử dụng thêm các message brokers, có thể kể đến hai cái tên phổ biến đó chính là Apache Kafka và RabbitMQ. Ở mô hình này, các service không trực tiếp giao tiếp với nhau mà sẽ thông qua các message brokers, khi service muốn truyền thông tin đi chúng sẽ publish cho message Broker nhận và xếp chúng vào hàng đợi (queue). Khi service muốn nhận thông tin thì chúng subscribe với message Broker và chúng sẽ nhận được message mà chúng cần. Kiểu giao tiếp và sử dụng các message brokers này là cốt lõi cho kiểu kiến trúc Event Driven - hệ thống dựa vào các sự kiện.

Với cách giao tiếp này sẽ có một số ưu điểm như sau:
![▪](https://static.xx.fbcdn.net/images/emoji.php/v9/tcd/2/16/25aa.png) Các service sẽ được loosely-coupled hơn, tức là không phụ thuộc vào nhau quá nhiều, giúp dễ dàng hơn trong việc thay đổi, thêm sửa các services mà không ảnh hưởng toàn hệ thống.
![▪](https://static.xx.fbcdn.net/images/emoji.php/v9/tcd/2/16/25aa.png) Mỗi service có thể được scale một cách độc lập. Message brokers hỗ trợ load balancing và đảm bảo rằng mỗi microservice nhận được lượng công việc phù hợp.
![▪](https://static.xx.fbcdn.net/images/emoji.php/v9/tcd/2/16/25aa.png) Message brokers nâng cao độ tin cậy của kiến trúc microservices bằng cách đảm bảo tính liên tục của message và khả năng chịu lỗi. Trong trường hợp một service bị lỗi, message có thể được thực hiện khi service hoạt động lại.
![▪](https://static.xx.fbcdn.net/images/emoji.php/v9/tcd/2/16/25aa.png) Nhiều loại message broker đang có hiện nay nên có thể hỗ trợ nhiều kiểu giao tiếp như request/reply, notifications, request/async response, publish/subscribe, publish/async response.

Ngược lại, nhược điểm của nó chính là làm phức tạp hệ thống rất nhiều so với sync, việc giao tiếp bất đồng bộ cần đòi hỏi cấu hình thêm các message brokers, gây ra nhiều khó khăn hơn trong lúc debug. Sự phức tạp này cũng sẽ làm gia tăng chi phí, cũng như là thời gian phát triển cho hệ thống.

Một microservice-based application sẽ thường sử dụng kết hợp cả 2 loại Synchronous và Asynchronous protocol. Tuy nhiên, phổ biến hơn vẫn là việc sử dụng HTTP/HTTPS để invoke API HTTP. Đồng thời, async protocol sẽ được tận dụng cho việc giao tiếp bất đông bộ giữa các service.

### Request/response communication with HTTP and REST

Ở phía trên mình đã giới thiệu xong 2 loại comunication trong mô hình micro-serice. Việc lựa chọn loại nào sẽ phụ thuộc vào mục đích cũng như tính chất của communication. Chẳng hạn, communication bạn cần thực thi là dạng request/response, HTTP và REST sẽ là protocol phổ biến và hiệu quả nhất, đặc biệt khi bạn published các serivce ra khỏi Docker host hoặc micro-service cluster. Còn nếu trường hợp comunication bạn cần thực thi là comunication giữa các service mang tính internal (nội bộ), bạn có thể cân nhắc đến việc sử dụng binary format communication mechanisms như TCP, WCF ... hoặc là message-based communication mechanisms (async protocol)

---
Phụ thuộc vào tính chất của serivce, người ta thường dùng 3 communication styles chính:
-   Remote Procedure Invocation
-   Messaging
-   Domain-specific protocol

### 1. Remote Procedure Invocation (RPI)

Sử dụng RPI để liên lạc giữa các service, client sử dụng một request/reply-based protocol để tạo request đến service.

Xem xét ví dụ cụ thể sau:

![](https://images.viblo.asia/c247ce56-e3bd-45fa-95a3-e209d4ba5863.png)

Service Order và Payment exposed các API để client hoặc các service khác gọi đến nó. Khi client call REST API request để thực hiện một Order. Order service nhận request xử lý business logic rồi gọi tới Payment Service qua API để thực hiện Payment. Mô hình trên là loại mô hình kết nối Point-To-Point, các service kết nối trực tiếp với nhau thông qua API end-point.

Một vài pattern cho RPI:

-   [REST](https://en.wikipedia.org/wiki/Representational_state_transfer)
-   [gRPC](https://www.grpc.io/)
-   [Apache Thrift](https://thrift.apache.org/)

Khi hệ thống micro-serivce sử dụng request/response comunication, các yếu tố sau cần được đảm bảo:

-   Client phải nhận được response trong 1 khoảng thời gian ngắn, thường là nhỏ hơn 1-2s
-   Đối với trường hợp delayed response, bạn nên sử dụng cách tiếp cận khác. Đó là asynchronous comunication

Đại diện tiểu biểu cho request/response communication: REST. REST , được implement cùng với HTTP protocols, với các HTTP verbs: GET, POST, PUT, OPTION, HEAD sẽ là cách tiếp cận phù hợp nhất với request/response communication. Hơn thế nữa, hầu hết với bất kì ngôn ngữ nào PHP, Javascript, .NET... việc implement REST là không hề khó khăn.

Việc sử dụng RPI là rất phổ biến vì chúng có những lợi ích:
-   Đơn giản và quen thuộc
-   Việc request/reply khá dễ dàng
-   Hệ thống trở nên đơn giản do không cần các message broker cho gửi nhận request/response

Tuy nhiên chúng cũng có vài nhược điểm:

-   Thông thường chỉ hỗ trợ request/reply mà không hỗ trợ notifications, request/async response, publish/subscribe, publish/async response
-   Client và service sẽ phải luôn có sẵn trong suốt thời gian tương tác

### 2. Messaging

Sử dụng asynchronous messaging để giao tiếp giữa các serivces. Các services trao đổi message qua các kênh message.

Tiếp tục với bài toán của RPI:

![](https://images.viblo.asia/562f9b20-4123-407e-bbba-79cc53ca2707.png)

Trong mô hình này, các Microservice không giao tiếp trực tiếp với nhau mà thông qua hệ thống Message Queue, giao tiếp bất đồng bộ.

-   _Order Microservice publish một message đến Message queue theo một topic nào đó._
-   _Payment Microservice và các Microservice sẽ subscribe các message theo một topic cụ thể. Ví dụ Payment Microservice subscribe message topic “ABC” thì chỉ khi Order Microservice gửi message ABC thì nó mới nhận._

Cơ chế này tương tự như cách bạn gửi thư từ A đến B. A sẽ không đem thư đến tận nơi cho B mà gửi qua bưu điện, ghi rõ địa chỉ người nhận. Bưu điện đóng vai trò như một Message Broker để phát thư đến người nhận theo địa chỉ đã cho.

Cụ thể, chúng ta có một vài pattern về asynchronous messaging:

-   [Apache Kafka](http://kafka.apache.org/)
-   [RabbitMQ](https://www.rabbitmq.com/)

Sử dụng messaging pattern có các ưu điểm sau:

-   Hỗ trợ nhiều kiểu giao tiếp như request/reply, notifications, request/async response, publish/subscribe, publish/async response
-   Vì chúng là asynchronous nên tách biệt người gửi và người nhận, và message broker sẽ lưu tin nhắn đến khi người nhận có thể xử lý.

Tuy nhiên chúng cũng có nhược điểm:

-   Hệ thống trở nên phức tạp hơn vì cần message broker

### 3. Domain-specific protocol

Trong một vài trường hợp đặc biệt chúng ta không thể sử dụng RPI hay Messaging mà thay vào đó cần dùng domain-specific protocol cho việc giao tiếp giữa các services.

Một vài ví dụ cụ thể về domain-specific protocol:

-   Email protocols như: SMTP, IMAP
-   Media streaming protocols như: RTMP, HLS, và HDS

----
### **Trích dẫn**
1. https://viblo.asia/p/tim-hieu-ve-microservices-phan-2-giao-tiep-giua-cac-services-maGK74D9Zj2
2. https://viblo.asia/p/giao-tiep-giua-cac-services-trong-mo-hinh-microservices-3P0lPmm45ox
