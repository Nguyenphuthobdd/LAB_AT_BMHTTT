
**BÁO CÁO THỰC HÀNH Buổi 15, LAB 6 **
- **Họ và tên:** Nguyễn Phú Thọ
- **Mã số sinh viên:** 1150080158
- **Lớp:** 11_ĐH_CNPM2
- **Tên bài Lab:** Lab 6 An toàn mạng và giám sát hệ thống
- **Link Video thực hành YouTube:** https://www.youtube.com/@akali6054
- **Link Video thực hành YouTube:** https://youtu.be/MG4lf0WYwTs

**1. Nội dung đã thực hiện**
- **Chuẩn bị môi trường thực hành**
  - Cài Python 3.12.10 song song với bản Python sẵn có trên máy, tạo môi trường ảo .venv riêng cho bài lab.
  - Cài đủ 4 thư viện trong requirements.txt gồm scapy, requests, psutil và python-telegram-bot.
  - Chạy kiem_tra_moi_truong.py để kiểm tra phiên bản Python, thư viện, Npcap, card Loopback và thông tin card mạng đang dùng, kết quả đạt đầy đủ các dòng OK.
  - Làm quen cú pháp Python qua hello.py và python_co_ban.py gồm biến, rẽ nhánh, vòng lặp, danh sách, hàm, từ điển, giá trị None và xử lý ngoại lệ.
- **Bài 01 Xây dựng Web Server**
  - Bậc 1 tạo máy chủ HTTP trả về một dòng văn bản cố định cho mọi đường dẫn, quan sát trình duyệt hiển thị nội dung Hello trên cổng 8080.
  - Tạo bản sao cố ý sai thụt lề để quan sát lỗi IndentationError, sau đó sửa lại đúng cấu trúc hàm.
  - Bậc 2 phân nhánh theo đường dẫn, trang chủ và trang quản trị trả mã 200, đường dẫn không tồn tại trả mã 404 kèm nội dung Page not found.
  - Bậc 3 phục vụ hai trang HTML index.html và admin.html, sửa tiêu đề trang chủ rồi tải lại để thấy nội dung thay đổi mà không cần khởi động lại máy chủ.
- **Bài 02 Hỏi ARP lấy địa chỉ MAC của gateway**
  - Xác định card Wi-Fi, địa chỉ IPv4 của máy và địa chỉ gateway trên mạng nhà.
  - Chạy network_scanner.py gửi yêu cầu ARP tới gateway, nhận phản hồi chứa địa chỉ MAC của gateway và tra được hãng sản xuất thiết bị.
  - Đối chiếu kết quả với bảng ARP của Windows bằng lệnh arp -a để kiểm chứng hai nguồn cho cùng một địa chỉ MAC.
- **Bài 03 Bắt gói TCP trên card Loopback**
  - Chạy network_capture.py nghe trên card Loopback Pseudo-Interface 1 với bộ lọc TCP cổng 8080 và địa chỉ 127.0.0.1.
  - Tạo kết nối HTTP tới trang quản trị trong thời gian bắt gói, thu được đủ ba gói bắt tay ba bước gồm cờ S, cờ SA và cờ A trên cùng một cặp cổng, kèm các gói dữ liệu PA và gói đóng kết nối FA.
- **Bài 04 Kiểm tra cổng trước và sau khi dừng máy chủ**
  - Chạy port_scanner.py thử kết nối TCP tới ba cổng 80, 443 và 8080 trên địa chỉ 127.0.0.1.
  - Phân biệt ba trạng thái OPEN khi kết nối thành công, CLOSED khi bị từ chối và UNKNOWN khi hết thời gian chờ hoặc gặp lỗi khác.
  - So sánh kết quả khi máy chủ Lab 6 đang chạy và sau khi dừng máy chủ để thấy cổng 8080 thay đổi trạng thái.
- **Bài 05 Quan sát ping và chỉnh sửa bản sao ICMP**
  - Chạy icmp_listen.py bắt gói ping cục bộ, thu được các cặp Echo Request Type 8 và Echo Reply Type 0 trùng ID và Seq, đồng thời lưu gói gốc vào icmp_original.pcap.
  - Chạy icmp_change.py đọc gói Echo Request đã lưu, thay payload thành LAB6_MODIFIED trên bản sao trong bộ nhớ, xóa trường độ dài và hai trường checksum để Scapy tính lại.
  - Kết quả cho độ dài IP bằng 41 byte, địa chỉ nguồn và đích giữ nguyên 127.0.0.1, bản sao được lưu vào icmp_modified.pcap và không phát lên mạng.
