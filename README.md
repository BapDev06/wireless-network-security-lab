# Tấn công và phòng vệ trên mạng không dây

Bài tập lớn môn **An toàn hệ thống thông tin**, thực hiện bởi **Nhóm 2 – DH24IT01**, Khoa Công nghệ Thông tin, Trường Đại học Mở Thành phố Hồ Chí Minh.

**Giảng viên hướng dẫn:** ThS. Lưu Quang Phương.

Repository lưu hướng dẫn dựng lab, báo cáo thực nghiệm, dữ liệu bắt gói và tài liệu tổng hợp của nhóm. Các phép thử được triển khai trong máy ảo với Wi-Fi mô phỏng và mạng LAN ảo do nhóm quản lý.

## Nội dung thực nghiệm

| Kịch bản | Nội dung và kết quả ghi nhận |
| --- | --- |
| **S1 – Kiểm tra mật khẩu WPA2** | Thu handshake và kiểm tra mật khẩu bằng Aircrack-ng. Báo cáo TV3 ghi nhận tìm được mật khẩu khi ứng viên đúng có trong wordlist. Kết quả phụ thuộc capture và danh sách thử của từng lần chạy. |
| **S2 – Deauthentication và PMF** | So sánh PMF tắt với PMF bắt buộc. Trong sáu lượt thử giả mạo bổ sung, cả ba lượt OFF đều ghi nhận Client ngắt rồi kết nối lại. Cả ba lượt ON ghi nhận Client loại bỏ khung giả mạo không được bảo vệ, duy trì kết nối và không mất gói ping trong khoảng đo. |
| **S3 – ARP spoofing và HTTP/HTTPS** | Quan sát thay đổi ánh xạ IP–MAC, thử Static ARP và so sánh lưu lượng HTTP/HTTPS. HTTP đọc được nội dung trong capture. Capture HTTPS cập nhật ghi nhận TLS 1.3 giữa Client và Server trong mạng lab. |

Kết quả chi tiết, cấu hình, ảnh và giới hạn của từng phép thử được trình bày trong báo cáo tương ứng. Phần phân tích Wireshark của TV6 sử dụng một số dữ liệu ban đầu. Khi đối chiếu PMF và HTTPS, cần tham chiếu thêm bộ thử giả mạo của TV4 và capture HTTPS cập nhật của TV5.

## Tài liệu trong repository

| Thư mục | Nội dung |
| --- | --- |
| [`moi-truong/`](moi-truong/) | Hướng dẫn thiết lập Kali Linux, Wi-Fi mô phỏng và bàn giao môi trường. |
| [`kich-ban/`](kich-ban/) | Báo cáo từng kịch bản, cấu hình, script, capture và log liên quan. |
| [`quan-ly/`](quan-ly/) | Phân công công việc và bảng theo dõi tiến độ. |
| [`bao-cao/`](bao-cao/) | Báo cáo tổng hợp và tài liệu trình bày của nhóm. |

## Môi trường và cách chạy lại

- **Nền tảng:** VMware Workstation và Kali Linux.
- **Wi-Fi mô phỏng:** `mac80211_hwsim`, network namespace, `hostapd`, `wpa_supplicant` và `iw`.
- **Thực nghiệm và phân tích:** Aircrack-ng, `arpspoof`, Wireshark và TShark.
- **Dịch vụ HTTP/HTTPS:** Python, OpenSSL và `curl`.

1. Thiết lập máy ảo và môi trường theo hướng dẫn trong [`moi-truong/`](moi-truong/).
2. Mở báo cáo của kịch bản cần thực hiện trong [`kich-ban/`](kich-ban/) và chuẩn bị đúng các file đi kèm.
3. Kiểm tra namespace, tên giao diện, IP, MAC và đường dẫn thực tế trước khi chạy lệnh. MAC và tên giao diện có thể thay đổi khi dựng lại lab.
4. Thực hiện theo thứ tự trong tài liệu, lưu capture và log của lần chạy, rồi đối chiếu với kết quả được báo cáo.

S1 và S2 sử dụng AP–Client Wi-Fi mô phỏng. S3 sử dụng mạng LAN ảo với Client và Server trong cùng subnet. Các kết quả áp dụng trong phạm vi mô hình và điều kiện thử nghiệm đã ghi nhận.

## Thành viên và phân công

| Thành viên | Công việc chính |
| --- | --- |
| Ngô Nhật Tuấn | Điều phối, kiểm tra bài và tổng hợp báo cáo. |
| Lương Thanh Tuấn | Thiết lập và bàn giao môi trường lab. |
| Trần Gia Khiêm | S1 – Handshake và kiểm tra mật khẩu WPA2. |
| Lê Nhân Nghĩa | S2 – Deauthentication và PMF. |
| Huỳnh Dương Khang | S3 – ARP spoofing và HTTP/HTTPS. |
| Nguyễn Trùng Khánh Nguyên | Phân tích gói tin bằng Wireshark. |
| Phùng Đăng Phúc | Kiểm tra chạy lại và quay video demo. |
