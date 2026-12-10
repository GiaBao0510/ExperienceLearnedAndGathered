# Nguyên tắc KISS – Keep It Simple, Stupid và ứng dụng

_Hệ thống phần mềm hiếm khi thất bại vì thiếu tính năng; chúng thường thất bại vì trở nên quá phức tạp để hiểu, vận hành và thay đổi. Bài viết này trình bày nguyên tắc KISS (Keep It Simple, Stupid): nguồn gốc, ý nghĩa thực sự, cách áp dụng trong lập trình và thiết kế hệ thống, cùng những hiểu nhầm phổ biến._

![](https://ocd.vn/wp-content/uploads/2025/04/Nguyen-tac-KISS-880x480.jpg)

## Đặt vấn đề

Hãy thử hỏi một lập trình viên mới vào nghề:

> "Nếu có thêm một tuần để làm tính năng này, em sẽ làm gì?"

Câu trả lời thường là thêm một thứ gì đó:

- Thêm cache.
- Thêm message queue.
- Thêm AI.
- Tách thành microservice.
- Thêm dashboard.
- Áp dụng thêm vài design pattern cho "chuẩn".

Đặt cùng câu hỏi cho một kỹ sư đã vận hành hệ thống production nhiều năm, câu trả lời thường rất khác:

> "Anh sẽ cố xóa bớt vài thứ."

Người mới nghĩ đến việc **thêm**. Người nhiều kinh nghiệm nghĩ đến việc **bớt**. Đó chính là tinh thần của một nguyên tắc đã tồn tại hơn sáu thập kỷ.

## Nguyên tắc KISS – Keep It Simple, Stupid là gì?

### Nguồn gốc

Cụm từ KISS thường được gắn với **Kelly Johnson**, kỹ sư trưởng của bộ phận Skunk Works thuộc Lockheed, vào khoảng năm 1960. Yêu cầu ông đặt ra cho đội thiết kế máy bay là: thiết bị phải đủ đơn giản để một thợ máy bình thường, với bộ dụng cụ cơ bản, có thể sửa chữa ngay tại thực địa trong điều kiện chiến đấu.

Chữ "Stupid" trong cụm từ ban đầu không nhằm xúc phạm người thiết kế. Phiên bản gốc được cho là không có dấu phẩy ("Keep it simple stupid"), với hàm ý "giữ cho nó đơn giản đến mức ngốc nghếch" – tức đơn giản đến mức ai cũng sửa được. Về sau xuất hiện nhiều biến thể nhẹ nhàng hơn như "Keep It Short and Simple" hay "Keep It Simple and Straightforward".

### Định nghĩa

> "Everything should be made as simple as possible, but not simpler."
> (Mọi thứ nên được làm đơn giản nhất có thể, nhưng không đơn giản hơn mức đó.)

Câu nói này thường được gán cho Albert Einstein. Trên thực tế, đây là cách diễn đạt rút gọn từ một ý trong bài giảng năm 1933 của ông về mục tiêu của lý thuyết khoa học: giảm các yếu tố cơ bản xuống tối thiểu **mà không đánh mất khả năng mô tả đầy đủ** thực tế.

Áp dụng vào lập trình, câu nói trên có hai vế đều quan trọng:

- **"Đơn giản nhất có thể"**: loại bỏ mọi thứ không phục vụ bài toán.
- **"Nhưng không đơn giản hơn"**: không được bỏ qua những phần phức tạp vốn thuộc về bản chất của bài toán.

Để phân biệt hai vế này, cần nắm hai khái niệm do Fred Brooks đưa ra trong bài luận _No Silver Bullet_ (1986):

| Loại độ phức tạp | Ý nghĩa | Ví dụ | Cách xử lý |
|---|---|---|---|
| **Essential complexity** (độ phức tạp bản chất) | Vốn có trong bài toán, không thể loại bỏ | Quy tắc tính thuế, xử lý giao dịch đồng thời, đảm bảo không trừ tiền hai lần | Chấp nhận, tổ chức cho rõ ràng |
| **Accidental complexity** (độ phức tạp ngẫu nhiên) | Do chính cách giải quyết của chúng ta sinh ra | Thêm service trung gian không cần thiết, abstraction thừa, framework cồng kềnh cho bài toán nhỏ | Loại bỏ |

KISS chủ yếu nhắm vào **accidental complexity**. Cố gắng "đơn giản hóa" essential complexity (ví dụ bỏ qua xử lý lỗi, bỏ qua kiểm tra dữ liệu đầu vào) không phải là KISS, mà là làm sai bài toán.

Tóm lại, nguyên tắc KISS khuyến khích:

- **Giữ mọi thứ đơn giản:** không làm cho giải pháp phức tạp hơn mức bài toán đòi hỏi.
- **Ưu tiên sự rõ ràng:** mã nguồn, thiết kế và hệ thống phải dễ hiểu, dễ sử dụng, dễ vận hành.
- **Loại bỏ yếu tố không cần thiết:** chỉ giữ lại những gì thực sự phục vụ mục tiêu.

Có thể phát biểu ngắn gọn:

> Nếu có hai cách giải quyết cùng một vấn đề và cả hai đều đáp ứng đầy đủ yêu cầu, hãy chọn cách đơn giản hơn.

Nghe thì hiển nhiên, nhưng làm được mới khó.

## Áp dụng KISS thì được lợi ích gì?

- **Dễ đọc, dễ hiểu:** thành viên mới trong nhóm nắm được mã nguồn nhanh hơn; code review hiệu quả hơn.
- **Ít lỗi hơn và tìm lỗi nhanh hơn:** ít nhánh logic, ít thành phần đồng nghĩa với ít chỗ có thể hỏng.
- **Dễ bảo trì và thay đổi:** khi yêu cầu mới xuất hiện, mã nguồn đơn giản dễ sửa và mở rộng hơn mã nguồn đã bị "thiết kế trước" cho những tình huống không bao giờ xảy ra.
- **Dễ kiểm thử:** hàm nhỏ, ít phụ thuộc thì dễ viết unit test.
- **Vận hành nhẹ hơn:** ít thành phần hạ tầng đồng nghĩa với ít thứ phải giám sát, cập nhật, vá lỗi bảo mật.
- **Phù hợp làm việc nhóm quy mô lớn:** mã nguồn mà ai cũng hiểu sẽ không phụ thuộc vào một vài cá nhân.

## Áp dụng KISS như thế nào?

Các bước dưới đây không khó hiểu, nhưng đòi hỏi kỷ luật để duy trì lâu dài.

1. **Khiêm tốn với chính mình.** Đừng viết code để chứng tỏ sự thông minh. Code "khéo léo" thường là code khó đọc. Hãy viết sao cho một đồng nghiệp bình thường, đọc vào lúc mệt mỏi, vẫn hiểu được.
2. **Hiểu bài toán trước khi viết code.** Dành thời gian phân tích yêu cầu, xác định đâu là phần cốt lõi. Viết code trong khi vẫn chưa rõ bài toán thường dẫn đến giải pháp chắp vá, nhiều nhánh xử lý thừa.
3. **Chia nhỏ công việc.** Chia tác vụ lớn thành các tác vụ nhỏ có thể hoàn thành trong khoảng nửa ngày đến một ngày làm việc; chia bài toán lớn thành các bài toán con mà mỗi bài chỉ cần vài thành phần để giải quyết.
4. **Giữ hàm nhỏ và chỉ làm một việc.** Một hàm nên có một trách nhiệm rõ ràng. Khi hàm có quá nhiều câu lệnh điều kiện lồng nhau hoặc phải cuộn màn hình mới đọc hết, đó là dấu hiệu nên tách. Con số 30–40 dòng thường được dùng làm mốc tham khảo, không phải quy tắc cứng.
5. **Giữ lớp/module nhỏ và tập trung**, theo cùng tinh thần với hàm.
6. **Chỉ xây dựng những gì đang cần.** Không thêm tham số, cấu hình hay lớp trừu tượng cho những yêu cầu "có thể sẽ có" trong tương lai (xem thêm nguyên tắc YAGNI ở phần Đề xuất mở rộng).
7. **Refactor liên tục.** Mỗi lần quay lại một đoạn code, hãy để nó tốt hơn và đơn giản hơn lúc trước.
8. **Không ngại viết lại.** Nếu việc cải tiến một giải pháp cũ tốn công hơn việc xây dựng lại với hiểu biết hiện tại, hãy cân nhắc viết lại – với điều kiện có đủ test để đảm bảo hành vi không thay đổi.

Một lưu ý thực tế: trong môi trường làm dự án ngắn hạn liên tục (ví dụ một số dự án outsource), lập trình viên dễ rơi vào thói quen "viết xong, bàn giao là xong" mà không có thời gian nhìn lại. Nếu môi trường làm việc không tạo điều kiện, hãy tự xây dựng dự án cá nhân để luyện tập việc thiết kế, refactor và đơn giản hóa – đây là kỹ năng chỉ hình thành qua thực hành.

## Phần mềm không chết vì thiếu tính năng

Một nghịch lý thường gặp: dự án mới khởi tạo chỉ có vài nghìn dòng code. Ai cũng hiểu. Deploy nhanh. Ít lỗi.

Rồi yêu cầu mới xuất hiện, và hệ thống lần lượt được bổ sung:

- Thêm vài API.
- Thêm authentication.
- Thêm Redis làm cache.
- Thêm Kafka làm message broker.
- Thêm scheduler cho các tác vụ định kỳ.
- Thêm Elasticsearch cho tìm kiếm.
- Thêm workflow engine.
- Thêm AI Agent.

Mỗi quyết định riêng lẻ đều có lý do hợp lý. Không ai sai. Nhưng sau ba năm, không còn ai hiểu toàn bộ hệ thống.

Điều đáng lo không phải là số dòng code, mà là **số lượng mối liên kết** giữa các thành phần.

## Một tính năng nhỏ có thể kéo theo cả dây chuyền

Giả sử yêu cầu rất đơn giản:

> "Hiển thị số lượt xem sản phẩm."

Nếu hệ thống đã quá phức tạp, luồng dữ liệu cho con số này có thể trở thành:

```text
Frontend
   │
API Gateway
   │
Product Service ──► Kafka (sự kiện "đã xem")
                       │
                    Consumer
                       │
                   ClickHouse
                       │
               Materialized View
                       │
                     Redis
                       │
                Product Service
                       │
                    Frontend
```

Một con số nhỏ nhưng đi qua gần mười thành phần. Chỉ cần một mắt xích gặp sự cố:

- Kafka bị chậm hoặc consumer lag tăng cao.
- Redis hết bộ nhớ.
- ClickHouse bị trễ replication.
- Consumer bị dừng.

thì con số "123 lượt xem" sai lệch hoặc biến mất. Vấn đề không nằm ở thuật toán, mà ở số tầng mà dữ liệu phải đi qua.

So sánh với giải pháp đơn giản nhất đáp ứng được yêu cầu ở quy mô vừa phải:

```sql
-- Thêm một cột vào bảng sản phẩm
ALTER TABLE products ADD COLUMN view_count BIGINT NOT NULL DEFAULT 0;

-- Tăng bộ đếm mỗi lượt xem (thao tác nguyên tử)
UPDATE products SET view_count = view_count + 1 WHERE id = $1;
```

Khi lưu lượng tăng đến mức thao tác ghi này gây tranh chấp khóa (lock contention) trên các sản phẩm nổi bật, bước tiến hóa tiếp theo hợp lý là đếm tạm trong Redis (`INCR`) và định kỳ ghi dồn về cơ sở dữ liệu. Kiến trúc phân tích sự kiện đầy đủ chỉ thực sự cần thiết khi có yêu cầu phân tích phức tạp (theo thời gian, theo nhóm người dùng, chống gian lận lượt xem...).

## Độ phức tạp tích lũy như một khoản nợ

Mỗi thành phần thêm vào có vẻ chỉ tăng một chút độ phức tạp. Nhưng độ phức tạp của hệ thống không tăng tuyến tính theo số thành phần, mà phụ thuộc vào **số lượng mối quan hệ** giữa chúng.

Trong trường hợp xấu nhất – mỗi service đều giao tiếp với mọi service khác (full mesh) – số kết nối cần quản lý là:

$$
\frac{N(N-1)}{2}
$$

| Số service (N) | Số kết nối tối đa |
|---|---|
| 5 | 10 |
| 10 | 45 |
| 20 | 190 |
| 50 | 1.225 |

Đây là mức tăng theo **bậc hai** (O(N²)): số service tăng 10 lần thì số kết nối tiềm năng tăng khoảng 100 lần. Trên thực tế, hiếm hệ thống nào là full mesh hoàn toàn, nhưng công thức này cho thấy vì sao việc kiểm soát phụ thuộc giữa các thành phần quan trọng hơn bản thân số lượng thành phần.

Mỗi mối quan hệ đều kéo theo các vấn đề cần xử lý:

- timeout và retry
- circuit breaker
- authentication và authorization
- versioning của API/contract
- logging, tracing và monitoring

Và mỗi thứ trong số đó đều có thể hỏng.

## KISS không có nghĩa là viết ít code

Đây là hiểu nhầm phổ biến nhất. KISS không nói "viết càng ít càng tốt", mà nói "đừng làm mọi thứ phức tạp hơn mức cần thiết". Thước đo là **mức độ dễ hiểu**, không phải số dòng.

Ví dụ 1 – rút gọn giúp code rõ hơn:

```python
# Dài dòng không cần thiết
if user.age >= 18:
    return True
else:
    return False

# Đơn giản hơn, ý nghĩa giữ nguyên
return user.age >= 18
```

Ví dụ 2 – đặt tên rõ ràng thay vì dùng "con số ma thuật" (magic number):

```python
# Khó hiểu: 1 nghĩa là gì?
if status == 1:
    process()

# Rõ ràng: đọc là hiểu
if order.status == OrderStatus.PAID:
    process_shipment(order)
```

Ví dụ 3 – code ngắn hơn nhưng **kém** KISS hơn:

```python
# Ngắn, nhưng người đọc phải dừng lại giải mã
result = [x for x in (y * 2 for y in data if y % 2) if x > 10] or None

# Dài hơn vài dòng, nhưng đọc là hiểu
odd_numbers = [y for y in data if y % 2 == 1]
doubled = [y * 2 for y in odd_numbers]
result = [x for x in doubled if x > 10]
if not result:
    result = None
```

Cũng không nên tạo thêm nhiều lớp abstraction (interface, factory, adapter...) chỉ để gọi một hàm duy nhất, khi chưa có nhu cầu thay thế hay mở rộng thực sự.

## Đơn giản không phải là sơ sài

Một thiết kế đơn giản không có nghĩa là thiết kế yếu hoặc thiếu sót.

Ngành hàng không là ví dụ điển hình về sự cân bằng này. Một mặt, các kỹ sư loại bỏ mọi bộ phận không cần thiết, vì mỗi bộ phận thêm vào đều mang theo xác suất hỏng hóc và chi phí bảo trì. Mặt khác, với những chức năng sống còn, họ chủ động **thêm dự phòng** (redundancy) – ví dụ nhiều hệ thống thủy lực độc lập – vì đó là độ phức tạp bản chất của yêu cầu an toàn. Đơn giản ở đây nghĩa là: không có gì thừa, nhưng cũng không thiếu thứ gì cần thiết.

Phần mềm cũng vậy. Mỗi class mới, service mới, dependency mới, framework mới đều là một thứ cần:

- cập nhật phiên bản theo thời gian;
- theo dõi lỗ hổng bảo mật (CVE);
- đề phòng rủi ro dự án bị ngừng duy trì;
- kiểm tra tương thích mỗi khi nâng cấp các thành phần khác.

Ngược lại, những thứ sau **không** nên bị cắt bỏ nhân danh KISS: xử lý lỗi, kiểm tra dữ liệu đầu vào, logging cần thiết cho vận hành, kiểm thử, và các cơ chế bảo mật. Bỏ chúng đi không làm hệ thống đơn giản hơn, mà chỉ chuyển độ phức tạp sang thời điểm sự cố xảy ra.

## Vì sao kỹ sư nhiều kinh nghiệm thường thích "xóa code"?

Có một câu nói được lưu truyền rộng rãi trong giới lập trình (phổ biến qua bài viết của Jeff Atwood):

> "The best code is no code at all." (Code tốt nhất là code không tồn tại.)

Nghe có vẻ cực đoan, nhưng thử nghĩ: một đoạn code không có bug, không cần test, không cần review, không cần bảo trì, không cần migrate, không cần cập nhật – đó chính là đoạn code đã bị xóa.

Rất nhiều lần tối ưu hệ thống, kết quả không phải là viết thêm mà là:

- bỏ một lớp cache không còn mang lại lợi ích;
- bỏ một service trung gian chỉ chuyển tiếp dữ liệu;
- bỏ một cron job không ai còn dùng kết quả;
- xóa vài nghìn dòng code chết (dead code);
- gộp hai API gần như trùng chức năng thành một.

Kết quả: hiệu năng tăng, lỗi giảm, đội vận hành nhẹ gánh hơn.

Lưu ý: xóa code chỉ an toàn khi bạn biết chắc nó không còn được sử dụng – dựa trên số liệu giám sát, công cụ phân tích mã nguồn và bộ test đầy đủ, không phải dựa trên cảm giác.

## KISS trong thời đại AI

AI khiến việc sinh code trở nên rất dễ. Chỉ cần yêu cầu:

> "Viết giúp tôi hệ thống chatbot."

Vài giây sau, bạn có thể nhận được hàng nghìn dòng code kèm Redis, Kafka, Docker, Kubernetes, CQRS, Event Sourcing...

Câu hỏi là: bạn có thật sự cần chúng không?

AI viết code rất nhanh, nhưng AI không chịu trách nhiệm vận hành hệ thống của bạn lúc 2 giờ sáng. Người trực production mới là người chịu. Hơn nữa, code do AI sinh ra vẫn là code bạn phải đọc hiểu, review, kiểm thử và bảo trì – chi phí sinh code giảm, nhưng chi phí sở hữu code thì không.

Vì vậy, kỹ năng ngày càng quan trọng không phải là "làm sao viết thêm", mà là "làm sao bỏ bớt": biết đặt yêu cầu rõ ràng và giới hạn phạm vi cho AI, và biết từ chối những phần không cần thiết trong kết quả nó đưa ra.

## Một bài học đáng nhớ

Nhà kinh tế học E. F. Schumacher từng viết một ý như sau:

> "Bất kỳ kẻ ngốc thông minh nào cũng có thể làm cho mọi thứ lớn hơn, phức tạp hơn. Cần một chút thiên tài – và rất nhiều can đảm – để đi theo hướng ngược lại."

Xây dựng một kiến trúc nhiều tầng không khó. Ghép thêm framework không khó. Sao chép một repository mẫu trên GitHub cũng không khó.

Điều khó là sau ba năm, năm năm, thậm chí mười năm, một kỹ sư mới vào công ty vẫn có thể đọc hiểu hệ thống chỉ sau vài ngày. Đó mới là giá trị thực sự của sự đơn giản.

---

## Tổng kết

KISS không phải lời khuyên viết ít code, cũng không phải lời khuyên chống lại công nghệ mới. Nó nhắc chúng ta một điều:

**Mỗi dòng code, mỗi thành phần mới đều là một cam kết rằng bạn sẽ phải bảo trì nó trong tương lai.**

Trước khi thêm một framework, một service hay một lớp abstraction mới, hãy tự hỏi:

- Nó giải quyết vấn đề nào đang thực sự tồn tại (có số liệu hoặc yêu cầu cụ thể), hay vấn đề "có thể sẽ xảy ra"?
- Có cách nào đơn giản hơn đáp ứng được yêu cầu hiện tại không?
- Nếu một kỹ sư mới đọc phần này sau hai năm, họ có hiểu ngay không?
- Nếu bỏ nó đi, hệ thống còn đáp ứng yêu cầu không?
- Độ phức tạp mình đang thêm vào là bản chất của bài toán, hay do cách giải quyết của mình sinh ra?

Đôi khi, tiến bộ không nằm ở việc xây thêm một tầng kiến trúc, mà ở việc đủ can đảm để xóa đi một tầng không còn cần thiết.

Sự đơn giản không đến từ sự lười biếng hay thiếu hiểu biết. Ngược lại, đó là thứ khó đạt được nhất, và chỉ đạt được sau khi đã hiểu đủ sâu về sự phức tạp. Nguyên tắc này áp dụng được cho mọi hệ thống, quy trình hay hình thức giao tiếp khi mục tiêu là sự rõ ràng, hiệu quả và dễ quản lý.

---

## Mở rộng

### 1. Phân biệt "Simple" và "Easy"

Trong bài nói _Simple Made Easy_ (2011), Rich Hickey phân biệt:

- **Simple (đơn giản):** ít thành phần đan xen, ít phụ thuộc lẫn nhau. Đây là thuộc tính khách quan của hệ thống.
- **Easy (dễ):** quen thuộc, gần tầm tay. Đây là thuộc tính chủ quan, phụ thuộc người dùng.

Một framework "dễ" dùng (chỉ cần vài dòng cấu hình) có thể khiến hệ thống kém "đơn giản" vì kéo theo nhiều phụ thuộc ẩn. KISS hướng tới **simple**, không nhất thiết là **easy**.

### 2. Các nguyên tắc liên quan

| Nguyên tắc | Nội dung | Quan hệ với KISS |
|---|---|---|
| **YAGNI** (You Aren't Gonna Need It) | Không xây dựng tính năng trước khi thực sự cần | Công cụ cụ thể nhất để thực hiện KISS trong lập trình hằng ngày |
| **DRY** (Don't Repeat Yourself) | Tránh lặp lại tri thức/logic | Có thể xung đột với KISS: trừu tượng hóa quá sớm để tránh lặp thường tạo ra abstraction sai. Nhiều kỹ sư chấp nhận lặp lại 2–3 lần trước khi trừu tượng hóa ("Rule of Three") |
| **Gall's Law** | Hệ thống phức tạp hoạt động được luôn tiến hóa từ một hệ thống đơn giản hoạt động được | Củng cố chiến lược "bắt đầu đơn giản, tiến hóa dần" |
| **Occam's Razor** | Khi có nhiều giả thuyết, ưu tiên giả thuyết cần ít giả định nhất | Nền tảng triết học của KISS; hữu ích cả khi debug |

### 3. KISS trong kiến trúc hệ thống: "Monolith First"

Martin Fowler đề xuất chiến lược **Monolith First**: bắt đầu bằng một ứng dụng nguyên khối có cấu trúc module rõ ràng (modular monolith), chỉ tách thành microservices khi ranh giới nghiệp vụ đã ổn định và có nhu cầu thực tế về mở rộng độc lập hoặc tổ chức nhóm. Đây là ứng dụng trực tiếp của KISS ở cấp kiến trúc, và là câu trả lời thực tế cho ví dụ ở mục "Phần mềm không chết vì thiếu tính năng".

### 4. KISS trong ngôn ngữ Go

Với lập trình viên backend sử dụng Go, ngôn ngữ này là ví dụ điển hình của triết lý KISS ở cấp thiết kế ngôn ngữ: số lượng từ khóa ít, không có kế thừa lớp, xử lý lỗi tường minh (explicit error handling), và văn hóa ưu tiên thư viện chuẩn trước framework. Các tài liệu như _Go Proverbs_ của Rob Pike (ví dụ: "Clear is better than clever", "A little copying is better than a little dependency") là nguồn tham khảo tốt để luyện tư duy đơn giản trong code thực tế.

### 5. Đo lường độ phức tạp thay vì cảm tính

Để KISS không chỉ là khẩu hiệu, có thể dùng các chỉ số định lượng:

- **Cyclomatic complexity** (độ phức tạp chu trình) của hàm – ví dụ dùng `gocyclo` cho Go, `radon` cho Python, hoặc tích hợp trong SonarQube.
- **Số lượng dependency trực tiếp và gián tiếp** của dự án.
- **Số lượng hop** (bước nhảy mạng) mà một request phải đi qua.
- **Thời gian onboarding** của thành viên mới – chỉ số gián tiếp nhưng phản ánh trung thực độ phức tạp của hệ thống.

---

### Tài liệu tham khảo

1. OCD – Nguyên tắc KISS – Keep It Simple, Stupid và ứng dụng: https://ocd.vn/nguyen-tac-kiss-keep-it-simple-stupid-va-ung-dung/
2. Viblo – Nguyên lý KISS trong lập trình: https://viblo.asia/p/nguyen-ly-kiss-trong-lap-trinh-gAm5yRzkKdb
3. Wikipedia – KISS principle: https://en.wikipedia.org/wiki/KISS_principle
4. Wikipedia – Occam's razor: https://en.wikipedia.org/wiki/Occam%27s_razor
5. Martin Fowler: https://martinfowler.com/ (tham khảo bài "MonolithFirst")
6. The Grug Brained Developer: https://grugbrain.dev/
7. Fred Brooks – _No Silver Bullet: Essence and Accident in Software Engineering_ (1986)
8. Rich Hickey – _Simple Made Easy_ (Strange Loop, 2011)
9. Rob Pike – Go Proverbs: https://go-proverbs.github.io/
10. Andrew Hunt & David Thomas – _The Pragmatic Programmer_
11. Robert C. Martin – _Clean Code_
