**BÁO CÁO THỰC HÀNH LAB 10**
- **Họ và tên:** Nguyễn Phú Thọ
- **Mã số sinh viên:** 1150080158
- **Tên bài Lab:** Lab 1 Mã hóa cổ điển
- **Link Video thực hành YouTube:** https://www.youtube.com/@akali6054
- **Link Video thực hành YouTube bổ sung:** https://youtu.be/SoR6nMo97DE

**1. Nội dung đã thực hiện**
- **Xây dựng lớp tiện ích đọc và ghi tệp**
  - **FileTextIO** hỗ trợ mở và lưu tệp văn bản txt bằng hộp chọn tệp, đọc và ghi nội dung UTF-8 trực tiếp vào ô văn bản trên giao diện Swing.
  - Lớp này được dùng chung cho các form thuật toán để mở bản rõ, lưu bản mã và kiểm tra lại kết quả sau khi lưu.
- **Hiện thực 6 thuật toán mã hóa cổ điển**
  - **Caesar:** dịch chuyển mỗi chữ cái theo khóa số nguyên, hỗ trợ mã hóa và giải mã, kiểm thử với bản rõ HELLO và khóa 3 cho ra bản mã KHOOR.
  - **Vigenere:** dùng khóa lặp để cộng modulo 26 trên các chữ cái, kiểm thử với bản rõ HELLO và khóa KEY cho ra bản mã RIJVS.
  - **Rail Fence:** ghi chữ theo đường zic zắc với số hàng cho trước rồi đọc theo hàng, kiểm thử với bản rõ HELLO WORLD và 3 hàng cho ra bản mã HOREL OLLWD.
  - **Playfair:** mã hóa theo từng cặp chữ trong ma trận 5 nhân 5, gộp hai chữ I và J, chèn chữ đệm X khi gặp cặp trùng hoặc độ dài lẻ, kiểm thử với bản rõ HELLOWORLD và khóa KEYWORD cho ra bản mã GYIZSCOKCFBU.
  - **Transposition:** đổi vị trí ký tự theo thứ tự cột của khóa, kiểm thử với bản rõ BAOMAT và khóa 2,3,1 cho ra bản mã AAOTBM.
  - **Autokey:** nối tiếp bản rõ vào sau khóa mồi để tạo dòng khóa dài bằng bản rõ, kiểm thử với bản rõ HELLO và khóa KEY cho ra bản mã RIJSS.
  - Mỗi thuật toán có một lớp xử lý riêng và một form Swing riêng, tách rõ phần tính toán và phần giao diện.
- **Kết nối SQL Server để lưu lịch sử**
  - Thiết kế database **LAB1_MaHoaCoDien** và bảng **history** để lưu vết thao tác, gồm mã dòng, thời gian, thuật toán, thao tác, dữ liệu đầu vào và kết quả.
  - **DbConfig** giữ thông tin kết nối do người dùng nhập trên form, mật khẩu chỉ nằm trong bộ nhớ khi chương trình chạy và không ghi vào mã nguồn.
  - **HistoryDao** dùng câu lệnh có tham số để chèn dữ liệu và đọc 50 dòng mới nhất lên bảng trên form lịch sử.
  - Xây dựng form **frm_KetNoiSQL** để kiểm tra kết nối và form **frm_LichSu** để xem lịch sử đã lưu.
- **Xây dựng form tổng hợp**
  - **frm_TongHop** gom cả 6 thuật toán vào một màn hình, chọn thuật toán bằng hộp chọn, tự ép kiểu khóa phù hợp với từng thuật toán.
  - Mỗi lần mã hóa hoặc giải mã đều tự ghi một dòng lịch sử vào SQL Server khi đã kết nối.
- **Xây dựng form tấn công và phân tích**
  - **Vét cạn Caesar:** thử toàn bộ 26 khóa, chấm điểm theo tần suất tiếng Anh để nhận ra bản rõ có nghĩa, tìm ra khóa 3 và bản rõ HELLO từ bản mã KHOOR.
  - **Phân tích tần suất:** thống kê số lần và tỉ lệ xuất hiện của từng ký tự trong bản mã để suy đoán quy luật thay thế.
  - **Tấn công biết trước bản rõ:** dùng cặp bản rõ và bản mã đã biết để dựng lại khóa Vigenere, kiểm thử suy ra khóa KEYKE từ HELLO và RIJVS.
- **Xây dựng menu chính**
  - **frm_Menu** là cửa sổ chính, tập trung các nút mở từng form thuật toán, form tổng hợp, form tấn công, form kết nối SQL và form lịch sử, có thể mở nhiều form cùng lúc.

**2. Kết quả thực hiện**
- **Hiểu rõ nguyên lý của từng họ mã cổ điển**
  - Phân biệt mã thay thế làm đổi tần suất ký tự và mã hoán vị giữ nguyên tần suất ký tự, chỉ đổi vị trí.
  - Hiểu vì sao Caesar yếu vì không gian khóa nhỏ, Vigenere yếu vì khóa lặp theo chu kỳ, Rail Fence và Transposition yếu vì không đổi chữ cái.
- **Thành thạo Java Swing và cách tổ chức chương trình**
  - Tách rõ lớp xử lý thuật toán, lớp thao tác dữ liệu và lớp giao diện, xử lý tốt tệp văn bản UTF-8 và lỗi dữ liệu đầu vào.
  - Dùng NetBeans GUI Builder để kéo thả giao diện, đổi tên biến đúng quy ước và viết mã sự kiện cho từng nút.
- **Làm chủ kết nối SQL Server trong ứng dụng Java**
  - Cấu hình kết nối qua cổng 14333, nạp driver JDBC, thao tác dữ liệu an toàn bằng câu lệnh có tham số.
  - Chương trình vẫn chạy bình thường khi chưa kết nối SQL Server và tự ghi lịch sử khi kết nối khả dụng.
- **Bảng kiểm thử đạt đầy đủ**
  - 6 trường hợp mã hóa của 6 thuật toán đều cho kết quả đúng như bảng kiểm thử trong hướng dẫn.
  - 3 trường hợp tấn công đều tìm đúng khóa hoặc đúng bản rõ, 1 trường hợp lưu lịch sử ghi thành công vào database.

**3. Các lưu ý**
- Ảnh chụp minh chứng cho từng giai đoạn, gồm đăng nhập SSMS, 6 form thuật toán, form tổng hợp, form lịch sử, kết quả truy vấn SSMS và 3 thí nghiệm tấn công, được trình bày đầy đủ trong file báo cáo Word đính kèm.
- Khi chạy dự án trên máy mới, cần bật dịch vụ SQL Server Browser, mở cổng 14333 trong SQL Server Configuration Manager và thêm thư viện JDBC vào project NetBeans.
- Các kỹ thuật tấn công trong lab chỉ phục vụ mục đích học tập, giúp thấy rõ vì sao mật mã cổ điển không còn an toàn trong thực tế.

