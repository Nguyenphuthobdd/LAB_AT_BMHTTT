**BÁO CÁO THỰC HÀNH LAB 13**
- **Họ và tên:** Nguyễn Phú Thọ
- **Mã số sinh viên:** 1150080158
- **Tên bài Lab:** Lab 4 Trao đổi khóa Diffie Hellman và TCP Socket
- **Link Video thực hành YouTube:** https://www.youtube.com/@akali6054
- **Link Video thực hành YouTube bổ sung:** chèn sau

**1. Nội dung đã thực hiện**
- **Xây dựng lớp tiện ích mã hóa và trao đổi khóa**
  - **CryptoUtil** tạo cặp khóa Diffie Hellman 2048 bit, tính bí mật chung, tạo vân tay SHA256, dẫn xuất khóa DES 8 byte và khóa AES 16 byte từ bí mật chung.
  - Lớp này cũng hỗ trợ mã hóa và giải mã DES CBC và AES GCM, chuyển đổi dữ liệu sang HEX và Base64.
  - **LocalExchange** trao đổi khóa công khai và khóa DES dẫn xuất qua các tệp trong thư mục data_lab4, khóa riêng chỉ nằm trong bộ nhớ và không bao giờ ghi ra tệp.
  - **FileTextIO** hỗ trợ mở và lưu tệp văn bản txt qua hộp chọn tệp.
- **Hiện thực trao đổi khóa Diffie Hellman với Alice và Bob**
  - **frm_Alice** tạo cặp khóa Diffie Hellman, lưu khóa công khai vào tệp A.pub, đọc khóa công khai của Bob từ tệp B.pub, tính bí mật chung và dẫn xuất khóa DES lưu vào tệp A.txt.
  - **frm_Bob** được sao chép từ form Alice rồi sửa tiêu đề và nhãn, đọc khóa công khai của Alice từ tệp A.pub để dùng cùng tham số chung, tạo cặp khóa của Bob, lưu khóa công khai vào tệp B.pub và lưu khóa DES vào tệp B.txt.
  - Thứ tự đúng là Alice tạo khóa trước, sau đó Bob tạo khóa, hai bên đọc khóa của nhau rồi mới tính bí mật chung, nếu Bob tạo khóa trước Alice thì chương trình báo lỗi chưa có tệp A.pub.
  - Hai bên so sánh vân tay SHA256 của bí mật chung, vân tay phải trùng nhau, khóa DES của hai bên cũng phải trùng nhau.
- **Hiện thực mã hóa DES bằng khóa chung**
  - **frm_DESCS** mở khóa DES của Alice từ tệp A.txt hoặc khóa DES của Bob từ tệp B.txt, nhập bản rõ rồi mã hóa bằng DES CBC.
  - Xóa bản rõ, mở khóa của bên còn lại rồi giải mã, bản rõ hiện lại đúng chứng tỏ hai khóa chung trùng nhau.
  - Form hỗ trợ lưu bản mã ra tệp và mở lại bản mã từ tệp, sửa một ký tự của khóa rồi giải mã thì chương trình báo giải mã thất bại.
- **Hiện thực trao đổi khóa qua TCP Socket**
  - **SocketProtocol** định nghĩa giao thức bắt tay, server gửi khóa công khai, client tạo cặp khóa cùng tham số rồi gửi khóa công khai của mình, hai bên tự tính bí mật chung và dẫn xuất khóa AES.
  - Mọi thông điệp sau bắt tay đều mã hóa bằng AES GCM, mỗi thông điệp tối đa 16000 byte, gửi bằng writeUTF và đọc bằng readUTF.
  - **socket_Server** và **socket_Client** là bản dòng lệnh, server chạy trước và chờ ở cổng 12345, client kết nối tới 127.0.0.1 cổng 12345, gõ thông điệp và gõ exit để thoát.
  - **ServerWorker** chạy server ở luồng nền để giao diện không bị đứng hình khi chờ client, gửi từng dòng nhật ký về form qua hàm log.
  - **frm_socket_Server** có nút Start và Stop, hiển thị nhật ký gồm bản mã nhận được và bản rõ sau khi giải mã.
  - **frm_socket_Client** có nút Connect, Send to Server và Disconnect, hiển thị vân tay khóa AES và bản mã đã gửi.
  - Mỗi lần kết nối mới đều tạo khóa AES mới nên vân tay khóa thay đổi, ngắt kết nối rồi kết nối lại vẫn gửi và nhận đúng.
  - Chạy bằng hai máy tính, máy server mở cổng 12345 và cho phép Java qua tường lửa, máy client nhập địa chỉ IP của máy server rồi kết nối.
