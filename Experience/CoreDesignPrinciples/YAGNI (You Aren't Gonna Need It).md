# Hiểu đúng nguyên tắc YAGNI trong phát triển phần mềm

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRfI579495EoPW1I6oLR3moPOQPQJE1JJlZ0hbbNW5M9g&s=10)

YAGNI là viết tắt của "You Aren't Gonna Need It" (tạm dịch: "Bạn sẽ không cần đến nó đâu"). Đây là một nguyên tắc nền tảng trong phát triển phần mềm, khuyến khích lập trình viên chỉ triển khai những gì yêu cầu hiện tại thực sự đòi hỏi, thay vì xây dựng sẵn cho những nhu cầu chỉ mới được suy đoán. Tuân thủ YAGNI giúp nhóm phát triển tránh độ phức tạp không cần thiết, giữ cho cơ sở mã nguồn (codebase) gọn gàng và dễ bảo trì. Bài viết trình bày nội dung nguyên tắc, lý do nó quan trọng, các ví dụ minh họa, cách áp dụng, và những giới hạn cần lưu ý.

**You Aren't Gonna Need It** - Đôi khi, lập trình viên có xu hướng nghĩ trước về tương lai của dự án và bổ sung thêm tính năng với lý do "phòng khi cần đến" hoặc "sớm muộn gì cũng cần". Nguyên tắc YAGNI đi ngược lại tư duy này: những tính năng chưa có yêu cầu cụ thể thì chưa nên xây dựng. Trong phần lớn trường hợp, tính năng được làm sẵn theo suy đoán sẽ không bao giờ được dùng đến, hoặc được dùng theo cách khác với dự kiến ban đầu.

YAGNI là một thực hành thuộc phương pháp Extreme Programming (XP), do Kent Beck, Ron Jeffries và cộng sự đề xuất, và có quan hệ chặt chẽ với nguyên tắc "Do the Simplest Thing That Could Possibly Work" (làm điều đơn giản nhất có thể hoạt động được) của XP. Dù xuất phát từ XP, YAGNI có thể áp dụng trong mọi phương pháp và quy trình phát triển phần mềm. Áp dụng đúng giúp tiết kiệm thời gian và giúp dự án tiến triển hiệu quả hơn.

#### **Mục tiêu là:**
- **Tránh thiết kế và xây dựng dựa trên suy đoán:** Tập trung vào các yêu cầu hiện tại thay vì cố gắng dự đoán nhu cầu trong tương lai (kể cả việc thiết kế "cho dễ mở rộng" khi chưa có nhu cầu mở rộng).
- **Giảm thiểu lãng phí:** Tiết kiệm thời gian và nguồn lực bằng cách không xây dựng những tính năng có thể sẽ chẳng bao giờ được sử dụng.
- **Duy trì sự đơn giản:** Giữ cho codebase đơn giản và dễ quản lý hơn.

### Tại sao YAGNI lại quan trọng?
- **Hiệu quả:** Chỉ triển khai những gì thực sự cần thiết giúp lập trình viên mang lại giá trị nhanh hơn.
- **Tính linh hoạt:** Một codebase đơn giản dễ thích ứng với thay đổi, giúp việc phản hồi các yêu cầu mới thuận tiện hơn.
- **Giảm thiểu độ phức tạp:** Tránh các tính năng không cần thiết giúp codebase tinh gọn, giảm nguy cơ phát sinh lỗi, đồng thời giúp mã nguồn dễ hiểu và dễ bảo trì hơn.

Khi cảm thấy muốn bổ sung một tính năng mở rộng mà hiện chưa ai yêu cầu, chỉ vì cho rằng nó sẽ hữu ích sau này, hãy dừng lại và quay về các công việc đang thực sự cần xử lý. Tính năng làm theo suy đoán thường phải sửa, thay đổi hoặc xóa bỏ khi yêu cầu thật sự xuất hiện, vì nó hiếm khi khớp hoàn toàn với nhu cầu của sản phẩm.

Martin Fowler phân tích chi phí của một tính năng được xây dựng theo suy đoán (presumptive feature) thành bốn phần:
- **Chi phí xây dựng (cost of build):** Thời gian và công sức dành cho tính năng chưa cần.
- **Chi phí trì hoãn (cost of delay):** Các tính năng thực sự cần bị đẩy lùi vì nguồn lực đã dùng cho tính năng suy đoán.
- **Chi phí mang theo (cost of carry):** Mã thừa làm codebase phức tạp hơn, khiến mọi thay đổi sau đó chậm và khó hơn.
- **Chi phí sửa chữa (cost of repair):** Nếu dự đoán sai, phải sửa hoặc gỡ bỏ phần đã làm.

### Các ví dụ thực tế về YAGNI
Các ví dụ dưới đây minh họa cách áp dụng YAGNI trong những tình huống thường gặp.

#### ***Ví dụ 1: Chuẩn bị cho tương lai của một hàm số***

