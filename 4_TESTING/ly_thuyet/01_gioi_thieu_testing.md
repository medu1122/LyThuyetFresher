# GIỚI THIỆU VỀ TESTING

## 📖 MỤC LỤC
1. [Testing là gì?](#1-testing-là-gì)
2. [Tại sao cần Testing?](#2-tại-sao-cần-testing)
3. [Các loại Testing](#3-các-loại-testing)
4. [Test Levels](#4-test-levels-các-cấp-độ-test)
5. [Phân biệt Testing và Debugging](#5-phân-biệt-testing-và-debugging)

---

## 1. Testing là gì?

### 📝 Định nghĩa

**Testing (Kiểm thử)** là quá trình **đánh giá sản phẩm phần mềm** bằng cách chạy thử nghiệm để xác định xem sản phẩm có **đáp ứng yêu cầu** hay không.

```
┌─────────────────────────────────────────────────────────────┐
│                       TESTING                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Mục tiêu:                                                │
│   ├── Phát hiện lỗi (bugs/defects)                       │
│   ├── Đảm bảo chất lượng phần mềm                        │
│   ├── Xác minh sản phẩm đáp ứng yêu cầu                  │
│   └── Ngăn ngừa lỗi trước khi release                    │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   Testing ≠ Debugging                                      │
│   ├── Testing: Tìm lỗi (What is wrong?)                   │
│   └── Debugging: Sửa lỗi (Where and why is it wrong?)     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🎯 Mục tiêu của Testing

```
┌─────────────────────────────────────────────────────────────┐
│                  MỤC TIÊU TESTING                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1️⃣  XÁC MINH (Verification)                            │
│   ────────────────────────────────────────                  │
│   "Are we building the product right?"                     │
│   → Sản phẩm có được phát triển đúng như thiết kế?       │
│                                                             │
│   2️⃣  THẨM ĐỊNH (Validation)                            │
│   ────────────────────────────────────────                  │
│   "Are we building the right product?"                    │
│   → Sản phẩm có đáp ứng nhu cầu khách hàng?             │
│                                                             │
│   3️⃣  TÌM LỖI                                           │
│   ──────────────────                                        │
│   Phát hiện các khiếm khuyết, lỗi trong phần mềm       │
│                                                             │
│   4️⃣  NGĂN NGỪA                                           │
│   ─────────────────                                         │
│   Phát hiện lỗi sớm → Giảm chi phí sửa lỗi             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Tại sao cần Testing?

### 📊 Số liệu về chi phí sửa lỗi

```
┌─────────────────────────────────────────────────────────────┐
│           CHI PHÍ SỬA LỖI THEO GIAI ĐOẠN                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Giai đoạn phát hiện    │  Chi phí sửa lỗi            │
│   ────────────────────────┼────────────────────────────    │
│   Requirements            │  1x (thấp nhất)             │
│   Design                 │  5x                          │
│   Coding                 │  10x                         │
│   Testing                │  20x                         │
│   Production             │  50-200x (cao nhất)          │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   💡 Phát hiện lỗi càng sớm → Chi phí sửa càng thấp!   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🎯 Lợi ích của Testing

```
┌─────────────────────────────────────────────────────────────┐
│                  LỢI ÍCH CỦA TESTING                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ✅ CHẤT LƯỢNG SẢN PHẨM                                │
│   ├── Phần mềm hoạt động đúng như yêu cầu              │
│   ├── Ít lỗi hơn khi release                            │
│   └── Đáng tin cậy hơn                                   │
│                                                             │
│   ✅ TIẾT KIỆM CHI PHÍ                                  │
│   ├── Phát hiện lỗi sớm → Sửa lỗi rẻ hơn             │
│   ├── Giảm chi phí bảo trì sau này                      │
│   └── Tránh tổn thất do lỗi production                   │
│                                                             │
│   ✅ AN TOÀN                                               │
│   ├── Tránh lỗi gây mất dữ liệu                        │
│   ├── Bảo vệ thông tin người dùng                       │
│   └── Tránh ảnh hưởng uy tín công ty                    │
│                                                             │
│   ✅ SỰ HÀI LÒNG KHÁCH HÀNG                             │
│   ├── Sản phẩm đáng tin cậy                              │
│   ├── Ít complaint hơn                                   │
│   └── Tăng trust và confidence                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Các loại Testing

### 📊 Phân loại theo đối tượng

```
┌─────────────────────────────────────────────────────────────┐
│                CÁC LOẠI TESTING                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────────────────────────────┐ │
│   │                  FUNCTIONAL TESTING                   │ │
│   │         (Kiểm thử chức năng)                        │ │
│   │                                                     │ │
│   │  • Unit Testing (Đơn vị)                           │ │
│   │  • Integration Testing (Tích hợp)                   │ │
│   │  • System Testing (Hệ thống)                        │ │
│   │  • Acceptance Testing (Chấp nhận)                  │ │
│   └─────────────────────────────────────────────────────┘ │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐ │
│   │              NON-FUNCTIONAL TESTING                  │ │
│   │         (Kiểm thử phi chức năng)                   │ │
│   │                                                     │ │
│   │  • Performance Testing                              │ │
│   │  • Security Testing                                  │ │
│   │  • Usability Testing                                │ │
│   │  • Compatibility Testing                            │ │
│   └─────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📝 Chi tiết từng loại

**Functional Testing (Kiểm thử chức năng):**
| Loại | Mô tả |
|-------|-------|
| **Unit Testing** | Test từng đơn vị nhỏ nhất (hàm, method) |
| **Integration Testing** | Test các module kết hợp với nhau |
| **System Testing** | Test toàn bộ hệ thống |
| **Acceptance Testing** | Test xác nhận đáp ứng yêu cầu người dùng |

**Non-Functional Testing (Kiểm thử phi chức năng):**
| Loại | Mô tả |
|-------|-------|
| **Performance** | Tốc độ, độ ổn định dưới tải |
| **Security** | Bảo mật, bảo vệ dữ liệu |
| **Usability** | Dễ sử dụng, UX |
| **Compatibility** | Tương thích trình duyệt, OS |

---

## 4. Test Levels (Các cấp độ Test)

### 📊 Sơ đồ các cấp độ

```
┌─────────────────────────────────────────────────────────────┐
│                    CÁC CẤP ĐỘ TEST                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                    ┌─────────────────┐                       │
│                    │    SYSTEM      │                       │
│                    │    TESTING     │                       │
│                    │   (Hệ thống)   │                       │
│                    └────────┬────────┘                       │
│                             │                                │
│                    ┌────────▼────────┐                       │
│                    │  INTEGRATION    │                       │
│                    │    TESTING     │                       │
│                    │  (Tích hợp)    │                       │
│                    └────────┬────────┘                       │
│                             │                                │
│                    ┌────────▼────────┐                       │
│                    │     UNIT        │                       │
│                    │    TESTING     │                       │
│                    │   (Đơn vị)     │                       │
│                    └─────────────────┘                       │
│                                                             │
│   ←─────────────────────────────────────────────────────    │
│   Chi phí đơn vị                    Chi phí hệ thống      │
│   Thấp                              Cao                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📝 Chi tiết từng cấp độ

| Cấp độ | Mô tả | Ai làm? | Ví dụ |
|---------|-------|---------|-------|
| **Unit Testing** | Test từng hàm, method riêng lẻ | Developer | Test hàm tính tổng |
| **Integration Testing** | Test các module kết hợp | Developer/Tester | Test kết nối DB |
| **System Testing** | Test toàn bộ hệ thống | Tester | Test chức năng đăng nhập |
| **Acceptance Testing** | Test xác nhận yêu cầu khách hàng | Khách hàng/Tester | Test theo acceptance criteria |

### 📊 Bảng so sánh

| Tiêu chí | Unit | Integration | System | Acceptance |
|-----------|------|-------------|--------|------------|
| **Phạm vi** | 1 hàm/method | Nhiều module | Toàn bộ hệ thống | Theo yêu cầu |
| **Ai làm** | Developer | Developer/Tester | Tester | Khách hàng |
| **Mục đích** | Code đúng? | Module kết nối? | Hệ thống đúng? | Đáp ứng yêu cầu? |
| **Khi nào** | Trong quá trình code | Sau Unit | Sau Integration | Trước release |

---

## 5. Phân biệt Testing và Debugging

```
┌─────────────────────────────────────────────────────────────┐
│            TESTING vs DEBUGGING                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌───────────────────────┐  ┌───────────────────────┐   │
│   │       TESTING         │  │      DEBUGGING        │   │
│   ├───────────────────────┤  ├───────────────────────┤   │
│   │ • Tìm lỗi           │  │ • Sửa lỗi            │   │
│   │ • Xác minh          │  │ • Tìm nguyên nhân    │   │
│   │ • Prevent bugs       │  │ • Fix bugs           │   │
│   │ • Đảm bảo chất lượng│  │ • Hiểu lỗi          │   │
│   └───────────────────────┘  └───────────────────────┘   │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   Testing:  WHAT is wrong?                                │
│   Debugging: WHERE and WHY is it wrong?                    │
│                                                             │
│   Testing:  "Sản phẩm này có lỗi không?"                 │
│   Debugging: "Lỗi ở đâu? Tại sao? Làm sao sửa?"          │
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
│   TESTING = Kiểm thử phần mềm                             │
│   ────────────────────────────────────────────────────      │
│   • Phát hiện lỗi trước khi release                      │
│   • Đảm bảo chất lượng sản phẩm                          │
│   • Tiết kiệm chi phí sửa lỗi                             │
│                                                             │
│   CÁC CẤP ĐỘ:                                             │
│   • Unit → Integration → System → Acceptance               │
│                                                             │
│   CÁC LOẠI:                                               │
│   • Functional: Chức năng đúng?                            │
│   • Non-Functional: Performance, Security, Usability...   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

**📝 Ghi nhớ:**
1. Testing = Tìm lỗi, Debugging = Sửa lỗi
2. Phát hiện lỗi càng sớm → Chi phí càng thấp
3. 4 cấp độ: Unit → Integration → System → Acceptance
4. Testing chia thành Functional và Non-Functional

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
