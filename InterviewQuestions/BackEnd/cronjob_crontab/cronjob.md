
# Cronjob

**Cronjob** là một tác vụ được lập lịch để tự động chạy vào một thời điểm hoặc theo chu kỳ nhất định trên hệ điều hành Linux/Unix.

Hiểu đơn giản, bạn có thể xem Cronjob như một chiếc "đồng hồ tự động". Khi đến đúng thời gian đã được thiết lập, hệ thống sẽ tự chạy một lệnh hoặc chương trình mà không cần người dùng thao tác thủ công.

Ví dụ, Cronjob có thể được sử dụng để:

-   Tự động sao lưu database mỗi ngày.
-   Gửi báo cáo định kỳ qua email.
-   Đồng bộ dữ liệu giữa các hệ thống.
-   Xóa file tạm hoặc file log cũ.
-   Chạy script kiểm tra tình trạng hệ thống.
-   Tự động cập nhật dữ liệu cho website.
-   Thực hiện các tác vụ nền của ứng dụng.

Cronjob đặc biệt phổ biến trên các máy chủ Linux như Ubuntu, Debian, CentOS, các môi trường Cloud Server và cũng như các ngôn ngữ lập trình (GO, JAVA, C-SHARP,...).

## Cronjob hoạt động như thế nào?

Để hiểu rõ hơn Cronjob là gì, cần biết Cronjob được vận hành bởi một dịch vụ nền có tên là **Cron**. Cron liên tục kiểm tra danh sách các tác vụ đã được lập lịch. Khi thời gian hiện tại trùng với thời gian được cấu hình, Cron sẽ tự động thực thi lệnh tương ứng.

Một Cronjob thường bao gồm ba thành phần chính:

-   **Thời gian thực hiện:** Xác định khi nào tác vụ sẽ chạy.
-   **Lệnh thực thi:** Xác định chương trình, script hoặc câu lệnh cần chạy.
- **Đầu ra:** mọi thứ lệnh in ra màn hình. cron gửi đầu ra này qua email cho chủ tài khoản (hoặc địa chỉ trong biến MAILTO), trừ khi bạn chuyển nó vào file log hay `/dev/null`.
   
Ví dụ, doanh nghiệp có thể thiết lập một tác vụ tự động sao lưu dữ liệu vào 2 giờ sáng mỗi ngày. Khi đến đúng thời gian, Cron sẽ tự động gọi script backup mà không cần quản trị viên đăng nhập vào server.

Nhờ cơ chế này, nhiều công việc lặp lại có thể được tự động hóa, giúp giảm thao tác thủ công và hạn chế nguy cơ quên thực hiện công việc.

## Cấu trúc cơ bản của Cronjob

Cronjob thường được cấu hình thông qua tệp **crontab**. Một dòng Cronjob cơ bản thường bao gồm các trường xác định thời gian và câu lệnh thực thi. Các trường thời gian phổ biến bao gồm:

| Trường         | Ý nghĩa                       |
|----------------|-------------------------------|
| Phút           | Tác vụ chạy vào phút nào       |
| Giờ            | Tác vụ chạy vào giờ nào        |
| Ngày trong tháng | Ngày cụ thể trong tháng      |
| Tháng          | Tháng thực hiện               |
| Ngày trong tuần | Thứ thực hiện                |
| Command        | Lệnh hoặc chương trình cần chạy |

