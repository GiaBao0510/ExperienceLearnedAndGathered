# Nguyên tắc DRY trong lập trình và công việc

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT4-CJ8-BO7UtIDaVDmC0VKlPbHesOtVsJOQMNfw9RWIssjTx9sh2rZJY8&s=10)


## Nguyên tắc DRY là gì theo phát biểu gốc

DRY viết tắt của Don't Repeat Yourself, xuất hiện trong cuốn *The Pragmatic Programmer* của Andy Hunt và Dave Thomas, xuất bản năm 1999. Phát biểu gốc của hai tác giả là: "Mỗi mẩu tri thức phải có một biểu diễn duy nhất, rõ ràng và có thẩm quyền trong hệ thống" (bản gốc tiếng Anh: "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system"). Đọc kỹ sẽ thấy câu này không nhắc tới ký tự, dòng lệnh hay thao tác sao chép, mà nhắc tới **tri thức** và **tính thẩm quyền** của nơi lưu giữ nó.

Tri thức ở đây có thể là một quy tắc nghiệp vụ, một công thức tính hay một cấu hình. Khi cùng một quy tắc tồn tại ở ba nơi, người sửa phải nhớ cả ba, và rất dễ bỏ sót một nơi nên hệ thống trở nên không nhất quán. Chi phí thật nằm ở khâu bảo trì, không nằm ở số dòng mã bạn gõ.

## DRY trong lập trình

