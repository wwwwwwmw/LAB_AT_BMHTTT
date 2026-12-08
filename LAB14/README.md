LAB 5: HÀM BĂM – CHỨNG CHỈ SỐ – BCRYPT



Thông tin sinh viên



Họ và tên: Lê Trí Anh



MSSV: 1150080125



Học phần: An toàn và Bảo mật thông tin



Project: LAB5\_HamBam (package week\_05)



Môi trường \& Thư viện sử dụng



Ngôn ngữ: Java (JDK 17)



Giao diện: Java Swing (Apache NetBeans GUI Builder)



Quản lý thư viện: Apache Maven



mssql-jdbc (12.8.1.jre11): Kết nối Microsoft SQL Server.



bcprov-jdk18on \& bcpkix-jdk18on (1.78.1): Thư viện Bouncy Castle tạo và ký chứng chỉ số X.509.



jbcrypt (0.4): Thư viện băm mật khẩu an toàn BCrypt.



Cơ sở dữ liệu: Microsoft SQL Server (cổng 14333, database LAB5\_HamBam)



Cấu trúc mã nguồn (src/main/java/week\_05)



1\. Lớp xử lý cốt lõi \& CSDL



HashUtil.java: Cung cấp hàm băm chuỗi UTF-8 và băm tệp tin theo khối đệm 8 KB (MessageDigest), xuất chuỗi HEX chữ thường.



FileTextIO.java: Hỗ trợ mở và lưu tệp văn bản .txt (UTF-8) qua JFileChooser.



DbConfig.java \& HistoryDao.java: Quản lý kết nối JDBC động trong bộ nhớ và ghi/truy vấn lịch sử thao tác vào 3 bảng dbo.HashHistory, dbo.PasswordUsers, dbo.CertificateHistory.



2\. Các bài thực hành \& Giao diện (Java Swing)



Bài 5.1 – Hàm băm MD5 (MD5Util.java, frm\_MD5.java): Tính giá trị băm MD5 128-bit (32 ký tự HEX) và minh họa hiệu ứng tuyết lở.



Bài 5.2 – Các hàm băm họ SHA (SHAUtil.java, frm\_SHA.java): Tính đồng thời giá trị băm SHA-1 (160-bit), SHA-256 (256-bit) và SHA-512 (512-bit).



Bài 5.3 – Kiểm tra tính toàn vẹn tệp tin (FileHashUtil.java, frm\_FileHash.java): Tính SHA-256 của tệp tin bất kỳ, xuất tệp đối chiếu .sha256 và xác minh tính toàn vẹn (MATCH / MISMATCH).



Bài 5.4 – Chứng chỉ số X.509 (SSLUtil.java, frm\_SSL.java): Sinh cặp khóa RSA 2048-bit, tạo và tự ký chứng chỉ X.509 (SHA256withRSA, thời hạn 365 ngày), hiển thị thông tin chi tiết cùng định dạng PEM.



Bài 5.5 – Băm mật khẩu BCrypt (BCryptUtil.java, UserDao.java, frm\_BCrypt.java): Băm mật khẩu kèm salt ngẫu nhiên 128-bit (cost = 12), xác minh mật khẩu và đăng ký/đăng nhập lưu trữ chuỗi băm 60 ký tự trên SQL Server.



Điều hướng \& Quản trị (frm\_Menu.java, frm\_KetNoiSQL.java, frm\_LichSu.java): Cửa sổ menu trung tâm mở các chức năng, cấu hình kết nối CSDL và tra cứu 50 dòng lịch sử băm gần nhất.

