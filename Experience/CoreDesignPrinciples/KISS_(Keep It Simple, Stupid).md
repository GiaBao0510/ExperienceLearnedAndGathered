
# Nguyên tắc KISS – Keep It Simple, Stupid và ứng dụng

_Bạn có bao giờ cảm thấy choáng ngợp bởi sự phức tạp? Nguyên tắc KISS (Keep It Simple, Stupid) chính là lời giải! Khám phá triết lý thiết kế mạnh mẽ này, cách nó giúp đơn giản hóa mọi thứ_

![](https://ocd.vn/wp-content/uploads/2025/04/Nguyen-tac-KISS-880x480.jpg)

## Đặt vấn đề

Có một điều khá thú vị.
Nếu bạn hỏi một lập trình viên mới vào nghề:

> “Nếu có thêm một tuần để làm tính năng này, em sẽ làm gì?”

Rất có thể câu trả lời sẽ là:

-   Thêm cache.
-   Thêm message queue.
-   Thêm AI.
-   Thêm microservice.
-   Thêm dashboard.
-   Thêm vài design pattern cho “chuẩn”.

Nhưng nếu hỏi cùng câu đó với một kỹ sư đã vận hành hệ thống nhiều năm, câu trả lời thường lại rất khác.

> “Anh sẽ cố xóa bớt vài thứ.”

Nghe hơi kỳ.
Người mới nghĩ đến việc **thêm**. Người nhiều kinh nghiệm lại nghĩ đến việc **bớt đi**.
Đó cũng chính là tinh thần của một nguyên tắc đã tồn tại hơn nửa thế kỷ.

## Nguyên tắc KISS – Keep It Simple, Stupid là gì?

> "Make things as simple as possible, but not simpler" –Einstein

Câu nói trên của Einstein, khi áp dụng trong tình huống lập trình, có nghĩa là “Hãy giữ cho mọi thứ càng đơn giản càng tốt, nhưng không có nghĩa là bỏ qua sự phức tạp của vấn đề cần giải quyết”. Và điều đó có nghĩa là, hãy giữ cho code của bạn thật đơn giản, đọc vào là hiểu ngay nhưng code của bạn vẫn có thể giải quyết được bài toán khó mà bạn đặt ra ban đầu.

Nguyên tắc KISS, viết tắt của **Keep It Simple, Stupid**, là một triết lý thiết kế và giao tiếp nhấn mạnh rằng _hầu hết các hệ thống hoạt động tốt nhất khi chúng được giữ đơn giản thay vì phức tạp hóa_. Do đó, sự đơn giản nên là mục tiêu chính trong thiết kế và tránh sự phức tạp không cần thiết.

Hiểu một cách đơn giản, nguyên tắc KISS khuyến khích bạn:

-   **Giữ mọi thứ đơn giản:** Tránh làm cho một thứ gì đó phức tạp hơn mức cần thiết.
-   **Tập trung vào sự rõ ràng:** Đảm bảo thông điệp, thiết kế hoặc hệ thống của bạn dễ hiểu và dễ sử dụng.
-   **Loại bỏ những yếu tố không cần thiết:** Chỉ giữ lại những gì thực sự quan trọng và cần thiết cho mục tiêu của bạn.

Nó chỉ muốn nhắc chúng ta một điều:
> Nếu có hai cách giải quyết một vấn đề, hãy chọn cách đơn giản hơn, miễn là nó vẫn đáp ứng được yêu cầu.

Nghe thì quá hiển nhiên.
Nhưng làm được mới khó.

## Áp dụng KISS thì được lợi ích gì?

Các lợi ích bạn sẽ có được là:

Bạn sẽ có khả năng giải quyết nhiều vấn đề hơn với tốc dộ nhanh hơn Bạn có khả năng xây dựng mã lệnh để xử lý các vấn đề phức tạp với số lượng mã ít hơn Bạn có khả năng nâng cao chất lượng của mã lệnh Bạn có thể xây dựng những hệ thống lớn và dễ dàng bảo trì Mã lệnh của bạn sẽ uyển chuyển hơn, dễ mở rộng, điều chỉnh hoặc cải tiến nếu có thêm các yêu cầu mới. Bạn có khả năng đạt được những điều mà bạn chưa từng nghĩ đến Bạn có khả năng làm việc trong những nhóm phát triển lớn và các dự án lớn khi tất cả mã lệnh bạn viết ra vô cùng đơn giản để hiểu.

## Áp dụng KISS như thế nào?

Để áp dụng KISS, có vài bước cần thực hiện, nói chung thì các bước này khá đơn giản, nhưng cũng khá thử thách, và bạn cần kiên trì để giữ cho mã lệnh của bạn luôn đơn giản. Luôn khiêm tốn, đừng nghĩ bạn là siêu thiên tài, nếu bạn nghĩ như vậy thì bạn đã phạm phải sai lầm đầu tiên. Và điều đó cũng có nghĩa là, bạn không cần phải viết ra cả mớ code phức tạp, hãy viết những dòng lệnh đơn giản, vô cùng dễ để hiểu, và bạn không cần có thiên tài để xử lý những dòng code đó. Chia nhỏ những tác vụ của bạn thành các tác vụ nhỏ hơn để bạn có thể xử lý nó trong vòng từ 4 đến 12 giờ. Chia nhỏ các bài toán của bạn thành các bài toán nhỏ hơn. Mỗi bài toán có thể giải quyết chỉ với một vài class (lớp). Hãy giữ cho phương thức của bạn thật nhỏ và gọn, mỗi phương thức đừng nên có hơn 30 hoặc 40 dòng. Mỗi phương thức chỉ nên xử lý một bài toán, chứ không để xử lý quá nhiều tính huống. Nếu bạn có quá nhiều mệnh lệnh điều kiện trong phương thức của bạn, hãy chia nhỏ thành các phương thức nhỏ hơn. Như vậy nó không chỉ giúp bạn dễ đọc và quản lý hơn mà bạn còn có thể tìm lỗi nhanh hơn. Giữ cho các lớp của bạn nhỏ, như cách bạn giữ cho các phương thức nhỏ và đơn giản. Tìm cách xử lý bài toán trước khi bắt đầu code. Nhiều lập trình viên tìm cách xử lý bài toán khi code, thực ra như vậy cũng chả có gì sai, nhưng vậy có nghĩa là bạn đang vi phạm nguyên tắc này. Vậy thì hãy kiên trì nâng cấp mã lệnh lần này đến lần khác, để mã lệnh của bạn sau mỗi lần xem lại sẽ tốt hơn, đơn giản hơn. Đừng sợ khi phải bỏ code cũ đi và làm lại từ đầu, đó cũng là một công việc quan trọng nên làm, tại sao không xây dựng một giải pháp tốt hơn cho một bài toán cũ nếu bạn thấy rằng việc cải tiến nó mất nhiều thời gian hơn? Nhìn vào tất cả các tình huống, cố gắng giữ cho chúng càng đơn giản càng tốt, và khi bạn áp dụng được như vậy, bạn sẽ nhìn lại và tự hỏi tại sao bạn lại làm những điều quá tệ trong quá khứ với các dự án của bạn.

Đối với lập trình viên Việt Nam, do thường phải làm các dự án out-source nhỏ, chúng ta cứ làm một dự án này rồi chuyển sang dự án khác mà không đủ thời gian quay lại để xem và học tập những dự án cũ, và viết code theo kiểu viết xong, giao cho khách hàng thế là được, chính vì vậy chúng ta tự dễ dãi với mình và làm ra những sản phẩm kém chất lượng, và chúng ta không nâng cấp được kỹ năng của chính mình. Nếu môi trường công ty không cho phép, hãy tự tạo những dự án của chính mình để luyện tập.

## Phần mềm không chết vì thiếu tính năng

Có một nghịch lý mình gặp khá nhiều.
Một project mới tạo.
Khoảng vài nghìn dòng code.

Ai cũng hiểu.
Deploy nhanh.
Bug ít.
Rồi khách hàng cần thêm tính năng.
- Lại thêm vài API.
- Lại thêm authentication.
- Lại thêm cache.
- Lại thêm MQ.
- Lại thêm scheduler.
- Lại thêm Kafka.
- Lại thêm Redis.
- Lại thêm Elasticsearch.
- Lại thêm AI Agent.
- Lại thêm MCP.
- Lại thêm Workflow.

Mỗi lần thêm vào đều rất hợp lý.
Không ai sai.
Nhưng sau ba năm.
Không còn ai hiểu toàn bộ hệ thống nữa.
Điều đáng sợ không phải là số dòng code.
Mà là số lượng mối liên kết giữa chúng.

## Một tính năng nhỏ có thể kéo theo cả dây chuyền

Giả sử khách hàng yêu cầu rất đơn giản.

> “Hiển thị số lượt xem sản phẩm.”

Nghe có vẻ chỉ cần thêm một cột.
Nhưng nếu hệ thống đã quá phức tạp, rất có thể nó sẽ trở thành:

```fallback
Frontend
      │
API Gateway
      │
Recommendation Service
      │
User Profile Service
      │
Analytics Service
      │
Kafka
      │
Consumer
      │
ClickHouse
      │
Materialized View
      │
Redis
      │
API
      │
Frontend
```

Một con số nhỏ.
Nhưng đi qua mười hệ thống.
- Nếu ở giữa Kafka bị chậm.
- Redis hết RAM.
- ClickHouse replication delay.
-Consumer chết.

Thì cái số “123 lượt xem” cũng biến mất.
Không phải vì thuật toán khó. Mà vì hệ thống đã quá nhiều tầng.

## Độ phức tạp giống như nợ lãi kép

Nghe thì có vẻ mỗi module chỉ thêm một chút.
Nhưng độ phức tạp không tăng tuyến tính.
Nó tăng gần giống số lượng mối quan hệ.

Giả sử có:
-   5 service

Mỗi service đều gọi nhau.

Số kết nối cần quản lý có thể lên tới:

\[
\frac{N(N-1)}{2}
\]

Khi đó:
-   5 service → 10 kết nối
-   10 service → 45 kết nối
-   20 service → 190 kết nối
-   50 service → 1225 kết nối

Điều làm đội vận hành mất ngủ không phải là số service.
Mà là số lượng quan hệ giữa chúng.

Mỗi quan hệ đều có:
-   timeout
-   retry
-   circuit breaker
-   authentication
-   version
-   logging
-   monitoring
-   permission

Và tất cả đều có thể hỏng.

## KISS không có nghĩa là viết ít code

Đây là chỗ nhiều người hiểu nhầm nhất.

KISS không nói:
> Viết càng ít càng tốt.

Nó nói:
> Đừng làm mọi thứ phức tạp hơn mức cần thiết.

Ví dụ.

Có người viết:
```python
if user.age >= 18:
    return True
else:
    return False
```

Trong khi chỉ cần:
```python
return user.age >= 18
```

Hay:
```python
if status == 1:
    process()

```

- Đơn giản.
- Dễ đọc.
- Dễ hiểu.

Không cần tạo thêm năm lớp abstraction chỉ để gọi một hàm.

## Đơn giản không phải là sơ sài

Đây là điểm khác biệt rất lớn.
Một cây cầu đơn giản không có nghĩa là cây cầu yếu.
Một chiếc máy bay đơn giản không có nghĩa là nó ít an toàn.

Ngược lại.
Trong ngành hàng không.
Người ta loại bỏ mọi thứ không cần thiết.
Vì mỗi một bộ phận thêm vào đều có xác suất hỏng.

Phần mềm cũng vậy.
- Mỗi class mới.
- Mỗi service mới.
- Mỗi dependency mới.
- Mỗi framework mới.

Đều là một thứ cần cập nhật.
- Một thứ có thể có CVE.
- Một thứ có thể hết người maintain.
- Một thứ có thể gây lỗi sau vài năm.

## Vì sao kỹ sư nhiều kinh nghiệm thường thích “xóa code”?
Có một câu nói khá nổi tiếng:

> “Code tốt nhất là code không tồn tại.”

Nghe hơi cực đoan.
Nhưng thử nghĩ.

Một đoạn code:
-   không có bug
-   không cần test
-   không cần review
-   không cần maintain
-   không cần migrate
-   không cần update

…chính là đoạn code đã được xóa.

Rất nhiều lần tối ưu hệ thống, kết quả cuối cùng không phải là viết thêm.

Mà là:
-   bỏ một lớp cache không cần thiết
-   bỏ một service trung gian
-   bỏ một cron job
-   bỏ vài nghìn dòng code cũ
-   gộp hai API thành một

Hiệu năng tăng.
Bug giảm.
Đội vận hành nhẹ đầu hơn.

## KISS trong thời đại AI

Đây là điều mình thấy khá thú vị vài năm gần đây.
AI khiến việc sinh code trở nên cực kỳ dễ.

Bạn chỉ cần gõ:
> “Viết giúp tôi hệ thống chatbot.”

Mười giây sau.
- Bạn có vài nghìn dòng code.
- Có Redis.
- Có Kafka.
- Có Docker.
- Có Kubernetes.
- Có CQRS.
- Có Event Sourcing.
- Có đủ mọi thứ.

Vấn đề là…
Bạn có thật sự cần chúng không?
AI rất giỏi viết code.
Nhưng AI không chịu trách nhiệm vận hành hệ thống của bạn lúc 2 giờ sáng.
Người trực production mới là người chịu.

Đó là lý do kỹ năng quan trọng hơn bao giờ hết không phải là:
> “Làm sao viết thêm?”

Mà là:
> “Làm sao bỏ bớt?”

## Một bài học mình rất thích

Có lần mình đọc được một câu nói đại ý như thế này:
> “Mọi kẻ ngốc đều có thể làm cho một hệ thống phức tạp hơn. Thiên tài là người làm cho nó đơn giản đi.”

Nghe có vẻ hơi ngạo mạn.
Nhưng nghĩ kỹ lại khá đúng.
Làm một kiến trúc nhiều tầng không khó.
Ghép thêm framework không khó.
Copy một repository trên GitHub cũng không khó.
Điều khó là sau ba năm, năm năm, thậm chí mười năm…

Một kỹ sư mới vào công ty vẫn có thể đọc hiểu hệ thống chỉ sau vài ngày.
Đó mới là giá trị của sự đơn giản.

----------
## Tổng kết

KISS không phải là lời khuyên để viết ít code.
Cũng không phải lời khuyên chống lại công nghệ mới.
Nó chỉ nhắc chúng ta một điều rất đơn giản:

**Mỗi dòng code mới đều là một lời hứa rằng bạn sẽ phải bảo trì nó trong tương lai.**
Trước khi thêm một framework, một service hay một lớp abstraction mới, hãy tự hỏi:

-   Có thật sự cần không?
-   Có cách nào đơn giản hơn không?
-   Nếu một kỹ sư mới đọc đoạn code này sau hai năm, họ có hiểu ngay không?
-   Nếu bỏ nó đi, hệ thống còn hoạt động không?

Đôi khi, tiến bộ không nằm ở việc xây thêm một tầng kiến trúc.
Mà nằm ở việc đủ can đảm để xóa đi một tầng không còn cần thiết.
Đó cũng chính là tinh thần của KISS.
Không phải vì lập trình viên lười.

Mà vì sự đơn giản là thứ khó đạt được nhất sau khi đã hiểu đủ nhiều về sự phức tạp.
Nhìn chung, nguyên tắc KISS có thể được áp dụng bất cứ khi nào bạn muốn **tối ưu hóa sự rõ ràng, hiệu quả và trải nghiệm** trong bất kỳ hệ thống, quy trình hoặc giao tiếp nào. Việc giữ cho mọi thứ đơn giản thường dẫn đến kết quả tốt hơn và dễ dàng quản lý hơn.

---
### Trích dẫn
1. https://www.google.com/search?q=KISS_(Keep+It+Simple%2C+Stupid)+l%C3%A0+g%C3%AC&oq=KISS_(Keep+It+Simple%2C+Stupid)+l%C3%A0+g%C3%AC&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIICAEQABgWGB4yCggCEAAYgAQYogQyBwgDEAAY7wUyCggEEAAYgAQYogQyCggFEAAYgAQYogQyBwgGEAAY7wXSAQgyNzMyajBqN6gCALACAA&sourceid=chrome&source=chrome.ob&ie=UTF-8&safe=active&ssui=on
2. https://ocd.vn/nguyen-tac-kiss-keep-it-simple-stupid-va-ung-dung/
3. [https://en.wikipedia.org/wiki/KISS_principle](https://en.wikipedia.org/wiki/KISS_principle
4. [https://en.wikipedia.org/wiki/Occam%27s_razor](https://en.wikipedia.org/wiki/Occam%27s_razor
5. [https://martinfowler.com/](https://martinfowler.com/)
6. [https://grugbrain.dev/](https://grugbrain.dev/)
7. The Pragmatic Programmer – Andrew Hunt & David Thomas
8. Clean Code – Robert C. Martin
9. https://viblo.asia/p/nguyen-ly-kiss-trong-lap-trinh-gAm5yRzkKdb
