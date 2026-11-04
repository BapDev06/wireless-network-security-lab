# Tấn công và phòng vệ trên mạng không dây

Bài tập lớn môn **An toàn hệ thống thông tin**, thực hiện bởi nhóm **7 thành viên**.

Đề tài tập trung tìm hiểu một số hình thức tấn công liên quan đến mạng không dây, mô phỏng trong môi trường máy ảo và thử nghiệm các biện pháp phòng vệ. Qua từng tình huống, nhóm ghi lại thao tác, quan sát kết quả và giải thích dựa trên dữ liệu thu được.

## Mục tiêu

- Tìm hiểu nguyên lý và điều kiện xảy ra của các tình huống được chọn.
- Dựng môi trường giả lập để thực hiện thử nghiệm và demo.
- Quan sát dấu hiệu qua bản bắt gói, log và trạng thái kết nối.
- So sánh kết quả trước và sau khi áp dụng biện pháp phòng vệ.
- Tổng hợp quá trình thực hiện thành báo cáo có hướng dẫn và ảnh minh chứng.

## Nội dung thực hiện

| Nội dung | Hướng thử nghiệm và đánh giá |
| --- | --- |
| Kiểm tra mật khẩu Wi-Fi WPA2 | Thu dữ liệu xác thực trong lab, kiểm tra bằng danh sách mật khẩu tự tạo và so sánh hai trường hợp mật khẩu yếu, mật khẩu dài ngẫu nhiên. |
| Giả mạo khung ngắt kết nối Wi-Fi | Quan sát ảnh hưởng đến kết nối và so sánh khi tắt, bật bắt buộc tính năng bảo vệ khung quản lý PMF. |
| ARP spoofing và HTTP/HTTPS | Mô phỏng trên mạng nội bộ ảo, theo dõi thay đổi bảng ARP và so sánh nội dung có thể quan sát khi sử dụng HTTP, HTTPS. |
| Phân tích và kiểm tra phòng vệ | Dùng Wireshark đối chiếu bản bắt gói với log, kiểm tra lại cấu hình phòng vệ và chạy lại các bước demo. |

Phần ARP spoofing minh họa rủi ro trong mạng nội bộ sau khi thiết bị đã kết nối vào mạng. Thử nghiệm này sử dụng mạng Ethernet ảo, không đại diện cho việc tấn công trực tiếp qua sóng Wi-Fi.

## Môi trường và công cụ

Các bài Wi-Fi sử dụng radio mô phỏng trong máy ảo Linux. Bài ARP spoofing sử dụng mạng riêng giữa các máy ảo hoặc các môi trường mạng được tách biệt bên trong máy ảo.

Các công cụ dự kiến sử dụng gồm:

- **mac80211_hwsim, hostapd, wpa_supplicant:** thiết lập AP và client Wi-Fi mô phỏng.
- **Aircrack-ng:** kiểm tra mật khẩu WPA2 từ dữ liệu thu trong lab.
- **Wireshark:** bắt gói và phân tích lưu lượng.
- **Bettercap:** thực hiện tình huống ARP spoofing.
- **Kismet:** thử quan sát và ghi nhận cảnh báo nếu nguồn thu mô phỏng tương thích.

Phiên bản, cấu hình và công cụ thực tế được ghi trong hướng dẫn của từng phần.

## Sản phẩm của đề tài

- Hướng dẫn thiết lập, khởi động và khôi phục môi trường lab.
- Tài liệu Word của từng thành viên, trình bày từng bước và chèn ảnh kết quả tương ứng.
- Bản bắt gói, log, cấu hình và dữ liệu thử cần thiết để đối chiếu kết quả.
- Báo cáo tổng hợp lý thuyết, thực nghiệm, biện pháp phòng vệ và hạn chế.
- Slide, kịch bản demo và video dự phòng từ lần chạy thực tế.

## Phạm vi thử nghiệm

Các thử nghiệm chỉ thực hiện trong môi trường giả lập do nhóm thiết lập, sử dụng thiết bị và dữ liệu của lab.

Kết quả được cập nhật theo tiến độ thực hiện. 
