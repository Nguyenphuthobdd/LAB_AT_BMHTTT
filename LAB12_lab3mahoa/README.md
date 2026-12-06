**BÁO CÁO THỰC HÀNH LAB 12**
- **Họ và tên:** Nguyễn Phú Thọ
- **Mã số sinh viên:** 1150080158
- **Tên bài Lab:** Lab 3 Mã hóa khóa công khai
- **Link Video thực hành YouTube:** https://www.youtube.com/@akali6054
- **Link Video thực hành YouTube bổ sung:** https://youtu.be/jZT1U0ShraA

**1. Nội dung đã thực hiện**
- **Xây dựng lớp dùng chung**
  - **CryptoSupport** chuyển đổi Base64 và UTF-8, sinh số ngẫu nhiên, mã hóa và giải mã AES 256 GCM, biến bí mật chung thành khóa AES bằng HKDF SHA256, đọc và ghi tệp khóa theo định dạng hai dòng PUBLIC và PRIVATE.
  - **FileTextIO** hỗ trợ mở và lưu tệp văn bản txt, mở và lưu chuỗi khóa, lưu và mở bản mã qua hộp chọn tệp.
- **Hiện thực mật mã RSA**
  - **RSACipher** tạo cặp khóa RSA 2048 bit và 3072 bit, mã hóa bằng khóa công khai và giải mã bằng khóa riêng, dùng đệm OAEP SHA256 để mỗi lần mã hóa cùng một câu cho bản mã khác nhau.
  - Giới hạn bản rõ là 190 byte với khóa 2048 bit và 318 byte với khóa 3072 bit, văn bản dài hơn giới hạn sẽ báo lỗi và cần dùng hệ mã lai.
  - **RSADemo** chạy trong cửa sổ Output để đo thời gian tạo khóa và kiểm tra mã hóa và giải mã, kiểm thử với bản rõ HELLO RSA cho kết quả khôi phục đúng.
  - **frm_RSA** là form Swing, chọn kích thước khóa bằng hộp chọn, bấm Generate Keys để tạo cặp khóa, bấm Encrypt và Decrypt để kiểm tra, lưu và mở khóa qua tệp.
- **Hiện thực mật mã ECC**
  - **ECCCipher** dùng đường cong secp256r1, khóa riêng là số ngẫu nhiên 256 bit, khóa công khai là điểm trên đường cong, mã hóa theo sơ đồ ECIES.
  - Mỗi lần mã hóa sinh một cặp khóa tạm, tính bí mật chung bằng ECDH, biến bí mật chung thành khóa AES bằng HKDF, rồi mã hóa dữ liệu bằng AES GCM.
  - Bản mã gồm khóa công khai tạm 91 byte, salt 16 byte, nonce 12 byte và dữ liệu AES GCM kèm tag, kiểm thử với bản rõ HELLO ECC cho kết quả giải mã đúng, đổi sang khóa sai thì giải mã thất bại.
- **Hiện thực hệ mã lai RSA và AES**
  - Hệ lai dùng RSA để mã hóa khóa AES ngẫu nhiên, dùng AES GCM để mã hóa dữ liệu dài, giải quyết giới hạn bản rõ ngắn của RSA.
  - Kiểm thử với văn bản dài trên 1000 ký tự cho kết quả giải mã đúng toàn văn, sửa một bit trong bản mã thì giải mã thất bại nhờ tag chống sửa.
- **Hiện thực chữ ký số ECDSA**
  - Tạo cặp khóa ECC, ký thông điệp bằng khóa riêng và xác minh chữ ký bằng khóa công khai.
  - Kiểm thử với thông điệp THONG DIEP A cho kết quả VALID khi chưa sửa, cho kết quả INVALID sau khi sửa thông điệp hoặc đổi sang khóa khác.
- **Kết nối SQL Server để lưu lịch sử**
  - Thiết kế database **LAB3_MaHoaKhoaCongKhai** và bảng **History** để lưu thuật toán, thao tác, độ dài dữ liệu và kết quả thành công hay không.
  - Bảng lịch sử có ràng buộc thao tác chỉ nhận ENCRYPT, DECRYPT, SIGN và VERIFY, tài khoản **lab3_user** chỉ có quyền SELECT và INSERT.
  - **DbConfig** giữ thông tin kết nối, **HistoryDao** ghi và đọc lịch sử bằng câu lệnh có tham số, chỉ lưu độ dài dữ liệu và kết quả, không lưu khóa hay bản rõ.
  - Xây dựng form **frm_KetNoiSQL** để kiểm tra kết nối và form **frm_LichSu** để xem 50 dòng lịch sử mới nhất.
- **Xây dựng menu chính**
  - **frm_Menu** là cửa sổ chính, tập trung các nút mở form RSA, form ECC, form hệ lai, form chữ ký số, form kết nối SQL và form lịch sử.

**2. Kết quả thực hiện**
- **Hiểu rõ nguyên lý mật mã khóa công khai**
  - Phân biệt mã hóa bằng khóa công khai và giải mã bằng khóa riêng, ký bằng khóa riêng và xác minh bằng khóa công khai.
  - Hiểu vì sao RSA chỉ mã hóa được dữ liệu ngắn, vì sao cần hệ lai để mã hóa dữ liệu dài, vì sao ECC 256 bit an toàn tương đương RSA 3072 bit nhưng khóa ngắn hơn nhiều.
- **Thành thạo quản lý khóa và tệp khóa**
  - Tạo, lưu và mở cặp khóa qua tệp, khóa công khai có thể chia sẻ, khóa riêng phải giữ bí mật tuyệt đối.
  - Hiểu định dạng tệp khóa hai dòng, biết cách nạp lại khóa từ tệp để mã hóa và giải mã ở lần chạy sau.
- **Làm chủ kết nối SQL Server và ghi lịch sử an toàn**
  - Cấu hình kết nối qua cổng 14333, dùng câu lệnh có tham số để tránh lỗi SQL Injection, giới hạn quyền tài khoản chỉ đọc và ghi lịch sử.
  - Mỗi lần mã hóa, giải mã, ký và xác minh đều ghi một dòng lịch sử kèm kết quả thành công hay không.
- **Bảng kiểm thử đạt đầy đủ**
  - RSA giải mã đúng với cả khóa 2048 bit và 3072 bit, ECC giải mã đúng và thất bại khi đổi khóa sai.
  - Hệ lai giải mã đúng văn bản dài trên 1000 ký tự, chữ ký số cho kết quả VALID và INVALID đúng như mong đợi, một lần mã hóa thành công ghi đúng một bản ghi vào bảng History.

**3. Các lưu ý**
- Không nộp khóa riêng thật trong báo cáo hay lên GitHub, chỉ nộp khóa công khai, tệp khóa mẫu phải ghi rõ là khóa kiểm thử.
- Văn bản dài hơn giới hạn của RSA phải dùng hệ mã lai, không cố mã hóa trực tiếp bằng RSA.
- Ảnh chụp minh chứng cho từng bài, gồm form RSA, form ECC, form hệ lai, form chữ ký số, form lịch sử và kết quả truy vấn SSMS, được trình bày đầy đủ trong file báo cáo Word đính kèm.
- Khi chạy dự án trên máy mới, cần bật TCP IP cổng 14333, bật Mixed Mode, thêm thư viện JDBC vào project NetBeans, kiểm tra đăng nhập bằng tài khoản lab3_user trong SSMS trước khi chạy chương trình.

