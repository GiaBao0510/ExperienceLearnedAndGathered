Một số sai lầm khi thiết kế cơ sở dữ liệu và viết câu lệnh SQL không gây vấn đề ngay, nhưng làm hiệu năng suy giảm dần khi dữ liệu tăng. Các triệu chứng thường gặp:

1. Lúc mới triển khai, hệ thống chạy nhanh. Dữ liệu càng nhiều, hệ thống càng chậm.
2. Tăng tài nguyên (RAM, CPU, SSD) chỉ cải thiện tạm thời, vì khối lượng công việc thừa vẫn còn và tiếp tục tăng theo dữ liệu.
3. Phải khởi động lại thường xuyên. Khởi động lại có thể giải phóng kết nối hoặc tiến trình đang kẹt, nhưng không sửa được câu lệnh chậm.
4. Lập trình viên được yêu cầu tối ưu nhưng không biết bắt đầu từ đâu.

Bài viết này phân tích một nguyên nhân phổ biến: câu lệnh thực hiện Full Table Scan ngoài ý muốn trên bảng lớn. Các ví dụ chính dùng PostgreSQL, có đối chiếu với MySQL và SQL Server.

## Full Table Scan là gì?

Full Table Scan (quét toàn bảng; PostgreSQL gọi là Sequential Scan, viết tắt Seq Scan) là cách hệ quản trị cơ sở dữ liệu (DBMS) đọc lần lượt toàn bộ bảng và kiểm tra điều kiện lọc trên từng dòng, thay vì dùng chỉ mục (index) để đi thẳng đến các dòng cần tìm. Index là một cấu trúc dữ liệu phụ, sắp xếp theo giá trị cột, tương tự mục lục của một cuốn sách.

DBMS không đọc từng dòng riêng lẻ từ ổ đĩa mà đọc theo trang (page hoặc block), là đơn vị lưu trữ có kích thước cố định, mặc định 8 KB ở PostgreSQL và SQL Server, 16 KB ở MySQL InnoDB. Khi quét toàn bảng, mọi trang chứa dữ liệu của bảng đều phải được xử lý, dù kết quả chỉ có 1 dòng. Trang nào đã nằm sẵn trong bộ nhớ đệm (buffer cache) thì không phải đọc lại từ đĩa, nhưng vẫn tốn CPU để kiểm tra.

---

### Full Table Scan có thực sự cần loại bỏ không?

Không phải lúc nào cũng cần. Query Optimizer (bộ tối ưu hóa truy vấn) có thể chủ động chọn Full Table Scan khi đó là phương án rẻ nhất:

- Bảng rất nhỏ: đọc thẳng vài trang rẻ hơn duyệt cây index rồi quay lại đọc bảng.
- Truy vấn lấy phần lớn dữ liệu: với mỗi dòng tìm thấy trong index, DBMS thường phải quay về bảng để lấy các cột còn lại (SQL Server gọi là Key Lookup). Khi số dòng lớn, tổng chi phí tra cứu ngược này cao hơn quét bảng một lần. Không có ngưỡng tỷ lệ cố định; điểm chuyển đổi phụ thuộc vào độ rộng dòng, cách dữ liệu sắp xếp trên đĩa, phần cứng và cấu hình.
- Tác vụ phân tích: OLAP (xử lý phân tích, báo cáo) và ETL (trích xuất, biến đổi, nạp dữ liệu theo lô) thường phải đọc phần lớn hoặc toàn bộ tập dữ liệu.

Full Table Scan đáng lo nhất khi xảy ra ngoài dự kiến trên hệ thống OLTP (xử lý giao dịch trực tuyến, nhiều truy vấn ngắn chạy đồng thời), trên bảng lớn và lặp lại với tần suất cao. Khi đó nó tiêu tốn CPU, I/O (đọc/ghi đĩa) và đẩy dữ liệu hữu ích ra khỏi bộ nhớ đệm, kéo chậm cả các truy vấn khác.

---

## Cơ chế hoạt động của Query Optimizer khi quyết định Full Table Scan

### 1. Vai trò của Query Optimizer (Bộ tối ưu hóa truy vấn)

