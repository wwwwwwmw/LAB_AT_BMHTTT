\# LAB 6: AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG



\- \*\*Sinh viên thực hiện:\*\* Lê Trí Anh | \*\*MSSV:\*\* 1150080125

\- \*\*Môi trường:\*\* Windows 11, Python 3.12, Visual Studio Code, Npcap



\## Nội dung thực hiện \& Kết quả dự kiến



\- \*\*Chuẩn bị môi trường:\*\* Thiết lập môi trường ảo `.venv`, cài đặt các thư viện (`scapy`, `requests`, `psutil`, `python-telegram-bot`) và kiểm tra card mạng Loopback qua Npcap.

\- \*\*Bài 01 – Tạo Web Server:\*\* Xây dựng máy chủ HTTP cục bộ (`127.0.0.1:8080`) qua 3 mức độ từ trả văn bản đơn giản đến phân nhánh đường dẫn trả mã HTTP `200`/`404` và hiển thị giao diện HTML (`index.html`, `admin.html`).

\- \*\*Bài 02 – Đối chiếu IP và MAC của Gateway:\*\* Gửi gói tin ARP Request tới Default Gateway trên mạng riêng được phép quản lý và đối chiếu địa chỉ MAC thu được với bảng `arp -a`.

\- \*\*Bài 03 – Bắt gói TCP trên Loopback:\*\* Lắng nghe lưu lượng TCP trên cổng `8080` giao diện Loopback, ghi nhận quá trình bắt tay 3 bước (`S`, `SA`, `A`) và truyền dữ liệu (`PA`).

\- \*\*Bài 04 – Kiểm tra trạng thái cổng:\*\* Quét các cổng `80`, `443` và `8080` trên `127.0.0.1`, ghi nhận cổng dịch vụ chuyển trạng thái từ `OPEN` sang `CLOSED (refused)` sau khi dừng Web Server.

\- \*\*Bài 05 – Quan sát Ping và chỉnh sửa bản sao ICMP:\*\* Bắt cặp gói Echo Request (`Type=8`) và Echo Reply (`Type=0`) trên loopback lưu ra PCAP; thay đổi payload trên bản sao ngoại tuyến và tính lại checksum IP/ICMP.

\- \*\*Bài 06 – Giám sát hệ thống và thông báo Telegram:\*\* Thu thập chỉ số CPU, RAM, ổ đĩa, lưu lượng mạng và tiến trình ghi vào nhật ký 3 mẫu; thực hiện tạo và gửi cảnh báo CPU/RAM định kỳ qua Telegram Bot (hoặc kiểm thử tạo bản tin cục bộ).

\- \*\*Bài tập mở rộng:\*\* Xây dựng giao diện đồ họa Tkinter kiểm tra trạng thái cổng cục bộ và bổ sung thông số dung lượng ổ đĩa vào bản tin giám sát.

