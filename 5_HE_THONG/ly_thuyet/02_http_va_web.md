# HTTP VÀ WEB

## 📖 MỤC LỤC
1. [HTTP là gì?](#1-http-là-gì)
2. [Cấu trúc HTTP Request/Response](#2-cấu-trúc-http-requestresponse)
3. [HTTP Methods](#3-http-methods)
4. [HTTP Status Codes](#4-http-status-codes)
5. [GET vs POST](#5-get-vs-post)

---

## 1. HTTP là gì?

### 📝 Định nghĩa

**HTTP (HyperText Transfer Protocol)** là giao thức truyền tải siêu văn bản, dùng để giao tiếp giữa **Client** (trình duyệt) và **Server** (web server).

```
┌─────────────────────────────────────────────────────────────┐
│                      HTTP                                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   HTTP = HyperText Transfer Protocol                       │
│                                                             │
│   Chức năng: Truyền tải dữ liệu web                     │
│   Port mặc định: 80 (HTTP), 443 (HTTPS)               │
│   HTTPS = HTTP + SSL/TLS (Mã hóa)                       │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   Client                              Server                 │
│   ┌─────────┐                      ┌─────────┐            │
│   │ Browser │ ──── Request ──────▶ │ Web     │            │
│   │         │ ◀──── Response ───── │ Server  │            │
│   └─────────┘                      └─────────┘            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 HTTPS vs HTTP

| Tiêu chí | HTTP | HTTPS |
|-----------|------|-------|
| **Bảo mật** | Không mã hóa | Mã hóa (SSL/TLS) |
| **Port** | 80 | 443 |
| **Chứng chỉ** | Không cần | Cần SSL Certificate |
| **Tốc độ** | Nhanh hơn | Chậm hơn một chút |

---

## 2. Cấu trúc HTTP Request/Response

### 📝 HTTP Request

```
┌─────────────────────────────────────────────────────────────┐
│                    HTTP REQUEST                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   GET /index.html HTTP/1.1                                │
│   Host: www.example.com                                    │
│   User-Agent: Mozilla/5.0                                   │
│   Accept: text/html                                        │
│   Accept-Language: en-US,en;q=0.9                         │
│   Cookie: session_id=abc123                                │
│   [Request Body - nếu có]                                 │
│                                                             │
│   ────────────────────────────────────────────────────────  │
│   Request Line:  METHOD  URI  VERSION                    │
│   Headers:        Key: Value                              │
│   Blank Line:     Phân cách header và body               │
│   Body:           Dữ liệu (POST, PUT)                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📝 HTTP Response

```
┌─────────────────────────────────────────────────────────────┐
│                   HTTP RESPONSE                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   HTTP/1.1 200 OK                                          │
│   Date: Fri, 17 Jul 2026 09:00:00 GMT                    │
│   Content-Type: text/html; charset=UTF-8                   │
│   Content-Length: 1256                                      │
│   Server: Apache/2.4.1                                    │
│   [Response Body]                                         │
│   <!DOCTYPE html>                                          │
│   <html>...</html>                                         │
│                                                             │
│   ────────────────────────────────────────────────────────  │
│   Status Line:     VERSION  STATUS  REASON               │
│   Headers:         Key: Value                              │
│   Blank Line:     Phân cách header và body               │
│   Body:           Nội dung trả về                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. HTTP Methods

### 📊 Các phương thức HTTP

| Method | Mô tả | Idempotent | Safe |
|--------|-------|------------|------|
| **GET** | Lấy dữ liệu | ✅ | ✅ |
| **POST** | Tạo mới dữ liệu | ❌ | ❌ |
| **PUT** | Cập nhật/Upsert | ✅ | ❌ |
| **DELETE** | Xóa dữ liệu | ✅ | ❌ |
| **PATCH** | Cập nhật một phần | ❌ | ❌ |
| **HEAD** | Lấy headers (không có body) | ✅ | ✅ |
| **OPTIONS** | Lấy các methods được hỗ trợ | ✅ | ✅ |

### 📝 Ví dụ

```
┌─────────────────────────────────────────────────────────────┐
│                    VÍ DỤ HTTP METHODS                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   GET /users                                              │
│   → Lấy danh sách users                                  │
│                                                             │
│   GET /users/123                                          │
│   → Lấy thông tin user có ID = 123                       │
│                                                             │
│   POST /users                                             │
│   Body: {"name": "John", "email": "john@email.com"}      │
│   → Tạo user mới                                        │
│                                                             │
│   PUT /users/123                                          │
│   Body: {"name": "John Updated"}                         │
│   → Cập nhật user ID = 123                              │
│                                                             │
│   DELETE /users/123                                       │
│   → Xóa user ID = 123                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. HTTP Status Codes

### 📊 Phân loại Status Codes

| Code | Loại | Ý nghĩa |
|------|------|---------|
| **1xx** | Informational | Đang xử lý |
| **2xx** | Success | Thành công |
| **3xx** | Redirection | Chuyển hướng |
| **4xx** | Client Error | Lỗi phía Client |
| **5xx** | Server Error | Lỗi phía Server |

### 📝 Các Status Codes phổ biến

**2xx - Success:**
| Code | Ý nghĩa |
|------|---------|
| 200 | OK - Thành công |
| 201 | Created - Tạo mới thành công |
| 204 | No Content - Thành công, không có nội dung |

**3xx - Redirection:**
| Code | Ý nghĩa |
|------|---------|
| 301 | Moved Permanently - Chuyển hướng vĩnh viễn |
| 302 | Found - Chuyển hướng tạm thời |
| 304 | Not Modified - Không thay đổi (cache) |

**4xx - Client Error:**
| Code | Ý nghĩa |
|------|---------|
| 400 | Bad Request - Yêu cầu không hợp lệ |
| 401 | Unauthorized - Chưa đăng nhập |
| 403 | Forbidden - Không có quyền truy cập |
| 404 | Not Found - Không tìm thấy |
| 405 | Method Not Allowed |
| 422 | Unprocessable Entity |
| 429 | Too Many Requests |

**5xx - Server Error:**
| Code | Ý nghĩa |
|------|---------|
| 500 | Internal Server Error - Lỗi server |
| 502 | Bad Gateway |
| 503 | Service Unavailable - Dịch vụ không khả dụng |
| 504 | Gateway Timeout |

---

## 5. GET vs POST

### 📊 So sánh chi tiết

```
┌─────────────────────────────────────────────────────────────┐
│                    GET vs POST                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   GET                                      POST             │
│   ──────────────────────────────────────────────────────  │
│   ┌─────────────────────────────────────────────────┐    │
│   │  GET /search?q=apple&category=fruit            │    │
│   │  → Dữ liệu trên URL                           │    │
│   │  → ?q=apple&category=fruit                    │    │
│   └─────────────────────────────────────────────────┘    │
│                                                             │
│   ┌─────────────────────────────────────────────────┐    │
│   │  POST /login                                    │    │
│   │  Body: username=admin&password=123              │    │
│   │  → Dữ liệu trong Request Body                  │    │
│   └─────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

| Tiêu chí | GET | POST |
|-----------|-----|------|
| **Vị trí dữ liệu** | URL (query string) | Request Body |
| **Kích thước dữ liệu | Giới hạn (~2KB) | Không giới hạn |
| **Bảo mật** | Kém (visible trên URL) | Tốt hơn |
| **Bookmark được** | ✅ Có | ❌ Không |
| **Cache được** | ✅ Có | ❌ Không |
| **Lịch sử trình duyệt** | Lưu URL | Không lưu body |
| **Mục đích** | Lấy dữ liệu | Gửi dữ liệu |

### 💡 Khi nào dùng?

```
┌─────────────────────────────────────────────────────────────┐
│              KHI NÀO NÊN DÙNG GET/POST?                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ✅ DÙNG GET KHI:                                        │
│   ├── Lấy dữ liệu (read)                                │
│   ├── Tìm kiếm (search)                                  │
│   ├── Dữ liệu không nhạy cảm                          │
│   └── Muốn bookmark/share được                           │
│                                                             │
│   ✅ DÙNG POST KHI:                                       │
│   ├── Gửi dữ liệu nhạy cảm (password)                 │
│   ├── Tạo mới dữ liệu (create)                          │
│   ├── Cập nhật dữ liệu (update)                         │
│   └── Gửi dữ liệu lớn                                    │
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
│   HTTP = Giao thức truyền tải web                        │
│   HTTPS = HTTP + SSL (mã hóa)                            │
│                                                             │
│   Methods: GET, POST, PUT, DELETE, PATCH                  │
│   GET = Lấy dữ liệu (URL), POST = Gửi dữ liệu (Body)   │
│                                                             │
│   Status Codes:                                           │
│   ├── 2xx = Thành công                                   │
│   ├── 3xx = Chuyển hướng                                │
│   ├── 4xx = Lỗi Client                                   │
│   └── 5xx = Lỗi Server                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

**📝 Ghi nhớ:**
1. **HTTP** là giao thức web, **HTTPS** = HTTP + mã hóa
2. **GET** gửi dữ liệu qua URL, **POST** gửi qua Body
3. **2xx** = thành công, **4xx** = lỗi client, **5xx** = lỗi server
4. **GET** idempotent, **POST** không idempotent

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