Trước khi chạy một câu SQL, DBMS phân tích câu lệnh và để Query Optimizer (PostgreSQL gọi là Query Planner) so sánh nhiều cách thực hiện. Mỗi cách là một Execution Plan (kế hoạch thực thi). Theo mô hình CBO (Cost-Based Optimization, tối ưu dựa trên chi phí), Optimizer chọn kế hoạch có chi phí ước lượng thấp nhất. Đây là ước lượng, nên có thể sai. Một số DBMS còn lưu lại kế hoạch để dùng cho các lần chạy sau (plan cache).

### 2. Cost-Based Optimization: Khi nào Optimizer "chọn" quét toàn bảng?

Chi phí được ước lượng từ số trang phải đọc, số dòng phải xử lý và hai kiểu truy cập đĩa:

- Sequential I/O (đọc tuần tự): đọc các trang nằm liền nhau.
- Random I/O (đọc ngẫu nhiên): nhảy đến các trang nằm rải rác.

Yếu tố quyết định là độ chọn lọc (selectivity) của điều kiện lọc. Điều kiện chọn lọc cao chỉ giữ lại ít dòng (ví dụ tìm theo email), rất hợp với index. Điều kiện chọn lọc thấp giữ lại phần lớn bảng (ví dụ lọc theo trạng thái mà 90% dòng cùng giá trị), khi đó quét tuần tự thường rẻ hơn Index Seek (đi theo cây index đến đúng vị trí cần tìm) kèm rất nhiều lần tra cứu ngẫu nhiên.

Đọc ngẫu nhiên chậm hơn đọc tuần tự rất nhiều trên ổ HDD; khoảng cách này nhỏ hơn đáng kể trên SSD. PostgreSQL mô tả chênh lệch bằng hai tham số `seq_page_cost` (mặc định 1) và `random_page_cost` (mặc định 4). Trên SSD, người quản trị thường hạ `random_page_cost`, nhưng cần đo trước và sau khi đổi.

Ngoài "quét toàn bảng" và "Index Scan" còn có phương án trung gian. PostgreSQL có Bitmap Heap Scan: dùng index để lập danh sách các trang cần đọc, rồi đọc các trang đó theo thứ tự vật lý. Heap là tên gọi vùng lưu dữ liệu chính của bảng.

### 3. Sự chi phối của Table Statistics (Thống kê dữ liệu)

Table Statistics là thông tin tóm tắt về dữ liệu: số dòng, số giá trị khác nhau, tỷ lệ giá trị NULL, phân bố giá trị của từng cột. Optimizer dựa vào đó để ước lượng mỗi điều kiện lọc sẽ giữ lại bao nhiêu dòng. Ước lượng này gọi là cardinality estimation.

PostgreSQL (qua autovacuum), MySQL InnoDB và SQL Server đều tự cập nhật thống kê khi dữ liệu thay đổi đủ nhiều. Tuy vậy, ngay sau một đợt import lớn, thống kê có thể chưa kịp cập nhật, khiến Optimizer chọn sai: quét toàn bảng khi nên dùng index, hoặc ngược lại.

---

## Các nguyên nhân phổ biến nhất gây ra Full Table Scan

### Thiếu Index hoặc Index không phù hợp

Đây là nguyên nhân thường gặp nhất: cột dùng để lọc (WHERE) hoặc nối bảng (JOIN) không có index, hoặc có index nhưng thứ tự cột không phù hợp với điều kiện lọc. Index trên cột sắp xếp (ORDER BY) giúp tránh bước sắp xếp, nhất là khi đi cùng LIMIT.

### Không đảm bảo tính SARGable (Sử dụng hàm trên cột)

SARGable (Search ARGument ABLE) mô tả một điều kiện lọc viết theo dạng DBMS có thể dùng index để thu hẹp phạm vi tìm kiếm. Index lưu giá trị gốc của cột, không lưu kết quả của hàm áp lên cột đó.

```sql
-- Không SARGable (cú pháp MySQL, SQL Server)
WHERE YEAR(created_at) = 2026

-- SARGable
WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01'
```

PostgreSQL không có hàm `YEAR()`, câu tương đương là `EXTRACT(YEAR FROM created_at) = 2026`. Nếu buộc phải lọc theo biểu thức, có thể tạo index trên chính biểu thức đó (expression index ở PostgreSQL, functional index ở MySQL 8.0.13 trở lên, index trên computed column ở SQL Server).

