# Các vấn đề thường gặp khi vận hành cronjob và scheduled job

Tài liệu này tổng hợp 13 tình huống thường gặp khi chạy tác vụ định kỳ (cronjob của hệ điều hành, Kubernetes CronJob hoặc scheduled job bên trong ứng dụng) và cách xử lý.

Ba khái niệm xuất hiện xuyên suốt:

- **Scheduled job:** tác vụ được hẹn chạy theo lịch.
- **Instance / pod:** một bản đang chạy của ứng dụng. "Pod" là đơn vị triển khai nhỏ nhất trong Kubernetes.
- **Idempotent (lũy đẳng):** thực hiện một lần hay nhiều lần cho cùng một kết quả. Ví dụ "đặt trạng thái đơn hàng thành đã thanh toán" là idempotent; "trừ thêm 100.000 đồng" thì không.

| STT | Vấn đề | Giải pháp chính |
|---|---|---|
| 1 | Chạy trùng khi scale ngang | Distributed lock, leader election, tách scheduler |
| 2 | Chạy chồng lấn, treo tiến trình | Lock và timeout |
| 3 | Lỗi im lặng, cron bị bỏ quên | Cảnh báo, kiểm kê job |
| 4 | Nhiều job cùng kích hoạt | Jitter, rải lịch, giới hạn đồng thời |
| 5 | Bị dừng giữa chừng | Checkpoint và idempotency |
| 6 | Lock không nhả hoặc hết hạn sớm | TTL, gia hạn lock, fencing token |
| 7 | Bão retry | Backoff, giới hạn số lần thử |
| 8 | Bỏ lỡ lịch chạy | Lưu kỳ xử lý, chạy bù |
| 9 | Sai múi giờ, DST | Khai báo múi giờ rõ ràng |
| 10 | Đầy ổ đĩa, hết inode | Xoay vòng log, dọn file |
| 11 | Quá tải database | Chia nhỏ giao dịch |
| 12 | Chạy "thành công" nhưng kết quả sai | Kiểm tra kết quả nghiệp vụ |
| 13 | Lộ thông tin bí mật | Quản lý secret đúng cách |

---

## Trường hợp 1: Chạy trùng lặp khi scale ngang (nhiều pod/instance)

**Vấn đề:** Khi scheduled job nằm bên trong ứng dụng và ứng dụng chạy nhiều bản, mỗi bản đều tự kích hoạt job. Hậu quả có thể là trừ tiền trùng, gửi email lặp hoặc tranh chấp khóa trong database.

**Giải pháp 1:** Dùng distributed lock, leader election hoặc tách scheduler thành một thành phần riêng. Dù chọn cách nào, job vẫn nên idempotent, vì các cơ chế này giảm mạnh nhưng không loại bỏ hoàn toàn khả năng chạy hai lần.

**Giải thích thuật ngữ:**

- **Scale ngang (horizontal scaling):** tăng năng lực bằng cách chạy thêm nhiều bản ứng dụng.
- **Distributed lock (khóa phân tán):** "chiếc chìa khóa" chung đặt ở nơi mọi instance đều truy cập được (Redis, database, etcd). Instance nào giữ khóa mới được chạy job.
- **Leader election (bầu chọn thủ lĩnh):** các instance tự chọn ra một bản duy nhất chịu trách nhiệm chạy job; nếu bản đó chết, một bản khác được chọn thay.

## Trường hợp 2: Chạy chồng lấn (overlapping) hoặc treo tiến trình

**Vấn đề:** Lần chạy trước chưa xong mà lượt mới đã đến, hoặc job bị treo vô thời hạn. Các tiến trình dồn lại làm cạn CPU, RAM hoặc giữ khóa database.

**Giải pháp 2:** Dùng lock để chặn lần chạy mới và đặt timeout để dừng job bị treo.

```sh
# Bỏ qua nếu lần trước còn chạy; yêu cầu dừng sau 4 phút, buộc dừng sau thêm 30 giây
*/5 * * * * flock -n /tmp/job.lock timeout --kill-after=30s 4m /scripts/job.sh
```