![](https://tenten.vn/tin-tuc/wp-content/uploads/2024/08/cronjob-2-768x231.png)

## Cú pháp cron gồm những gì?

Cú pháp cron gồm 5 trường thời gian cách nhau bằng dấu cách, tiếp theo là lệnh. Thứ tự luôn là phút, giờ, ngày trong tháng, tháng, thứ trong tuần; dấu `*` nghĩa là “mọi giá trị” ([man crontab(5), Ubuntu 24.04](https://manpages.ubuntu.com/manpages/noble/man5/crontab.5.html)).

![](https://tino.vn/blog/wp-content/uploads/2026/10/cron-jobs-la-gi-cu-phap-5-truong-1024x549.webp)

Một số điểm bài cũ và nhiều tài liệu trên mạng viết sai:

-   Trường thứ nhận **0–7**, trong đó cả 0 và 7 đều là Chủ nhật; `1-5` là thứ Hai đến thứ Sáu, `2-4` là thứ Ba đến thứ Năm.
-   Có thể viết tên thay số: `mon,wed,fri`, `jan-mar`.
-   Ký hiệu `L`, `W`, `#`, `?` và trường giây là cú pháp của Quartz (Java) hay một số dịch vụ đám mây, **không** dùng được trong crontab của Linux.
-   Khi cả “ngày trong tháng” và “thứ” cùng bị giới hạn, lệnh chạy khi **một trong hai** khớp. Ví dụ `30 4 1,15 * 5` chạy lúc 4:30 ngày 1, ngày 15 _và_ mọi thứ Sáu.
-   Ký tự `%` trong lệnh bị cron đổi thành xuống dòng; muốn dùng (ví dụ trong `date +%F`) phải viết `\%`.

### Ví dụ lịch cron hay dùng

***Ví dụ 1:***
| Biểu thức | Ý nghĩa | Dùng cho |
| --- | --- | --- |
| `*/5 * * * *` | Mỗi 5 phút | Hàng đợi email, wp-cron.php |
| `0 * * * *` | Phút 0 của mỗi giờ | Đồng bộ dữ liệu, sitemap |
| `30 2 * * *` | 2:30 sáng mỗi ngày | Backup database, mã nguồn (backup WordPress) |
| `0 8 * * 1-5` | 8:00 thứ Hai đến thứ Sáu | Báo cáo ngày làm việc |
| `0 0 1 * *` | 0:00 ngày 1 hàng tháng | Xoá log cũ, chốt số liệu tháng |
| `0 3 * * 0` | 3:00 sáng Chủ nhật | Dọn file tạm, tối ưu bảng |
| `15 1 1,15 * *` | 1:15 sáng các ngày 1, 15 | Hoá đơn, nhắc gia hạn |

***Ví dụ 2:***
| Diễn đạt | Ý nghĩa |
| --- | --- |
| `0 0 * * * /bin/sh backup.sh` | Chạy backup cơ sở dữ liệu vào giữa đêm hàng ngày. |
| `0 6,18 * * * /bin/sh backup.sh` | Chạy backup cơ sở dữ liệu lúc 6AM và 6PM hàng ngày. |
| `0 */6 * * * /scripts/monitor.sh` | Thực thi giám sát mỗi 6 giờ. |
| `*/10 * * * * /home/user/script.sh` | Chạy script trong thư mục chính mỗi 10 phút. |
| `0 * 20 7 * /bin/sh backup.sh` | Chạy backup cơ sở dữ liệu mỗi giờ vào ngày 20/07. |
| `0 0 * * 2 /bin/sh backup.sh` | Chạy backup cơ sở dữ liệu vào giữa đêm mỗi thứ Ba. |
| `* * * 1,2,5 * /script/script.sh` | Chạy lệnh vào tháng 1, tháng 2 và tháng 5. |
| `10-59/5 5 * * * /home/user/script.sh` | Chạy lệnh mỗi 5 phút từ 5:10AM đến 5:59AM hàng ngày. |
| `0 8 1 */3 * /home/user/script.sh` | Chạy lệnh hàng quý vào ngày 1 lúc 8AM. |
| `* * * * * /scripts/script.sh; /scripts/script2.sh` | Đặt lịch nhiều job trên cron job độc lập. |
| `@reboot /scripts/script.sh` | Chạy tác vụ nhất định mỗi khi khởi động hệ thống. |
| `0 0 1 * * /home/user/script.sh` | Chạy lệnh vào ngày đầu tiên của mỗi tháng. |

***Ví dụ 3:***
```sh
#Chạy vào lúc 3 giờ hàng ngày
0 3 * * *  /script/clean.sh
#Chạy vào lúc 17h ngày chủ nhật hàng tuần
0 17 * * sun /scripts/clean.sh
#Cứ 8 tiếng là chạy
0 */8 * * * /scripts/clean.sh
#Cứ 30 phút chạy một lần
*/30 * * * * /script/clean.sh
# Cứ 5 phút lúc 5AM, bắt đầu lúc 5:10 AM.
10-59/5 5 * * *  /script/clean.sh
# Cứ chạy vào tháng 1,2,5 mỗi năm
* * * 1,2,5 *  /script/clean.sh
# Cứ chạy vào ngày đầu tiên của tháng
0 0 1 * *   /script/clean.sh
```

Giờ chạy tính theo múi giờ của máy chủ hosting

Cron còn có các chuỗi tắt thay cho 5 trường: `@hourly` (= `0 * * * *`), `@daily` (= `0 0 * * *`), `@weekly` (= `0 0 * * 0`), `@monthly` (= `0 0 1 * *`), `@yearly` (= `0 0 1 1 *`) và `@reboot` (chạy một lần sau khi máy khởi động)

---
### Trích dẫn:
1. https://tino.vn/blog/cron-jobs-la-gi/
2. https://devops.vn/posts/cron-job-trong-bash-devops-tu-dong-hoa-theo-lich-hieu-qua/