Ép kiểu ngầm cũng gây lỗi tương tự. Ví dụ, so sánh cột chuỗi với một số trong MySQL làm index trên cột đó không được dùng để tìm kiếm.

### Toán tử LIKE với Wildcard ở đầu chuỗi (%keyword)

Wildcard là ký tự đại diện; `%` khớp với chuỗi bất kỳ. Index kiểu B-Tree (cây cân bằng, lưu giá trị theo thứ tự) tìm được theo tiền tố, tức phần đầu chuỗi. Với `WHERE ten LIKE '%nguyen'`, DBMS không biết chuỗi bắt đầu bằng gì nên không thể thu hẹp phạm vi tìm trong cây.

Lưu ý với PostgreSQL: nếu database không dùng collation "C" (collation là quy tắc so sánh và sắp xếp chuỗi), ngay cả `LIKE 'nguyen%'` cũng cần index khai báo `text_pattern_ops` hoặc `varchar_pattern_ops`. Với tìm kiếm chứa chuỗi (`'%nguyen%'`), xem extension `pg_trgm` (lập index theo các cụm 3 ký tự).

### Bảng có kích thước quá nhỏ (Small Tables)

Như đã nêu ở trên, với bảng chỉ có vài trang dữ liệu, quét toàn bảng thường rẻ hơn tra cứu qua index. Đây là hành vi bình thường, không cần khắc phục.

### Lạm dụng SELECT * và thiếu điều kiện lọc

Cần tách hai vấn đề:

- Thiếu điều kiện WHERE (và không có LIMIT): truy vấn yêu cầu mọi dòng, nên phải đọc toàn bộ dữ liệu.
- `SELECT *`: không tự gây Full Table Scan. Truy vấn lọc theo khóa chính vẫn dùng index bình thường. Tác hại của nó là truyền nhiều dữ liệu thừa và làm mất khả năng dùng Covering Index (index chứa đủ mọi cột truy vấn cần), khiến chi phí dùng index tăng và Optimizer dễ chuyển sang quét bảng hơn.

### Thống kê dữ liệu lỗi thời

Sau khi INSERT, UPDATE hoặc DELETE khối lượng lớn, phân bố dữ liệu thay đổi. Nếu thống kê chưa phản ánh thay đổi đó, Optimizer có thể chọn kế hoạch kém. Cập nhật thủ công bằng:

|DBMS|Lệnh|
|---|---|
|PostgreSQL|`ANALYZE ten_bang;`|
|MySQL|`ANALYZE TABLE ten_bang;`|
|SQL Server|`UPDATE STATISTICS schema.ten_bang;`|


---

## Cách phát hiện Full Table Scan qua Execution Plan

Không nên đoán nguyên nhân. Hãy đọc Execution Plan, bản mô tả từng bước DBMS thực hiện truy vấn.

### Sử dụng lệnh EXPLAIN / EXPLAIN ANALYZE (PostgreSQL, MySQL)

- `EXPLAIN` chỉ hiển thị kế hoạch dự kiến, không chạy câu lệnh.
- `EXPLAIN ANALYZE` chạy câu lệnh thật rồi báo số liệu thực tế. Với INSERT, UPDATE, DELETE, dữ liệu sẽ bị thay đổi. Nếu cần thử trên PostgreSQL, đặt trong transaction rồi `ROLLBACK`.
- PostgreSQL: dùng `EXPLAIN (ANALYZE, BUFFERS)` để thấy thêm số trang đã đọc. `Seq Scan` trên một bảng là quét toàn bảng đó. Các bước quét thường nằm ở lớp trong cùng (nút lá) của cây kế hoạch, không phải ở trên cùng.
- MySQL: dùng `EXPLAIN <query>` và xem cột `type`. `ALL` là quét toàn bảng. `index` là quét toàn bộ cây index, cũng cần lưu ý. `EXPLAIN ANALYZE` có từ MySQL 8.0.18.

### Phân tích qua Actual Execution Plan trong SQL Server (SSMS)

SQL Server Management Studio (SSMS) hiển thị kế hoạch dưới dạng đồ họa; mỗi bước là một nút (operator). Hai nút cần chú ý:

