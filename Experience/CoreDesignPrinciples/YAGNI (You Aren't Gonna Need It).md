# Understanding the YAGNI Principle in Software Development

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRfI579495EoPW1I6oLR3moPOQPQJE1JJlZ0hbbNW5M9g&s=10)

Nguyên lý YAGNI – viết tắt của cụm từ "You Aren't Gonna Need It" (tạm dịch: "Bạn sẽ không cần đến nó đâu") – là một khái niệm nền tảng trong phát triển phần mềm, khuyến khích các lập trình viên tập trung vào những yêu cầu hiện tại thay vì suy đoán về các nhu cầu trong tương lai. Bằng cách tuân thủ YAGNI, các nhóm phát triển có thể tránh được sự phức tạp không cần thiết, đồng thời giữ cho cơ sở mã nguồn (codebase) luôn gọn gàng và dễ bảo trì. Bài viết này sẽ đi sâu tìm hiểu về nguyên lý YAGNI, tầm quan trọng của nó, cũng như đưa ra các ví dụ thực tế để minh họa cho việc áp dụng nguyên lý này.

**You Aren't Gonna Need It** - Đôi khi, là những lập trình viên, chúng ta cố gắng nghĩ cách để tiến về phía trước, về tương lai của dự án, Làm thêm một vài tính năng "_Trong trường hợp chúng ta cần chúng_" hoặc nghĩ rằng "_cuối cùng chúng ta sẽ cần chúng_". Chỉ một từ thôi: **Wrong!** Bạn không cần nó, bạn không cần làm điều này và trong nhiều trường hợp ... "Bạn thực sự không cần".

YAGN là một nguyên tắc đằng sau extreme programming (XP) practice của " _Do the Simplest Thing That Could Possibly Work_ ". Ngay cả khi những nguyên tắc này là một phần của XP, Nó được áp dụng trong tất cả các phương pháp và quá trình của nhà phát triển. Bằng cách thực hiện các ý tưởng của "You Aren't Gonna Need It". Bạn sẽ tiết kiệm được thời gian của chính bạn và cũng có thể tiến lên phía trước với những dự án hiệu quả.

#### **Mục tiêu là:**
- **Tránh tối ưu hóa sớm:** Tập trung vào các yêu cầu hiện tại thay vì cố gắng dự đoán những nhu cầu trong tương lai.
- **Giảm thiểu lãng phí:** Tiết kiệm thời gian và nguồn lực bằng cách không xây dựng các tính năng có thể sẽ chẳng bao giờ được sử dụng.
- **Duy trì sự đơn giản:** Giữ cho cơ sở mã nguồn (codebase) đơn giản và dễ quản lý hơn.

### Tại sao YAGNI lại quan trọng? 
- **Hiệu quả:** Bằng cách chỉ triển khai những gì thực sự cần thiết, các lập trình viên có thể mang lại giá trị một cách nhanh chóng và hiệu quả hơn.
- **Tính linh hoạt:** Một cơ sở mã (codebase) đơn giản hơn sẽ dễ thích ứng với thay đổi, giúp việc phản hồi các yêu cầu mới trở nên thuận tiện hơn.
- **Giảm thiểu độ phức tạp:** Việc tránh các tính năng không cần thiết giúp cơ sở mã luôn tinh gọn, từ đó giảm nguy cơ phát sinh lỗi, đồng thời giúp mã nguồn dễ hiểu và dễ bảo trì hơn.

Khi bạn cảm thấy lo lắng, khó hiểu để làm thêm vài tính năng mở rộng thì trong lúc này là không cần thiết, nhưng bạn nghĩ rằng chúng sẽ hữu ích trong tương lai, Hãy bình tĩnh và xem lại những công việc đang chờ bạn xử lý ngay lúc này. Bạn không thể lãng phí thời gian để làm những tính năng mà bạn có lẽ cần sửa, thay đổi, xóa vì chúng không phù hợp với nhu cầu của sản phẩm.

### Các ví dụ thực tế về YAGNI 
Chúng ta hãy cùng xem xét một vài ví dụ để thấy cách nguyên lý YAGNI có thể được áp dụng trong các tình huống thực tế.

#### ***Ví dụ 1: Chuẩn bị cho tương lai của một hàm số***
Tình huống: Bạn được giao nhiệm vụ viết một hàm tính tổng của hai số. Bạn dự đoán rằng các yêu cầu trong tương lai có thể đòi hỏi hàm này phải xử lý những phép toán phức tạp hơn, chẳng hạn như phép nhân hoặc phép chia.

**Non-YAGNI Approach**:

```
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
```
function calculateSum(a, b) {
    return a + b;
}
```

**Phân tích:**
- Cách tiếp cận không theo nguyên tắc YAGNI làm tăng độ phức tạp bằng cách bao gồm các thao tác hiện không cần thiết.
- Cách tiếp cận YAGNI chỉ tập trung vào yêu cầu hiện tại, làm cho chức năng đơn giản và dễ hiểu hơn.

#### ***Ví dụ 2: Thiết kế quá phức tạp một lớp***

Tình huống: Bạn cần tạo một lớp User (Người dùng) với các thuộc tính cơ bản như tên và email. Bạn dự đoán rằng trong tương lai, hệ thống có thể sẽ cần thêm các tính năng như vai trò người dùng, quyền hạn và ảnh đại diện.

**Non-YAGNI Approach**:
```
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
```
class User {
    constructor(name, email) {
        this.name = name;
        this.email = email;
    }
}
```

**Phân tích:**
- Cách tiếp cận không tuân theo nguyên tắc YAGNI làm cho lớp (class) trở nên phức tạp với các tính năng hiện chưa cần thiết.
- Cách tiếp cận tuân theo nguyên tắc YAGNI giúp lớp tập trung vào các yêu cầu hiện tại, nhờ đó trở nên đơn giản hơn và dễ dàng mở rộng hơn về sau nếu cần.

#### ***Ví dụ 3: Dự đoán các trường cơ sở dữ liệu trong tương lai***

Tình huống: Bạn đang thiết kế lược đồ cơ sở dữ liệu cho một ứng dụng blog, trong đó hiện tại cần lưu trữ các bài viết gồm tiêu đề và nội dung. Bạn dự đoán rằng trong tương lai, có thể sẽ cần lưu trữ thêm các thẻ (tags), danh mục (categories) và bình luận (comments).

**Non-YAGNI Approach**:
```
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
```
CREATE TABLE posts (
    id INT PRIMARY KEY,
    title VARCHAR(255),
    content TEXT
);
```
**Phân tích:**

- Cách tiếp cận không tuân theo nguyên tắc YAGNI bổ sung các trường không cần thiết vào thời điểm hiện tại.
- Cách tiếp cận tuân theo nguyên tắc YAGNI chỉ bao gồm các trường thiết yếu, giúp đơn giản hóa lược đồ (schema) và tạo thuận lợi cho các thay đổi trong tương lai.

### **Cách áp dụng nguyên lý YAGNI vào quy trình làm việc của bạn**
1. Tập trung vào các yêu cầu trước mắt: Luôn bắt đầu bằng việc giải quyết những nhu cầu hiện tại của dự án.
2. Phát triển theo từng giai đoạn (lặp): Sử dụng các phương pháp Agile như các vòng lặp (iterations) hoặc sprint để triển khai tính năng một cách dần dần.
3. Thường xuyên tái cấu trúc (refactor): Định kỳ xem xét và tái cấu trúc mã nguồn để đảm bảo mã luôn gọn gàng và phù hợp với các yêu cầu hiện tại.
4. Đánh giá mã nguồn (code review): Khuyến khích việc đánh giá mã nguồn để kịp thời phát hiện tình trạng thiết kế quá phức tạp (overengineering) hoặc các tính năng không cần thiết.
5. Sản phẩm khả thi tối thiểu (MVP): Xây dựng phiên bản đơn giản nhất của sản phẩm vẫn mang lại giá trị, sau đó cải tiến dần dựa trên phản hồi thực tế.

### **Kết luận**
Nguyên lý YAGNI là một kim chỉ nam hiệu quả trong phát triển phần mềm, giúp thúc đẩy sự đơn giản, tính hiệu quả và khả năng thích ứng. Bằng cách tập trung vào các yêu cầu hiện tại thay vì cố gắng dự đoán những nhu cầu trong tương lai, các lập trình viên có thể xây dựng những hệ thống vững chắc và dễ bảo trì hơn. Hãy nhớ rằng: bạn sẽ chưa cần đến nó đâu—cho đến khi thực sự cần.

Để giảm bớt sự lãng phí trên, đừng làm thêm những nội dung ngoài yêu cầu, chỉ cần **ĐÚNG và ĐỦ** yêu cầu đầu ra (output requirements) của công việc. Hãy xác định chính xác đầu ra của công việc và tập trung vào nó.  
Tóm lại là: **Nếu nó đang hoạt động bình thường thì đừng có động vào.**

---
### trích dẫn

1. [Nguyên tắc KISS YAGNI & DRY trong lập trình](https://viblo.asia/p/nguyen-tac-kiss-yagni-dry-trong-lap-trinh-vyDZOpnklwj)
2. [(16) 🚀 Understanding the YAGNI Principle in Software Development | LinkedIn](https://www.linkedin.com/pulse/understanding-yagni-principle-software-development-rakesh-bisht-oroqc/)
3. [Nguyên tắc coding chuyên nghiệp: YAGNI | Diễn đàn Minecraft Việt Nam](https://minevn.net/nguyen-tac-coding-chuyen-nghiep-yagni.t45093/)
