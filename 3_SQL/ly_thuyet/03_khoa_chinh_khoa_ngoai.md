# KHÓA CHÍNH VÀ KHÓA NGOẠI

## Mục lục
1. [Khóa chính (Primary Key)](#1-khóa-chính-primary-key)
2. [Khóa ngoại (Foreign Key)](#2-khóa-ngoại-foreign-key)
3. [Ràng buộc tham chiếu](#3-ràng-buộc-tham-chiếu)
4. [Ví dụ thực tế với nhiều bảng](#4-ví-dụ-thực-tế-với-nhiều-bảng)

---

## Database mẫu

```sql
-- Bảng Customers
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    CustomerName VARCHAR(100),
    Email VARCHAR(100),
    Phone VARCHAR(20)
);

-- Bảng Products
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    Price DECIMAL(10,2),
    CategoryID INT
);

-- Bảng Categories
CREATE TABLE Categories (
    CategoryID INT PRIMARY KEY,
    CategoryName VARCHAR(50)
);

-- Bảng Orders
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    TotalAmount DECIMAL(10,2)
);

-- Bảng OrderDetails
CREATE TABLE OrderDetails (
    OrderDetailID INT PRIMARY KEY,
    OrderID INT,
    ProductID INT,
    Quantity INT,
    Price DECIMAL(10,2)
);
```

---

## 1. Khóa chính (Primary Key)

### Định nghĩa

Khóa chính là **cột (hoặc tập cột) DUY NHẤT** xác định mỗi dòng trong bảng.

### Tính chất của Primary Key

```
✅ UNIQUE - Không có giá trị trùng lặp
✅ NOT NULL - Không chấp nhận giá trị NULL
✅ Mỗi bảng chỉ có MỘT Primary Key
✅ Primary Key có thể gồm NHIỀU cột (Composite Key)
```

### Cách tạo Primary Key

```sql
-- Cách 1: Định nghĩa trong CREATE TABLE
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50)
);

-- Cách 2: Định nghĩa sau tên cột (nhiều cột)
CREATE TABLE Enrollments (
    StudentID INT,
    CourseID INT,
    PRIMARY KEY (StudentID, CourseID)  -- Composite Key
);

-- Cách 3: ALTER TABLE
ALTER TABLE Students ADD PRIMARY KEY (StudentID);

-- Xem Primary Key
DESCRIBE Students;
-- Hoặc
SHOW KEYS FROM Students WHERE Key_name = 'PRIMARY';
```

### Ví dụ

```sql
-- Bảng Products với Primary Key
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    Price DECIMAL(10,2)
);

-- Insert dữ liệu
INSERT INTO Products VALUES (1, 'Laptop', 1500.00);  -- ✅ OK
INSERT INTO Products VALUES (2, 'Phone', 800.00);    -- ✅ OK
INSERT INTO Products VALUES (1, 'Tablet', 500.00);   -- ❌ LỖI! Trùng Primary Key
INSERT INTO Products VALUES (NULL, 'Watch', 200.00); -- ❌ LỖI! NULL không được phép
```

### Lỗi thường gặp

```
-- Lỗi: Trùng Primary Key
ERROR: Duplicate entry '1' for key 'PRIMARY'

-- Lỗi: NULL trong Primary Key  
ERROR: Column 'ProductID' cannot be null
```

---

## 2. Khóa ngoại (Foreign Key)

### Định nghĩa

Khóa ngoại là **cột tham chiếu** đến Primary Key của bảng khác, tạo mối quan hệ giữa hai bảng.

### Tính chất của Foreign Key

```
✅ Tham chiếu đến Primary Key của bảng khác
✅ Có thể trùng giá trị (nhiều Orders cùng CustomerID)
✅ Có thể là NULL (khách hàng chưa có đơn hàng)
✅ Đảm bảo RÀNG BUỘC THAM CHIẾU (referential integrity)
```

### Cách tạo Foreign Key

```sql
-- Cách 1: Trong CREATE TABLE
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

-- Cách 2: ALTER TABLE
ALTER TABLE Orders
ADD CONSTRAINT fk_customer
FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID);

-- Cách 3: Đặt tên cho constraint
ALTER TABLE Orders
ADD CONSTRAINT FK_Orders_Customers
FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID);
```

### Ví dụ với nhiều bảng

```sql
-- Bảng Categories (Parent table - có Primary Key)
CREATE TABLE Categories (
    CategoryID INT PRIMARY KEY,
    CategoryName VARCHAR(50)
);

-- Bảng Products (Child table - có Foreign Key)
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    Price DECIMAL(10,2),
    CategoryID INT,
    FOREIGN KEY (CategoryID) REFERENCES Categories(CategoryID)
);

-- Insert dữ liệu
INSERT INTO Categories VALUES (1, 'Electronics');
INSERT INTO Categories VALUES (2, 'Clothing');

INSERT INTO Products VALUES (1, 'Laptop', 1500.00, 1);  -- ✅ Electronics
INSERT INTO Products VALUES (2, 'Phone', 800.00, 1);    -- ✅ Electronics
INSERT INTO Products VALUES (3, 'Shirt', 50.00, 2);      -- ✅ Clothing
INSERT INTO Products VALUES (4, 'Bike', 500.00, 99);     -- ❌ LỖI! CategoryID 99 không tồn tại
```

### Sơ đồ quan hệ

```
┌──────────────────┐         ┌──────────────────┐
│    Customers     │         │      Orders      │
├──────────────────┤         ├──────────────────┤
│ PK CustomerID    │◄────────│ FK CustomerID    │
│    CustomerName  │         │ PK OrderID      │
│    Email         │         │    OrderDate    │
└──────────────────┘         └──────────────────┘
        │                              │
        │                              │
        │         ┌───────────────────┘
        │         │
        │    ┌────┴─────┐
        │    │OrderDetails│
        │    ├──────────┤
        │    │ PK DetailID│
        │    │ FK OrderID │
        └───►│ FK ProductID│
             │    Quantity │
             └────────────┘
                     ▲
                     │
             ┌───────┴───────┐
             │   Products   │
             ├───────────────┤
             │ PK ProductID  │
             │ FK CategoryID │
             │   Price      │
             └───────────────┘
                     ▲
                     │
             ┌───────┴───────┐
             │  Categories   │
             ├───────────────┤
             │PK CategoryID  │
             │CategoryName   │
             └───────────────┘
```

---

## 3. Ràng buộc tham chiếu

### ON DELETE và ON UPDATE

Khi Primary Key được thay đổi hoặc xóa, Foreign Key cần được cập nhật tương ứng.

```sql
-- Cú pháp đầy đủ
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    FOREIGN KEY (CustomerID) 
        REFERENCES Customers(CustomerID)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

### Các tùy chọn

#### NO ACTION / RESTRICT - Ngăn chặn thay đổi

```sql
-- RESTRICT: Ngăn xóa/ cập nhật Parent row
CREATE TABLE Orders (
    ...
    FOREIGN KEY (CustomerID) 
        REFERENCES Customers(CustomerID)
        ON DELETE RESTRICT    -- Không cho xóa Customer nếu có Orders
        ON UPDATE RESTRICT   -- Không cho cập nhật CustomerID nếu có Orders
);

-- Thử xóa Customer có Orders
DELETE FROM Customers WHERE CustomerID = 1;
-- ❌ LỖI! Cannot delete or update a parent row
```

#### CASCADE - Xóa/ cập nhật theo

```sql
-- CASCADE: Xóa/ cập nhật Parent → tự động xóa/ cập nhật Child
CREATE TABLE Orders (
    ...
    FOREIGN KEY (CustomerID) 
        REFERENCES Customers(CustomerID)
        ON DELETE CASCADE     -- Xóa Customer → xóa luôn Orders của họ
        ON UPDATE CASCADE    -- Đổi CustomerID → cập nhật Orders
);

-- Xóa Customer
DELETE FROM Customers WHERE CustomerID = 1;
-- ✅ Xóa thành công! Tất cả Orders của Customer 1 cũng bị xóa
```

**Ví dụ minh họa:**
```
Customers:
│ CustomerID │ Name  │
│ 1          │ An    │ ← XÓA DÒNG NÀY
│ 2          │ Binh  │

Orders:
│ OrderID │ CustomerID │
│ 101     │ 1          │ ← Bị XÓA theo (ON DELETE CASCADE)
│ 102     │ 1          │ ← Bị XÓA theo (ON DELETE CASCADE)
│ 103     │ 2          │ ← Không bị ảnh hưởng
```

#### SET NULL - Đặt thành NULL

```sql
-- SET NULL: Xóa/ cập nhật Parent → đặt Child thành NULL
CREATE TABLE Orders (
    ...
    FOREIGN KEY (CustomerID) 
        REFERENCES Customers(CustomerID)
        ON DELETE SET NULL   -- Xóa Customer → Orders.CustomerID = NULL
        ON UPDATE SET NULL
);

-- Xóa Customer
DELETE FROM Customers WHERE CustomerID = 1;
-- Kết quả:
-- Orders.CustomerID = NULL cho các đơn đã xóa
```

#### SET DEFAULT - Đặt thành giá trị mặc định

```sql
-- SET DEFAULT: Xóa/ cập nhật → đặt Child thành giá trị DEFAULT
CREATE TABLE Orders (
    CustomerID INT DEFAULT 1,
    ...
    FOREIGN KEY (CustomerID) 
        REFERENCES Customers(CustomerID)
        ON DELETE SET DEFAULT
);
```

### Bảng tổng hợp

| Hành động | RESTRICT/NO ACTION | CASCADE | SET NULL | SET DEFAULT |
|-----------|-------------------|---------|----------|-------------|
| Xóa Parent | ❌ Báo lỗi | ✅ Xóa Child | ✅ Set NULL | ✅ Set DEFAULT |
| Update Parent | ❌ Báo lỗi | ✅ Update Child | ✅ Set NULL | ✅ Set DEFAULT |

---

## 4. Ví dụ thực tế với nhiều bảng

### Tạo database với đầy đủ ràng buộc

```sql
-- ==================== TẠO BẢNG ====================

-- 1. Bảng Categories
CREATE TABLE Categories (
    CategoryID INT PRIMARY KEY,
    CategoryName VARCHAR(50) NOT NULL
);

-- 2. Bảng Products (tham chiếu Categories)
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100) NOT NULL,
    Price DECIMAL(10,2) CHECK (Price >= 0),
    CategoryID INT,
    FOREIGN KEY (CategoryID) REFERENCES Categories(CategoryID)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);

-- 3. Bảng Customers
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    CustomerName VARCHAR(100) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Phone VARCHAR(20)
);

-- 4. Bảng Orders (tham chiếu Customers)
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT NOT NULL,
    OrderDate DATE DEFAULT CURRENT_DATE,
    TotalAmount DECIMAL(10,2) DEFAULT 0,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);