- Table Scan: quét toàn bộ một bảng heap (bảng không có Clustered Index, tức index quyết định cách lưu chính dữ liệu của bảng).
- Clustered Index Scan: đọc các trang lá của Clustered Index, cũng chính là dữ liệu bảng. Nếu nó đọc hết các trang lá thì tương đương Full Table Scan. Một số truy vấn có TOP hoặc ORDER BY có thể dừng sớm.

### Giải mã các chỉ số (Metrics) quan trọng

- Cost (chi phí): đơn vị ước lượng tương đối của Optimizer, không phải thời gian. PostgreSQL ghi dạng `cost=khởi_động..tổng`, chi phí của nút cha đã gồm nút con. SSMS hiển thị thêm tỷ lệ phần trăm của từng nút.
- Số dòng đọc và số dòng trả về: đọc 1.000.000 dòng để trả về 5 dòng là dấu hiệu rõ của lãng phí. PostgreSQL thể hiện qua `Rows Removed by Filter`. MySQL có cột `rows` (ước lượng số dòng phải đọc). SQL Server có `Number of Rows Read`.
- Ước lượng và thực tế: so `rows` dự kiến với `actual ... rows`. Lệch nhiều lần thường do thống kê.
- `loops`: ở PostgreSQL, `actual time` và `rows` là trung bình mỗi lần lặp. Muốn biết tổng phải nhân với `loops`.
- `Buffers`: `hit` là trang lấy từ bộ nhớ đệm của PostgreSQL, `read` là trang phải đọc từ ngoài bộ đệm (đĩa hoặc cache của hệ điều hành).

---

#### **Vấn Đề: Query Trên Bảng Lớn Bị Chậm Do Full Scan**

**Scenario:**  
Bảng `transactions` chứa 10 triệu giao dịch, với các cột:

- `transaction_id` (PK, khóa chính)
- `user_id`
- `amount`
- `created_at` (kiểu `timestamp`)

Truy vấn tính tổng tiền theo người dùng trong quý 1/2024:

```sql
SELECT user_id, SUM(amount)
FROM transactions
WHERE created_at >= '2024-01-01'
  AND created_at <  '2024-04-01'
GROUP BY user_id;
```

Dữ liệu thử để bạn tự chạy lại:

```sql
CREATE TABLE transactions (
  transaction_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id        int           NOT NULL,
  amount         numeric(12,2) NOT NULL,
  created_at     timestamp     NOT NULL
);

-- 10 triệu dòng, chèn theo thứ tự thời gian, trải đều 1011 ngày
INSERT INTO transactions (user_id, amount, created_at)
SELECT (random() * 14999)::int + 1,
       round((random() * 1000)::numeric, 2),
       timestamp '2023-01-01' + g * (interval '1011 days' / 10000000)
FROM generate_series(0, 9999999) AS g;

VACUUM ANALYZE transactions;

-- Tắt xử lý song song và biên dịch JIT để kế hoạch dễ đọc
SET max_parallel_workers_per_gather = 0;
SET jit = off;
```

Môi trường đo: PostgreSQL 16, máy 2 CPU, 8 GB RAM. Số liệu lấy ở lần chạy thứ hai. Thời gian trên máy của bạn sẽ khác; điều cần so sánh là loại thao tác, số trang đọc và mức chênh lệch.

#### **Phân Tích Execution Plan**

##### **Bước 1: Chạy** `EXPLAIN (ANALYZE, BUFFERS)` (PostgreSQL)

```
HashAggregate  (cost=227922.11..228110.06 rows=15036) (actual time=1007.960..1014.261 rows=15000 loops=1)
  Group Key: user_id
  Batches: 1  Memory Usage: 6417kB
  Buffers: shared hit=11957 read=61573
  ->  Seq Scan on transactions  (cost=0.00..223531.20 rows=878183) (actual time=216.634..656.829 rows=900099 loops=1)
        Filter: ((created_at >= '2024-01-01') AND (created_at < '2024-04-01'))
        Rows Removed by Filter: 9099901
        Buffers: shared hit=11957 read=61573
Execution Time: 1014.822 ms
```

(Kế hoạch đã được rút gọn: bỏ `width`, phần Planning và chú thích kiểu dữ liệu.)

##### **Bước 2: Giải Mã Vấn Đề**

