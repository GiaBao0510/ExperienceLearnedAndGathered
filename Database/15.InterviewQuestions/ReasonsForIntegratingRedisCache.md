# Lý do tích hợp Redis cache vào hệ thống

Tài liệu giải thích vì sao hệ thống backend nên tích hợp Redis làm lớp cache, đồng thời so sánh mức chịu tải và vai trò của Redis với PostgreSQL và MongoDB. Nội dung chia thành ba phần: lý do dùng Redis, so sánh với PostgreSQL, so sánh với MongoDB.

![](https://images.viblo.asia/d302f967-c0f2-4228-b9d3-eaab7a4b2c35.png)

---

## 1. Tại sao dùng Redis?

Redis là kho dữ liệu dạng key-value lưu trên RAM, thường được đặt phía trước cơ sở dữ liệu chính (ví dụ PostgreSQL) làm lớp cache. Lý do chính để tích hợp:

![](https://images.viblo.asia/d797d844-7e90-4c1f-98cb-9acc6e31ba9a.png)

- **Giảm tải cho cơ sở dữ liệu.** Thay vì mọi request từ client đều đổ vào DB, các dữ liệu được đọc nhiều sẽ được Redis trả lời trực tiếp, DB chỉ phải xử lý phần còn lại.
- **Tốc độ truy vấn rất cao.** Dữ liệu nằm trên RAM nên mỗi thao tác đọc/ghi đơn giản chỉ tốn một phần nhỏ của một mili-giây.
- **Phù hợp với dữ liệu được đọc thường xuyên và ít thay đổi.** Ví dụ danh mục sản phẩm, cấu hình hệ thống, thông tin hồ sơ người dùng. Dữ liệu thay đổi liên tục sẽ làm cache nhanh chóng lỗi thời và giảm hiệu quả.
- **Dữ liệu cache thường có thời hạn (TTL).** Khi hết hạn, khóa tự bị xóa, giúp giới hạn thời gian dữ liệu cũ tồn tại và tránh phình bộ nhớ.
- **Quản lý session tập trung.** Khi chạy nhiều server (nhiều node), mọi node cùng đọc session từ Redis, nên người dùng không bị đăng xuất khi request được chuyển sang node khác.

### Những điều cần lưu ý khi dùng Redis làm cache

Phần này là bổ sung, vì bản gốc chỉ nêu lợi ích mà chưa nêu các vấn đề phải xử lý khi vận hành.

| Vấn đề | Mô tả | Hướng xử lý thường dùng |
| :--- | :--- | :--- |
| Cache-aside | Ứng dụng đọc cache trước; nếu không có (cache miss) thì đọc DB rồi ghi lại vào cache | Mẫu phổ biến nhất, ứng dụng kiểm soát toàn bộ logic |
| Dữ liệu lỗi thời (stale) | Dữ liệu trong DB đã đổi nhưng cache vẫn giữ giá trị cũ | Xóa hoặc cập nhật cache khi ghi vào DB; đặt TTL hợp lý |
| Cache stampede | Một khóa nóng hết hạn, nhiều request cùng lúc đổ vào DB để nạp lại | Khóa khi nạp lại (chỉ một request nạp), cộng thêm độ lệch ngẫu nhiên vào TTL |
| Cache penetration | Truy vấn khóa không tồn tại trong DB nên không bao giờ được cache, luôn đi xuống DB | Cache kết quả rỗng với TTL ngắn, hoặc dùng Bloom filter |
| Đầy bộ nhớ | RAM hữu hạn nên Redis phải loại bớt khóa | Đặt `maxmemory` và chính sách loại bỏ (`maxmemory-policy`, ví dụ `allkeys-lru`) |
| Mất dữ liệu khi khởi động lại | Dữ liệu chỉ nằm trên RAM | Bật RDB hoặc AOF nếu cần phục hồi; với cache thuần túy, coi Redis là nơi có thể mất dữ liệu và luôn có DB làm nguồn gốc |

---

## 2. So sánh sức chịu tải của PostgreSQL và Redis

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQNq4UvkBnIih0ZJ6E7vW37oq4O4mY7m8MmrNWY0hLpWqBoANKBpzF6uew&s=10)

Trước hết cần nhìn nhận đúng bản chất: hai hệ thống này không thay thế nhau mà bổ trợ nhau. PostgreSQL là cơ sở dữ liệu quan hệ lưu bền vững trên đĩa; Redis là kho dữ liệu trên RAM thường dùng làm cache. Việc so sánh nhằm giải thích vì sao đặt Redis phía trước PostgreSQL.

Sức chịu tải của cả hai không có con số cố định, vì phụ thuộc vào phần cứng (RAM, CPU, SSD), cấu hình, kích thước dữ liệu và kiểu truy vấn. Vì vậy cần xem xét cấu hình phần cứng cụ thể trước khi so sánh số liệu.

- **Độ trễ và thông lượng (throughput).** Redis lưu dữ liệu trên RAM nên một thao tác đọc/ghi đơn giản thường có độ trễ khoảng 0,1 - 0,5 ms (tính cả độ trễ mạng trong cùng trung tâm dữ liệu) và một instance xử lý được từ vài chục nghìn đến hàng trăm nghìn request/giây. PostgreSQL thường mất khoảng 1 - 5 ms cho truy vấn có index tốt, và dễ chạm ngưỡng CPU/I/O sớm hơn khi tải cao liên tục.
- **Kết nối đồng thời.** PostgreSQL tạo một process riêng cho mỗi kết nối, mỗi kết nối tốn bộ nhớ (thường vào khoảng vài MB đến hơn 10 MB tùy cấu hình và truy vấn) cùng chi phí quản lý process, nên thường cần thêm bộ gom kết nối (connection pooler) như PgBouncer khi có nhiều kết nối. Redis dùng mô hình vòng lặp sự kiện (event loop) nên xử lý số lượng lớn kết nối nhẹ hơn nhiều cho các thao tác ngắn.
- **Dung lượng và chi phí lưu trữ.** PostgreSQL phù hợp với tập dữ liệu lớn nhờ lưu trên đĩa/SSD (kết hợp bộ nhớ đệm trên RAM). Redis phụ thuộc RAM nên dữ liệu càng lớn thì chi phí phần cứng càng cao.
- **Độ phức tạp truy vấn và ACID.** PostgreSQL mạnh về JOIN, lọc, tổng hợp phức tạp và giao dịch ACID đầy đủ. Redis không có truy vấn quan hệ phức tạp; giao dịch của Redis (`MULTI`/`EXEC`) đảm bảo các lệnh chạy liền nhau không bị xen kẽ nhưng không có rollback như RDBMS: nếu một lệnh trong giao dịch lỗi, các lệnh còn lại vẫn được thực thi.

---

## 3. So sánh sức chịu tải của MongoDB và Redis

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRL-ttw-y83y5bSrAvfUVT3NSaPkvMHsIQBP3DP6wFSCH-I6AMdfPf7FGA&s=10)

