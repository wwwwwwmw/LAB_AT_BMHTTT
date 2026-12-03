LAB 4: TRAO ĐỔI KHÓA DIFFIE-HELLMAN VÀ TCP SOCKET



Thông tin sinh viên



Họ và tên: Lê Trí Anh



MSSV: 1150080125



Học phần: An toàn và Bảo mật thông tin



Project: LAB4\_DHSocket (package week\_04)



Môi trường \& Công nghệ sử dụng



Ngôn ngữ: Java (JDK 17)



Giao diện: Java Swing (Apache NetBeans GUI Builder)



Quản lý thư viện: Apache Maven (mssql-jdbc phiên bản 12.8.1.jre11)



Cơ sở dữ liệu: Microsoft SQL Server (cổng 14333, database LAB4\_DHSocket)



Cấu trúc mã nguồn (src/main/java/week\_04)



1\. Lớp xử lý cốt lõi \& CSDL



CryptoUtil.java: Sinh cặp khóa Diffie-Hellman 2048-bit, tính bí mật chung (KeyAgreement), tạo dấu vân tay SHA-256 (16 ký tự HEX), dẫn xuất khóa DES 8-byte / AES 16-byte và mã hóa/giải mã DES/CBC/PKCS5Padding, AES/GCM/NoPadding.



LocalExchange.java: Trao đổi khóa công khai (A.pub, B.pub) và khóa phiên dẫn xuất (A.txt, B.txt) qua thư mục cục bộ data\_lab4.



FileTextIO.java: Đọc và lưu tệp văn bản .txt chuẩn UTF-8 qua hộp thoại JFileChooser.



DbConfig.java \& HistoryDao.java: Quản lý kết nối JDBC động trong bộ nhớ và ghi/truy vấn nhật ký sự kiện vào bảng dbo.EventHistory bằng PreparedStatement.



2\. Giao diện chức năng (Java Swing)



frm\_Menu.java: Cửa sổ điều hướng trung tâm cho phép mở đồng thời các form chức năng.



frm\_Alice.java \& frm\_Bob.java: Mô phỏng quy trình trao đổi khóa Diffie-Hellman giữa Alice và Bob, đối chiếu dấu vân tay SHA-256 và xuất khóa DES 64-bit.



frm\_DESCS.java: Mã hóa và giải mã thông điệp bằng thuật toán DES-CBC sử dụng khóa chung vừa thỏa thuận.



SocketProtocol.java, ServerWorker.java, frm\_socket\_Server.java, frm\_socket\_Client.java: Thiết lập kênh truyền TCP (cổng 12345), bắt tay Diffie-Hellman tự động và truyền nhận bản tin mã hóa AES/GCM/NoPadding đa luồng.



socket\_Server.java \& socket\_Client.java: Phiên bản chạy trên giao diện dòng lệnh (CLI).



frm\_KetNoiSQL.java \& frm\_LichSu.java: Cấu hình kết nối SQL Server và hiển thị 50 sự kiện thao tác gần nhất.