-- 5. Bảng OrderDetails (tham chiếu Orders và Products)
CREATE TABLE OrderDetails (
    OrderDetailID INT PRIMARY KEY,
    OrderID INT NOT NULL,
    ProductID INT NOT NULL,
    Quantity INT CHECK (Quantity > 0),
    Price DECIMAL(10,2),
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID)
        ON DELETE CASCADE,
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
        ON DELETE RESTRICT
);

-- ==================== INSERT DỮ LIỆU ====================

-- Insert Categories
INSERT INTO Categories VALUES (1, 'Electronics');
INSERT INTO Categories VALUES (2, 'Clothing');
INSERT INTO Categories VALUES (3, 'Books');

-- Insert Products
INSERT INTO Products VALUES (1, 'Laptop', 1500.00, 1);
INSERT INTO Products VALUES (2, 'Phone', 800.00, 1);
INSERT INTO Products VALUES (3, 'Shirt', 50.00, 2);
INSERT INTO Products VALUES (4, 'Pants', 70.00, 2);
INSERT INTO Products VALUES (5, 'Java Book', 40.00, 3);

-- Insert Customers
INSERT INTO Customers VALUES (1, 'Nguyen An', 'an@email.com', '0901234567');
INSERT INTO Customers VALUES (2, 'Tran Binh', 'binh@email.com', '0902345678');
INSERT INTO Customers VALUES (3, 'Le Chi', 'chi@email.com', '0903456789');

