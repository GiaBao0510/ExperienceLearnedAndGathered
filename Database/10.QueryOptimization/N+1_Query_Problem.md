# N+1 Query Problem

![Minh họa N+1 Query Problem](https://media.licdn.com/dms/image/v2/D5612AQGHhxY7vJtCSA/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1737527632410?e=1797465600&v=beta&t=60XF_ftVbYgMGEKdnDOF7IR3lKoem1rV6tBQ5DjVTM4)

---

## N+1 Query là gì?

**N+1 Query Problem** là vấn đề hiệu năng xảy ra khi application thực hiện một truy vấn để lấy danh sách bản ghi, sau đó tiếp tục thực hiện thêm một truy vấn riêng cho từng bản ghi để lấy dữ liệu liên quan.

Vấn đề thường xuất hiện khi làm việc với quan hệ giữa các bảng, đặc biệt khi backend sử dụng ORM để truy vấn dữ liệu. Tuy nhiên, N+1 không chỉ xuất hiện ở ORM; developer cũng có thể vô tình tạo ra vấn đề này khi viết SQL thủ công và đặt truy vấn bên trong vòng lặp.

Tên gọi N+1 xuất phát từ số lượng truy vấn: một query ban đầu để lấy danh sách, cộng thêm N query để lấy dữ liệu liên quan cho N bản ghi.

Ví dụ: cần lấy danh sách 100 người dùng kèm đơn hàng của họ. Application thực hiện 1 truy vấn lấy 100 người dùng, sau đó thực hiện thêm 100 truy vấn riêng biệt để lấy đơn hàng của từng người, tổng cộng 101 truy vấn.
 
### Bản chất cơ chế

N+1 xảy ra vì application xử lý dữ liệu liên quan **theo từng bản ghi** thay vì **theo nhóm**. Cơ chế gồm hai bước: một câu lệnh SQL lấy N bản ghi bảng cha, sau đó N câu lệnh SQL riêng lẻ lấy dữ liệu bảng con cho từng bản ghi cha. Số query tăng tuyến tính theo N, mỗi query lại tốn thêm một lượt giao tiếp (round trip) tới cơ sở dữ liệu.

Khi dữ liệu có nhiều tầng, số query tăng nhanh hơn nữa. Ví dụ với chuỗi user, post, comment: nếu 100 user có tổng cộng 270 bài viết và application lặp lồng nhau để lấy bài viết của từng user rồi lấy bình luận của từng bài viết, số query là 1 + 100 + 270 = 371.

Có thể ước lượng chi phí như sau:

```text
Tổng thời gian ≈ số query × (thời gian round trip mạng + thời gian thực thi mỗi query)
```

Giả sử mỗi query mất trung bình 2 ms (con số chỉ mang tính minh họa), 101 query tuần tự mất khoảng 200 ms, trong khi 2 query gộp chỉ mất vài mili giây. Cần lưu ý một lần lấy dữ liệu theo nhóm có thể trả nhiều dòng hơn, nên mức chênh lệch thực tế phụ thuộc vào dữ liệu và hạ tầng.

### Ví dụ thực tế về N+1 Query

Giả sử hệ thống có hai bảng `users` và `posts`. Một user có thể có nhiều bài viết, còn mỗi bài viết thuộc về một user.

```text
users
- id
- name

posts
- id
- user_id
- title
```

Quan hệ giữa hai bảng là one-to-many. Backend cần tạo API trả danh sách user kèm các bài viết tương ứng.

Bước đầu tiên, application truy vấn danh sách user:

```sql
SELECT id, name
FROM users;
```

Giả sử kết quả có 100 user. Tiếp theo, application cần lấy bài viết của từng người:

```sql
SELECT id, title
FROM posts
WHERE user_id = 1;
```

Sau đó, query tương tự được chạy với `user_id = 2`, `user_id = 3` và tiếp tục cho đến user cuối cùng.

Kết quả là:

- Một query lấy danh sách user.
- Một trăm query lấy bài viết của từng user.

Tổng cộng 101 query cho một yêu cầu logic.

### Vì sao N+1 gây chậm?

Nguyên nhân chính là application thực hiện quá nhiều lần giao tiếp với database cho một yêu cầu logic.

Ngay cả khi mỗi query riêng lẻ chỉ mất vài mili giây, hàng trăm query tuần tự vẫn có thể làm tổng thời gian xử lý tăng đáng kể. Ngoài thời gian database thực thi SQL, application còn phải trả chi phí cho network round trip, lấy và trả kết nối từ connection pool, và xử lý kết quả của từng query.

N+1 cũng làm tăng số lần database phải tiếp nhận và xử lý câu lệnh. Khi nhiều request cùng xảy ra, lượng query phát sinh có thể tạo thêm áp lực lên connection pool và database server.

N+1 còn khó nhận ra vì từng query riêng lẻ đều nhanh nên không xuất hiện trong nhật ký truy vấn chậm (slow query log). Với dữ liệu thử nghiệm nhỏ (ví dụ 5 user), vấn đề gần như không thể thấy; nó chỉ lộ ra khi N lớn trên môi trường thật.

---
## Nguyên nhân thường gặp của N+1 Query

N+1 thường xuất hiện khi application tải một danh sách bản ghi trước, rồi truy xuất dữ liệu liên quan riêng cho từng bản ghi.

Ví dụ phổ biến là lấy danh sách order rồi lấy thông tin user của từng order; lấy danh sách user rồi lấy posts của từng người; lấy danh sách posts rồi tiếp tục lấy comments của từng post.

Với nhiều ORM, vấn đề xuất hiện khi quan hệ được tải một cách trì hoãn (_lazy loading_) và application vô tình truy cập quan hệ trong vòng lặp. Khi đó, mỗi lần truy cập quan hệ kích hoạt thêm một query. Cơ chế này có ở các ORM như Hibernate/JPA, Django ORM, ActiveRecord hay Eloquent.

Với Go và GORM thì khác: GORM không tự tải trì hoãn các association, nên N+1 xuất hiện khi chính code gọi query trong vòng lặp, như ví dụ ở mục Eager Loading bên dưới. Dạng thường gặp nhất là N+1 **ẩn sau lớp repository**: một usecase lặp qua danh sách và gọi một hàm kiểu `postRepo.ListByUserID(ctx, id)` cho từng phần tử. Nhìn từ usecase chỉ thấy một lời gọi hàm, nhưng bên dưới là một query mỗi lần gọi. Cách khắc phục là bổ sung hàm nhận nhiều ID, ví dụ `ListByUserIDs(ctx, ids)`.

---

## Cách phát hiện N+1 Query

Không nên chờ đến khi hệ thống chậm mới tìm N+1. Các cách phát hiện sớm gồm:

- **Bật log SQL khi phát triển.** Dấu hiệu nhận biết là một câu lệnh giống hệt nhau lặp lại nhiều lần, chỉ khác tham số. Với GORM, có thể bật log cho một truy vấn khi gỡ lỗi:
    
    ```go
    db.Debug().Preload("Posts").Find(&users)
    ```
    
- **Kiểm tra số query trong test.** Nguyên tắc là số query của một endpoint **không được phụ thuộc vào N**. Chạy cùng một test với 5 user rồi với 50 user: nếu số query tăng theo, đó là N+1. Có thể đếm query bằng logger hoặc callback của GORM.
    
- **Thống kê phía database.** Với PostgreSQL, extension `pg_stat_statements` gộp các câu lệnh theo dạng chuẩn hóa (tham số được thay bằng placeholder). Một câu như `SELECT ... FROM posts WHERE user_id = $1` có số lần gọi (`calls`) vượt xa số request là dấu hiệu rõ ràng.
    
- **Distributed tracing hoặc APM** (ví dụ OpenTelemetry): trace của một request có hàng trăm span database giống nhau.
    
- **`EXPLAIN` sau khi gộp query.** Khi đã gom nhiều truy vấn thành một câu `WHERE user_id IN (...)`, cần kiểm tra câu này dùng index. PostgreSQL **không tự tạo index cho cột khóa ngoại** (khác với MySQL InnoDB), nên nếu thiếu, truy vấn gộp có thể quét toàn bảng:
    
    ```sql
    EXPLAIN ANALYZE
    SELECT * FROM posts WHERE user_id IN (1, 2, 3);
    
    CREATE INDEX idx_posts_user_id ON posts (user_id);
    ```
    
    Trong thử nghiệm trên SQLite với cùng cấu trúc bảng, kế hoạch thực thi chuyển từ `SCAN posts` (quét toàn bảng) sang `SEARCH posts USING INDEX idx_posts_user_id` sau khi tạo index. PostgreSQL hiển thị các dạng tương ứng là `Seq Scan` và `Index Scan`.
    
---

## Cách giải quyết N+1 Query

### Eager Loading (Preloading)

Đây là cách phổ biến nhất để xử lý N+1 query. Eager loading tải trước các dữ liệu liên quan chỉ với một vài truy vấn, thay vì thực hiện N+1 truy vấn riêng lẻ.

Giả sử các model được khai báo như sau:

```go
type User struct {
    ID    uint
    Name  string
    Posts []Post `gorm:"foreignKey:UserID"`
}

type Post struct {
    ID     uint
    UserID uint
    Title  string
}
```

Cách dễ phát sinh N+1:

```go
var users []User

if err := db.Find(&users).Error; err != nil {
    return err
}

for i := range users {
    if err := db.
        Where("user_id = ?", users[i].ID).
        Find(&users[i].Posts).Error; err != nil {
        return err
    }
}
```

Ở đây, query đầu tiên lấy danh sách user. Sau đó, mỗi user tạo thêm một query để lấy posts.

Cách cải thiện bằng GORM:

```go
var users []User

if err := db.Preload("Posts").Find(&users).Error; err != nil {
    return err
}
```

Thay vì truy vấn posts riêng cho từng user, GORM thường thực hiện hai query:

```sql
SELECT * FROM users;

SELECT * FROM posts
WHERE user_id IN (1, 2, 3, 4, ...);
```

Query thứ hai lấy posts của nhóm user và GORM ánh xạ các kết quả về đúng association tương ứng.

Như vậy, nếu cần tải posts cho 100 user, số query cơ bản thường giảm từ 101 xuống còn 2, không tính những query khác mà application có thể thực hiện. Đây là lợi ích chính của eager loading.

Một số điểm cần lưu ý khi dùng `Preload`:

- **Quan hệ nhiều tầng:** mỗi tầng association thêm một query. Ví dụ `Preload("Posts.Comments")` tạo thêm query lấy comments, nên tổng số query phụ thuộc vào số tầng, không phụ thuộc vào N.
    
- **Chỉ lấy cột cần thiết:** có thể giới hạn cột của bảng con, nhưng **phải giữ cột khóa ngoại**, nếu không GORM không có căn cứ để gắn bản ghi con vào đúng bản ghi cha:
    
    ```go
    db.Preload("Posts", func(tx *gorm.DB) *gorm.DB {
        return tx.Select("id", "user_id", "title")
    }).Find(&users)
    ```
    
- **Bộ nhớ:** `Preload` nạp toàn bộ bản ghi con của tất cả bản ghi cha vào bộ nhớ. Nếu mỗi user có hàng nghìn bài viết, nên phân trang danh sách user trước, hoặc xem phần Đề xuất mở rộng về giới hạn số bản ghi con.

### Batch Query

**Batch Query** là cách lấy dữ liệu liên quan cho nhiều bản ghi trong một query thay vì truy vấn từng bản ghi một.

Đây là ý tưởng cốt lõi mà eager loading thường sử dụng. Tuy nhiên, batch query cũng có thể được triển khai thủ công nếu application dùng SQL thuần hoặc không muốn phụ thuộc vào tính năng ORM.

Thay vì:

```sql
SELECT * FROM posts WHERE user_id = 1;
SELECT * FROM posts WHERE user_id = 2;
SELECT * FROM posts WHERE user_id = 3;
```

application lấy các user ID rồi truy vấn một lần:

```sql
SELECT *
FROM posts
WHERE user_id IN (1, 2, 3);
```

Sau đó, application gom các posts theo `user_id` trong bộ nhớ và gắn chúng vào từng user. Ví dụ bằng Go:

```go
var users []User
if err := db.Find(&users).Error; err != nil {
    return err
}
if len(users) == 0 {
    return nil
}

ids := make([]uint, 0, len(users))
for _, u := range users {
    ids = append(ids, u.ID)
}

var posts []Post
if err := db.Where("user_id IN ?", ids).Find(&posts).Error; err != nil {
    return err
}

postsByUser := make(map[uint][]Post, len(users))
for _, p := range posts {
    postsByUser[p.UserID] = append(postsByUser[p.UserID], p)
}
for i := range users {
    users[i].Posts = postsByUser[users[i].ID] // nil nếu user không có bài viết
}
```

Cách làm này giảm số query, nhưng cần chú ý các trường hợp không có bài viết (map trả về `nil`, như trong ví dụ trên), tập ID rỗng và giới hạn số lượng tham số của database driver.

- **Tập ID rỗng:** cần kiểm tra trước khi truy vấn, như `len(users) == 0` ở trên. Cú pháp `IN ()` không hợp lệ ở một số database như PostgreSQL, và dù hợp lệ thì query đó cũng vô nghĩa.
    
- **Giới hạn tham số:** nhiều database giới hạn số tham số trong một câu lệnh (ví dụ khoảng 65535 với PostgreSQL và MySQL). Với danh sách rất lớn, nên chia ID thành từng batch nhỏ để tránh câu query quá lớn hoặc tiêu thụ quá nhiều bộ nhớ:
    
    ```go
    // Go 1.23 trở lên: slices.Chunk
    var posts []Post
    for chunk := range slices.Chunk(ids, 1000) {
        var part []Post
        if err := db.Where("user_id IN ?", chunk).Find(&part).Error; err != nil {
            return err
        }
        posts = append(posts, part...)
    }
    ```
    

Kích thước batch (1000 trong ví dụ) chỉ là giá trị minh họa; nên chọn theo kích thước dữ liệu, giới hạn driver và hiệu năng thực tế.

### Sử dụng JOIN

JOIN kết hợp dữ liệu từ nhiều bảng trong một truy vấn duy nhất. Cách này hiệu quả nhất với quan hệ **many-to-one** hoặc **one-to-one**, vì mỗi bản ghi chính chỉ khớp với đúng một bản ghi liên quan nên số dòng kết quả không đổi. Ví dụ lấy danh sách bài viết kèm tên tác giả:

```sql
SELECT p.id, p.title, u.name AS author_name
FROM posts p
JOIN users u ON u.id = p.user_id;
```

Với quan hệ **one-to-many** như user và posts, JOIN trả về **một dòng cho mỗi cặp (user, post)**, nên dữ liệu của user bị lặp lại ở mỗi dòng:

```sql
SELECT u.id AS user_id, u.name AS user_name, p.id AS post_id, p.title AS post_title
FROM users u
LEFT JOIN posts p ON p.user_id = u.id
ORDER BY u.id;
```

```text
user_id | user_name | post_id | post_title
1       | user1     | 1       | ...
1       | user1     | 2       | ...
1       | user1     | 3       | ...
10      | user10    | NULL    | NULL
```

Với bộ dữ liệu mẫu (100 user, 270 bài viết), kết quả có 280 dòng cho 100 user: user có 3 bài viết xuất hiện 3 lần, user không có bài viết vẫn xuất hiện 1 dòng nhờ `LEFT JOIN`. Application phải gom các dòng này lại thành từng user:

```go
type UserPostRow struct {
    UserID    uint
    UserName  string
    PostID    *uint   // NULL khi user chưa có bài viết
    PostTitle *string
}

var rows []UserPostRow
err := db.Table("users").
    Select("users.id AS user_id, users.name AS user_name, posts.id AS post_id, posts.title AS post_title").
    Joins("LEFT JOIN posts ON posts.user_id = users.id").
    Order("users.id").
    Scan(&rows).Error
if err != nil {
    return err
}

index := make(map[uint]*User)
order := make([]uint, 0)
for _, r := range rows {
    u, ok := index[r.UserID]
    if !ok {
        u = &User{ID: r.UserID, Name: r.UserName}
        index[r.UserID] = u
        order = append(order, r.UserID)
    }
    if r.PostID != nil {
        u.Posts = append(u.Posts, Post{ID: *r.PostID, UserID: r.UserID, Title: *r.PostTitle})
    }
}

users := make([]User, 0, len(order))
for _, id := range order {
    users = append(users, *index[id])
}
```

Cần cân nhắc các hạn chế của JOIN với quan hệ one-to-many:

- **Dòng bị nhân bản:** cột của bảng cha được gửi lặp lại, làm tăng lượng dữ liệu truyền đi, đặc biệt khi bảng cha có nhiều cột hoặc cột văn bản lớn. Nếu JOIN đồng thời hai bảng con độc lập, số dòng bằng tích của chúng (user có 3 bài viết và 4 đơn hàng sinh ra 12 dòng).
- **Phân trang:** `LIMIT 20` áp dụng cho số dòng sau JOIN, không phải số user, nên có thể cắt giữa chừng danh sách bài viết của một user. Cần phân trang user trước rồi mới nạp dữ liệu con, hoặc dùng `Preload`.
- **`INNER JOIN` làm mất bản ghi cha không có bản ghi con:** trên bộ dữ liệu mẫu, `INNER JOIN` chỉ trả về 90 trong 100 user. Nếu cần giữ đủ user, phải dùng `LEFT JOIN`.

### Chỉ lấy dữ liệu cần thiết

Dù dùng cách nào ở trên, vẫn nên tối thiểu hóa lượng dữ liệu mỗi query lấy về: chỉ chọn các cột response thực sự dùng, phân trang danh sách bản ghi cha trước khi nạp quan hệ, và không nạp các association mà response không trả về. Một query gộp nhưng lấy toàn bộ cột và toàn bộ bản ghi con vẫn có thể tốn tài nguyên hơn cần thiết.

---

## Tổng kết

**N+1 Query Problem** xảy ra khi application lấy một tập bản ghi bằng một query, rồi thực hiện thêm query riêng cho từng bản ghi để truy xuất dữ liệu liên quan. Vấn đề làm số query tăng theo quy mô dữ liệu, tạo thêm network round trip và tải xử lý database.

Những cách khắc phục quan trọng nhất là:

- **Eager Loading:** Chủ động tải association theo nhóm, ví dụ `Preload()` trong GORM.
- **Batch Query:** Dùng `IN (...)` hoặc cách truy vấn theo nhóm để lấy dữ liệu cho nhiều bản ghi cùng lúc.
- **JOIN:** Kết hợp bảng trong một truy vấn khi cấu trúc kết quả và quan hệ phù hợp.
- **Query tối thiểu:** Chỉ lấy dữ liệu mà response thực sự cần.
- **Logging và EXPLAIN:** Kiểm tra query thực tế và kế hoạch thực thi thay vì đoán.

Bảng dưới đây giúp chọn cách xử lý theo tình huống:

| Cách                      | Số query                                                    | Phù hợp khi                                                  | Lưu ý                                                                     |
| :------------------------ | :---------------------------------------------------------- | :----------------------------------------------------------- | :------------------------------------------------------------------------ |
| Eager Loading (`Preload`) | 1 query cho bảng gốc, cộng 1 query cho mỗi tầng association | Quan hệ one-to-many, many-to-many; muốn code ngắn gọn        | Nạp toàn bộ bản ghi con vào bộ nhớ; danh sách ID lớn tạo câu `IN` rất dài |
| Batch Query thủ công      | 2 (hoặc 1 cộng số batch)                                    | SQL thuần, tầng repository, cần kiểm soát hoàn toàn câu lệnh | Tự gom nhóm; phải xử lý tập ID rỗng và giới hạn tham số                   |
| JOIN                      | 1                                                           | Quan hệ many-to-one, one-to-one; kết quả cần dạng phẳng      | One-to-many nhân bản dòng, khó phân trang, cần gom nhóm                   |

---

## Mở rộng

Các mục dưới đây không được áp dụng vào nội dung chính vì chúng là lựa chọn thiết kế hoặc công cụ ngoài phạm vi bài gốc. Mỗi mục nêu đánh đổi để bạn tự quyết định.

### 1. Giới hạn số bản ghi con của mỗi bản ghi cha

Ví dụ chỉ cần 3 bài viết mới nhất của mỗi user. `Preload` và Batch Query ở trên đều lấy toàn bộ bài viết.

| Phương án                                                                 | Ưu điểm                                                 | Nhược điểm                                                                |
| :------------------------------------------------------------------------ | :------------------------------------------------------ | :------------------------------------------------------------------------ |
| Nạp toàn bộ rồi cắt trong application                                     | Đơn giản, dùng được ngay với `Preload`                  | Lãng phí bộ nhớ và băng thông khi mỗi user có nhiều bản ghi con           |
| Window function (`ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY ...)`) | Một query, chỉ lấy đúng số dòng cần                     | SQL phức tạp hơn, ORM thường không hỗ trợ trực tiếp nên phải viết SQL thô |
| `LATERAL JOIN` (PostgreSQL)                                               | Rõ ràng, tận dụng được index để lấy top-N cho từng user | Không có ở mọi database; cú pháp ít quen thuộc                            |

### 2. Tự động gom truy vấn bằng DataLoader (liên quan API GraphQL)

Với GraphQL, mỗi resolver chạy độc lập nên N+1 rất dễ xuất hiện. Mẫu DataLoader gom các yêu cầu phát sinh trong cùng một lượt xử lý thành một query theo nhóm.

| Phương án                                   | Ưu điểm                                                                        | Nhược điểm                                                                       |
| :------------------------------------------ | :----------------------------------------------------------------------------- | :------------------------------------------------------------------------------- |
| Gọi `Preload` ở tầng lấy dữ liệu ngoài cùng | Đơn giản, không cần thư viện thêm                                              | Phải biết trước resolver nào sẽ cần association nào; dễ nạp thừa                 |
| DataLoader theo từng request                | Tự gom theo nhu cầu thực tế của từng resolver, kèm cache trong phạm vi request | Thêm một tầng trừu tượng và vòng đời đối tượng theo request cần quản lý cẩn thận |

### 3. Gom dữ liệu con ngay trong database bằng hàm tổng hợp JSON

Thay vì trả nhiều dòng lặp như JOIN, database trả về mỗi user một dòng với mảng bài viết (ví dụ `json_agg` trong PostgreSQL, `JSON_ARRAYAGG` trong MySQL).

| Phương án                  | Ưu điểm                                                                      | Nhược điểm                                                                                                  |
| :------------------------- | :--------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| `Preload` hoặc Batch Query | Không phụ thuộc cú pháp riêng của từng database, ánh xạ trực tiếp vào struct | Cần hai query, application tự gom nhóm                                                                      |
| Hàm tổng hợp JSON          | Một query, không nhân bản dòng cha                                           | Phải parse JSON ở application, phụ thuộc cú pháp từng database, kém thuận lợi khi cần kiểu dữ liệu chặt chẽ |

### 4. Viết truy vấn gộp tường minh bằng công cụ sinh code từ SQL (ví dụ sqlc)

Với cách tiếp cận này, N+1 không còn "tự xuất hiện" từ cơ chế của ORM, mà người viết quyết định mỗi truy vấn. Ví dụ với PostgreSQL có thể viết `WHERE user_id = ANY($1::bigint[])` để nhận danh sách ID.

| Phương án                                | Ưu điểm                                                          | Nhược điểm                                                                    |
| :--------------------------------------- | :--------------------------------------------------------------- | :---------------------------------------------------------------------------- |
| ORM với `Preload`                        | Ít code, đủ nhanh cho đa số trường hợp                           | Câu lệnh sinh ra phụ thuộc cơ chế của ORM, cần kiểm tra log để biết chính xác |
| SQL tường minh và sinh code (ví dụ sqlc) | Kiểm soát hoàn toàn câu lệnh, kiểu dữ liệu an toàn khi biên dịch | Phải tự viết bước gom nhóm; mỗi kiểu truy vấn mới cần thêm một câu SQL        |
