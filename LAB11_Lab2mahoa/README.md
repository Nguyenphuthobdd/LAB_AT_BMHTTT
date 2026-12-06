**BÁO CÁO THỰC HÀNH LAB 11**
- **Họ và tên:** Nguyễn Phú Thọ
- **Mã số sinh viên:** 1150080158
- **Tên bài Lab:** Lab 2 Mã hóa hiện đại
- **Link Video thực hành YouTube:** https://www.youtube.com/@akali6054
- **Link Video thực hành YouTube bổ sung:** https://youtu.be/jZT1U0ShraA

**1. Nội dung đã thực hiện**
- **Xây dựng hai lớp dùng chung**
  - **CipherUtil** chuyển đổi chữ và byte UTF-8, chuyển đổi Base64 và HEX, sinh số ngẫu nhiên an toàn cho IV, nonce và salt, tạo khóa bằng PBKDF2.
  - **FileTextIO** hỗ trợ mở và lưu tệp văn bản txt, mở và lưu chuỗi tùy ý để lưu kèm IV và nonce trong cùng một tệp.
- **Hiện thực mật mã DES**
  - **DESCipher** mã hóa khối 8 byte theo chế độ CBC, đệm PKCS5, khóa đúng 8 ký tự, IV ngẫu nhiên 8 byte sinh mới mỗi lần mã hóa.
  - Bản mã hiển thị dạng Base64 gồm IV ghép ở đầu và dữ liệu đã mã hóa, giải mã tự tách IV rồi khôi phục bản rõ.
  - Kiểm thử với bản rõ Xin chào Lab 2 Mã hóa hiện đại và khóa 12345678, mã hóa hai lần cho hai bản mã khác nhau nhưng đều giải mã đúng.
- **Hiện thực mật mã TripleDES**
  - **TripleDESCipher** chạy DES 3 lần với khóa 24 byte gồm 3 khóa DES ghép lại, vẫn dùng CBC, IV 8 byte và đệm PKCS5.
  - Kiểm thử khóa đúng 24 ký tự thì mã hóa và giải mã đúng, khóa chỉ còn 23 ký tự thì chương trình báo lỗi độ dài khóa.
- **Hiện thực mật mã AES với đăng ký và đăng nhập**
  - **AESCipher** dùng AES 256 chế độ GCM, vừa mã hóa vừa tạo tag chống sửa bản mã, khóa AES 32 byte tạo từ mật khẩu bằng PBKDF2 với salt ngẫu nhiên 16 byte và 120000 vòng.
  - Bản mã gồm salt 16 byte, nonce 12 byte và dữ liệu mã hóa kèm tag 16 byte, sai khóa hoặc sửa bản mã thì giải mã báo lỗi ngay.
  - **UserDao** đăng ký và đăng nhập bằng bảng **app_users**, không lưu mật khẩu gốc, chỉ lưu salt ngẫu nhiên 16 byte và giá trị băm PBKDF2 32 byte, mật khẩu ít nhất 8 ký tự, tên người dùng từ 3 đến 40 ký tự.
  - Sau khi đăng nhập thành công, chương trình cấp một ticket ngẫu nhiên 128 bit làm vé phiên làm việc, chỉ khi có vé mới được dùng mã hóa và giải mã.
- **Hiện thực mật mã RC4**
  - **RC4Cipher** mã hóa dòng, kiểm thử cố định với bản rõ Plaintext và khóa Key cho bản mã HEX đúng BBF316E8D940AF0AD3.
- **Hiện thực mật mã Twofish**
  - Dùng thư viện **BouncyCastle 1.78.1** để cài đặt Twofish, sinh IV bằng nút Generate IV, lưu tệp kèm IV rồi mở tệp để khôi phục IV và giải mã đúng.
- **Hiện thực AES CTR bằng Java và AES CBC bằng Python**
  - **AES CTR** dùng khóa và nonce ngẫu nhiên, không đệm nên độ dài bản mã bằng độ dài bản rõ, giải mã đúng toàn bộ.
  - **AES CBC bằng Python Tkinter** mã hóa văn bản dài, tự kiểm tra khi chạy và in ra kết quả tự kiểm tra đạt.
- **Kết nối SQL Server để lưu tài khoản và lịch sử**
  - Thiết kế database **LAB2_MaHoaHienDai** với bảng **app_users** lưu tài khoản và bảng **crypto_history** lưu lịch sử thao tác.
  - Bảng lịch sử chỉ lưu tên thuật toán, thao tác, tên người dùng, độ dài đầu vào và độ dài đầu ra, không lưu bản rõ, bản mã hay khóa.
  - **DbConfig** giữ thông tin kết nối, **HistoryDao** ghi và đọc lịch sử bằng câu lệnh có tham số, **UserDao** xử lý đăng ký và đăng nhập.
  - Xây dựng form **frm_KetNoiSQL** để kiểm tra kết nối và form **frm_LichSu** để xem 50 dòng lịch sử mới nhất.
- **Xây dựng menu chính**
  - **frm_Menu** là cửa sổ chính, tập trung các nút mở từng form DES, TripleDES, AES, RC4, Twofish, AES CTR, form kết nối SQL và form lịch sử.

**2. Kết quả thực hiện**
- **Hiểu rõ nguyên lý mã khối và mã dòng hiện đại**
  - Phân biệt mã khối cần đệm và mã dòng không cần đệm, hiểu vai trò của IV, nonce, salt và tag trong việc chống lặp bản mã và chống sửa bản mã.
  - Hiểu vì sao DES và TripleDES đã lỗi thời, còn AES GCM là chuẩn được dùng trong thực tế.
- **Thành thạo Java Swing, Python Tkinter và cách tổ chức chương trình**
  - Tách rõ lớp xử lý thuật toán, lớp tiện ích chuyển đổi dữ liệu, lớp thao tác dữ liệu và lớp giao diện.
  - Xử lý tốt dữ liệu dạng byte, hiển thị bản mã bằng Base64 và HEX, xử lý lỗi khóa sai độ dài và bản mã hỏng.
- **Làm chủ bảo vệ mật khẩu và phiên đăng nhập**
  - Không lưu mật khẩu gốc, chỉ lưu salt và giá trị băm, so sánh băm bằng phép so sánh thời gian hằng để chống rò rỉ thời gian.
  - Hiểu cách cấp ticket sau đăng nhập và cách kiểm tra ticket trước khi cho mã hóa và giải mã.
- **Bảng kiểm thử đạt đầy đủ**
  - DES, TripleDES, AES, RC4, Twofish, AES CTR và AES CBC bằng Python đều giải mã đúng bản rõ ban đầu.
  - Đăng ký và đăng nhập tài khoản mới thành công, bảng tài khoản và bảng lịch sử đều có dòng mới.

**3. Các lưu ý**
- DES và TripleDES trong lab chỉ dùng để học, ứng dụng thật nên dùng AES, khóa DES quá ngắn nên có thể bị vét cạn.
- Mỗi lần mã hóa phải sinh IV và nonce mới, không dùng lại IV và nonce cũ, kiểm tra độ dài khóa trước khi mã hóa.
- Ảnh chụp minh chứng cho từng bài, gồm các form thuật toán, form đăng ký và đăng nhập AES, form lịch sử và kết quả truy vấn SSMS, được trình bày đầy đủ trong file báo cáo Word đính kèm.
- Khi chạy dự án trên máy mới, cần bật TCP IP cổng 14333, bật Mixed Mode, thêm thư viện JDBC và thư viện BouncyCastle vào project NetBeans, cài Python 3.10 trở lên cho phần AES CBC.