-- Insert Orders
INSERT INTO Orders VALUES (1, 1, '2024-01-15', 2300.00);
INSERT INTO Orders VALUES (2, 1, '2024-01-20', 1500.00);
INSERT INTO Orders VALUES (3, 2, '2024-01-18', 120.00);
INSERT INTO Orders VALUES (4, 3, '2024-01-22', 40.00);

-- Insert OrderDetails
INSERT INTO OrderDetails VALUES (1, 1, 1, 1, 1500.00);  -- Order 1: Laptop
INSERT INTO OrderDetails VALUES (2, 1, 3, 10, 500.00);   -- Order 1: 10 Shirts
INSERT INTO OrderDetails VALUES (3, 1, 2, 1, 800.00);   -- Order 2: Phone
INSERT INTO OrderDetails VALUES (4, 2, 3, 2, 100.00);   -- Order 2: 2 Shirts
INSERT INTO OrderDetails VALUES (5, 2, 4, 1, 70.00);    -- Order 2: 1 Pants
INSERT INTO OrderDetails VALUES (6, 3, 3, 1, 50.00);    -- Order 3: 1 Shirt
INSERT INTO OrderDetails VALUES (7, 3, 4, 1, 70.00);    -- Order 3: 1 Pants
INSERT INTO OrderDetails VALUES (8, 4, 5, 1, 40.00);    -- Order 4: 1 Book
```

### Các truy vấn JOIN

```sql
-- 1. Lấy thông tin đơn hàng kèm tên khách hàng
SELECT o.OrderID, c.CustomerName, o.OrderDate, o.TotalAmount
FROM Orders o
INNER JOIN Customers c ON o.CustomerID = c.CustomerID;

