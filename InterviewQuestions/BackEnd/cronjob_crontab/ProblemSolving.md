
***Trường hợp 1:*** **Chạy trùng lặp khi scale ngang (multiple pods/instances):** Cùng một scheduled job đặt trong app có thể chạy đồng thời trên nhiều pod, gây trừ tiền trùng, gửi mail lặp hoặc khóa DB. 
*Giải pháp 1:* Cần distributed lock, leader election hoặc tách riêng scheduler.

***Trường hợp 2:*** **Chạy chồng lấn (overlapping) / treo tiến trình:** Khi job lần trước chưa xong mà lượt mới đã tới, dùng lock (`flock` hoặc PID lockfile) và đặt timeout để tránh ăn cạn CPU/RAM hoặc khóa DB

***Trường hợp 3:*** **Silent failure & "zombie cron":** Job fail nửa chừng nhưng không alert, hoặc cron cũ không ai nhớ còn chạy và âm thầm sửa dữ liệu

***Trường hợp 4:*** **Thundering Herd (Hiệu ứng bầy đàn) vào mốc giờ chẵn:** Hàng chục job hoặc hàng trăm node cùng kích hoạt đúng vào `00:00` hoặc đầu mỗi phút (`* * * * *`), gây sập kết nối database, cạn kiệt CPU hoặc dính rate-limit của API bên thứ ba.  
_Giải pháp 4:_ Thêm **random jitter** (trì hoãn ngẫu nhiên từ vài giây đến vài phút trước khi thực thi), rải đều lịch chạy sang các phút lẻ (`7, 23, 41`), và dùng cơ chế **rate limiting / semaphore** để giới hạn số lượng worker gọi ra ngoài cùng lúc. 

***Trường hợp 5:***  **Crash hoặc bị kill (OOMKill / Deploy) giữa chừng gây dở dang dữ liệu:** Khi xử lý batch lớn (ví dụ 100.000 đơn hàng), pod bị khởi động lại do deploy bản mới hoặc tràn RAM ở bản ghi thứ 45.000, khiến dữ liệu bị xử lý một nửa mà lần chạy sau không biết bắt đầu lại từ đâu.  
_Giải pháp 5:_ Chia nhỏ tác vụ theo lô (chunk/batch) kết hợp **checkpoint / cursor** lưu trạng thái tiến độ vào DB. Mọi thao tác ghi dữ liệu cần thiết kế **idempotent** (dùng idempotency key hoặc `UPSERT` / `ON CONFLICT DO NOTHING`) để khi chạy lại từ đầu hoặc từ checkpoint không làm sai lệch dữ liệu

***Trường hợp 6:*****Lock không tự giải phóng hoặc hết hạn quá sớm (Lock Expiry Race):** Worker đang giữ lock (Redis/DB) thì bị crash đột ngột khiến lock không bao giờ được xóa (deadlock vĩnh viễn); ngược lại, nếu đặt TTL quá ngắn mà job chạy chậm (do GC pause hoặc mạng lag), lock tự hết hạn và worker thứ hai nhảy vào chạy đè lên worker thứ nhất.  
_Giải pháp 6:_ Luôn đặt TTL cho lock, triển khai cơ chế **heartbeat / lock renewal** (tự động gia hạn TTL định kỳ khi tiến trình còn sống) và dùng **fencing token** (số thứ tự tăng dần) để hệ thống lưu trữ từ chối mọi thao tác ghi từ worker cũ đã mất quyền giữ lock. 

***Trường hợp 7:*** **Bão retry (Retry Storm) khi dịch vụ phụ thuộc gặp sự cố:** Khi DB hoặc đối tác thanh toán bị chậm, cronjob bắn retry liên tục không nghỉ, làm tình trạng nghẽn cổ chai trầm trọng hơn và chặn đứng cả các luồng request chính của người dùng.  
_Giải pháp 7:_ Chỉ retry với các lỗi tạm thời (mạng, HTTP 429/503), tuyệt đối không retry lỗi logic (HTTP 4xx). Áp dụng **Exponential Backoff + Jitter**, giới hạn số lần thử tối đa và đẩy các bản ghi lỗi sang **Dead Letter Queue (DLQ)** để kiểm tra thủ công thay vì chặn cả tiến trình.

