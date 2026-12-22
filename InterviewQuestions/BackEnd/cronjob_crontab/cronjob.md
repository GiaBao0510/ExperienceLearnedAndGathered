# Cronjob

**Cronjob** là một tác vụ được lập lịch để tự động chạy vào một thời điểm hoặc theo chu kỳ nhất định trên hệ điều hành Linux/Unix.

Có thể hình dung cronjob như một chiếc "đồng hồ hẹn giờ": đến đúng thời điểm đã thiết lập, hệ thống tự chạy một lệnh hoặc chương trình mà không cần người dùng thao tác.

Cronjob thường được dùng để:

- Sao lưu database mỗi ngày.
- Gửi báo cáo định kỳ qua email.
- Đồng bộ dữ liệu giữa các hệ thống.
- Xóa file tạm hoặc file log cũ.
- Chạy script kiểm tra tình trạng hệ thống.
- Cập nhật dữ liệu cho website.
- Thực hiện các tác vụ nền định kỳ của ứng dụng.

Cronjob phổ biến trên các máy chủ Linux như Ubuntu, Debian, RHEL, Rocky Linux, AlmaLinux và trên các máy chủ cloud. Trong phát triển ứng dụng, nhiều ngôn ngữ (Go, Java, C#...) có thư viện lập lịch sử dụng cú pháp tương tự cron, nhưng đó là cơ chế chạy bên trong ứng dụng, không phải cron của hệ điều hành.

## Cronjob hoạt động như thế nào?

Cronjob được vận hành bởi một dịch vụ nền (daemon) tên là **cron** (`cron` trên Debian/Ubuntu, `crond` trên RHEL). Mỗi phút, cron kiểm tra danh sách tác vụ đã lập lịch; nếu thời gian hiện tại khớp với cấu hình thì thực thi lệnh tương ứng. Vì vậy, **độ chi tiết nhỏ nhất của cron là 1 phút**.

Một cronjob gồm các yếu tố chính:

- **Thời gian thực hiện:** xác định khi nào tác vụ chạy.
- **Lệnh thực thi:** chương trình, script hoặc câu lệnh cần chạy.
- **Đầu ra:** mọi nội dung lệnh ghi ra stdout và stderr. Cron gửi đầu ra này qua email cho chủ crontab (hoặc địa chỉ trong biến `MAILTO`), trừ khi bạn chuyển hướng vào file log hoặc `/dev/null`. Việc gửi email chỉ hoạt động khi máy đã cài và cấu hình trình gửi thư (MTA); nhiều máy chủ mặc định không có, khi đó đầu ra có thể bị mất.

Ví dụ, doanh nghiệp thiết lập tác vụ sao lưu dữ liệu vào 2 giờ sáng mỗi ngày. Đến giờ, cron tự gọi script backup mà quản trị viên không cần đăng nhập vào server. Cơ chế này giúp tự động hóa công việc lặp lại, giảm thao tác thủ công và hạn chế việc quên thực hiện.

Cần lưu ý: cron chỉ **khởi chạy** lệnh. Cron không tự thử lại khi lệnh thất bại, không ngăn hai lần chạy chồng lên nhau và không chạy bù những lần bị lỡ khi máy đang tắt.

## Cấu trúc cơ bản của Cronjob

Cronjob thường được cấu hình thông qua tệp **crontab**. Mỗi dòng gồm các trường thời gian và lệnh thực thi:

| Trường | Giá trị hợp lệ | Ý nghĩa |
|---|---|---|
| Phút | 0–59 | Tác vụ chạy vào phút nào |
| Giờ | 0–23 | Tác vụ chạy vào giờ nào |
| Ngày trong tháng | 1–31 | Ngày cụ thể trong tháng |
| Tháng | 1–12 hoặc `jan`–`dec` | Tháng thực hiện |
| Ngày trong tuần | 0–7 hoặc `sun`–`sat` (0 và 7 đều là Chủ nhật) | Thứ thực hiện |
| Command | Chuỗi lệnh | Lệnh hoặc chương trình cần chạy |

![](https://tenten.vn/tin-tuc/wp-content/uploads/2024/08/cronjob-2-768x231.png)

## Cú pháp cron gồm những gì?

Cú pháp cron gồm 5 trường thời gian cách nhau bằng dấu cách (hoặc tab), tiếp theo là lệnh. Thứ tự luôn là: phút, giờ, ngày trong tháng, tháng, ngày trong tuần ([man crontab(5), Ubuntu 24.04](https://manpages.ubuntu.com/manpages/noble/man5/crontab.5.html)).

```text
 ┌───────────── phút (0-59)
 │ ┌─────────── giờ (0-23)
 │ │ ┌───────── ngày trong tháng (1-31)
 │ │ │ ┌─────── tháng (1-12)
 │ │ │ │ ┌───── ngày trong tuần (0-7)
 │ │ │ │ │
 * * * * *  lệnh cần chạy
```

Các toán tử:

| Ký hiệu | Ý nghĩa | Ví dụ |
|---|---|---|
| `*` | Mọi giá trị | `*` ở trường giờ: mọi giờ |
| `,` | Danh sách | `6,18`: lúc 6 và 18 |
| `-` | Khoảng | `1-5`: từ thứ Hai đến thứ Sáu |
| `/` | Bước nhảy | `*/10` ở trường phút: phút 0, 10, 20, 30, 40, 50 |

![](https://tino.vn/blog/wp-content/uploads/2026/10/cron-jobs-la-gi-cu-phap-5-truong-1024x549.webp)

Một số điểm dễ nhầm:

- Trường ngày trong tuần nhận **0–7**, trong đó 0 và 7 đều là Chủ nhật; `1-5` là thứ Hai đến thứ Sáu, `2-4` là thứ Ba đến thứ Năm.
- Có thể viết tên thay số: `mon,wed,fri`, `jan-mar` (được hỗ trợ trên các bản cron hiện đại như Debian cron và cronie; một số bản cũ không cho phép dùng tên trong khoảng hoặc danh sách).
- Ký hiệu `L`, `W`, `#`, `?` và trường giây là cú pháp của Quartz (Java) hoặc một số dịch vụ cloud, **không** dùng được trong crontab của Linux.
- Khi cả "ngày trong tháng" và "ngày trong tuần" cùng bị giới hạn (không bắt đầu bằng `*`), lệnh chạy khi **một trong hai** khớp. Ví dụ `30 4 1,15 * 5` chạy lúc 4:30 ngày 1, ngày 15 **và** mọi thứ Sáu.
- `*/n` tính lại từ đầu mỗi chu kỳ. `*/7` ở trường phút chạy ở phút 0, 7, ..., 56 rồi lại phút 0, nên khoảng cách cuối chỉ là 4 phút.
- Ký tự `%` trong lệnh được cron hiểu là xuống dòng, phần phía sau dấu `%` đầu tiên được đưa vào stdin. Muốn dùng ký tự này (ví dụ trong `date +%F`) phải viết `\%`.
- Chú thích `#` phải nằm trên **dòng riêng**. Chú thích đặt cuối dòng lệnh sẽ bị coi là một phần của lệnh.
- Dòng cuối của crontab phải kết thúc bằng ký tự xuống dòng.

### Ví dụ lịch cron hay dùng

**Ví dụ 1: Các lịch thông dụng**

| Biểu thức | Ý nghĩa | Dùng cho |
|---|---|---|
| `*/5 * * * *` | Mỗi 5 phút | Xử lý hàng đợi email, `wp-cron.php` |
| `0 * * * *` | Phút 0 của mỗi giờ | Đồng bộ dữ liệu, tạo sitemap |
| `30 2 * * *` | 2:30 sáng mỗi ngày | Backup database, mã nguồn |
| `0 8 * * 1-5` | 8:00 từ thứ Hai đến thứ Sáu | Báo cáo ngày làm việc |
| `0 0 1 * *` | 0:00 ngày 1 hằng tháng | Xóa log cũ, chốt số liệu tháng |
| `0 3 * * 0` | 3:00 sáng Chủ nhật | Dọn file tạm, tối ưu bảng |
| `15 1 1,15 * *` | 1:15 sáng ngày 1 và 15 | Hóa đơn, nhắc gia hạn |

**Ví dụ 2: Các biểu thức dễ đọc nhầm**

| Dòng crontab | Ý nghĩa thực tế |
|---|---|
| `0 6,18 * * * /bin/sh /home/user/backup.sh` | Chạy backup lúc 06:00 và 18:00 hằng ngày. |
| `0 */6 * * * /scripts/monitor.sh` | Chạy lúc 00:00, 06:00, 12:00, 18:00. |
| `0 * 20 7 * /bin/sh /home/user/backup.sh` | Chạy mỗi giờ trong ngày 20/07 (24 lần). |
| `* * * 1,2,5 * /scripts/script.sh` | Chạy **mỗi phút** trong suốt tháng 1, 2 và 5. |
| `0 0 1 1,2,5 * /scripts/script.sh` | Chạy đúng một lần vào 00:00 ngày 1 của tháng 1, 2 và 5. |
| `10-59/5 5 * * * /home/user/script.sh` | Chạy mỗi 5 phút từ 05:10 đến 05:55. |
| `0 8 1 */3 * /home/user/script.sh` | Chạy hằng quý: 08:00 ngày 1 của tháng 1, 4, 7, 10. |
| `* * * * * /scripts/script.sh; /scripts/script2.sh` | **Một** cronjob chạy hai lệnh nối tiếp nhau, mỗi phút. |
| `@reboot /scripts/script.sh` | Chạy một lần khi cron daemon khởi động cùng hệ thống. |

**Ví dụ 3: Một tệp crontab hoàn chỉnh**

```sh
# Shell dùng để chạy lệnh (mặc định là /bin/sh)
SHELL=/bin/bash
# Khai báo PATH tường minh; cron không nạp PATH từ phiên đăng nhập
PATH=/usr/local/bin:/usr/bin:/bin
# Tắt gửi email; đầu ra được ghi vào file log
MAILTO=""

# Dọn file tạm lúc 03:00 hằng ngày
0 3 * * * /scripts/clean.sh >> /home/deploy/logs/clean.log 2>&1

# Backup lúc 02:00, không chạy chồng nếu lần trước chưa xong
0 2 * * * flock -n /tmp/backup.lock /scripts/backup.sh >> /home/deploy/logs/backup.log 2>&1

# 17:00 Chủ nhật hằng tuần
0 17 * * sun /scripts/weekly.sh >> /home/deploy/logs/weekly.log 2>&1

# Mỗi 8 giờ (00:00, 08:00, 16:00)
0 */8 * * * /scripts/sync.sh >> /home/deploy/logs/sync.log 2>&1

# Mỗi 30 phút, ghi log theo ngày (dấu % phải viết là \%)
*/30 * * * * /scripts/monitor.sh >> /home/deploy/logs/monitor-$(date +\%F).log 2>&1
```

**Múi giờ:** giờ chạy được tính theo múi giờ hệ thống của máy đang chạy cron, không phải múi giờ của người quản trị. Máy chủ cloud thường đặt UTC: 02:00 UTC là 09:00 giờ Việt Nam. Kiểm tra bằng `timedatectl`. Debian cron không hỗ trợ lịch theo múi giờ riêng cho từng người dùng; cronie (RHEL) hỗ trợ biến `CRON_TZ`. Với múi giờ có giờ mùa hè (DST), nên tránh đặt lịch trong khung giờ chuyển đổi.

**Chuỗi tắt** thay cho 5 trường thời gian:

| Chuỗi | Tương đương |
|---|---|
| `@hourly` | `0 * * * *` |
| `@daily` (hoặc `@midnight`) | `0 0 * * *` |
| `@weekly` | `0 0 * * 0` |
| `@monthly` | `0 0 1 * *` |
| `@yearly` (hoặc `@annually`) | `0 0 1 1 *` |
| `@reboot` | Chạy một lần khi cron daemon khởi động |

Lưu ý: `@reboot` có thể chạy trước khi các dịch vụ khác (database, mạng) sẵn sàng.

## Quản lý crontab và lưu ý vận hành

### Các lệnh cơ bản

```sh
crontab -e                      # Chỉnh sửa crontab của người dùng hiện tại
crontab -l                      # Xem danh sách
crontab -r                      # XÓA TOÀN BỘ crontab, không hỏi lại
crontab -i -r                   # Xóa nhưng có hỏi xác nhận
sudo crontab -u www-data -e     # Chỉnh crontab của người dùng khác

crontab -l > crontab.bak        # Sao lưu trước khi sửa
```

Ngoài crontab của từng người dùng còn có `/etc/crontab` và thư mục `/etc/cron.d/`. Hai nơi này có thêm **trường tên người dùng** trước lệnh:

```text
0 2 * * * deploy /scripts/backup.sh
```

Trên Debian/Ubuntu, tên file trong `/etc/cron.d/` không nên chứa dấu chấm (ví dụ `backup.cron` sẽ bị bỏ qua).

### Những lỗi thường gặp

| Triệu chứng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Lệnh chạy được trong terminal nhưng không chạy bằng cron | Môi trường của cron tối giản, `PATH` khác, không nạp `.bashrc` | Dùng đường dẫn tuyệt đối, khai báo biến môi trường trong crontab hoặc script |
| Script báo không có quyền | Thiếu quyền thực thi hoặc sai người dùng | `chmod +x`, kiểm tra crontab thuộc người dùng nào |
| Cú pháp Bash bị lỗi | Cron mặc định dùng `/bin/sh` | Thêm shebang `#!/bin/bash` hoặc đặt `SHELL=/bin/bash` |
| Nhiều tiến trình chạy chồng nhau | Tác vụ chạy lâu hơn chu kỳ | Dùng `flock -n` |
| Không biết job có chạy hay không | Không ghi log | Chuyển hướng `>> file.log 2>&1` |

Xem nhật ký của cron daemon: `journalctl -u cron` (Debian/Ubuntu) hoặc `journalctl -u crond` (RHEL). Nhật ký này cho biết lệnh có được khởi chạy hay không; lỗi bên trong lệnh cần xem ở file log của chính tác vụ.

---

## Mở rộng: các giải pháp thay thế

Phần này không thuộc nội dung chính. Cron vẫn là lựa chọn phù hợp cho tác vụ đơn giản trên một máy.

| Giải pháp | Phù hợp khi | Đánh đổi |
|---|---|---|
| **systemd timer** | Cần log tập trung qua `journalctl`, chạy bù lần bị lỡ (`Persistent=true`), quản lý phụ thuộc giữa dịch vụ | Phải viết hai file (`.service`, `.timer`), dài hơn một dòng crontab |
| **anacron** | Máy không bật liên tục nhưng tác vụ hằng ngày/tuần phải được chạy bù | Độ chi tiết tính theo ngày |
| **Kubernetes CronJob** | Ứng dụng đã chạy trên Kubernetes; có `concurrencyPolicy`, `timeZone`, chính sách thử lại | Cần hạ tầng Kubernetes; tác vụ nên lũy đẳng vì có thể chạy hơn một lần |
| **Thư viện trong ứng dụng** (`robfig/cron` cho Go, Quartz cho Java, Hangfire cho .NET) | Lịch gắn chặt với logic ứng dụng | Khi chạy nhiều instance, cần khóa phân tán để tránh chạy trùng |
| **Workflow orchestrator** (Airflow, Temporal) | Nhiều bước phụ thuộc nhau, cần thử lại và theo dõi trạng thái | Phức tạp để triển khai và vận hành |

**Giám sát:** với tác vụ quan trọng như backup, nên dùng cơ chế "dead man's switch": tác vụ gửi tín hiệu đến dịch vụ giám sát sau khi chạy thành công, và hệ thống cảnh báo khi **không** nhận được tín hiệu đúng hạn. Đồng thời cần định kỳ thử khôi phục từ bản backup.

---

### Tài liệu tham khảo

1. https://tino.vn/blog/cron-jobs-la-gi/
2. https://devops.vn/posts/cron-job-trong-bash-devops-tu-dong-hoa-theo-lich-hieu-qua/
3. crontab(5), Ubuntu 24.04: https://manpages.ubuntu.com/manpages/noble/man5/crontab.5.html
4. crontab(5), Debian: https://manpages.debian.org/testing/cron/crontab.5.en.html
