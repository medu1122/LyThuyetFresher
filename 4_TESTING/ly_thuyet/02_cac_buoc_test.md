# CÁC CẤP ĐỘ TEST

## 📖 MỤC LỤC
1. [Tổng quan các cấp độ](#1-tổng-quan-các-cấp-độ)
2. [Unit Testing](#2-unit-testing)
3. [Integration Testing](#3-integration-testing)
4. [System Testing](#4-system-testing)
5. [Acceptance Testing](#5-acceptance-testing)

---

## 1. Tổng quan các cấp độ

### 📊 Sơ đồ kim tự tháp

```
┌─────────────────────────────────────────────────────────────┐
│                 TESTING PYRAMID                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                           ▲                                  │
│                          /│\                                 │
│                         / │ \                                │
│                        /  │  \                               │
│                       /   │   \                              │
│                      /    │    \                             │
│                     /─────┼─────\                           │
│                    /      │      \                          │
│                   /   SYSTEM        \                        │
│                  /    TESTING        \                      │
│                 /───────────────────────\                   │
│                /    INTEGRATION         \                   │
│               /      TESTING             \                  │
│              /─────────────────────────────\                │
│             /        UNIT                   \               │
│            /         TESTING                   \             │
│           ─────────────────────────────────────────────     │
│                                                             │
│   • Nhiều Unit Tests nhất (nền tảng)                     │
│   • Ít Integration Tests hơn                              │
│   • Ít System Tests nhất (đỉnh)                           │
│                                                             │
│   → Chi phí cao dần, số lượng giảm dần                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Bảng tổng quan

| Cấp độ | Phạm vi | Ai làm? | Mục tiêu | Khi nào |
|---------|---------|---------|-----------|---------|
| **Unit** | 1 hàm/method | Developer | Code đúng? | Trong khi code |
| **Integration** | Nhiều module | Dev/Tester | Module kết nối? | Sau Unit |
| **System** | Toàn bộ hệ thống | Tester | Hệ thống đúng? | Sau Integration |
| **Acceptance** | Theo yêu cầu KH | KH/Tester | Đáp ứng yêu cầu? | Trước release |

---

## 2. Unit Testing

### 📝 Định nghĩa

**Unit Testing** là kiểm thử **từng đơn vị nhỏ nhất** của phần mềm - thường là **1 hàm hoặc 1 method**.

```
┌─────────────────────────────────────────────────────────────┐
│                    UNIT TESTING                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Đơn vị (Unit):                                          │
│   ├── 1 hàm (function)                                    │
│   ├── 1 method                                            │
│   ├── 1 class nhỏ                                        │
│   └── Thường viết bởi Developer                           │
│                                                             │
│   Mục tiêu:                                               │
│   ├── Xác minh từng đơn vị code hoạt động đúng         │
│   ├── Phát hiện lỗi sớm nhất                            │
│   └── Làm cho code dễ bảo trì                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🎯 Đặc điểm của Unit Test tốt

```
┌─────────────────────────────────────────────────────────────┐
│           ĐẶC ĐIỂM UNIT TEST TỐT (AAA)                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   A - Arrange: Chuẩn bị dữ liệu test                     │
│   ────────────────────────────────────────                  │
│   • Khởi tạo objects                                      │
│   • Chuẩn bị input                                        │
│   • Setup dependencies                                     │
│                                                             │
│   A - Act: Thực hiện hành động cần test                  │
│   ────────────────────────────────────────                  │
│   • Gọi method cần test                                   │
│   • Thực thi business logic                               │
│                                                             │
│   A - Assert: Kiểm tra kết quả                            │
│   ────────────────────────────────────────                  │
│   • So sánh kết quả thực tế với kết quả mong đợi        │
│   • Verify behavior                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Ví dụ Unit Test

```java
// ═══════════════════════════════════════════════════════════
// CLASS CẦN TEST
// ═══════════════════════════════════════════════════════════
public class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
    
    public int subtract(int a, int b) {
        return a - b;
    }
    
    public int divide(int a, int b) {
        if (b == 0) {
            throw new ArithmeticException("Cannot divide by zero");
        }
        return a / b;
    }
}

// ═══════════════════════════════════════════════════════════
// UNIT TEST
// ═══════════════════════════════════════════════════════════
public class CalculatorTest {
    
    @Test
    public void testAdd_PositiveNumbers() {
        // Arrange
        Calculator calc = new Calculator();
        
        // Act
        int result = calc.add(3, 5);
        
        // Assert
        assertEquals(8, result);
    }
    
    @Test
    public void testAdd_NegativeNumbers() {
        Calculator calc = new Calculator();
        assertEquals(-5, calc.add(-2, -3));
    }
    
    @Test
    public void testDivide_ByZero() {
        Calculator calc = new Calculator();
        
        // Kiểm tra exception khi chia cho 0
        assertThrows(ArithmeticException.class, () -> {
            calc.divide(10, 0);
        });
    }
}
```

---

## 3. Integration Testing

### 📝 Định nghĩa

**Integration Testing** là kiểm thử **sự kết hợp** của nhiều module/components với nhau.

```
┌─────────────────────────────────────────────────────────────┐
│                INTEGRATION TESTING                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────┐   ┌─────────┐   ┌─────────┐                │
│   │ Module A│──▶│ Module B│──▶│ Module C│                │
│   └─────────┘   └─────────┘   └─────────┘                │
│                     │                                     │
│                     ▼                                     │
│               ┌─────────┐                                 │
│               │ Database│                                 │
│               └─────────┘                                 │
│                                                             │
│   Integration Test:                                        │
│   ├── Test A + B kết nối đúng?                          │
│   ├── Test B + Database kết nối đúng?                   │
│   └── Test dòng dữ liệu giữa các module                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Các loại Integration Testing

| Loại | Mô tả | Ưu điểm | Nhược điểm |
|------|-------|---------|------------|
| **Big Bang** | Tích hợp tất cả cùng lúc | Đơn giản | Khó tìm lỗi |
| **Top-Down** | Test từ trên xuống | Sớm thấy lỗi lớn | Cần stub |
| **Bottom-Up** | Test từ dưới lên | Có thể test song song | Cần driver |
| **Sandwich** | Kết hợp Top-Down và Bottom-Up | Cân bằng | Phức tạp |

### 📝 Ví dụ

```java
// ═══════════════════════════════════════════════════════════
// Integration Test: Test kết nối Database
// ═══════════════════════════════════════════════════════════

@Test
public void testUserRepository_SaveAndFind() {
    // Arrange
    DatabaseConnection db = new DatabaseConnection();
    UserRepository repo = new UserRepository(db);
    
    User user = new User("user123", "user@email.com");
    
    // Act
    repo.save(user);
    User found = repo.findById("user123");
    
    // Assert
    assertNotNull(found);
    assertEquals("user@email.com", found.getEmail());
}

@Test
public void testOrderService_CreateOrder() {
    // Arrange
    OrderService orderService = new OrderService();
    ProductService productService = new ProductService();
    PaymentService paymentService = new PaymentService();
    
    // Setup dependencies
    orderService.setProductService(productService);
    orderService.setPaymentService(paymentService);
    
    // Act
    Order order = orderService.createOrder("user123", "prod001", 2);
    
    // Assert
    assertNotNull(order);
    assertEquals(OrderStatus.PENDING, order.getStatus());
    assertTrue(order.getTotalAmount() > 0);
}
```

---

## 4. System Testing

### 📝 Định nghĩa

**System Testing** là kiểm thử **toàn bộ hệ thống** như một đơn vị hoàn chỉnh.

```
┌─────────────────────────────────────────────────────────────┐
│                   SYSTEM TESTING                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │                 HỆ THỐNG                           │  │
│   │                                                     │  │
│   │   ┌─────────┐  ┌─────────┐  ┌─────────┐          │  │
│   │   │Module A │  │Module B │  │Module C │          │  │
│   │   └────┬────┘  └────┬────┘  └────┬────┘          │  │
│   │        └────────────┼─────────────┘                 │  │
│   │                     │                               │  │
│   │              ┌──────▼──────┐                       │  │
│   │              │   Database  │                       │  │
│   │              └─────────────┘                       │  │
│   │                                                     │  │
│   │   ┌─────────┐  ┌─────────┐  ┌─────────┐          │  │
│   │   │  API    │  │  Web UI │  │ Mobile  │          │  │
│   │   └─────────┘  └─────────┘  └─────────┘          │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   System Test: Kiểm tra toàn bộ hệ thống hoạt động       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Các loại System Testing

| Loại | Mô tả |
|------|-------|
| **Functional Testing** | Tất cả chức năng hoạt động đúng? |
| **Performance Testing** | Tốc độ, độ ổn định dưới tải |
| **Security Testing** | Bảo mật, lỗ hổng bảo mật |
| **Usability Testing** | Dễ sử dụng, UX |
| **Compatibility Testing** | Tương thích trình duyệt, OS |

### 📝 Ví dụ Test Case System Testing

```java
// ═══════════════════════════════════════════════════════════
// System Test: Test chức năng đặt hàng
// ═══════════════════════════════════════════════════════════

@Test
public void testOrderWorkflow_CompleteFlow() {
    // Given - Người dùng đã đăng nhập
    User user = loginAs("testuser", "password");
    assertTrue(user.isLoggedIn());
    
    // When - Thêm sản phẩm vào giỏ
    Product product = productService.findById("PROD001");
    cart.addItem(product, 2);
    assertEquals(2, cart.getTotalItems());
    
    // And - Tiến hành checkout
    Order order = checkoutPage.placeOrder();
    
    // Then - Xác nhận đơn hàng
    assertNotNull(order);
    assertEquals(OrderStatus.CONFIRMED, order.getStatus());
    assertEquals(2, order.getItems().size());
    assertTrue(order.getTotalAmount() > 0);
    
    // And - Kiểm tra email xác nhận
    Email email = emailService.getLastEmail(user.getEmail());
    assertTrue(email.getSubject().contains("Xác nhận đơn hàng"));
}
```

---

## 5. Acceptance Testing

### 📝 Định nghĩa

**Acceptance Testing** là kiểm thử **xác nhận** rằng hệ thống đáp ứng các **yêu cầu nghiệp vụ** và sẵn sàng để **bàn giao cho khách hàng**.

```
┌─────────────────────────────────────────────────────────────┐
│                ACCEPTANCE TESTING                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Mục tiêu:                                                │
│   ├── Xác nhận hệ thống đáp ứng yêu cầu KH              │
│   ├── Quyết định có chấp nhận hay không                   │
│   └── Đánh dấu hoàn thành dự án                          │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   Ai làm?                                                  │
│   ├── UAT (User Acceptance Testing): Khách hàng            │
│   ├── OAT (Operational Acceptance): Quản trị viên          │
│   └── Contract Acceptance: Bên thứ 3                       │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   Kết quả:                                                 │
│   ├── ✅ PASS → Chấp nhận, triển khai production         │
│   └── ❌ FAIL → Báo lỗi, yêu cầu sửa                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Phân biệt các loại Acceptance

| Loại | Ai làm? | Mục đích |
|------|---------|---------|
| **UAT** | Khách hàng/Người dùng cuối | Đáp ứng nhu cầu thực tế |
| **Alpha Testing** | Tester trong công ty | Test trong môi trường dev |
| **Beta Testing** | Người dùng thực tế | Phản hồi thực tế |
| **Contract Acceptance** | Bên thứ 3 | Tuân thủ hợp đồng |

### 📝 Ví dụ Acceptance Criteria

```
┌─────────────────────────────────────────────────────────────┐
│              ACCEPTANCE CRITERIA                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Yêu cầu: Người dùng có thể đặt hàng online           │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   Acceptance Criteria:                                     │
│   ├── [ ] Đăng nhập thành công với email/password       │
│   ├── [ ] Xem được danh sách sản phẩm                     │
│   ├── [ ] Thêm sản phẩm vào giỏ hàng                     │
│   ├── [ ] Cập nhật số lượng trong giỏ                   │
│   ├── [ ] Xóa sản phẩm khỏi giỏ                         │
│   ├── [ ] Thanh toán với thẻ Visa/Mastercard              │
│   ├── [ ] Nhận email xác nhận đơn hàng                 │
│   ├── [ ] Theo dõi được trạng thái đơn hàng              │
│   └── [ ] Hủy đơn hàng trước khi giao hàng              │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   Sign-off:                                                │
│   □ Khách hàng xác nhận                                    │
│   □ Ngày: ___/___/______                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Tóm tắt so sánh

```
┌─────────────────────────────────────────────────────────────┐
│                SO SÁNH CÁC CẤP ĐỘ TEST                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────┬───────────────┬────────────────────────┐   │
│   │  Cấp    │    Ai làm?    │      Mục tiêu          │   │
│   ├──────────┼───────────────┼────────────────────────┤   │
│   │ Unit     │  Developer    │ Code đúng?              │   │
│   │          │              │ Logic đúng?             │   │
│   ├──────────┼───────────────┼────────────────────────┤   │
│   │Integrat. │Dev/Tester   │ Modules kết nối?        │   │
│   │          │              │ Dữ liệu truyền đúng?    │   │
│   ├──────────┼───────────────┼────────────────────────┤   │
│   │ System   │  Tester      │ Hệ thống hoạt động?    │   │
│   │          │              │ Đáp ứng yêu cầu?        │   │
│   ├──────────┼───────────────┼────────────────────────┤   │
│   │Accept.   │  Khách hàng │ Đáp ứng nhu cầu KH?    │   │
│   │          │              │ Sẵn sàng bàn giao?     │   │
│   └──────────┴───────────────┴────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

**📝 Ghi nhớ:**
1. **Unit Test**: Test từng hàm → Developer làm
2. **Integration Test**: Test kết nối modules → Dev + Tester
3. **System Test**: Test toàn bộ hệ thống → Tester
4. **Acceptance Test**: Test xác nhận yêu cầu → Khách hàng

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
