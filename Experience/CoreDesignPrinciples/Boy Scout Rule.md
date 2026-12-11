# Boy Scout Rule

**Boy Scout Rule** là một nguyên tắc trong phát triển phần mềm, lấy cảm hứng từ tinh thần của phong trào Hướng đạo (Scouting). Trong cộng đồng hướng đạo sinh Mỹ, tinh thần này thường được diễn đạt bằng câu: _"Leave the campground cleaner than you found it"_ – hãy để lại khu cắm trại sạch sẽ hơn lúc bạn đến.

Trong phát triển phần mềm, nguyên tắc này được phát biểu là: **mỗi lần chạm vào một đoạn code, hãy để lại nó tốt hơn một chút so với lúc bạn bắt đầu**. Yêu cầu tối thiểu là không được làm cho đoạn code đã có trở nên tồi tệ hơn.

![](https://images.viblo.asia/93cab7fc-950a-4ea9-88ed-e504b4d43a95.jpg)

## Nguồn gốc trong phần mềm

Nguyên tắc này được Robert C. Martin (Uncle Bob) phổ biến trong cuốn _Clean Code_ (2008) và trong bài viết "The Boy Scout Rule" thuộc tuyển tập _97 Things Every Programmer Should Know_ (2010). Nó có nhiều cách phát biểu tương đương:

- _"Always leave the code you're editing a little better than you found it."_
- _"Always leave the code cleaner than you found it."_
- _"Always check a module in cleaner than when you checked it out."_ – cách phát biểu của Robert C. Martin, dùng thuật ngữ check-in/check-out của các hệ thống quản lý phiên bản thời kỳ trước.

Từ khóa quan trọng nhất là **"a little"** (một chút). Boy Scout Rule không yêu cầu làm sạch toàn bộ hệ thống, mà yêu cầu những cải thiện nhỏ, liên tục, gắn với phần code bạn đang làm việc.

## Vì sao nên áp dụng?

Code xuống cấp dần theo thời gian: mỗi lần sửa vội một chút, mỗi lần "tạm thời" bỏ qua một chút. Hiện tượng này thường được gọi là **software entropy** (hay **code rot**). Hiện tượng **"cửa sổ vỡ"** (broken windows) được mô tả trong _The Pragmatic Programmer_ cũng tương tự: khi một đoạn code đã lộn xộn, người sau dễ có tâm lý viết thêm code lộn xộn vì "đằng nào nó cũng đã vậy rồi".

Boy Scout Rule đảo ngược xu hướng này bằng những cải thiện nhỏ nhưng đều đặn. Mỗi cải thiện tốn thêm một ít công sức tại thời điểm làm, nhưng xét trên toàn bộ vòng đời phần mềm, đây là cách trả **nợ kỹ thuật** (technical debt) rẻ nhất, vì:

- Bạn đang có sẵn ngữ cảnh: vừa đọc và hiểu đoạn code đó, không phải tốn thời gian tìm hiểu lại.
- Các **code smell** (dấu hiệu code có vấn đề) nếu để lâu sẽ lan rộng: code mới được viết dựa trên code xấu, khiến chi phí sửa về sau tăng lên đáng kể.
- Không cần xin một khoảng thời gian riêng cho "dự án refactor lớn" – điều mà trên thực tế hiếm khi được ưu tiên.

## Áp dụng như thế nào?

Những cải thiện nhỏ phù hợp với Boy Scout Rule:

- Đổi tên biến, hàm cho rõ nghĩa hơn (`d` thành `daysUntilExpiry`).
- Tách một hàm quá dài thành các hàm nhỏ có tên mô tả rõ ràng.
- Thay magic number bằng hằng số có tên.
- Xóa code chết (dead code), import không dùng, comment đã lỗi thời.
- Bổ sung test cho đoạn logic bạn vừa phải đọc hiểu.
- Đơn giản hóa điều kiện lồng nhau (ví dụ dùng guard clause / early return).
- Xử lý một lỗi (error) đang bị bỏ qua một cách im lặng.

Ví dụ trong Go – trong lúc sửa một lỗi ở hàm sau, bạn tiện tay cải thiện tên và cấu trúc:

```go
// Trước
func chk(u *User) bool {
    if u != nil {
        if u.Status == 1 {
            if time.Since(u.CreatedAt).Hours() > 720 {
                return true
            }
        }
    }
    return false
}

// Sau
const minAccountAgeForReview = 30 * 24 * time.Hour

func isEligibleForReview(u *User) bool {
    if u == nil || u.Status != StatusActive {
        return false
    }
    return time.Since(u.CreatedAt) > minAccountAgeForReview
}
```

Hành vi không đổi, nhưng người đọc sau hiểu ngay hàm làm gì và vì sao.

## Trách nhiệm chung với code

Nên cải thiện code bất kể ai là tác giả ban đầu. Đây là tinh thần **collective code ownership** (sở hữu code chung): code thuộc về cả đội, không phải "lãnh địa" riêng của một người. Khi cả đội cùng tuân theo nguyên tắc này, chất lượng hệ thống tăng dần theo thời gian thay vì giảm đi; mỗi người quan tâm đến phần code của người khác như người khác quan tâm đến phần code của mình.

Tuy nhiên, "loại bỏ code thừa" chỉ an toàn khi bạn **chắc chắn** nó không được dùng. Một số trường hợp code trông như không dùng nhưng thực ra vẫn được gọi:

- Hàm/kiểu được export trong thư viện, có thể được dự án khác sử dụng.
- Code được gọi qua reflection, cấu hình, hoặc theo tên (ví dụ handler đăng ký động).
- Code phục vụ tác vụ chạy hiếm (job cuối tháng, script khôi phục sự cố).

Hãy dựa vào công cụ phân tích tĩnh, công cụ tìm kiếm trong toàn bộ codebase và bộ test, thay vì phán đoán.

## Giới hạn: khi nào không nên "dọn dẹp"?

Boy Scout Rule dễ bị lạm dụng thành cái cớ để refactor tràn lan. Các giới hạn sau giúp áp dụng đúng:

1. **Giữ phạm vi nhỏ và liên quan.** Chỉ cải thiện phần code bạn đang chạm vào vì nhiệm vụ hiện tại. Nếu thấy vấn đề lớn ở chỗ khác, hãy tạo ticket riêng thay vì sửa luôn.
2. **Có test trước khi sửa.** Refactor không có test bảo vệ là đánh cược. Nếu đoạn code chưa có test, việc cải thiện đầu tiên nên là viết test cho nó.
3. **Tách commit (hoặc PR) refactor khỏi commit thay đổi tính năng.** Một PR trộn lẫn sửa lỗi và đổi tên hàng loạt sẽ rất khó review và khó revert khi có sự cố.
4. **Không thay đổi hành vi.** Cải thiện theo Boy Scout Rule là refactoring: cấu trúc thay đổi, hành vi bên ngoài giữ nguyên.
5. **Tôn trọng quy ước của đội.** Nếu cách "tốt hơn" theo bạn khác với coding convention đang dùng, hãy thống nhất với đội trước – một codebase nhất quán quan trọng hơn sở thích cá nhân.
6. **Cân nhắc thời điểm.** Trong lúc xử lý sự cố production (hotfix), ưu tiên là sửa đúng và nhanh; việc dọn dẹp nên để sang một thay đổi tiếp theo.

---

## Đề xuất mở rộng

### 1. Opportunistic Refactoring

Martin Fowler gọi cách làm tương tự là **opportunistic refactoring**: refactor khi có cơ hội trong lúc làm việc thường ngày, thay vì lên lịch riêng. Ông chia thành các dạng như _preparatory refactoring_ (refactor để chuẩn bị cho tính năng sắp thêm – "make the change easy, then make the easy change" theo Kent Beck) và _comprehension refactoring_ (refactor để hiểu code). Đây là khung tư duy cụ thể hơn để áp dụng Boy Scout Rule.

### 2. Tự động hóa phần "dọn dẹp" cơ học

Nhiều cải thiện nhỏ có thể giao cho công cụ thay vì làm thủ công, giúp review tập trung vào logic:

- Định dạng code: `gofmt` / `goimports` (Go), `prettier`, `black`.
- Linter: `golangci-lint` (Go), `eslint`, `ruff`.
- Phát hiện code chết: `staticcheck` (kiểm tra `U1000`), `deadcode` (Go).
- Chặn hồi quy chất lượng trong CI: SonarQube với quality gate "không làm xấu thêm code mới" (Clean as You Code) – chính là Boy Scout Rule ở dạng tự động.

### 3. Liên hệ với các nguyên tắc khác

| Nguyên tắc | Quan hệ |
|---|---|
| **KISS** | Boy Scout Rule là cách thực hiện KISS liên tục: mỗi lần chạm vào code, làm nó đơn giản hơn một chút |
| **YAGNI** | Giới hạn của Boy Scout Rule: dọn dẹp không có nghĩa là thêm abstraction "cho tương lai" |
| **Kaizen** (cải tiến liên tục) | Cùng triết lý: tích lũy các cải tiến nhỏ, đều đặn thay vì thay đổi lớn đột ngột |

---

### Tài liệu tham khảo

1. Viblo – Một số design principles trong lập trình mà bạn nên biết: https://viblo.asia/p/mot-so-design-principles-trong-lap-trinh-ma-ban-nen-biet-eW65GvJOlDO
2. Viblo – Tìm hiểu về một số nguyên tắc thiết kế trong lập trình: https://viblo.asia/p/tim-hieu-ve-mot-so-nguyen-tac-thiet-ke-trong-lap-trinh-GrLZD0bOZk0
3. Robert C. Martin – _Clean Code: A Handbook of Agile Software Craftsmanship_ (2008)
4. Kevlin Henney (biên tập) – _97 Things Every Programmer Should Know_ (2010), bài "The Boy Scout Rule" của Robert C. Martin
5. Andrew Hunt & David Thomas – _The Pragmatic Programmer_ (mục "Software Entropy")
6. Martin Fowler – _Refactoring_ (2nd edition, 2018) và bài "Workflows of Refactoring": https://martinfowler.com/articles/workflowsOfRefactoring/