- **Kết nối SQL Server để lưu lịch sử sự kiện**
  - Thiết kế database **LAB4_DHSocket** và bảng **EventHistory** chỉ lưu thời gian, tác nhân, thao tác và kết quả, không lưu bản rõ, khóa riêng hay bí mật chung.
  - Tài khoản **lab4_user** chỉ có quyền SELECT và INSERT trên bảng lịch sử.
  - **DbConfig** giữ thông tin kết nối, **HistoryDao** ghi và đọc lịch sử bằng câu lệnh có tham số.
  - Xây dựng form **frm_KetNoiSQL** để kiểm tra kết nối và form **frm_LichSu** để xem lịch sử thao tác.
- **Xây dựng menu chính**
  - **frm_Menu** là cửa sổ chính, tập trung các nút mở form Alice, form Bob, form DESCS, form Socket Server, form Socket Client, form kết nối SQL và form lịch sử.

**2. Kết quả thực hiện**
- **Hiểu rõ nguyên lý trao đổi khóa Diffie Hellman**
  - Hiểu cách hai bên dùng tham số công khai chung để tạo bí mật chung mà không cần gửi bí mật qua mạng, người nghe lén biết tham số và khóa công khai nhưng không tính được khóa riêng.
  - Hiểu Diffie Hellman không xác thực nên có nguy cơ bị tấn công xen giữa, vì vậy hai bên phải so sánh vân tay khóa chung qua kênh khác.
  - Hiểu bí mật chung không dùng trực tiếp để mã hóa, phải băm SHA256 để dẫn xuất khóa DES và khóa AES.
- **Thành thạo lập trình Socket và lập trình đa luồng**
  - Hiểu quy trình server chờ kết nối, bắt tay trao đổi khóa, mã hóa và giải mã từng thông điệp, xử lý khi client ngắt kết nối và chờ client mới.
  - Hiểu vì sao phải chạy server ở luồng nền, vì gọi hàm chờ kết nối trực tiếp trong nút bấm sẽ làm giao diện đứng hình.
  - Xử lý tốt lỗi cổng đã bị chiếm và lỗi kết nối bị từ chối khi server chưa chạy.
- **Làm chủ kết nối SQL Server và ghi lịch sử sự kiện**
  - Cấu hình kết nối qua cổng 14333, ghi lịch sử cho từng sự kiện tạo khóa, tính bí mật chung, mã hóa, giải mã, khởi động server, kết nối client, gửi và nhận thông điệp.
  - Chương trình vẫn chạy bình thường khi chưa kết nối SQL Server và tự ghi lịch sử khi kết nối khả dụng.
- **Bảng kiểm thử đạt đầy đủ**
  - Vân tay SHA256 của Alice và Bob trùng nhau, khóa DES của hai bên trùng nhau, mã bằng khóa Alice và giải bằng khóa Bob cho đúng bản rõ.
  - Vân tay khóa AES ở server và client trùng nhau, bản rõ giải mã ở server đúng từng ký tự đã gõ ở client.

**3. Các lưu ý**
- Nếu một bên bấm tạo khóa lại sau khi bên kia đã đọc khóa thì tham số và khóa thay đổi, hai vân tay sẽ khác nhau, phải làm lại đúng thứ tự tạo khóa, đọc khóa rồi tính bí mật chung.
- Lỗi cổng đã bị chiếm nghĩa là server cũ chưa dừng, lỗi kết nối bị từ chối nghĩa là server chưa chạy hoặc sai địa chỉ IP và cổng.
- Ảnh chụp minh chứng cho từng bài, gồm form Alice, form Bob, form DESCS, cửa sổ dòng lệnh server và client, form Socket Server và form Socket Client, form lịch sử và kết quả truy vấn SSMS, được trình bày đầy đủ trong file báo cáo Word đính kèm.
- Khi chạy dự án trên máy mới, cần bật TCP IP cổng 14333, bật Mixed Mode, thêm thư viện JDBC vào project NetBeans, kiểm tra đăng nhập bằng tài khoản lab4_user trong SSMS trước khi chạy chương trình.
- Khóa riêng không bao giờ ghi ra tệp hay chụp màn hình, chỉ khóa công khai và khóa DES dẫn xuất được lưu trong thư mục data_lab4.
