Tại sao dùng redis? => 
Redis giúp giảm tài cho DB. giúp cho số lượng req từ client thay vì đổ hết lên DB thì ở đây có redis chịu tải giúp. Và đồng thời redis có tốc độ truy vấn cực cao do dữ liệu nằm trên ram
Redis ở đây chủ yếu sẽ lưu trữ thông tin dữ liệu thường được truy cập và ít thay đổi hay cập nhập
Dữ liệu lưu trên redis thường sẽ có thời hạn (TTL)
Quản lý session tập trung: Khi chạy nhiều server, mọi server cùng đọc session ở Redis nên người dùng không bị văng đăng nhập khi đổi node

Ví dụ thấy có postgresDB chịu tải được bao nhiêu? Và redis chịu tải được bao nhiêu?
- Về việc so sức chịu tải của cả postgreSQL và redis, thì trước tiên sẽ xem xét về mặt cấu hình phần cứng của cả hai trước là như thế nào? Vì sức chịu tải của cả hai không có con số cố định vì nó phụ thuộc vào phần cứng (RAM, CPU, SSD)
- Độ trễ & Thông lượng (Throughput): Redis lưu dữ liệu trên RAM nên đọc/ghi chỉ khoảng 0,1 - 0,5 ms và xử lý được hàng trăm nghìn request/giây. PostgreSQL thường mất khoảng 1 - 5 ms cho truy vấn có index tốt và dễ chạm ngưỡng CPU/I/O sớm hơn khi tải cao liên tục
- Kết nối đồng thời: Mỗi kết nối trực tiếp tới PostgreSQL tốn khoảng ~10 MB RAM và chi phí quản lý process/thread cao, nên thường cần thêm PgBouncer khi có nhiều kết nối. Redis xử lý kết nối nhẹ hơn nhiều cho các thao tác ngắn
- Dung lượng & Chi phí lưu trữ: PostgreSQL tối ưu cho tập dữ liệu lớn nhờ lưu trên đĩa/SSD (kết hợp cache RAM). Redis phụ thuộc RAM nên dữ liệu càng lớn thì chi phí phần cứng càng cao
- Độ phức tạp truy vấn & ACID: PostgreSQL mạnh về JOIN, lọc/tổng hợp phức tạp và giao dịch ACID đầy đủ. Redis không có truy vấn quan hệ phức tạp hay rollback giao dịch đầy đủ như RDBMS

Vậy thấy MongoDB thì sao? So sức chịu tải của mongoDB so với redis?
- Redis chịu tải request (RPS/throughput) và độ trễ thấp vượt trội so với MongoDB nhờ lưu dữ liệu trên RAM, nhưng lại bị giới hạn dung lượng theo kích thước RAM. Ngược lại, MongoDB lưu trên ổ đĩa (kèm cache RAM WiredTiger) nên chịu được lượng dữ liệu lớn hơn nhiều với chi phí rẻ hơn, nhưng tốc độ xử lý request/giây thấp hơn và chậm hẳn khi dữ liệu vượt khỏi phần cache RAM.
- Thông lượng & độ trễ (Throughput & Latency):
  - Redis: Xử lý cực nhanh (mức micro-giây, có thể đạt hàng triệu request/giây tùy hạ tầng và Redis Cluster) vì thao tác trực tiếp trên bộ nhớ. Một số benchmark cơ bản ghi nhận Redis nhanh hơn MongoDB rõ rệt trên các tác vụ đọc/ghi đơn giản khi dữ liệu nằm trên RAM.
  - MongoDB: Nhanh khi working set nằm gọn trong cache WiredTiger, nhưng có thêm chi phí parse BSON, index, journal/disk và xử lý truy vấn phức tạp nên thông lượng thấp hơn ở các workload tần suất cao.
- Dung lượng dữ liệu (Data Volume):
  - Redis: Giới hạn cứng bởi RAM (tối đa 512 MB cho mỗi string/key). Dữ liệu lớn sẽ tốn rất nhiều tiền RAM.
  - MongoDB: Giới hạn bởi ổ đĩa (tối đa 16 MB cho mỗi document), phù hợp lưu tập dữ liệu lớn dài hạn với chi phí tiết kiệm hơn trên mỗi GB. [1, 2, 3, 4]
- Mở rộng quy mô (Scaling):
  - Redis: Dùng Redis Cluster (chia 16,384 hash slots) để tăng cả RAM lẫn thông lượng.
  - MongoDB: Dùng Replica Set (tăng khả năng đọc và dự phòng) kết hợp Sharding để chia nhỏ dữ liệu lớn và tải ghi