DRY (Don't Repeat Yourself) là một nguyên tắc thiết kế phần mềm (software design principle) nhằm giảm thiểu sự trùng lặp **tri thức** trong mã nguồn.

Theo nguyên tắc này, mỗi đoạn logic, mỗi quy tắc nghiệp vụ (business rule) chỉ nên có một biểu diễn duy nhất trong toàn bộ hệ thống.

**Mục tiêu chính của DRY là:**
- Tránh việc lặp lại cùng một đoạn code hoặc cùng một logic ở nhiều nơi.
- Khi cần thay đổi, chỉ cần chỉnh sửa ở một chỗ, tránh lỗi không nhất quán (inconsistency).
- Giữ cho hệ thống dễ bảo trì, dễ mở rộng và giảm sai sót do copy-paste code.

**Ví dụ vi phạm DRY:**

```csharp
double CalculateAreaOfCircle(double radius) {
    return 3.14159 * radius * radius;
}

double CalculateCylinderVolume(double radius, double height) {
    return 3.14159 * radius * radius * height;
}
```

**Và tuân thủ DRY:**

```csharp
const double PI = 3.14159;

double CalculateAreaOfCircle(double radius) {
    return PI * radius * radius;
}

double CalculateCylinderVolume(double radius, double height) {
    return CalculateAreaOfCircle(radius) * height;
}
```

Ở ví dụ trên, giá trị của **PI** và logic tính diện tích được tái sử dụng, giúp giảm lỗi tiềm ẩn nếu cần thay đổi công thức trong tương lai.

**Tri thức không chỉ là mã nguồn.** DRY áp dụng cho mọi thứ mà một thay đổi phải được thực hiện đồng bộ nhiều nơi, ví dụ:
- Cùng một quy tắc kiểm tra dữ liệu (validation) được viết riêng ở frontend và backend.
- Hằng số hoặc giá trị cấu hình (URL, giới hạn, tên khóa) chép ở nhiều tệp.
- Tài liệu API viết tay song song với mã nguồn, dễ lệch nhau khi mã đổi.


## DRY nói về tri thức, không phải về các đoạn mã trông giống nhau

Đây là chỗ nguyên tắc DRY hay bị hiểu chệch. Hai hàm có thể giống nhau tới từng dòng nhưng phục vụ hai nghiệp vụ độc lập, chẳng hạn cách tính phụ cấp đi lại và cách tính phí giao hàng tình cờ cùng nhân với một hệ số. Gộp chúng thành một hàm dùng chung nghĩa là bạn tuyên bố hai nghiệp vụ ấy phải thay đổi cùng nhau mãi mãi. Đến ngày phòng nhân sự đổi cách tính phụ cấp, người sửa phải thêm tham số điều kiện rồi thêm nhánh rẽ, và hàm chung ấy dần thành nơi không ai dám đụng vào.

Trùng lặp ngẫu nhiên (accidental duplication) là thuật ngữ chỉ đúng tình huống này. Cách phân biệt thực dụng là tự hỏi: khi có yêu cầu mới, hai chỗ này có buộc phải đổi cùng lúc không. Nếu có thì chúng chia sẻ tri thức và nên gộp, nếu không thì chỉ tình cờ giống nhau. Tư duy này thuộc nhóm kỹ năng thiết kế của lập trình viên; xem thêm bài [kỹ năng cần có của lập trình viên](https://www.careerlink.vn/cam-nang-viec-lam/goc-ky-nang/ky-nang-can-co-cua-lap-trinh-vien).

## Khi DRY bị đẩy quá đà

Áp dụng DRY một cách máy móc dẫn tới trừu tượng hóa quá sớm (premature abstraction), tức tạo lớp dùng chung khi chưa đủ dữ kiện để biết cái chung thật sự là gì. Lập trình viên Sandi Metz viết trong bài *The Wrong Abstraction* (2016) rằng lặp lại rẻ hơn nhiều so với một trừu tượng hóa sai ("duplication is far cheaper than the wrong abstraction"). Vài khái niệm dưới đây được dùng như đối trọng với DRY.

**Ví dụ:**

Một developer muốn tránh lặp lại logic xử lý dữ liệu cho nhiều loại API khác nhau, nên tạo ra một class "đa năng" với hàng loạt tham số và generic method để xử lý "mọi trường hợp". Kết quả là mã nguồn trở nên khó đọc, khó debug, và bất kỳ thay đổi nhỏ nào cũng dễ làm hỏng toàn bộ hệ thống. Đây là hệ quả của việc áp dụng DRY quá đà, dẫn tới trừu tượng hóa quá mức (over-abstraction).

### Dấu hiệu bạn đang "Too DRY"

- Code chứa các abstraction quá tổng quát, khó hiểu đối với người mới.
- Một thay đổi nhỏ ở module A lại làm hỏng module B vì cả hai "vô tình" dùng chung logic.
- Việc đọc code mất nhiều thời gian hơn là viết lại một đoạn tương tự.
- Bạn phải truyền hàng loạt tham số hoặc type generic chỉ để dùng lại một phần nhỏ của hàm.

| Khái niệm | Nội dung | Vai trò |
| :--- | :--- | :--- |
| Rule of three | Hai lần lặp thì để yên, tới lần thứ ba mới tách ra dùng chung | Cho bạn một điểm dừng cụ thể; do Don Roberts nêu và được Martin Fowler phổ biến trong cuốn *Refactoring* |
| WET | Cách nói ngược lại DRY, thường được hiểu là "Write Everything Twice" (viết mọi thứ hai lần) | Nhắc rằng lần lặp đầu tiên chưa đủ dữ kiện để khái quát |
| AHA | Avoid Hasty Abstractions, tránh trừu tượng hóa vội vàng; thuật ngữ do Cher Scarlett đặt, Kent C. Dodds phổ biến | Ưu tiên khả năng thay đổi hơn là gộp sớm cho gọn |

Điểm chung của ba khái niệm là khuyên bạn chờ thêm dữ kiện. Hai bản sao chưa cho biết sự giống nhau là bản chất hay trùng hợp, còn bản thứ ba thường đủ để nhìn ra quy luật.

> _Lặp lại một đoạn mã là chi phí bạn nhìn thấy được; một trừu tượng hóa sai là chi phí bạn chỉ phát hiện sau vài tháng, khi mọi thay đổi đều phải lách qua nó._

> **Lưu ý khi gộp code**
>
> Trước khi gộp hai đoạn giống nhau, hãy xét xem chúng có cùng lý do thay đổi hay không. Nếu lớp dùng chung phải mang theo nhiều tham số điều kiện, đó là dấu hiệu của trừu tượng hóa sai.

## Khi nào nên và không nên áp dụng DRY

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSgg9vJOO8LZxbFUBqsReSZXVa5MG96TRWz0hJ1GCG0W5-q4BqPjefQJe9r&s=10)

**Nên áp dụng DRY khi:**

- Logic hoặc quy tắc nghiệp vụ lặp lại ở nhiều nơi.
- Bạn cần đảm bảo tính nhất quán khi thay đổi code.
- Các đoạn code chia sẻ cùng một ý nghĩa (semantic meaning).
- Bạn đang phát triển thư viện hoặc module dùng chung.

**Không nên áp dụng DRY khi:**

- Việc "chia sẻ logic" khiến code trở nên khó hiểu hoặc khó mở rộng.
- Các đoạn code trông giống nhau nhưng ngữ cảnh khác nhau (context differs).
- Giữa các tầng của hệ thống (DTO, ViewModel, entity), việc khai báo các trường tương tự ở mỗi tầng đôi khi giúp dễ đọc, tường minh hơn và tránh phụ thuộc chéo giữa các tầng.
- Bạn chưa hiểu rõ nghiệp vụ, vì trừu tượng hóa sớm (premature abstraction) thường gây hại nhiều hơn lợi.


## Áp dụng nguyên tắc DRY vào công việc văn phòng

Ra khỏi phạm vi lập trình, tinh thần một nguồn duy nhất (single source of truth) vẫn giữ nguyên giá trị. Một con số chỉ nên có một nơi lưu có thẩm quyền, còn các báo cáo khác tham chiếu về đó thay vì chép tay sang từng tệp. Chuyện quen thuộc ở nhiều phòng ban là chỉ tiêu doanh thu nằm trong ba bảng tính, mỗi bảng do một người cập nhật, tới cuộc họp thì không ai biết con số nào mới nhất. Vấn đề không nằm ở việc sao chép mà ở chỗ không nơi nào được coi là bản gốc.

- Chốt một tệp hoặc một hệ thống làm nơi lưu gốc cho mỗi loại số liệu quan trọng.
- Dùng biểu mẫu chung cho toàn bộ phận thay vì để mỗi người tự chỉnh một bản riêng.
- Viết quy trình một lần vào tài liệu nội bộ rồi dẫn liên kết, thay vì giải thích lại trong từng email.

Cách kiểm chứng giống hệt bên lập trình: hỏi xem khi một dữ kiện thay đổi, bạn phải sửa ở mấy nơi. Con số càng lớn thì rủi ro sai lệch càng cao.

> **Lời khuyên thực hành**
>
> - Mỗi khi định sao chép, hãy tự hỏi nơi này có phải bản gốc có thẩm quyền hay không.
> - Ghi rõ trong tài liệu nội bộ ai là người giữ bản gốc của từng loại số liệu.

## Câu hỏi thường gặp

**1. Copy-paste code có phải lúc nào cũng vi phạm nguyên tắc DRY không?**

Không hẳn. Nếu hai chỗ sao chép phục vụ hai nghiệp vụ độc lập và không thay đổi cùng nhau, giữ hai bản riêng có thể rẻ hơn gộp chung. Điều nên tránh là chép một quy tắc nghiệp vụ rồi quên mất mình đã chép.

**2. Vậy nên gộp lại ở thời điểm nào là hợp lý?**

Quy tắc số ba là mốc tham khảo thực dụng: tới lần lặp thứ ba, bạn đã có đủ mẫu để nhìn ra phần chung. Quan trọng hơn con số là ba chỗ đó có cùng lý do thay đổi hay không.

**3. Người không làm kỹ thuật có cần biết nguyên tắc DRY không?**

Có ích, vì bản chất là quản lý một nguồn thông tin gốc. Người làm nhân sự, kế toán hay vận hành gặp đúng vấn đề đó dưới dạng bảng tính trùng lặp và biểu mẫu mỗi nơi một kiểu.

Hiểu đúng **nguyên tắc DRY** nghĩa là chuyển câu hỏi từ "hai chỗ này có giống nhau không" sang "hai chỗ này có cùng một tri thức không". Cách đặt câu hỏi ấy giữ cho hệ thống dễ sửa, đồng thời tránh được những lớp dùng chung cồng kềnh sinh ra từ thiện chí gộp sớm. Hãy thử soi lại một dự án bạn đang làm và tìm xem con số nào đang nằm ở nhiều nơi.

_Nội dung trong bài mang tính tham khảo, tổng hợp từ tài liệu kỹ thuật phổ biến; cách áp dụng cụ thể thay đổi theo quy mô hệ thống và bối cảnh từng đội nhóm._

---

## Đề xuất mở rộng

Các mục dưới đây là lựa chọn kỹ thuật và tổ chức, không được áp dụng vào nội dung chính. Mỗi mục nêu đánh đổi để bạn tự quyết định.

### 1. Cách xử lý một tri thức xuất hiện ở nhiều nơi

| Phương án | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- |
| Giữ các bản riêng, chấp nhận lặp lại | Mỗi nơi tự thay đổi độc lập, không có phụ thuộc chéo | Nếu thực sự là cùng một tri thức thì dễ lệch nhau khi sửa; cần ghi chú để người sau biết các bản có liên quan |
| Gộp thành hàm hoặc module dùng chung trong cùng mã nguồn | Một nơi sửa, nhất quán; dễ kiểm thử | Tạo ràng buộc thay đổi giữa các nơi dùng; dễ phình tham số nếu về sau yêu cầu khác nhau |
| Sinh mã (code generation) từ một nguồn duy nhất, ví dụ từ đặc tả API (OpenAPI) hoặc schema | Giữ đúng tinh thần DRY ở mức tri thức, ngay cả khi mã sinh ra ở nhiều ngôn ngữ hoặc nhiều dịch vụ | Phải dựng và bảo trì quy trình sinh mã; mã sinh ra có thể khó đọc hoặc khó tùy biến |
| Tách thư viện dùng chung giữa nhiều dịch vụ | Chia sẻ một bản cài đặt cho nhiều dịch vụ | Làm các dịch vụ phụ thuộc vào cùng một phiên bản, khó triển khai độc lập; trong cộng đồng Go có câu nói quen thuộc rằng chép một chút còn tốt hơn phụ thuộc một chút (a little copying is better than a little dependency) |

### 2. Cách chọn thời điểm gộp

| Phương án | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- |
| Rule of three (gộp ở lần thứ ba) | Dễ nhớ, có mốc cụ thể | Con số mang tính quy ước; ba bản sao giống nhau vẫn có thể là trùng hợp |
| Tiêu chí "cùng lý do thay đổi" | Đúng bản chất của DRY, không phụ thuộc số lần lặp | Cần hiểu nghiệp vụ và dự đoán hướng thay đổi, khó với người mới |
| Phương pháp AHA (chờ đến khi thấy rõ mẫu chung) | Tránh trừu tượng hóa sai, linh hoạt | Có thể để trùng lặp tồn tại lâu nếu không có người rà soát định kỳ |

### 3. Nơi lưu "bản gốc" của số liệu trong công việc văn phòng

| Phương án | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- |
| Một bảng tính gốc, các báo cáo khác tham chiếu về | Đơn giản, không cần hệ thống mới | Phụ thuộc kỷ luật của người dùng; liên kết giữa các tệp dễ hỏng khi đổi tên hoặc di chuyển |
| Hệ thống chuyên dụng (cơ sở dữ liệu, công cụ BI, hệ thống ERP) | Một nguồn có kiểm soát truy cập và lịch sử thay đổi | Chi phí triển khai, cần người vận hành và đào tạo |
| Trang tài liệu nội bộ (wiki) dẫn liên kết tới nguồn | Dễ tìm, gắn được người chịu trách nhiệm | Nếu không có người rà soát, dễ lỗi thời; số liệu chỉ là bản chép lại |

---

### Trích dẫn

1. [Nguyên tắc DRY trong lập trình và công việc (CareerLink)](https://www.careerlink.vn/cam-nang-viec-lam/goc-ky-nang/nguyen-tac-dry-trong-lap-trinh-va-cong-viec) (nguồn gốc của bài)
2. [Don't repeat yourself (Wikipedia)](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself): phát biểu gốc của DRY và ý nghĩa của WET.
3. [Rule of three (computer programming) (Wikipedia)](https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming)): xuất xứ của Rule of three (Don Roberts, Martin Fowler).
4. [The Wrong Abstraction (Sandi Metz, 20/01/2016)](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction)
5. [AHA Programming (Kent C. Dodds)](https://kentcdodds.com/blog/aha-programming): nêu rõ AHA lấy từ Cher Scarlett.