- Trên một máy: ưu tiên `flock` hơn PID lockfile tự viết.
- Nhiều máy: `flock` không có tác dụng giữa các máy, cần distributed lock.
- Kubernetes CronJob: đặt `concurrencyPolicy: Forbid` (mặc định là `Allow`, tức cho phép chạy chồng) và `activeDeadlineSeconds` để giới hạn thời gian chạy.

**Giải thích thuật ngữ:**

- **flock:** công cụ Linux khóa một file; khóa tự được nhả khi tiến trình kết thúc, kể cả khi bị lỗi.
- **PID lockfile:** file ghi mã số tiến trình (PID) đang chạy. Nếu tiến trình chết đột ngột, file còn sót lại, hoặc PID được cấp cho tiến trình khác, gây nhận định sai.
- **Timeout:** thời gian tối đa được phép chạy.

## Trường hợp 3: Lỗi im lặng (silent failure) và "cron bị bỏ quên"

**Vấn đề:** Job lỗi giữa chừng nhưng không có cảnh báo, hoặc một cron cũ không còn ai nhớ vẫn âm thầm sửa dữ liệu.

**Giải pháp 3:**

- Script phải trả exit code khác 0 khi lỗi (với Bash, dùng `set -euo pipefail` và vẫn kiểm tra các lệnh quan trọng), ghi log và gửi cảnh báo.
- Quản lý lịch chạy trong Git thay vì sửa trực tiếp trên server.
- Mỗi job có người chịu trách nhiệm, mục đích và cách tắt được ghi lại; rà soát định kỳ và gỡ job không còn dùng.
- Phát hiện job **không chạy** bằng Dead Man's Switch (trường hợp 12).

**Giải thích thuật ngữ:**

- **Silent failure:** hệ thống lỗi nhưng không ai được thông báo.
- **Cron bị bỏ quên (bản gốc gọi là "zombie cron"):** job không còn cần thiết nhưng vẫn chạy. Khái niệm này khác với "zombie process" của Unix, là tiến trình đã kết thúc nhưng chưa được tiến trình cha thu hồi.
- **Exit code:** số mà chương trình trả về khi kết thúc; 0 là thành công, khác 0 là lỗi.

## Trường hợp 4: Thundering Herd (hiệu ứng bầy đàn) vào mốc giờ tròn

**Vấn đề:** Hàng chục job hoặc hàng trăm máy cùng kích hoạt lúc `00:00` hay đầu mỗi giờ, mỗi phút, gây quá tải database, cạn CPU hoặc bị đối tác chặn do vượt giới hạn gọi API.

**Giải pháp 4:**

- Thêm **random jitter**: chờ ngẫu nhiên vài giây đến vài phút trước khi chạy, nhưng ngắn hơn đáng kể so với chu kỳ của job.
- Rải lịch sang các phút không tròn (ví dụ 7, 23, 41).
- Dùng **semaphore** để giới hạn số worker chạy cùng lúc và **rate limiting** để giới hạn số lời gọi trong một khoảng thời gian.

```sh
# Chờ ngẫu nhiên 0-59 giây (RANDOM là của Bash; dấu % phải viết là \%)
*/5 * * * * /bin/bash -c 'sleep $((RANDOM \% 60)); /scripts/job.sh'
```

**Giải thích thuật ngữ:**

- **Thundering Herd:** rất nhiều tiến trình cùng "thức dậy" và tranh giành một tài nguyên.
- **Jitter:** độ lệch ngẫu nhiên được cố ý thêm vào để dàn đều thời điểm.
- **Semaphore:** bộ đếm số "suất" được phép chạy đồng thời.
- **Rate limiting:** giới hạn tốc độ, ví dụ tối đa 100 yêu cầu mỗi giây.
- **Worker:** tiến trình thực hiện công việc.

> Cải thiện: Tách rõ semaphore (giới hạn số việc cùng lúc) và rate limiting (giới hạn tốc độ), bản gốc gộp làm một. Thêm ví dụ vì viết jitter trong crontab dễ sai do `/bin/sh` không có `RANDOM` và dấu `%` có ý nghĩa đặc biệt.