***Trường hợp 8:*** **Bỏ lỡ lịch chạy (Missed Schedule) do downtime hoặc bảo trì:** Hệ thống bị sập hoặc bảo trì đúng khung giờ cron kích hoạt (ví dụ 02:00 sáng chạy chốt sổ ngày), khiến tác vụ của ngày hôm đó biến mất hoàn toàn mà hệ thống không tự chạy bù khi khôi phục.  
_Giải pháp 8:_ Không phụ thuộc vào đồng hồ thời gian thực để xác định kỳ dữ liệu. Lưu các kỳ cần xử lý (ví dụ `period_date`) vào bảng trạng thái trong DB để khi job thức dậy, nó tự quét và chạy bù (**catch-up / backfill**) cho những kỳ còn thiếu, đồng thời cấu hình `startingDeadlineSeconds` phù hợp nếu dùng Kubernetes CronJob

***Trường hợp 9:*** **Lệch múi giờ (Timezone Drift) và đổi giờ mùa hè (DST):** Server chạy UTC trong khi nghiệp vụ tính theo giờ địa phương (`Asia/Ho_Chi_Minh`), hoặc gọi API đối tác ở nước có áp dụng Daylight Saving Time khiến job chạy lệch 1 tiếng, chạy 2 lần hoặc bỏ qua 1 lần vào ngày đổi giờ.  
_Giải pháp 9:_ Chuẩn hóa toàn bộ hạ tầng và DB về **UTC**, lưu trữ thời gian dạng ISO-8601 có kèm offset, hoặc khai báo rõ ràng biến `CRON_TZ` / trường `timeZone` trong cấu hình scheduler thay vì ngầm hiểu giờ hệ thống

***Trường hợp 10:*** **Tràn ổ cứng (Disk Full) hoặc cạn kiệt Inode do log và file tạm:** Cronjob xuất file report, dump DB hoặc ghi log mỗi phút nhưng không dọn dẹp, sau vài tháng làm đầy 100% ổ cứng khiến toàn bộ server hoặc container ngừng hoạt động.  
_Giải pháp 10:_ Dùng `logrotate` để xoay vòng và nén log định kỳ, ghi file tạm vào thư mục riêng kèm `trap` dọn dẹp ngay khi script kết thúc (`EXIT`), và thiết lập cảnh báo dung lượng ổ đĩa sớm.

***Trường hợp 11:*** **Quá tải Database (Lock Contention & Replication Lag):** Cronjob chạy câu lệnh `DELETE` hoặc `UPDATE` hàng triệu dòng cùng lúc gây khóa bảng (table lock), làm chậm các truy vấn của người dùng thật, hoặc đọc nhầm dữ liệu cũ từ read-replica chưa đồng bộ kịp.  
_Giải pháp 11:_ Phân trang theo khóa chính (keyset/cursor pagination) thay vì `OFFSET` lớn, chia nhỏ giao dịch (mỗi lần 500–1.000 dòng kèm `sleep` ngắn giữa các batch) và ưu tiên trỏ các tác vụ báo cáo nặng sang node read-replica chuyên biệt

***Trường hợp 12:*** **Job chạy thành công (Exit Code 0) nhưng kết quả sai nghiệp vụ:** Script kết thúc không báo lỗi kỹ thuật nhưng lại xử lý 0 bản ghi do nguồn dữ liệu đầu vào rỗng, API đối tác đổi cấu trúc JSON hoặc chứng chỉ SSL sắp hết hạn.  
_Giải pháp 12:_ Gắn **Dead Man's Switch** (heartbeat monitoring như [Healthchecks.io](http://healthchecks.io/), Better Stack) yêu cầu job phải ping báo cáo kèm số lượng bản ghi đã xử lý thành công. Nếu quá hạn không nhận được ping hoặc số bản ghi bằng 0 bất thường, hệ thống lập tức gửi cảnh báo

***Trường hợp 13:*** **Lộ thông tin nhạy cảm (Secrets) qua tham số dòng lệnh hoặc log:** Truyền trực tiếp mật khẩu DB, API token vào lệnh trong crontab (`mysql -pSecret...`), khiến bất kỳ ai chạy lệnh `ps aux` trên máy chủ hoặc xem log lỗi đều đọc được.  
_Giải pháp 13:_ Nạp thông tin nhạy cảm qua biến môi trường từ Secret Manager (Vault, AWS Secrets Manager, Kubernetes Secrets) hoặc file cấu hình được phân quyền đọc nghiêm ngặt (`chmod 600`), đồng thời lọc (mask) dữ liệu nhạy cảm trước khi xuất log.