Tình huống: Bạn được giao viết một hàm tính tổng của hai số. Bạn dự đoán rằng sau này hàm có thể phải xử lý thêm phép nhân hoặc phép chia.

**Non-YAGNI Approach**:

```javascript
function calculate(a, b, operation = 'sum') {
    if (operation === 'sum') {
        return a + b;
    } else if (operation === 'multiply') {
        return a * b;
    } else if (operation === 'divide') {
        if (b !== 0) {
            return a / b;
        } else {
            return 'Error: Division by zero';
        }
    } else {
        return 'Error: Unsupported operation';
    }
}
```

**YAGNI Approach**:
```javascript
function calculateSum(a, b) {
    return a + b;
}
```

**Phân tích:**
- Cách tiếp cận không theo YAGNI làm tăng độ phức tạp bằng cách đưa vào các phép toán hiện chưa cần, kéo theo nhiều nhánh cần kiểm thử và bảo trì.
- Cách tiếp cận YAGNI chỉ tập trung vào yêu cầu hiện tại, giúp hàm đơn giản, rõ ràng và dễ kiểm thử.

#### ***Ví dụ 2: Thiết kế quá phức tạp một lớp***

Tình huống: Bạn cần tạo lớp `User` (Người dùng) với các thuộc tính cơ bản là tên và email. Bạn dự đoán rằng sau này hệ thống có thể cần thêm vai trò người dùng, quyền hạn và ảnh đại diện.

**Non-YAGNI Approach**:
```javascript
class User {
    constructor(name, email, role = 'user', permissions = [], profilePicture = null) {
        this.name = name;
        this.email = email;
        this.role = role;
        this.permissions = permissions;
        this.profilePicture = profilePicture;
    }

    setRole(role) {
        this.role = role;
    }

    addPermission(permission) {
        this.permissions.push(permission);
    }

    setProfilePicture(profilePicture) {
        this.profilePicture = profilePicture;
    }
}
```

**YAGNI Approach**:
```javascript
class User {
    constructor(name, email) {
        this.name = name;
        this.email = email;
    }
}
```

**Phân tích:**
- Cách tiếp cận không theo YAGNI làm lớp phức tạp với các thuộc tính và phương thức hiện chưa ai sử dụng. Các phần này vẫn phải được đọc, kiểm thử và duy trì.
- Cách tiếp cận theo YAGNI giữ lớp tập trung vào yêu cầu hiện tại. Khi nhu cầu thật sự xuất hiện, việc bổ sung thuộc tính vào một lớp nhỏ gọn thường dễ và ít rủi ro hơn.

#### ***Ví dụ 3: Dự đoán các trường cơ sở dữ liệu trong tương lai***

Tình huống: Bạn đang thiết kế lược đồ (schema) cơ sở dữ liệu cho một ứng dụng blog. Hiện tại chỉ cần lưu bài viết gồm tiêu đề và nội dung. Bạn dự đoán rằng sau này sẽ cần thêm thẻ (tags), danh mục (categories) và bình luận (comments).

**Non-YAGNI Approach**:
```sql
CREATE TABLE posts (
    id INT PRIMARY KEY,
    title VARCHAR(255),
    content TEXT,
    tags VARCHAR(255),
    categories VARCHAR(255),
    comments TEXT
);
```

**YAGNI Approach**:
```sql
CREATE TABLE posts (
    id INT PRIMARY KEY,
    title VARCHAR(255),
    content TEXT
);
```

**Phân tích:**
- Cách tiếp cận không theo YAGNI thêm các cột chưa cần thiết ở thời điểm hiện tại.
- Cách tiếp cận theo YAGNI chỉ gồm các trường thiết yếu, giúp lược đồ đơn giản và việc thay đổi sau này dễ dàng hơn.

### **Cách áp dụng nguyên tắc YAGNI vào quy trình làm việc của bạn**
1. **Tập trung vào các yêu cầu trước mắt:** Luôn bắt đầu bằng việc giải quyết những nhu cầu hiện tại của dự án.
2. **Phát triển theo từng giai đoạn (lặp):** Sử dụng các phương pháp Agile như vòng lặp (iteration) hoặc sprint để triển khai tính năng dần dần.
3. **Thường xuyên tái cấu trúc (refactor):** Định kỳ xem xét và tái cấu trúc mã nguồn để mã luôn gọn gàng và phù hợp với yêu cầu hiện tại.
4. **Đánh giá mã nguồn (code review):** Khuyến khích code review để kịp thời phát hiện tình trạng thiết kế quá mức (overengineering) hoặc tính năng không cần thiết.
5. **Sản phẩm khả thi tối thiểu (MVP):** Xây dựng phiên bản đơn giản nhất của sản phẩm vẫn mang lại giá trị, sau đó cải tiến dần dựa trên phản hồi thực tế.

#### Phạm vi áp dụng và những hiểu lầm thường gặp