Tương tự phần trên, MongoDB là cơ sở dữ liệu tài liệu (document) lưu bền vững trên đĩa, còn Redis chủ yếu là kho dữ liệu trên RAM.

**Tóm tắt:** Redis vượt trội về thông lượng (RPS) và độ trễ nhờ lưu dữ liệu trên RAM, nhưng bị giới hạn bởi dung lượng RAM. Ngược lại, MongoDB lưu trên đĩa (kèm bộ nhớ đệm WiredTiger trên RAM) nên chứa được lượng dữ liệu lớn hơn nhiều với chi phí rẻ hơn mỗi GB, nhưng tốc độ xử lý request/giây thấp hơn và chậm đi rõ rệt khi dữ liệu thường dùng (working set) vượt quá phần cache trên RAM.

- **Thông lượng và độ trễ (Throughput và Latency):**
  - **Redis:** Thao tác trực tiếp trên bộ nhớ nên tốc độ xử lý của lệnh ở mức micro-giây; độ trễ đầu cuối thường dưới 1 ms do còn tính độ trễ mạng. Một instance có thể đạt hàng trăm nghìn lệnh/giây, và hàng triệu lệnh/giây khi dùng pipeline hoặc mở rộng bằng Redis Cluster, tùy hạ tầng. Trên các tác vụ đọc/ghi đơn giản khi dữ liệu nằm trên RAM, Redis nhanh hơn MongoDB rõ rệt.
  - **MongoDB:** Nhanh khi working set nằm gọn trong cache WiredTiger, nhưng phải tốn thêm chi phí xử lý BSON, index, journal/ghi đĩa và truy vấn phức tạp, nên thông lượng thấp hơn ở các workload tần suất cao.