## Trường hợp 5: Bị dừng giữa chừng (crash, OOMKill, deploy) gây dở dang dữ liệu

**Vấn đề:** Khi xử lý lô lớn (ví dụ 100.000 đơn hàng), job bị dừng ở bản ghi thứ 45.000. Dữ liệu chỉ được xử lý một phần và lần chạy sau không biết tiếp tục từ đâu.

**Giải pháp 5:**

- Chia tác vụ thành các lô nhỏ và lưu **checkpoint** vào database.
- Cập nhật dữ liệu và checkpoint **trong cùng một transaction**.
- Mọi thao tác phải idempotent. Với tác động ra bên ngoài (gọi cổng thanh toán, gửi email), dùng **idempotency key**.
- Xử lý tín hiệu `SIGTERM` để dừng gọn sau lô hiện tại. Lưu ý OOMKill không cho ứng dụng cơ hội dọn dẹp, nên checkpoint vẫn là lớp bảo vệ chính.

```sql
BEGIN;
-- ... xử lý và cập nhật dữ liệu của lô hiện tại ...
UPDATE job_checkpoint SET last_id = :last_id WHERE job_name = 'settle_orders';
COMMIT;
```

**Giải thích thuật ngữ:**

- **OOMKill (Out Of Memory Kill):** hệ điều hành buộc dừng tiến trình vì hết bộ nhớ.
- **Batch / chunk:** một lô gồm nhiều bản ghi được xử lý cùng nhau.
- **Checkpoint / cursor:** "dấu trang" ghi lại đã xử lý đến đâu.
- **Transaction (giao dịch):** nhóm thao tác database hoặc thành công tất cả, hoặc không thay đổi gì.
- **Idempotency key:** mã định danh gửi kèm yêu cầu để bên nhận biết đó là yêu cầu lặp lại và không thực hiện lần hai.
- **UPSERT:** chèn mới, nếu đã tồn tại thì cập nhật.
- **SIGTERM:** tín hiệu yêu cầu tiến trình kết thúc, cho phép dọn dẹp trước khi thoát.

## Trường hợp 6: Lock không được nhả hoặc hết hạn quá sớm (lock expiry race)

**Vấn đề:**

- Worker giữ lock không có thời hạn rồi bị crash: lock tồn tại mãi và job không bao giờ chạy lại.
- TTL quá ngắn trong khi job chạy chậm (do GC pause hoặc mạng trễ): lock hết hạn, worker thứ hai nhảy vào chạy song song.

**Giải pháp 6:**

- Đặt TTL cho lock.
- Gia hạn lock định kỳ bằng **heartbeat** khi tiến trình còn sống.
- Dùng **fencing token** để nơi lưu dữ liệu từ chối thao tác ghi từ worker đã mất lock.

```sql
-- Chỉ ghi được nếu chưa có worker nào mang token mới hơn
UPDATE reports
SET total = :total, fence_token = :token
WHERE id = :id AND fence_token <= :token;
```

**Giải thích thuật ngữ:**

- **TTL (Time To Live):** thời gian sống; hết thời gian này lock tự bị xóa.
- **Race condition:** kết quả phụ thuộc vào việc tiến trình nào nhanh hơn, dẫn đến sai lệch khó tái hiện.
- **GC pause:** khoảng ngừng của chương trình khi bộ dọn rác (garbage collector) thu hồi bộ nhớ.
- **Fencing token:** số thứ tự tăng dần được cấp mỗi lần lấy lock. Token nhỏ hơn nghĩa là "chủ cũ".

## Trường hợp 7: Bão retry (retry storm) khi dịch vụ phụ thuộc gặp sự cố

**Vấn đề:** Database hoặc đối tác thanh toán bị chậm, cronjob thử lại liên tục làm nghẽn nặng hơn và ảnh hưởng cả yêu cầu của người dùng.

**Giải pháp 7:**