- `Seq Scan`: đọc toàn bộ 73.530 trang (khoảng 574 MB), kiểm tra 10 triệu dòng, loại hơn 9 triệu dòng để giữ 900.099 dòng.
- `HashAggregate`: gom nhóm bằng bảng băm trong bộ nhớ, không cần sắp xếp trước. `Batches: 1` nghĩa là không phải ghi tạm ra đĩa.
- Điểm nghẽn chính là phần dữ liệu đọc thừa ở bước quét.

#### **Tối Ưu: Sử Dụng Index Phù Hợp**

##### **Bước 1: Tạo B-tree Index Trên** `created_at`

```sql
CREATE INDEX idx_transactions_created_at ON transactions (created_at);
```

Trên hệ thống đang chạy, dùng `CREATE INDEX CONCURRENTLY` để không chặn thao tác ghi (xem phần Q&A).

##### **Bước 2: Chạy Lại Query – Execution Plan Mới**

```
HashAggregate  (cost=37643.23..37830.05 rows=14945) (actual time=524.538..531.013 rows=15000 loops=1)
  Group Key: user_id
  Batches: 1  Memory Usage: 6417kB
  Buffers: shared hit=9081
  ->  Index Scan using idx_transactions_created_at on transactions
        (cost=0.43..33299.47 rows=868752) (actual time=0.015..112.745 rows=900099 loops=1)
        Index Cond: ((created_at >= '2024-01-01') AND (created_at < '2024-04-01'))
        Buffers: shared hit=9081
Execution Time: 531.504 ms
```

##### **Bước 3: Tiến thêm một bước với Covering Index**

```sql
DROP INDEX idx_transactions_created_at;
CREATE INDEX idx_tx_cover ON transactions (created_at) INCLUDE (user_id, amount);
VACUUM ANALYZE transactions;
```

```
HashAggregate  (cost=40773.36..40960.62 rows=14981) (actual time=433.226..438.683 rows=15000 loops=1)
  Group Key: user_id
  Batches: 1  Memory Usage: 6417kB
  Buffers: shared hit=4439
  ->  Index Only Scan using idx_tx_cover on transactions
        (cost=0.43..36220.38 rows=910597) (actual time=0.015..91.451 rows=900099 loops=1)
        Index Cond: ((created_at >= '2024-01-01') AND (created_at < '2024-04-01'))
        Heap Fetches: 0
        Buffers: shared hit=4439
Execution Time: 439.206 ms
```

`INCLUDE` gắn thêm cột vào index mà không dùng chúng làm khóa tìm kiếm. `Heap Fetches: 0` nghĩa là không phải quay về bảng. PostgreSQL chỉ làm được vậy với những trang mà visibility map (bản đồ đánh dấu trang có dữ liệu mọi transaction đều nhìn thấy) đã ghi nhận; `VACUUM` là thao tác cập nhật bản đồ này.

##### **Kết Quả:**

- Số trang đọc: 73.530 (quét bảng), 9.081 (B-tree), 4.439 (covering).
- Thời gian: khoảng 1.015 ms, 532 ms, 439 ms.
- Đổi lại là dung lượng: B-tree trên một cột chiếm 214 MB, covering index chiếm 386 MB, trên bảng 574 MB.
- Covering index có cost ước lượng cao hơn nhưng đo thực tế lại nhanh hơn: cost chỉ là ước lượng, cần đối chiếu với số đo.

#### **Tổng Kết**

|**Chỉ Số**|**Không có index**|**B-tree trên `created_at`**|**Covering Index**|
|---|---|---|---|
|Total Cost (ước lượng)|228.110|37.830|40.961|
|Execution Time|1.015 ms|532 ms|439 ms|
|Phương pháp truy cập|Seq Scan|Index Scan|Index Only Scan|
|Số trang đã đọc|73.530|9.081|4.439|
|Kích thước index|0|214 MB|386 MB|

**Lý Do Hiệu Quả:**

- B-tree hỗ trợ tìm theo khoảng, nên chỉ đọc phần index và phần bảng thuộc quý 1.
- Dữ liệu được chèn theo thời gian, nên các dòng của quý 1 nằm liền nhau trên đĩa. Đây là điều kiện quan trọng (PostgreSQL gọi mức độ này là correlation).

**Giới hạn của ví dụ:** khi chép cùng dữ liệu vào một bảng khác theo thứ tự ngẫu nhiên, PostgreSQL chọn Bitmap Heap Scan, phải đọc khoảng 76.000 trang và mất khoảng 1.190 ms, tức không nhanh hơn quét toàn bảng. Index không tự động làm truy vấn nhanh hơn.