- **Dung lượng dữ liệu (Data Volume):**
  - **Redis:** Tổng dữ liệu bị giới hạn bởi RAM khả dụng (cộng thêm phần dự trữ cho sao chép, snapshot). Dữ liệu lớn sẽ tốn rất nhiều chi phí RAM. Riêng mỗi giá trị kiểu string có kích thước tối đa 512 MB.
  - **MongoDB:** Tổng dữ liệu bị giới hạn bởi dung lượng đĩa, phù hợp lưu tập dữ liệu lớn dài hạn với chi phí tiết kiệm hơn trên mỗi GB. Riêng mỗi document có kích thước tối đa 16 MB.
- **Mở rộng quy mô (Scaling):**
  - **Redis:** Dùng Redis Cluster (chia khóa vào 16.384 hash slot trên nhiều node) để tăng cả dung lượng RAM lẫn thông lượng.
  - **MongoDB:** Dùng Replica Set chủ yếu để đảm bảo tính sẵn sàng cao và dự phòng; đọc từ node phụ (secondary) có thể tăng khả năng đọc nhưng chấp nhận dữ liệu có thể trễ so với node chính. Kết hợp Sharding để chia nhỏ dữ liệu lớn và phân tán tải ghi.

---

## Đề xuất mở rộng

Các mục dưới đây là lựa chọn kiến trúc hoặc công nghệ, không được áp dụng vào nội dung chính. Mỗi mục nêu đánh đổi để bạn tự quyết định.

### 1. Chiến lược cache

| Phương án | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- |
| Cache-aside (nêu ở phần 1) | Đơn giản, ứng dụng kiểm soát hoàn toàn; DB vẫn hoạt động khi Redis lỗi | Lần đọc đầu tiên luôn chậm; có thể lỗi thời nếu quên xóa cache khi ghi |
| Write-through | Cache luôn khớp với DB sau mỗi lần ghi | Mỗi lần ghi phải ghi hai nơi, tăng độ trễ ghi; cache chứa cả dữ liệu ít được đọc |
| Write-behind | Ghi rất nhanh, gom nhiều lần ghi vào DB | Có thể mất dữ liệu nếu Redis lỗi trước khi ghi xuống DB; triển khai phức tạp |

### 2. Dùng Redis làm session store hay lưu session trong DB

| Phương án | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- |
| Redis | Truy cập nhanh, TTL tự hết hạn phiên | Mất phiên nếu Redis mất dữ liệu mà không bật lưu bền vững; phải vận hành thêm một thành phần |
| Lưu trong cơ sở dữ liệu quan hệ | Bền vững, không cần thêm hạ tầng | Mỗi request đều đọc DB, tăng tải; phải tự dọn phiên hết hạn |
| Token không trạng thái (JWT) | Không cần lưu phiên phía server | Khó thu hồi token trước hạn; token lớn hơn; cần quản lý thời hạn và xoay vòng |

### 3. Lựa chọn kho dữ liệu trên RAM

| Phương án | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- |
| Redis | Phổ biến nhất, hệ sinh thái và tài liệu phong phú, nhiều kiểu dữ liệu | Cần kiểm tra điều khoản giấy phép của phiên bản đang dùng, vì giấy phép của Redis đã thay đổi trong những năm gần đây |
| Valkey (nhánh phát triển từ Redis, mã nguồn mở) | Tương thích giao thức với Redis, giấy phép cho phép nhiều bên sử dụng | Hệ sinh thái nhỏ hơn; có thể khác biệt tính năng theo thời gian |
| Memcached | Rất đơn giản và nhẹ, phù hợp cache key-value thuần túy | Ít kiểu dữ liệu, không có lưu bền vững hay cấu trúc phức tạp như Redis |

> **Ghi chú:** Phần giấy phép và quan hệ giữa Redis và Valkey có thể đã thay đổi; trước khi quyết định cần kiểm tra điều khoản của phiên bản cụ thể mà bạn dự định dùng.