- Chỉ retry lỗi **tạm thời**: lỗi mạng, timeout, HTTP 408, 429, 502, 503, 504.
- Không retry lỗi do yêu cầu sai, ví dụ HTTP 400, 401, 403, 404, 422.
- Thao tác không idempotent (như thanh toán) chỉ được retry khi có idempotency key, vì timeout không có nghĩa là bên kia chưa thực hiện.
- Áp dụng **exponential backoff** kèm jitter, giới hạn số lần thử, tôn trọng header `Retry-After` nếu có.
- Chuyển bản ghi lỗi vào **Dead Letter Queue** hoặc bảng lỗi để xử lý sau, không chặn cả tiến trình.

**Giải thích thuật ngữ:**

- **Retry:** thử lại.
- **Exponential backoff:** thời gian chờ tăng theo cấp số nhân, ví dụ 1, 2, 4, 8 giây.
- **Dead Letter Queue (DLQ):** hàng đợi riêng chứa các thông điệp xử lý thất bại nhiều lần để kiểm tra.
- **HTTP 4xx / 5xx:** mã lỗi phía yêu cầu / phía máy chủ.

## Trường hợp 8: Bỏ lỡ lịch chạy (missed schedule) do downtime hoặc bảo trì

**Vấn đề:** Hệ thống ngừng đúng giờ job cần chạy (ví dụ chốt sổ lúc 02:00). Cron truyền thống không chạy bù, nên kỳ xử lý đó bị bỏ sót.

**Giải pháp 8:**

- Không suy ra kỳ dữ liệu chỉ từ đồng hồ tại thời điểm chạy. Lưu trạng thái từng kỳ (ví dụ `period_date`) trong database.
- Mỗi lần chạy, job tìm mọi kỳ còn thiếu và xử lý lần lượt (**catch-up / backfill**).
- Với Kubernetes CronJob, đặt `startingDeadlineSeconds` phù hợp. Tham số này chỉ quy định một lần chạy được phép khởi động **trễ tối đa bao lâu**, không chạy bù cho mọi kỳ đã lỡ. Nếu không đặt và số lần lỡ vượt quá 100, controller sẽ không khởi chạy job và ghi lỗi.

**Giải thích thuật ngữ:**

- **Downtime:** thời gian hệ thống ngừng hoạt động.
- **Catch-up / backfill:** chạy bù, xử lý lại dữ liệu của các kỳ còn thiếu.

## Trường hợp 9: Lệch múi giờ (timezone mismatch) và giờ mùa hè (DST)

**Vấn đề:** Server chạy UTC trong khi nghiệp vụ tính theo giờ địa phương. Ví dụ 02:00 ngày 23 tại Việt Nam là 19:00 ngày 22 theo UTC, nên job có thể chốt nhầm ngày. Ở nơi áp dụng DST, job đặt vào khung giờ chuyển đổi có thể bị bỏ qua hoặc chạy hai lần.

**Giải pháp 9:**

- Lưu **thời điểm đã xảy ra** theo UTC (ISO 8601 kèm offset, hoặc kiểu `timestamptz` trong PostgreSQL).
- Với lịch chạy và khái niệm "ngày nghiệp vụ", khai báo rõ tên múi giờ, ví dụ `Asia/Ho_Chi_Minh`: trường `spec.timeZone` của Kubernetes CronJob, hoặc `CRON_TZ` trên cronie (Debian cron không hỗ trợ lịch theo múi giờ riêng).
- Tính ranh giới ngày theo múi giờ nghiệp vụ, không theo múi giờ của server.

**Giải thích thuật ngữ:**

- **UTC:** giờ chuẩn quốc tế; Việt Nam là UTC+7.
- **DST (Daylight Saving Time):** một số nước chỉnh đồng hồ sớm một giờ vào mùa hè. Việt Nam không áp dụng.
- **ISO 8601:** chuẩn viết ngày giờ, ví dụ `2026-12-22T14:55:00+07:00`.

## Trường hợp 10: Đầy ổ đĩa hoặc cạn inode do log và file tạm