-- 2. Lấy chi tiết đơn hàng với tên sản phẩm
SELECT od.OrderID, p.ProductName, od.Quantity, od.Price
FROM OrderDetails od
INNER JOIN Products p ON od.ProductID = p.ProductID;

-- 3. Đơn hàng của khách hàng kèm sản phẩm đã mua
SELECT o.OrderID, c.CustomerName, p.ProductName, od.Quantity
FROM Orders o
INNER JOIN Customers c ON o.CustomerID = c.CustomerID
INNER JOIN OrderDetails od ON o.OrderID = od.OrderID
INNER JOIN Products p ON od.ProductID = p.ProductID
ORDER BY o.OrderID;

-- 4. Khách hàng chưa có đơn hàng nào (LEFT JOIN)
SELECT c.CustomerID, c.CustomerName
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.OrderID IS NULL;

-- 5. Sản phẩm chưa được bán (RIGHT JOIN với OrderDetails)
SELECT p.ProductID, p.ProductName
FROM OrderDetails od
RIGHT JOIN Products p ON od.ProductID = p.ProductID
WHERE od.OrderDetailID IS NULL;
```

---

## Tóm tắt

### Primary Key
```
✅ UNIQUE + NOT NULL
✅ Mỗi bảng có 1 PK
✅ Có thể là Composite Key
✅ Dùng để tham chiếu từ FK
```

### Foreign Key
```
✅ Tham chiếu đến PK của bảng khác
✅ Tạo quan hệ giữa các bảng
✅ Có thể NULL
✅ Có thể trùng lặp
```

### ON DELETE / ON UPDATE
```
RESTRICT  - Ngăn chặn (không xóa được)
CASCADE   - Xóa theo (tự động xóa child)
SET NULL  - Đặt NULL
SET DEFAULT - Đặt giá trị mặc định
```

### Checklist Foreign Key
```
□ Xác định Parent table (có PK)
□ Xác định Child table (có FK)
□ FK phải cùng kiểu dữ liệu với PK
□ FK có thể NULL (optional relationship)
□ Chọn ON DELETE/UPDATE phù hợp:
   - CASCADE: Khi xóa Parent, xóa hết Child
   - RESTRICT: Khi muốn giữ nguyên, không cho xóa
   - SET NULL: Khi Child có thể tồn tại độc lập
```
