# BÀI TẬP TESTING

## 📖 MỤC LỤC
1. [Viết Test Case](#phần-1-viết-test-case)
2. [Câu hỏi lý thuyết](#phần-2-câu-hỏi-lý-thuyết)
3. [Đáp án](#đáp-án-tham-khảo)

---

## PHẦN 1: VIẾT TEST CASE

### Bài 1: Chức năng Đăng ký tài khoản

**Yêu cầu:**
Viết 5 test case cho chức năng đăng ký tài khoản với các trường:
- Họ tên (bắt buộc, 2-50 ký tự)
- Email (bắt buộc, định dạng email hợp lệ)
- Mật khẩu (bắt buộc, tối thiểu 8 ký tự, có chữ hoa, chữ thường, số)
- Xác nhận mật khẩu (phải giống mật khẩu)

**Gợi ý:**
- Viết cả Positive và Negative test cases
- Nên có test case cho Boundary values

---

### Bài 2: Chức năng Thanh toán

**Yêu cầu:**
Viết test case cho chức năng thanh toán đơn hàng với:
- Phương thức: Thẻ Visa/Mastercard
- Thông tin cần nhập: Số thẻ (16 số), Tên chủ thẻ, Ngày hết hạn, CVV
- Điều kiện: Số dư tài khoản >= số tiền thanh toán

**Gợi ý:**
- Test với thẻ hợp lệ
- Test với thẻ hết hạn
- Test với số dư không đủ

---

### Bài 3: Chức năng Tìm kiếm sản phẩm

**Yêu cầu:**
Viết test case cho chức năng tìm kiếm sản phẩm trên website thương mại điện tử.

**Gợi ý:**
- Tìm với từ khóa chính xác
- Tìm với từ khóa một phần
- Tìm với từ khóa không tồn tại
- Tìm với ký tự đặc biệt

---

## PHẦN 2: CÂU HỎI LÝ THUYẾT

### Câu 1:
Phân biệt **Testing** và **Debugging**?

### Câu 2:
Nêu 4 cấp độ của Testing và mục tiêu của mỗi cấp độ?

### Câu 3:
Tại sao phát hiện lỗi càng sớm càng tốt?

### Câu 4:
Sự khác nhau giữa **Positive Testing** và **Negative Testing**?

### Câu 5:
Phân biệt **Severity** và **Priority** của Bug?

### Câu 6:
Nêu các thành phần cơ bản của một Test Case?

### Câu 7:
Thứ tự thực hiện các cấp độ Testing là gì? Tại sao?

### Câu 8:
Ai là người thực hiện Unit Testing và tại sao?

---

## ĐÁP ÁN THAM KHẢO

### Bài 1: Test Case Đăng ký

```
┌─────────────────────────────────────────────────────────────┐
│   TC_REG_001: Đăng ký với thông tin hợp lệ                │
├─────────────────────────────────────────────────────────────┤
│   Steps:                                                    │
│   1. Mở trang đăng ký                                    │
│   2. Nhập Họ tên: "Nguyễn Văn A"                         │
│   3. Nhập Email: "test@email.com"                         │
│   4. Nhập Mật khẩu: "Password123"                        │
│   5. Nhập Xác nhận: "Password123"                         │
│   6. Click nút "Đăng ký"                                  │
│   Expected: Đăng ký thành công, hiển thị thông báo        │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│   TC_REG_002: Email không đúng định dạng                   │
├─────────────────────────────────────────────────────────────┤
│   Steps:                                                    │
│   1. Mở trang đăng ký                                    │
│   2. Nhập Email: "invalidemail"                           │
│   Expected: Hiển thị lỗi "Email không hợp lệ"             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│   TC_REG_003: Mật khẩu dưới 8 ký tự                     │
├─────────────────────────────────────────────────────────────┤
│   Steps:                                                    │
│   1. Mở trang đăng ký                                    │
│   2. Nhập Mật khẩu: "Pass1"                             │
│   Expected: Hiển thị lỗi "Mật khẩu phải từ 8 ký tự"     │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│   TC_REG_004: Xác nhận mật khẩu không khớp                 │
├─────────────────────────────────────────────────────────────┤
│   Steps:                                                    │
│   1. Mở trang đăng ký                                    │
│   2. Nhập Mật khẩu: "Password123"                        │
│   3. Nhập Xác nhận: "Password456"                        │
│   Expected: Hiển thị lỗi "Mật khẩu không khớp"            │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│   TC_REG_005: Họ tên để trống                             │
├─────────────────────────────────────────────────────────────┤
│   Steps:                                                    │
│   1. Mở trang đăng ký                                    │
│   2. Để trống Họ tên                                    │
│   Expected: Hiển thị lỗi "Họ tên bắt buộc"              │
└─────────────────────────────────────────────────────────────┘
```

### Đáp án Lý thuyết

**Câu 1: Testing vs Debugging**
- Testing: Tìm lỗi, xác minh sản phẩm
- Debugging: Sửa lỗi, tìm nguyên nhân lỗi

**Câu 2: 4 cấp độ Testing**
1. Unit: Test từng đơn vị code
2. Integration: Test kết nối giữa các module
3. System: Test toàn bộ hệ thống
4. Acceptance: Test xác nhận yêu cầu khách hàng

**Câu 3: Phát hiện sớm**
- Chi phí sửa lỗi càng sớm càng rẻ
- Lỗi production có thể gây mất dữ liệu, ảnh hưởng uy tín

**Câu 4: Positive vs Negative**
- Positive: Test với input hợp lệ
- Negative: Test với input không hợp lệ

**Câu 5: Severity vs Priority**
- Severity: Mức độ nghiêm trọng của lỗi (Critical → Low)
- Priority: Độ ưu tiên sửa lỗi (Urgent → Low)

**Câu 6: Thành phần Test Case**
- Test Case ID
- Title
- Steps
- Test Data
- Expected Result
- Actual Result
- Status

**Câu 7: Thứ tự cấp độ**
- Unit → Integration → System → Acceptance
- Vì phát hiện lỗi ở cấp thấp trước, chi phí sửa thấp hơn

**Câu 8: Unit Testing**
- Developer viết vì họ hiểu rõ code nhất
- Cần test ngay trong quá trình phát triển

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
