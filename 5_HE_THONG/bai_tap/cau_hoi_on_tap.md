# CÂU HỎI ÔN TẬP HỆ THỐNG

## 📖 MỤC LỤC
1. [Mạng máy tính](#phần-1-mạng-máy-tính)
2. [HTTP và Web](#phần-2-http-và-web)
3. [Hệ điều hành](#phần-3-hệ-điều-hành)
4. [Git](#phần-4-git)

---

## PHẦN 1: MẠNG MÁY TÍNH

### Câu 1:
Phân biệt **Client** và **Server**?

### Câu 2:
Sự khác nhau giữa **LAN**, **MAN**, **WAN**?

### Câu 3:
Địa chỉ IP **Public** và **Private** khác nhau như thế nào?

### Câu 4:
**Port 80** và **Port 443** là gì? Dùng cho mục đích gì?

### Câu 5:
Mô tả cấu trúc của một Domain Name (ví dụ: www.google.com.vn)?

---

## PHẦN 2: HTTP VÀ WEB

### Câu 6:
**HTTP** là gì? **HTTPS** khác **HTTP** như thế nào?

### Câu 7:
Phân biệt **GET** và **POST** method?

### Câu 8:
Các nhóm mã trạng thái HTTP (1xx, 2xx, 3xx, 4xx, 5xx) có ý nghĩa gì?

### Câu 9:
**Status code 200, 301, 404, 500** có ý nghĩa gì?

### Câu 10:
Cấu trúc của một HTTP Request gồm những phần nào?

---

## PHẦN 3: HỆ ĐIỀU HÀNH

### Câu 11:
Phân biệt **Process** và **Thread**?

### Câu 12:
**Stack** và **Heap** khác nhau như thế nào?

### Câu 13:
Tại sao **Multi-threading** hiệu quả hơn **Single-threading**?

### Câu 14:
Điều gì xảy ra khi xảy ra **Stack Overflow**?

---

## PHẦN 4: GIT

### Câu 15:
Mô tả **Git Workflow** (Working Directory → Staging → Repository)?

### Câu 16:
Sự khác nhau giữa **git merge** và **git rebase**?

### Câu 17:
Khi nào xảy ra **Merge Conflict** và cách xử lý?

### Câu 18:
Phân biệt **git pull** và **git fetch**?

### Câu 19:
**Branch** trong Git dùng để làm gì?

---

## ĐÁP ÁN THAM KHẢO

### Câu 1: Client vs Server
- **Client**: Gửi yêu cầu (request) đến server
- **Server**: Nhận yêu cầu, xử lý, trả kết quả (response)

### Câu 2: LAN vs MAN vs WAN
- **LAN**: Mạng cục bộ (phòng, tòa nhà)
- **MAN**: Mạng đô thị (thành phố)
- **WAN**: Mạng diện rộng (quốc gia, Internet)

### Câu 3: Public vs Private IP
- **Public IP**: Địa chỉ công khai, truy cập Internet
- **Private IP**: Địa chỉ nội bộ, không truy cập Internet trực tiếp

### Câu 4: Port 80 và 443
- **Port 80**: HTTP (truyền dữ liệu không mã hóa)
- **Port 443**: HTTPS (truyền dữ liệu mã hóa SSL)

### Câu 5: Domain Name
- **www**: Subdomain
- **google**: Second Level Domain
- **com**: Top Level Domain
- **vn**: Country Code TLD

### Câu 6: HTTP vs HTTPS
- **HTTP**: Giao thức truyền tải web, không mã hóa
- **HTTPS**: HTTP + SSL/TLS, dữ liệu được mã hóa

### Câu 7: GET vs POST
- **GET**: Gửi dữ liệu qua URL, giới hạn kích thước, có thể bookmark
- **POST**: Gửi dữ liệu trong Request Body, không giới hạn, bảo mật hơn

### Câu 8: HTTP Status Codes
- **1xx**: Informational (đang xử lý)
- **2xx**: Success (thành công)
- **3xx**: Redirection (chuyển hướng)
- **4xx**: Client Error (lỗi phía client)
- **5xx**: Server Error (lỗi phía server)

### Câu 9: Status codes
- **200**: OK - Thành công
- **301**: Moved Permanently - Chuyển hướng vĩnh viễn
- **404**: Not Found - Không tìm thấy
- **500**: Internal Server Error - Lỗi server

### Câu 10: HTTP Request
- Request Line (Method, URI, Version)
- Headers
- Blank Line
- Body (nếu có)

### Câu 11: Process vs Thread
- **Process**: Chương trình đang chạy, có bộ nhớ riêng
- **Thread**: Đơn vị nhỏ nhất, chia sẻ bộ nhớ với các thread khác

### Câu 12: Stack vs Heap
- **Stack**: Tự động, nhanh, kích thước cố định
- **Heap**: Động, cần quản lý thủ công, kích thước linh hoạt

### Câu 13: Multi-threading
- Tận dụng CPU đa lõi
- Tiết kiệm tài nguyên (chia sẻ memory)
- Nhanh hơn trong xử lý song song

### Câu 14: Stack Overflow
- Khi stack vượt quá kích thước giới hạn
- Thường do đệ quy không có điều kiện dừng
- Gây crash ứng dụng

### Câu 15: Git Workflow
1. **Working Directory**: Thư mục làm việc, chứa file
2. **Staging Area**: Nơi chuẩn bị commit
3. **Repository**: Kho lưu trữ commit

### Câu 16: Merge vs Rebase
- **Merge**: Gộp branch giữ nguyên lịch sử
- **Rebase**: Xếp lại commit, lịch sử gọn hơn

### Câu 17: Merge Conflict
- Xảy ra khi cùng sửa 1 dòng trên 2 branch
- Cần resolve conflict thủ công
- Chọn code đúng và tiếp tục commit

### Câu 18: Pull vs Fetch
- **fetch**: Chỉ tải metadata, không merge
- **pull**: Tải về + merge vào branch hiện tại

### Câu 19: Branch
- Dòng phát triển độc lập
- Cho phép làm nhiều feature song song
- Không ảnh hưởng đến branch khác

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
