# MẠNG MÁY TÍNH

## 📖 MỤC LỤC
1. [Tổng quan](#1-tổng-quan)
2. [Mô hình Client-Server](#2-mô-hình-client-server)
3. [Phân loại mạng](#3-phân-loại-mạng)
4. [Địa chỉ IP](#4-địa-chỉ-ip)
5. [Domain Name và Port](#5-domain-name-và-port)

---

## 1. Tổng quan

### 📝 Mạng máy tính là gì?

**Mạng máy tính** là hệ thống gồm hai hay nhiều thiết bị (máy tính, server, router...) được **kết nối với nhau** để **trao đổi dữ liệu** và **chia sẻ tài nguyên**.

```
┌─────────────────────────────────────────────────────────────┐
│                    MẠNG MÁY TÍNH                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│        ┌─────────┐      ┌─────────┐      ┌─────────┐        │
│        │   PC 1  │──────│ Switch │──────│   PC 2  │        │
│        └─────────┘      └────┬────┘      └─────────┘        │
│                              │                               │
│                              │                               │
│                    ┌─────────┴─────────┐                     │
│                    │       Router      │                     │
│                    └─────────┬─────────┘                     │
│                              │                               │
│                              │                               │
│        ┌─────────┐          │          ┌─────────┐        │
│        │ Server  │──────────┴──────────│ Internet│        │
│        └─────────┘                     └─────────┘        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🎯 Mục đích của mạng

| Mục đích | Ví dụ |
|-----------|-------|
| **Chia sẻ tài nguyên** | Printer, file, database |
| **Truyền thông tin** | Email, chat, video call |
| **Truy cập từ xa** | SSH, Remote Desktop |
| **Internet** | Web browsing |

---

## 2. Mô hình Client-Server

### 📝 Khái niệm

```
┌─────────────────────────────────────────────────────────────┐
│                  MÔ HÌNH CLIENT-SERVER                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   CLIENT                                      SERVER       │
│   ──────                                    ───────       │
│   • Gửi yêu cầu (Request)                 • Nhận yêu cầu  │
│   • Hiển thị kết quả                      • Xử lý yêu cầu │
│   • Tương tác với người dùng             • Trả kết quả    │
│   • Ví dụ: Trình duyệt web               • Ví dụ: Web server│
│                                                             │
│   ┌─────────────────────────────────────────────────────┐ │
│   │                                                     │ │
│   │   Client: "Cho tôi xem trang chủ google.com"      │ │
│   │              │                                        │ │
│   │              ▼                                        │ │
│   │         ┌─────────┐                                   │ │
│   │         │ Server  │                                   │ │
│   │         │ (Google)│                                   │ │
│   │         └────┬────┘                                   │ │
│   │              │                                        │ │
│   │              ▼                                        │ │
│   │   Server: "Đây là nội dung trang chủ"              │ │
│   │                                                     │ │
│   └─────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 So sánh Client và Server

| Client | Server |
|--------|--------|
| Gửi yêu cầu | Nhận yêu cầu |
| Trực tiếp tương tác với user | Chạy liên tục 24/7 |
| Ví dụ: Browser, App | Ví dụ: Apache, Nginx |
| Ít tài nguyên hơn | Nhiều tài nguyên hơn |
| Nhiều clients kết nối đến 1 server | 1 server phục vụ nhiều clients |

---

## 3. Phân loại mạng

### 📊 Theo phạm vi địa lý

```
┌─────────────────────────────────────────────────────────────┐
│              PHÂN LOẠI MẠNG THEO PHẠM VI                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   LAN (Local Area Network)                                 │
│   ├── Phạm vi: Phòng, tòa nhà, khuôn viên             │
│   ├── Tốc độ: Nhanh (100Mbps - 1Gbps)                 │
│   └── Ví dụ: Mạng trong công ty                         │
│                                                             │
│   MAN (Metropolitan Area Network)                         │
│   ├── Phạm vi: Thành phố                                │
│   ├── Tốc độ: Trung bình                               │
│   └── Ví dụ: Mạng liên trường đại học                 │
│                                                             │
│   WAN (Wide Area Network)                                 │
│   ├── Phạm vi: Quốc gia, toàn cầu                      │
│   ├── Tốc độ: Chậm hơn LAN                             │
│   └── Ví dụ: Internet                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Theo topology (cấu trúc)

| Topology | Mô tả | Ưu điểm | Nhược điểm |
|----------|-------|---------|------------|
| **Bus** | Tất cả kết nối vào 1 đường dây | Tiết kiệm dây | 1 điểm chết → toàn mạng chết |
| **Star** | Kết nối vào 1 hub/switch trung tâm | Dễ quản lý | Phụ thuộc switch |
| **Ring** | Nối thành vòng tròn | Dễ triển khai | 1 điểm chết → mạng chết |
| **Mesh** | Mỗi máy nối với nhiều máy khác | Rất tin cậy | Chi phí cao |

---

## 4. Địa chỉ IP

### 📝 IPv4

**Địa chỉ IP phiên bản 4** là dãy 32 bit, được biểu diễn dưới dạng 4 số thập phân (0-255), cách nhau bởi dấu chấm.

```
┌─────────────────────────────────────────────────────────────┐
│                        IPv4                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Format: XXX.XXX.XXX.XXX                                  │
│                                                             │
│   Ví dụ: 192.168.1.1                                     │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐ │
│   │  192      .    168      .     1      .     1      │ │
│   │  11000000 . 10101000 . 00000001 . 00000001        │ │
│   │  (8 bits)  (8 bits)   (8 bits)    (8 bits)        │ │
│   └─────────────────────────────────────────────────────┘ │
│                                                             │
│   Tổng số địa chỉ: 2^32 ≈ 4.3 tỷ                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Phân loại IP

| Loại | Dải IP | Mục đích |
|------|--------|----------|
| **Public IP** | Không thuộc dải private | Kết nối Internet |
| **Private IP** | 10.x.x.x, 172.16-31.x.x, 192.168.x.x | Mạng nội bộ |
| **Loopback** | 127.0.0.1 | Localhost |

### 📝 IPv6

**IPv6** sử dụng 128 bits, biểu diễn bằng 8 nhóm 4 số hex, cách nhau bởi dấu `:`.

```
Ví dụ: 2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

---

## 5. Domain Name và Port

### 📝 Domain Name

**Domain Name** là tên dễ nhớ thay thế cho địa chỉ IP.

```
┌─────────────────────────────────────────────────────────────┐
│                    DOMAIN NAME                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   www.google.com                                           │
│   ├── TLD: .com (Top Level Domain)                      │
│   ├── SLD: google (Second Level Domain)                  │
│   └── Sub: www (Subdomain)                               │
│                                                             │
│   Ví dụ TLD:                                              │
│   ├── .com - Commercial                                   │
│   ├── .org - Organization                                │
│   ├── .edu - Education                                   │
│   ├── .vn - Việt Nam                                    │
│   └── .io - Input/Output                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📝 Port Number

**Port** là số định danh cho một ứng dụng/dịch vụ cụ thể trên server.

```
┌─────────────────────────────────────────────────────────────┐
│                       PORT NUMBER                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   IP + Port = Socket                                       │
│   192.168.1.1:80 = 192.168.1.1:80                       │
│   (Server IP)   (Application Port)                        │
│                                                             │
│   Các Port phổ biến:                                    │
│   ├── 80   → HTTP                                        │
│   ├── 443  → HTTPS                                       │
│   ├── 21   → FTP                                        │
│   ├── 22   → SSH                                        │
│   ├── 3306 → MySQL                                      │
│   └── 5432 → PostgreSQL                                 │
│                                                             │
│   Port ranges: 0 - 65535                                │
│   ├── Well-known ports: 0 - 1023                        │
│   ├── Registered ports: 1024 - 49151                     │
│   └── Dynamic ports: 49152 - 65535                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Tóm tắt

```
┌─────────────────────────────────────────────────────────────┐
│                    TÓM TẮT                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   LAN: Mạng cục bộ (phòng, tòa nhà)                    │
│   MAN: Mạng đô thị                                       │
│   WAN: Mạng diện rộng (Internet)                       │
│                                                             │
│   Client: Gửi yêu cầu, hiển thị kết quả                │
│   Server: Nhận yêu cầu, xử lý, trả kết quả            │
│                                                             │
│   IPv4: 32 bits, 4 số (VD: 192.168.1.1)               │
│   IPv6: 128 bits, 8 nhóm hex                             │
│                                                             │
│   Port: Số định danh ứng dụng (0-65535)                │
│   Port 80 = HTTP, Port 443 = HTTPS                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

**📝 Ghi nhớ:**
1. **Client** gửi request, **Server** xử lý và trả response
2. **LAN** < **MAN** < **WAN** về phạm vi
3. **IPv4**: 32 bits, IPv6: 128 bits
4. **Port** 80 = HTTP, 443 = HTTPS

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