Khi bật lại cấu hình mặc định (có xử lý song song) và giữ B-tree trên `created_at`, truy vấn chạy khoảng 378 ms với Parallel Index Scan.

---

## Cách tối ưu và khắc phục triệt để Full Table Scan

Áp dụng theo thứ tự từ rẻ đến tốn kém: sửa câu lệnh và index trước, đổi kiến trúc sau.

### 1. Thiết kế chiến lược Index (Chỉ mục) thông minh

- Single-column Index (index một cột): dùng cho cột thường được lọc độc lập và có độ chọn lọc cao.
- Composite Index (index nhiều cột): dùng khi lọc nhiều cột cùng lúc. Theo quy tắc leftmost prefix (tiền tố bên trái), index `(a, b)` phục vụ tốt cho điều kiện trên `a`, hoặc `a` và `b`; thường kém hiệu quả nếu chỉ lọc `b`. Thứ tự viết điều kiện trong WHERE không quan trọng. Quy tắc chung: cột so sánh bằng đặt trước, cột lọc theo khoảng đặt sau. Một số DBMS có skip scan (nhảy qua từng giá trị của cột đầu) để tận dụng index khi thiếu điều kiện trên cột đầu, ví dụ PostgreSQL 18, hiệu quả khi cột đầu có ít giá trị khác nhau.
- Covering Index (index bao phủ): chứa đủ mọi cột truy vấn cần, cho phép Index Only Scan. Đổi lại, index lớn hơn và ghi chậm hơn.

### 2. Viết lại câu lệnh SQL chuẩn SARGable

- Tránh dùng hàm lên cột lọc. Ví dụ, để lấy đơn hàng tháng 1/2026, thay `MONTH(order_date) = 1 AND YEAR(order_date) = 2026` bằng `order_date >= '2026-01-01' AND order_date < '2026-02-01'`.
- Chỉ SELECT các cột cần thiết.
- Đánh index cho cột nối bảng khi cần. PostgreSQL và SQL Server không tự tạo index cho khóa ngoại (Foreign Key); MySQL InnoDB thì yêu cầu và tự tạo nếu chưa có. Không phải mọi phép JOIN đều dùng index: khi nối hai tập lớn, Hash Join kèm quét bảng có thể là phương án tốt nhất.
- Thêm phân trang (LIMIT) khi giao diện chỉ hiển thị một phần kết quả.

### 3. Bảo trì và cập nhật Table Statistics định kỳ

Giữ cơ chế tự cập nhật thống kê luôn bật. Sau đợt ETL hoặc thay đổi lớn, chạy thủ công `ANALYZE`, `ANALYZE TABLE` hoặc `UPDATE STATISTICS` ngay, không đợi đến lịch đêm. Với bảng rất lớn trong PostgreSQL, có thể giảm `autovacuum_analyze_scale_factor` riêng cho bảng đó để thống kê được cập nhật thường hơn.

### 4. Phân vùng dữ liệu (Table Partitioning) cho bảng khổng lồ

Partitioning chia một bảng lớn thành nhiều phần vật lý theo một cột, gọi là partition key (ví dụ theo tháng). Khi truy vấn lọc theo partition key, DBMS bỏ qua các phần không liên quan (Partition Pruning) và chỉ quét phần còn lại.

Lưu ý:

- Truy vấn không lọc theo partition key vẫn phải đụng đến mọi phân vùng.
- Ở PostgreSQL, khóa chính và ràng buộc duy nhất phải chứa partition key.
- Lợi ích lớn thường đến khi xóa hoặc lưu trữ dữ liệu cũ theo cả phân vùng.
- Không có ngưỡng dung lượng cố định; quyết định dựa trên số đo và cách truy vấn.

### 5. Scale hạ tầng và tách biệt Workload (OLTP vs OLAP)

Một số báo cáo bắt buộc đọc lượng dữ liệu lớn. Trước hết vẫn nên xem xét giảm khối lượng đọc (chỉ lấy cột cần thiết, tổng hợp sẵn). Sau đó mới tính đến hạ tầng:

