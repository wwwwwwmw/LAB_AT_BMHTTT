LAB 6: AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG

- Sinh viên thực hiện: Lê Trí Anh | MSSV: 1150080125
- Môi trường: Windows 10, Python 3.11.9 (`.venv`), Visual Studio Code, Npcap

Nội dung thực hiện & Kết quả đạt được

- Chuẩn bị môi trường: Khởi tạo môi trường ảo `.venv` với Python 3.11.9, cài đặt đầy đủ 4 thư viện (`scapy 2.8.0`, `requests 2.34.2`, `psutil 7.2.2`, `python-telegram-bot 22.8`) và xác nhận hoạt động của trình điều khiển Npcap cùng giao diện `Loopback Pseudo-Interface 1`.
- Bài 01 – Tạo Web Server: Xây dựng thành công máy chủ HTTP cục bộ tại `127.0.0.1:8080` qua 3 mức độ: trả văn bản tĩnh (`200`), phân nhánh đường dẫn trả mã HTTP `200`/`404` và phục vụ giao diện HTML (`index.html`, `admin.html`), đồng thời kiểm tra và khắc phục lỗi thụt lề (`IndentationError`).
- Bài 02 – Đối chiếu IP và MAC của Gateway: Xác định giao diện mạng `Wi-Fi` (`IPv4: 192.168.101.166`, `Gateway: 192.168.101.1`), gửi gói tin ARP Request xác nhận địa chỉ MAC của gateway và đối chiếu khớp với bảng `arp -a`.
- Bài 03 – Bắt gói TCP trên Loopback: Bắt được lưu lượng TCP trên giao diện Loopback tại cổng `8080`, ghi nhận đầy đủ quá trình bắt tay 3 bước (`S`, `SA`, `A`), truyền dữ liệu (`PA`) và đóng kết nối (`FA`).
- Bài 04 – Kiểm tra trạng thái cổng: Quét các cổng `80`, `443` và `8080` trên `127.0.0.1`; ghi nhận cổng `8080` chuyển từ trạng thái `OPEN` sang `CLOSED (refused)` sau khi dừng Web Server.
- Bài 05 – Quan sát Ping và chỉnh sửa bản sao ICMP: Bắt được các cặp gói Echo Request (`Type=8`) và Echo Reply (`Type=0`) trên loopback lưu ra `icmp_original.pcap`; thay đổi payload trên bản sao ngoại tuyến thành `LAB6_MODIFIED` (13 byte), tính lại độ dài IP (`41` byte) và checksum IP/ICMP lưu ra `icmp_modified.pcap`.
- Bài 06 – Giám sát hệ thống và thông báo: Thu thập đầy đủ 3 mẫu thông số hệ thống (CPU, Memory, OS, Python, Disk, Network, 5 tiến trình đầu) ghi vào `system_monitor.log` và kiểm thử tạo/gửi bản tin giám sát định kỳ.
- Bài tập mở rộng: Xây dựng giao diện đồ họa Tkinter (`Lab 6 - Port Scanner`) kiểm tra trạng thái 3 cổng cục bộ và bổ sung chỉ số sử dụng ổ đĩa (`Disk`) vào bản tin giám sát.