- **Bài 06 Giám sát hệ thống và tạo bản tin thông báo**
  - Đo nhanh CPU và RAM bằng monitor_b1.py, sau đó chạy monitor.py ghi ba mẫu giám sát cách nhau 10 giây vào system_monitor.log.
  - Mỗi mẫu gồm thời gian, CPU, bộ nhớ, hệ điều hành, phiên bản Python, đĩa, lưu lượng mạng và tối đa năm tiến trình.
  - Đi nhánh ngoại tuyến bằng monitor-bot-offline.py tạo ba bản tin Local chứa Sample, CPU và RAM cách nhau 60 giây, không gửi Telegram và không dùng token hay Chat ID.
- **Bài tập mở rộng**
  - Xây dựng giao diện Tkinter port_gui.py kiểm tra ba cổng trên máy, bấm nút Quet để hiển thị trạng thái từng cổng, cổng 8080 hiện OPEN khi máy chủ đang chạy.

**2. Kết quả thực hiện**
- **Hiểu cách máy chủ HTTP xử lý yêu cầu**
  - Phân biệt mã trạng thái 200 và 404, hiểu vai trò của đường dẫn trong việc chọn nội dung trả về và cách sửa tệp HTML có hiệu lực ngay khi tải lại trang.
  - Nhận biết lỗi thụt lề trong Python và cách đọc thông báo lỗi để xác định đúng dòng gây lỗi.
- **Hiểu cơ chế phân giải địa chỉ trong mạng cục bộ**
  - ARP giúp máy tìm địa chỉ MAC tương ứng với địa chỉ IP của gateway trước khi gửi khung dữ liệu trong mạng nhà.
  - Kết quả tra hãng từ địa chỉ MAC cho thấy gateway thuộc nhà mạng đang sử dụng.
- **Đọc được quá trình thiết lập kết nối TCP**
  - Gói S do phía khách gửi để mở kết nối, gói SA do phía máy chủ trả lời, gói A do phía khách xác nhận, sau đó dữ liệu HTTP mới được trao đổi.
  - Việc bắt gói chỉ thực hiện trên card Loopback của chính máy, không nghe lưu lượng của thiết bị khác.
- **Đánh giá được trạng thái cổng dịch vụ**
  - Cổng OPEN cho thấy có dịch vụ đang chấp nhận kết nối, cổng CLOSED cho thấy kết nối bị từ chối tại thời điểm thử.
  - Kết quả cổng 443 OPEN cho thấy trên máy còn dịch vụ khác đang dùng cổng này, cần ghi đúng thực tế thay vì ép theo ví dụ trong tài liệu.
- **Hiểu cấu trúc gói ICMP và vai trò của checksum**
  - Echo Request và Echo Reply phân biệt bằng trường Type, cặp gói cùng lượt có ID và Seq trùng nhau.
  - Khi payload thay đổi, độ dài gói và checksum phải tính lại, việc chỉnh sửa chỉ làm trên bản sao đã lưu để bảo đảm an toàn.
- **Theo dõi được tài nguyên hệ thống theo thời gian**
  - Ba mẫu giám sát cho thấy CPU và RAM thay đổi giữa các thời điểm đo, nhật ký có dấu thời gian giúp đối chiếu lại sau khi chương trình kết thúc.
  - Nhánh ngoại tuyến kiểm chứng được nội dung bản tin mà không cần tài khoản Telegram, kết quả được ghi là Local thay vì Sent.

**3. Các lưu ý**
- Ảnh chụp minh chứng cho từng bài, gồm kiểm tra môi trường, Web Server ba bậc, ARP gateway, bắt tay TCP, kiểm tra cổng, ping ICMP, nhật ký giám sát, ba dòng Local và giao diện mở rộng, được trình bày trong file báo cáo Word đính kèm.
- Khi chạy lại bài lab cần mở đúng thư mục Lab06 chứa requirements.txt, dùng Python trong .venv cho mọi lệnh và bảo đảm cổng 8080 đang trống, nếu trùng với Apache của XAMPP thì tắt Apache hoặc đổi cổng theo hướng dẫn trong tài liệu.
- Bài 02 chỉ thực hiện trên Wi-Fi nhà hoặc điểm phát cá nhân, tắt VPN khi hỏi ARP gateway, Bài 03 và Bài 05 chỉ bắt gói trên card Loopback của chính máy.
- Gói ICMP đã chỉnh sửa tuyệt đối không phát lên mạng, chỉ lưu thành tệp PCAP để quan sát.
- Khi đóng gói nộp bài không đưa .venv, tệp PCAP, tệp nhật ký sinh ra khi chạy và thông tin đăng nhập vào gói mã nguồn.