**Vấn đề:** Job xuất báo cáo, dump database hoặc ghi log liên tục mà không dọn. Sau một thời gian ổ đĩa đầy, khiến dịch vụ trên máy hoặc container gặp lỗi.

**Giải pháp 10:**

- Dùng `logrotate` để xoay vòng, nén và xóa log cũ.
- Ghi file tạm vào thư mục riêng và dọn bằng `trap`.
- Đặt chính sách lưu giữ (retention) cho file backup và báo cáo.
- Cảnh báo sớm cả dung lượng (`df -h`) lẫn inode (`df -i`).

```sh
tmp_dir=$(mktemp -d)
trap 'rm -rf "$tmp_dir"' EXIT
```

`trap` không chạy được nếu tiến trình bị `SIGKILL`, nên vẫn cần dọn file cũ định kỳ.

**Giải thích thuật ngữ:**

- **Inode:** bản ghi mô tả một file. Số inode có giới hạn; quá nhiều file nhỏ có thể làm hết inode dù ổ đĩa còn trống.
- **logrotate:** công cụ Linux quản lý vòng đời file log.
- **trap:** lệnh shell chỉ định việc cần làm khi script thoát hoặc nhận tín hiệu.
- **Dump:** file xuất toàn bộ hoặc một phần database.

## Trường hợp 11: Quá tải database (lock contention và replication lag)

**Vấn đề:** Một lệnh `DELETE` hoặc `UPDATE` hàng triệu dòng giữ rất nhiều khóa trong thời gian dài, làm chậm truy vấn của người dùng và khiến replica bị trễ. Job đọc từ replica trễ có thể nhận dữ liệu cũ.

**Giải pháp 11:**

- Chia thành nhiều transaction ngắn, mỗi lần khoảng 500–1.000 dòng, nghỉ ngắn giữa các lô. Con số phù hợp cần được đo trên hệ thống thực.
- Duyệt bằng **keyset pagination** thay vì `OFFSET` lớn; đảm bảo điều kiện lọc có index.
- Báo cáo nặng và chấp nhận dữ liệu trễ: đọc từ read replica riêng. Nghiệp vụ cần số liệu chính xác (chốt sổ, đối soát): đọc từ primary hoặc chỉ đọc replica sau khi xác nhận đã đồng bộ đến mốc cần thiết.

```sql
-- PostgreSQL: xóa từng lô theo khóa chính
DELETE FROM logs
WHERE id IN (
    SELECT id FROM logs
    WHERE id > :last_id AND created_at < :cutoff
    ORDER BY id
    LIMIT 1000
)
RETURNING id;
```

**Giải thích thuật ngữ:**

- **Lock contention:** nhiều giao dịch phải xếp hàng chờ cùng một khóa.
- **Replica / primary:** primary nhận thao tác ghi; replica là bản sao, thường dùng để đọc.
- **Replication lag:** độ trễ giữa primary và replica.
- **Keyset / cursor pagination:** lấy trang tiếp theo bằng điều kiện "khóa lớn hơn giá trị cuối đã xử lý", không phải bỏ qua N dòng đầu.
- **Index:** cấu trúc giúp database tìm dòng nhanh.

## Trường hợp 12: Job "thành công" (exit code 0) nhưng kết quả sai nghiệp vụ

**Vấn đề:** Script không báo lỗi nhưng xử lý 0 bản ghi hoặc xử lý sai, ví dụ do nguồn đầu vào rỗng, API đối tác đổi cấu trúc JSON, hoặc lỗi kết nối (như chứng chỉ TLS hết hạn) bị script bắt rồi bỏ qua.

**Giải pháp 12:**

- Job tự kiểm tra kết quả: số bản ghi, tổng tiền, cấu trúc dữ liệu đầu vào. Bất thường thì trả exit code khác 0 và báo lỗi.
- Gắn **Dead Man's Switch** (ví dụ [Healthchecks.io](http://healthchecks.io/), Better Stack): job gửi tín hiệu khi thành công; quá hạn mà không nhận được thì cảnh báo.
- Theo dõi ngày hết hạn chứng chỉ bằng một kiểm tra riêng.