> **Ghi chú bổ sung:** Phần này được thêm mới vì bản gốc thiếu thông tin về giới hạn của YAGNI, trong khi đây là kiến thức người đọc cần để tránh áp dụng sai.

- **YAGNI không có nghĩa là bỏ qua thiết kế hoặc chất lượng mã.** YAGNI loại bỏ tính năng và cấu trúc theo suy đoán, không loại bỏ những thực hành giúp mã dễ thay đổi như kiểm thử tự động, đặt tên rõ ràng, tách module hợp lý và refactor liên tục. Chính các thực hành này khiến việc "để sau" trở nên rẻ.
- **YAGNI không áp dụng cho các yêu cầu đã rõ.** Nếu yêu cầu phi chức năng (bảo mật, tuân thủ pháp lý, hiệu năng, khả năng chịu tải) đã được xác định, việc đáp ứng chúng là một phần của yêu cầu hiện tại.
- **Cẩn trọng với những quyết định đắt đỏ nếu thay đổi sau này.** Ví dụ: hợp đồng API công khai đã có người dùng bên ngoài, định dạng dữ liệu không thể bổ sung ngược, hoặc lựa chọn công nghệ lõi. Với các trường hợp này nên cân nhắc kỹ trước, thay vì áp dụng YAGNI một cách máy móc.
- **Phân biệt với KISS và DRY.** KISS nhấn mạnh giải pháp đơn giản; DRY nhấn mạnh tránh lặp lại tri thức trong mã; YAGNI nhấn mạnh không làm những gì chưa cần. Ba nguyên tắc bổ trợ nhau nhưng không thay thế nhau.

### **Kết luận**
Nguyên tắc YAGNI là một kim chỉ nam hiệu quả trong phát triển phần mềm, thúc đẩy sự đơn giản, hiệu quả và khả năng thích ứng. Bằng cách tập trung vào yêu cầu hiện tại thay vì dự đoán nhu cầu tương lai, lập trình viên có thể xây dựng những hệ thống vững chắc và dễ bảo trì hơn. Hãy nhớ: chưa có yêu cầu thì chưa cần xây dựng; khi nhu cầu thực sự xuất hiện, hãy triển khai đúng lúc và dựa trên một codebase đủ sạch để thay đổi an toàn.

Để giảm lãng phí, đừng làm thêm những nội dung nằm ngoài yêu cầu; hãy làm **ĐÚNG và ĐỦ** theo yêu cầu đầu ra (output requirements) của công việc. Hãy xác định chính xác đầu ra cần có và tập trung vào nó.

---
### Đề xuất mở rộng

1. **Bài viết gốc của Martin Fowler về YAGNI** (https://martinfowler.com/bliki/Yagni.html): trình bày chi tiết bốn loại chi phí của tính năng suy đoán và phân biệt giữa "tính năng suy đoán" với "việc làm cho phần mềm dễ sửa đổi".
2. **Quản lý thay đổi lược đồ bằng migration** (Flyway, Liquibase, Alembic, Prisma Migrate, Entity Framework Migrations...): giúp YAGNI ở tầng cơ sở dữ liệu khả thi, vì thêm cột hoặc bảng sau này là thao tác có kiểm soát và có thể hoàn tác.
3. **Rule of Three (quy tắc ba lần):** chỉ trừu tượng hóa khi cùng một mẫu mã xuất hiện lần thứ ba. Đây là cách bổ trợ YAGNI để tránh tạo abstraction quá sớm.
4. **Last Responsible Moment** (thời điểm chịu trách nhiệm cuối cùng) và **Architecture Decision Records (ADR):** trì hoãn các quyết định kiến trúc đến khi có đủ thông tin, đồng thời ghi lại lý do quyết định để dễ xem xét lại.
5. **Feature flag:** cho phép phát hành tính năng từng phần, bật tắt theo nhu cầu thực tế thay vì xây sẵn một lượng lớn chức năng chưa kiểm chứng.
6. **Kiểm thử tự động (TDD, kiểm thử đơn vị và tích hợp):** là điều kiện để áp dụng YAGNI an toàn, vì cho phép refactor và thay đổi thiết kế mà không sợ phá vỡ hành vi hiện có.

---
### Trích dẫn

1. [Nguyên tắc KISS YAGNI & DRY trong lập trình](https://viblo.asia/p/nguyen-tac-kiss-yagni-dry-trong-lap-trinh-vyDZOpnklwj)
2. [Understanding the YAGNI Principle in Software Development | LinkedIn](https://www.linkedin.com/pulse/understanding-yagni-principle-software-development-rakesh-bisht-oroqc/)
3. [Nguyên tắc coding chuyên nghiệp: YAGNI | Diễn đàn Minecraft Việt Nam](https://minevn.net/nguyen-tac-coding-chuyen-nghiep-yagni.t45093/)
4. [Yagni - Martin Fowler](https://martinfowler.com/bliki/Yagni.html) (nguồn bổ sung cho phần phân tích chi phí)
