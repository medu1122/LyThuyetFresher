# CÁCH VIẾT TEST CASE

## 📖 MỤC LỤC
1. [Test Case là gì?](#1-test-case-là-gì)
2. [Cấu trúc Test Case](#2-cấu-trúc-test-case)
3. [Kỹ thuật viết Test Case](#3-kỹ-thuật-viết-test-case)
4. [Ví dụ Test Case](#4-ví-dụ-test-case)
5. [Phân loại Bug](#5-phân-loại-bug)

---

## 1. Test Case là gì?

### 📝 Định nghĩa

**Test Case** là một **tài liệu** mô tả các bước thực hiện, dữ liệu đầu vào, điều kiện thực hiện và kết quả mong đợi để **xác minh một chức năng** cụ thể của phần mềm.

```
┌─────────────────────────────────────────────────────────────┐
│                      TEST CASE                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Test Case = Bộ hướng dẫn để TEST một chức năng         │
│                                                             │
│   Bao gồm:                                                 │
│   ├── Mục đích: Test gì?                                   │
│   ├── Input: Dữ liệu đầu vào                              │
│   ├── Steps: Các bước thực hiện                           │
│   ├── Expected: Kết quả mong đợi                          │
│   └── Actual: Kết quả thực tế                              │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   Test Suite = Tập hợp nhiều Test Cases liên quan        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Cấu trúc Test Case

### 📊 Template Test Case chuẩn

```
┌─────────────────────────────────────────────────────────────┐
│                  TEST CASE TEMPLATE                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1. Test Case ID:  TC_XXX_###                            │
│   2. Test Suite:      [Tên module/chức năng]              │
│   3. Title:          [Mô tả ngắn gọn]                    │
│   4. Objective:       [Mục tiêu của test]                 │
│   5. Priority:        [High/Medium/Low]                   │
│   6. Pre-condition:   [Điều kiện trước khi test]        │
│   7. Test Steps:      [Các bước thực hiện]                │
│   8. Test Data:       [Dữ liệu sử dụng]                  │
│   9. Expected Result: [Kết quả mong đợi]                   │
│  10. Actual Result:   [Kết quả thực tế]                    │
│  11. Status:          [Pass/Fail/Blocked]                  │
│  12. Notes:           [Ghi chú thêm]                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📝 Chi tiết từng trường

| Trường | Mô tả | Ví dụ |
|--------|-------|-------|
| **Test Case ID** | Mã định danh duy nhất | TC_LOGIN_001 |
| **Test Suite** | Nhóm test case | Login Module |
| **Title** | Tên test case | Verify login with valid credentials |
| **Objective** | Mục tiêu test | Kiểm tra đăng nhập thành công |
| **Priority** | Mức ưu tiên | High/Medium/Low |
| **Pre-condition** | Điều kiện trước | User đã đăng ký |
| **Test Steps** | Các bước thực hiện | 1. Mở trang login... |
| **Test Data** | Dữ liệu test | Username: test@email.com |
| **Expected Result** | Kết quả mong đợi | Hiển thị trang chủ |
| **Actual Result** | Kết quả thực tế | (Sau khi test) |
| **Status** | Trạng thái | Pass/Fail |

---

## 3. Kỹ thuật viết Test Case

### 📝 Nguyên tắc viết Test Case tốt

```
┌─────────────────────────────────────────────────────────────┐
│           7 NGUYÊN TẮC VIẾT TEST CASE TỐT                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1️⃣  RÕ RÀNG                                         │
│   ────────────────────────────────────                      │
│   • Mỗi test case test MỘT chức năng                     │
│   • Tên và mục tiêu dễ hiểu                              │
│   • Không viết tắt, không mơ hồ                          │
│                                                             │
│   2️⃣  CÓ THỂ TÁI SỬ DỤNG                               │
│   ────────────────────────────────────                      │
│   • Viết sao cho có thể dùng lại nhiều lần              │
│   • Pre-condition rõ ràng                                │
│                                                             │
│   3️⃣  CÓ THỂ TRACEABILITY                              │
│   ────────────────────────────────────                      │
│   • Liên kết với Requirements                             │
│   • Mỗi requirement có test case tương ứng               │
│                                                             │
│   4️⃣  KHÁCH QUAN                                         │
│   ────────────────────────────────────                      │
│   • Không thiên vị kết quả                               │
│   • Expected result phải rõ ràng                          │
│                                                             │
│   5️⃣  ĐẦY ĐỦ                                          │
│   ────────────────────────────────────                      │
│   • Test cả Positive và Negative cases                    │
│   • Test cả Boundary values                              │
│                                                             │
│   6️⃣  THỰC TẾ                                          │
│   ────────────────────────────────────                      │
│   • Test data thực tế nhất có thể                        │
│   • Không test với dữ liệu vô nghĩa                     │
│                                                             │
│   7️⃣  CẬP NHẬT                                         │
│   ────────────────────────────────────                      │
│   • Cập nhật khi requirement thay đổi                   │
│   • Review định kỳ                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Phân loại Test Cases

```
┌─────────────────────────────────────────────────────────────┐
│              PHÂN LOẠI TEST CASES                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────────────────────────────┐ │
│   │              POSITIVE TEST CASES                     │ │
│   │         (Test với dữ liệu ĐÚNG)                     │ │
│   │                                                     │ │
│   │  • Input hợp lệ                                    │ │
│   │  • Mong đợi hệ thống hoạt động bình thường        │ │
│   │  • VD: Đăng nhập với email/password đúng           │ │
│   └─────────────────────────────────────────────────────┘ │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐ │
│   │              NEGATIVE TEST CASES                     │ │
│   │         (Test với dữ liệu SAI)                      │ │
│   │                                                     │ │
│   │  • Input không hợp lệ                              │ │
│   │  • Mong đợi hệ thống xử lý lỗi                   │ │
│   │  • VD: Đăng nhập với password sai                  │ │
│   └─────────────────────────────────────────────────────┘ │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐ │
│   │              BOUNDARY TEST CASES                     │ │
│   │         (Test ở GIỚI HẠN)                          │ │
│   │                                                     │ │
│   │  • Giá trị nhỏ nhất, lớn nhất                     │ │
│   │  • Giá trị ngay trước/sau boundary                │ │
│   │  • VD: Tuổi từ 0-150, test 0, 1, 150, 151       │ │
│   └─────────────────────────────────────────────────────┘ │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Ví dụ Test Case

### 📊 Ví dụ 1: Đăng nhập

```
┌─────────────────────────────────────────────────────────────┐
│         TEST CASE: XÁC THỰC ĐĂNG NHẬP                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Test Case ID      : TC_AUTH_001                          │
│   Test Suite        : Authentication                        │
│   Title             : Verify user can login with valid cred  │
│   Objective         : Kiểm tra đăng nhập thành công        │
│   Priority          : High                                  │
│   ───────────────────────────────────────────────────────  │
│   Pre-condition     : User đã đăng ký với:                 │
│                       Email: testuser@email.com             │
│                       Password: Test123                     │
│   ───────────────────────────────────────────────────────  │
│   Test Steps:                                               │
│   1. Mở trình duyệt, truy cập https://example.com        │
│   2. Click nút "Đăng nhập"                                │
│   3. Nhập email: testuser@email.com                        │
│   4. Nhập password: Test123                                │
│   5. Click nút "Đăng nhập"                                 │
│   ───────────────────────────────────────────────────────  │
│   Test Data:        Email: testuser@email.com              │
│                     Password: Test123                       │
│   ───────────────────────────────────────────────────────  │
│   Expected Result:  ✓ Hiển thị thông báo "Đăng nhập      │
│                       thành công"                          │
│                     ✓ Chuyển hướng đến trang Dashboard     │
│                     ✓ Hiển thị tên user ở góc phải        │
│   ───────────────────────────────────────────────────────  │
│   Actual Result:    [Điền sau khi test]                   │
│   Status:           ☐ Pass  ☐ Fail  ☐ Blocked            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Ví dụ 2: Đặt hàng

```
┌─────────────────────────────────────────────────────────────┐
│         TEST CASE: ĐẶT HÀNG                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Test Case ID      : TC_ORDER_001                         │
│   Test Suite        : Order Management                      │
│   Title             : Verify order creation success         │
│   Objective         : Kiểm tra tạo đơn hàng thành công    │
│   Priority          : High                                  │
│   ───────────────────────────────────────────────────────  │
│   Pre-condition     : 1. User đã đăng nhập                │
│                       2. Có sản phẩm trong giỏ hàng        │
│                       3. Địa chỉ giao hàng đã cập nhật   │
│   ───────────────────────────────────────────────────────  │
│   Test Steps:                                               │
│   1. Đăng nhập với user: testuser@email.com               │
│   2. Truy cập trang Giỏ hàng                              │
│   3. Chọn sản phẩm "Laptop ABC"                           │
│   4. Nhấn nút "Thanh toán"                                │
│   5. Chọn phương thức thanh toán "Thẻ Visa"              │
│   6. Nhấn nút "Xác nhận đặt hàng"                        │
│   ───────────────────────────────────────────────────────  │
│   Expected Result:                                          │
│   ✓ Hiển thị thông báo "Đặt hàng thành công"             │
│   ✓ Sinh ra mã đơn hàng (VD: ORD-2024-001)               │
│   ✓ Gửi email xác nhận đến email đã đăng ký             │
│   ✓ Giảm số lượng tồn kho của sản phẩm                   │
│   ✓ Hiển thị trạng thái đơn hàng "Chờ xác nhận"         │
│   ───────────────────────────────────────────────────────  │
│   Actual Result:    [Điền sau khi test]                   │
│   Status:           ☐ Pass  ☐ Fail  ☐ Blocked            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Ví dụ 3: Boundary Testing

```
┌─────────────────────────────────────────────────────────────┐
│         TEST CASE: TUỔI NGƯỜI DÙNG                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Business Rule: Tuổi người dùng phải từ 18-99           │
│                                                             │
│   ───────────────────────────────────────────────────────  │
│                                                             │
│   Test Case 1: TC_AGE_001 - Giá trị hợp lệ (min)        │
│   ───────────────────────────────────────────────────────  │
│   Input: 18                                                 │
│   Expected: Cho phép đăng ký                               │
│   ───────────────────────────────────────────────────────  │
│                                                             │
│   Test Case 2: TC_AGE_002 - Giá trị hợp lệ (max)        │
│   ───────────────────────────────────────────────────────  │
│   Input: 99                                                 │
│   Expected: Cho phép đăng ký                               │
│   ───────────────────────────────────────────────────────  │
│                                                             │
│   Test Case 3: TC_AGE_003 - Giá trị dưới min             │
│   ───────────────────────────────────────────────────────  │
│   Input: 17                                                 │
│   Expected: Hiển thị lỗi "Tuổi phải từ 18 trở lên"     │
│   ───────────────────────────────────────────────────────  │
│                                                             │
│   Test Case 4: TC_AGE_004 - Giá trị trên max              │
│   ───────────────────────────────────────────────────────  │
│   Input: 100                                                │
│   Expected: Hiển thị lỗi "Tuổi không hợp lệ"            │
│   ───────────────────────────────────────────────────────  │
│                                                             │
│   Test Case 5: TC_AGE_005 - Giá trị bằng 0                │
│   ───────────────────────────────────────────────────────  │
│   Input: 0                                                  │
│   Expected: Hiển thị lỗi "Tuổi phải > 0"                │
│   ───────────────────────────────────────────────────────  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. Phân loại Bug

### 📊 Severity (Mức độ nghiêm trọng)

| Mức | Tên | Mô tả | Ví dụ |
|------|-----|-------|-------|
| **S1** | Critical | Lỗi nghiêm trọng, hệ thống không thể hoạt động | App crash, mất dữ liệu |
| **S2** | High | Lỗi lớn, chức năng chính không hoạt động | Không thể đăng nhập |
| **S3** | Medium | Lỗi trung bình, chức năng hoạt động nhưng có vấn đề | Giao diện lệch |
| **S4** | Low | Lỗi nhỏ, ảnh hưởng không đáng kể | Lỗi chính tả |

### 📊 Priority (Độ ưu tiên sửa)

| Mức | Tên | Mô tả |
|------|-----|-------|
| **P1** | Urgent | Sửa ngay lập tức |
| **P2** | High | Sửa trong sprint hiện tại |
| **P3** | Medium | Sửa trong sprint tiếp theo |
| **P4** | Low | Sửa khi có thời gian |

### 📊 Ma trận Severity vs Priority

```
┌─────────────────────────────────────────────────────────────┐
│          SEVERITY vs PRIORITY                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                  Priority: Urgent   High   Medium   Low     │
│   Severity                                                 │
│   ─────────────────────────────────────────────────────   │
│   Critical   │       P1         P1      P1       P2       │
│   High       │       P1         P2      P2       P3       │
│   Medium     │       P2         P2      P3       P4       │
│   Low        │       P3         P3      P4       P4       │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   💡 Critical + Urgent → Sửa NGAY!                         │
│   💡 Low + Low → Sửa khi có thời gian                     │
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
│   TEST CASE = Hướng dẫn thực hiện test                    │
│   ────────────────────────────────────────────────────      │
│   • Xác định rõ input, steps, expected output             │
│   • Có thể tái sử dụng                                    │
│   • Có traceability với requirements                       │
│                                                             │
│   VIẾT TEST CASE TỐT:                                      │
│   • Rõ ràng, đầy đủ, khách quan                          │
│   • Test cả Positive, Negative, Boundary                  │
│                                                             │
│   BUG SEVERITY: Nghiêm trọng đến đâu?                      │
│   BUG PRIORITY: Sửa khi nào?                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

**📝 Ghi nhớ:**
1. Test Case = Hướng dẫn test chi tiết
2. Viết rõ: Steps, Input, Expected
3. Test cả Positive và Negative cases
4. Phân biệt Severity (mức độ) và Priority (độ ưu tiên)

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