**Giải thích thuật ngữ:**

- **Dead Man's Switch / heartbeat monitoring:** giám sát ngược, cảnh báo khi **không** nhận được tín hiệu.
- **Ping:** ở đây là một lời gọi HTTP ngắn để báo "tôi đã chạy xong" (không phải lệnh `ping` mạng).
- **TLS/SSL certificate:** chứng chỉ dùng để mã hóa và xác thực kết nối HTTPS.

## Trường hợp 13: Lộ thông tin bí mật (secret) qua dòng lệnh hoặc log

**Vấn đề:** Đưa mật khẩu hoặc API token trực tiếp vào lệnh trong crontab khiến bí mật nằm dạng văn bản thô trong crontab, có thể xuất hiện trong danh sách tiến trình (`ps aux`), lịch sử lệnh hoặc log.

**Giải pháp 13:**

- Lấy bí mật từ secret manager, hoặc từ file cấu hình chỉ chủ sở hữu đọc được (`chmod 600`).
- Che (mask) dữ liệu nhạy cảm trước khi ghi log; không bật `set -x` ở đoạn xử lý bí mật.
- Cấp cho job tài khoản có quyền tối thiểu.

```sh
# Với MySQL, --defaults-extra-file phải là tùy chọn đầu tiên
mysqldump --defaults-extra-file=/etc/myapp/backup.cnf mydb > /backup/mydb.sql
```

**Giải thích thuật ngữ:**

- **Secret:** thông tin phải giữ kín như mật khẩu, token, khóa mã hóa.
- **Secret Manager:** dịch vụ lưu, cấp và thay đổi bí mật (Vault, AWS Secrets Manager).
- **Biến môi trường:** giá trị cấu hình truyền cho tiến trình lúc khởi chạy.
- **`chmod 600`:** chỉ chủ sở hữu được đọc và ghi file.
- **Quyền tối thiểu (least privilege):** chỉ cấp đúng quyền cần thiết.

> Lưu ý: Biến môi trường an toàn hơn tham số dòng lệnh nhưng vẫn có thể bị người có đủ quyền đọc. Kubernetes Secrets mặc định chỉ mã hóa base64 (không phải mã hóa bảo mật), cần bật mã hóa khi lưu trữ và giới hạn quyền truy cập (RBAC). Một số công cụ như MySQL client cố che mật khẩu trên dòng lệnh, nhưng cách truyền này vẫn không an toàn.

---

## Mở rộng

Phần này không thuộc nội dung chính.

### 1. Tách "lập lịch" và "xử lý" bằng hàng đợi

Scheduler chỉ tạo công việc và đẩy vào message queue; nhiều worker lấy ra xử lý. Cách này giúp giới hạn đồng thời, retry, DLQ và mở rộng thuận tiện hơn. Đánh đổi là thêm hạ tầng, và worker vẫn phải idempotent vì thông điệp có thể được giao nhiều lần.

### 2. Dùng công cụ có sẵn thay vì tự xây cơ chế

| Nhu cầu | Công cụ có thể cân nhắc |
|---|---|
| Chạy bù, log tập trung trên một máy | systemd timer (`Persistent=true`, `RandomizedDelaySec`) |
| Scheduled job phân tán trong ứng dụng Go | `asynq`, `river` |
| Ứng dụng Java, .NET | Quartz (chế độ cluster), Hangfire |
| Quy trình nhiều bước, cần khôi phục trạng thái và backfill | Temporal, Airflow |

### 3. Bảng lịch sử chạy job

Mỗi lần chạy ghi một dòng gồm tên job, kỳ xử lý, thời điểm bắt đầu và kết thúc, trạng thái, số bản ghi. Đặt ràng buộc duy nhất trên (tên job, kỳ xử lý) giúp chống chạy trùng, hỗ trợ chạy bù và phục vụ kiểm tra. Cần có quy tắc giành lại bản ghi bị kẹt ở trạng thái "đang chạy".