- Tăng phần cứng: ổ đĩa có IOPS (số thao tác đọc/ghi mỗi giây) và băng thông cao hơn, ví dụ NVMe SSD; thêm RAM cho buffer pool (vùng nhớ đệm dữ liệu).
- Read Replica (bản sao chỉ đọc): chuyển truy vấn báo cáo sang bản sao để bảo vệ máy chủ chính (Primary). Cần chấp nhận replication lag (bản sao chậm hơn bản chính một khoảng), và ở PostgreSQL truy vấn dài trên bản sao có thể bị hủy do xung đột với dữ liệu đang đồng bộ.

---

## Q&A

Q1: Tại sao đôi khi database vẫn chọn Full Scan dù đã có index?

A: Vì Optimizer ước lượng quét bảng rẻ hơn, hoặc vì index không dùng được:

- Truy vấn lấy tỷ lệ lớn số dòng, hoặc bảng quá nhỏ.
- Điều kiện không SARGable, lệch kiểu dữ liệu, hoặc `LIKE '%...'`.
- Composite index nhưng không có điều kiện trên cột đầu.
- Thống kê lỗi thời làm ước lượng sai.

Q2: **Khi Nào Index Không Giúp Giảm Full Scan?**

A:

- **Selectivity thấp:** điều kiện giữ lại phần lớn bảng, ví dụ `status IN ('active', 'pending')` khi hai trạng thái này chiếm đa số. Nếu chúng chỉ chiếm ít dòng, index vẫn hiệu quả.
- **Dữ liệu nằm rải rác:** các dòng thỏa điều kiện nằm trên hầu hết các trang, như thí nghiệm thứ tự ngẫu nhiên ở trên.
- **Index không bao phủ:** phải quay về bảng nhiều lần. Đây là yếu tố làm index đắt hơn, không tự nó gây quét toàn bảng.
- **Thống kê sai:** ước tính sai số dòng dẫn đến chọn kế hoạch không tối ưu.

Q3: **Cảnh Báo Khi Tạo Index**

A:

- **Chi phí duy trì:** INSERT, DELETE và nhiều trường hợp UPDATE phải cập nhật index, làm ghi chậm hơn và tốn dung lượng.
- **Khóa bảng:** `CREATE INDEX` thông thường của PostgreSQL chặn ghi trong lúc tạo.
- **Index thừa:** index `(a)` thường dư nếu đã có `(a, b)`. Rà soát và xóa index không dùng.
- **Composite index:** thiết kế theo truy vấn thực tế, ví dụ `(user_id, created_at)` cho điều kiện `user_id = ? AND created_at >= ?`.

Q4: Làm sao tạo index trên hệ thống đang chạy mà không chặn ghi?

A: PostgreSQL dùng `CREATE INDEX CONCURRENTLY`: chậm hơn, không chạy được trong transaction block, và nếu thất bại sẽ để lại index ở trạng thái INVALID cần xóa. MySQL InnoDB hỗ trợ online DDL (`ALGORITHM=INPLACE, LOCK=NONE`). SQL Server có tùy chọn `ONLINE = ON` tùy phiên bản và edition. Cả ba vẫn cần khóa ngắn ở một số thời điểm.

Q5: Làm sao tìm ra bảng và truy vấn đang gây quét toàn bảng trên PostgreSQL?

A: Xem `pg_stat_user_tables` để biết bảng nào bị quét tuần tự nhiều, sau đó dùng extension `pg_stat_statements` để tìm truy vấn tốn thời gian và chạy `EXPLAIN` cho chúng.

```sql
SELECT relname, seq_scan, seq_tup_read, idx_scan
FROM pg_stat_user_tables
ORDER BY seq_tup_read DESC
LIMIT 10;
```

---

### trích dẫn

1. [Full Table Scan trong Database là gì? Nguyên nhân, Cách phát hiện và Tối ưu](https://viettelidc.com.vn/tin-tuc/full-table-scan-trong-database-la-gi-nguyen-nhan-cach-phat-hien-va-toi-uu-5574)
2. [PostgreSQL 18: Multicolumn Indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html)
3. [PostgreSQL: Operator Classes and Operator Families](https://www.postgresql.org/docs/17/indexes-opclass.html)
4. [MySQL: EXPLAIN Output Format](https://dev.mysql.com/doc/refman/en/explain-output.html)
5. [SQL Server: Statistics](https://learn.microsoft.com/en-us/sql/relational-databases/statistics)