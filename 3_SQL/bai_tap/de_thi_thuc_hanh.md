# ĐỀ THI THỰC HÀNH SQL

## Cấu trúc đề thi
- **Thời gian:** 90 phút
- **Số câu:** 5 bài tổng hợp
- **Mỗi bài:** 3-5 câu truy vấn

---

## Database mẫu

```sql
-- ==================== TẠO BẢNG ====================

-- Bảng Categories (Danh mục sản phẩm)
CREATE TABLE Categories (
    CategoryID INT PRIMARY KEY,
    CategoryName VARCHAR(50)
);

-- Bảng Products (Sản phẩm)
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    Price DECIMAL(10,2),
    Stock INT,
    CategoryID INT,
    FOREIGN KEY (CategoryID) REFERENCES Categories(CategoryID)
);

-- Bảng Customers (Khách hàng)
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    CustomerName VARCHAR(100),
    Email VARCHAR(100),
    Phone VARCHAR(20),
    City VARCHAR(50)
);

-- Bảng Orders (Đơn hàng)
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    Status VARCHAR(20),
    TotalAmount DECIMAL(12,2),
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

-- Bảng OrderDetails (Chi tiết đơn hàng)
CREATE TABLE OrderDetails (
    OrderDetailID INT PRIMARY KEY,
    OrderID INT,
    ProductID INT,
    Quantity INT,
    UnitPrice DECIMAL(10,2),
    FOREIGN KEY (OrderID) REFERENCES Orders(OrderID),
    FOREIGN KEY (ProductID) REFERENCES Products(ProductID)
);

-- ==================== DỮ LIỆU MẪU ====================

-- Categories
INSERT INTO Categories VALUES (1, 'Electronics');
INSERT INTO Categories VALUES (2, 'Clothing');
INSERT INTO Categories VALUES (3, 'Books');
INSERT INTO Categories VALUES (4, 'Home & Garden');

-- Products
INSERT INTO Products VALUES (1, 'Laptop', 1500.00, 50, 1);
INSERT INTO Products VALUES (2, 'Smartphone', 800.00, 100, 1);
INSERT INTO Products VALUES (3, 'Headphones', 150.00, 200, 1);
INSERT INTO Products VALUES (4, 'T-Shirt', 30.00, 500, 2);
INSERT INTO Products VALUES (5, 'Jeans', 60.00, 300, 2);
INSERT INTO Products VALUES (6, 'Jacket', 120.00, 150, 2);
INSERT INTO Products VALUES (7, 'Java Book', 45.00, 100, 3);
INSERT INTO Products VALUES (8, 'Python Book', 50.00, 80, 3);
INSERT INTO Products VALUES (9, 'Desk Lamp', 35.00, 120, 4);
INSERT INTO Products VALUES (10, 'Plant Pot', 15.00, 300, 4);

-- Customers
INSERT INTO Customers VALUES (1, 'Nguyen Van A', 'na@email.com', '0901234567', 'Hanoi');
INSERT INTO Customers VALUES (2, 'Tran Van B', 'tb@email.com', '0902345678', 'HCMC');
INSERT INTO Customers VALUES (3, 'Le Thi C', 'lc@email.com', '0903456789', 'Danang');
INSERT INTO Customers VALUES (4, 'Pham Van D', 'pd@email.com', '0904567890', 'Hanoi');
INSERT INTO Customers VALUES (5, 'Hoang Thi E', 'he@email.com', '0905678901', 'HCMC');
INSERT INTO Customers VALUES (6, 'Vu Van F', 'vf@email.com', '0906789012', 'Danang');

-- Orders
INSERT INTO Orders VALUES (1, 1, '2024-01-15', 'Completed', 1680.00);
INSERT INTO Orders VALUES (2, 1, '2024-01-20', 'Completed', 800.00);
INSERT INTO Orders VALUES (3, 2, '2024-01-18', 'Completed', 135.00);
INSERT INTO Orders VALUES (4, 3, '2024-02-01', 'Completed', 45.00);
INSERT INTO Orders VALUES (5, 3, '2024-02-05', 'Shipped', 600.00);
INSERT INTO Orders VALUES (6, 4, '2024-02-10', 'Processing', 150.00);
INSERT INTO Orders VALUES (7, 5, '2024-02-15', 'Completed', 90.00);
INSERT INTO Orders VALUES (8, 1, '2024-02-20', 'Cancelled', 300.00);
INSERT INTO Orders VALUES (9, 2, '2024-03-01', 'Completed', 4500.00);
INSERT INTO Orders VALUES (10, 6, '2024-03-05', 'Shipped', 75.00);

-- OrderDetails
INSERT INTO OrderDetails VALUES (1, 1, 1, 1, 1500.00);  -- Laptop
INSERT INTO OrderDetails VALUES (2, 1, 3, 2, 150.00);   -- 2x Headphones
INSERT INTO OrderDetails VALUES (3, 2, 2, 1, 800.00);   -- Smartphone
INSERT INTO OrderDetails VALUES (4, 3, 4, 3, 30.00);    -- 3x T-Shirt
INSERT INTO OrderDetails VALUES (5, 3, 5, 1, 60.00);    -- 1x Jeans
INSERT INTO OrderDetails VALUES (6, 4, 7, 1, 45.00);   -- Java Book
INSERT INTO OrderDetails VALUES (7, 5, 4, 10, 30.00);    -- 10x T-Shirt
INSERT INTO OrderDetails VALUES (8, 5, 5, 5, 60.00);    -- 5x Jeans
INSERT INTO OrderDetails VALUES (9, 6, 9, 4, 35.00);    -- 4x Desk Lamp
INSERT INTO OrderDetails VALUES (10, 7, 6, 1, 120.00);  -- Jacket
INSERT INTO OrderDetails VALUES (11, 7, 10, 2, 15.00);  -- 2x Plant Pot
INSERT INTO OrderDetails VALUES (12, 8, 4, 10, 30.00);  -- 10x T-Shirt (Cancelled)
INSERT INTO OrderDetails VALUES (13, 9, 1, 3, 1500.00); -- 3x Laptop
INSERT INTO OrderDetails VALUES (14, 10, 8, 1, 50.00); -- Python Book
INSERT INTO OrderDetails VALUES (15, 10, 9, 1, 35.00);  -- Desk Lamp
```

---

## BÀI 1: PHÂN TÍCH ĐƠN HÀNG

### Câu 1.1: Thống kê đơn hàng theo trạng thái

**Yêu cầu:** Đếm số đơn hàng và tính tổng tiền theo từng trạng thái.

**Đáp án:**
```sql
SELECT 
    Status AS 'Trạng thái',
    COUNT(*) AS 'Số đơn',
    SUM(TotalAmount) AS 'Tổng tiền',
    AVG(TotalAmount) AS 'TB tiền'
FROM Orders
GROUP BY Status
ORDER BY COUNT(*) DESC;
```

**Kết quả:**
```
Trạng thái  Số đơn  Tổng tiền    TB tiền
----------  ------  ----------  ----------
Completed   6       5760.00    960.00
Shipped     2       675.00     337.50
Processing  1       150.00     150.00
Cancelled   1       300.00     300.00
```

---

### Câu 1.2: Đơn hàng có giá trị cao nhất

**Yêu cầu:** Tìm 3 đơn hàng có giá trị cao nhất, kèm tên khách hàng.

**Đáp án:**
```sql
SELECT 
    o.OrderID,
    c.CustomerName,
    o.OrderDate,
    o.TotalAmount
FROM Orders o
INNER JOIN Customers c ON o.CustomerID = c.CustomerID
ORDER BY o.TotalAmount DESC
LIMIT 3;
```

---

### Câu 1.3: Tỷ lệ đơn hàng bị hủy

**Yêu cầu:** Tính tỷ lệ đơn hàng bị hủy so với tổng số đơn.

**Đáp án:**
```sql
SELECT 
    CONCAT(ROUND(
        COUNT(CASE WHEN Status = 'Cancelled' THEN 1 END) * 100.0 / COUNT(*), 
        2
    ), '%') AS 'Tỷ lệ hủy đơn'
FROM Orders;
```

---

## BÀI 2: PHÂN TÍCH SẢN PHẨM

### Câu 2.1: Sản phẩm bán chạy nhất

**Yêu cầu:** Liệt kê top 5 sản phẩm bán được nhiều nhất (tính theo tổng số lượng).

**Đáp án:**
```sql
SELECT 
    p.ProductID,
    p.ProductName,
    p.Price,
    SUM(od.Quantity) AS TongSoLuong,
    SUM(od.Quantity * od.UnitPrice) AS DoanhThu
FROM Products p
INNER JOIN OrderDetails od ON p.ProductID = od.ProductID
GROUP BY p.ProductID, p.ProductName, p.Price
ORDER BY SUM(od.Quantity) DESC
LIMIT 5;
```

---

### Câu 2.2: Sản phẩm chưa bán được

**Yêu cầu:** Tìm các sản phẩm chưa có đơn đặt hàng nào.

**Đáp án:**
```sql
SELECT 
    p.ProductID,
    p.ProductName,
    p.Price,
    p.Stock
FROM Products p
WHERE p.ProductID NOT IN (
    SELECT DISTINCT ProductID FROM OrderDetails
);
```

---

### Câu 2.3: Sản phẩm cần nhập thêm

**Yêu cầu:** Liệt kê sản phẩm có số lượng tồn < 50 và có ít nhất 1 đơn hàng.

**Đáp án:**
```sql
SELECT 
    p.ProductID,
    p.ProductName,
    p.Stock,
    COALESCE(SUM(od.Quantity), 0) AS DaBan
FROM Products p
LEFT JOIN OrderDetails od ON p.ProductID = od.ProductID
WHERE p.Stock < 50
GROUP BY p.ProductID, p.ProductName, p.Stock
HAVING SUM(od.Quantity) > 0;
```

---

### Câu 2.4: Doanh thu theo danh mục

**Yêu cầu:** Tính doanh thu và số sản phẩm bán ra theo từng danh mục.

**Đáp án:**
```sql
SELECT 
    c.CategoryName,
    COUNT(od.OrderDetailID) AS SoDonHang,
    SUM(od.Quantity) AS TongSoLuong,
    SUM(od.Quantity * od.UnitPrice) AS DoanhThu
FROM Categories c
INNER JOIN Products p ON c.CategoryID = p.CategoryID
INNER JOIN OrderDetails od ON p.ProductID = od.ProductID
GROUP BY c.CategoryID, c.CategoryName
ORDER BY DoanhThu DESC;
```

---

## BÀI 3: PHÂN TÍCH KHÁCH HÀNG

### Câu 3.1: Khách hàng mua nhiều nhất

**Yêu cầu:** Tìm top 5 khách hàng có tổng giá trị đơn hàng cao nhất (chỉ tính đơn Completed).

**Đáp án:**
```sql
SELECT 
    c.CustomerID,
    c.CustomerName,
    c.City,
    COUNT(o.OrderID) AS SoDon,
    SUM(o.TotalAmount) AS TongChiTieu
FROM Customers c
INNER JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.Status = 'Completed'
GROUP BY c.CustomerID, c.CustomerName, c.City
ORDER BY SUM(o.TotalAmount) DESC
LIMIT 5;
```

---

### Câu 3.2: Khách hàng theo thành phố

**Yêu cầu:** Thống kê số khách hàng và tổng chi tiêu theo từng thành phố.

**Đáp án:**
```sql
SELECT 
    c.City AS 'Thành phố',
    COUNT(DISTINCT c.CustomerID) AS SoKhachHang,
    SUM(o.TotalAmount) AS TongChiTieu,
    AVG(o.TotalAmount) AS TBTieuChi
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID AND o.Status = 'Completed'
GROUP BY c.City
ORDER BY SUM(o.TotalAmount) DESC;
```

---

### Câu 3.3: Khách hàng chưa mua

**Yêu cầu:** Tìm khách hàng chưa có đơn hàng nào.

**Đáp án:**
```sql
SELECT 
    c.CustomerID,
    c.CustomerName,
    c.Email,
    c.City
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.OrderID IS NULL;
```

---

### Câu 3.4: RFM Analysis đơn giản

**Yêu cầu:** Phân tích khách hàng theo:
- **R**ecency: Ngày mua gần nhất
- **F**requency: Số lần mua
- **M**onetary: Tổng chi tiêu

**Đáp án:**
```sql
SELECT 
    c.CustomerID,
    c.CustomerName,
    MAX(o.OrderDate) AS LanMuaGanNhat,
    COUNT(o.OrderID) AS SoLanMua,
    SUM(o.TotalAmount) AS TongChiTieu
FROM Customers c
INNER JOIN Orders o ON c.CustomerID = o.CustomerID
WHERE o.Status = 'Completed'
GROUP BY c.CustomerID, c.CustomerName
ORDER BY TongChiTieu DESC;
```

---

## BÀI 4: BÁO CÁO THỜI GIAN

### Câu 4.1: Doanh thu theo tháng

**Yêu cầu:** Thống kê doanh thu theo từng tháng trong năm 2024.

**Đáp án:**
```sql
SELECT 
    MONTH(OrderDate) AS Thang,
    YEAR(OrderDate) AS Nam,
    COUNT(*) AS SoDon,
    SUM(TotalAmount) AS DoanhThu
FROM Orders
WHERE YEAR(OrderDate) = 2024 AND Status = 'Completed'
GROUP BY MONTH(OrderDate), YEAR(OrderDate)
ORDER BY Thang;
```

---

### Câu 4.2: So sánh tháng

**Yêu cầu:** So sánh doanh thu tháng 2 với tháng 1 năm 2024.

**Đáp án:**
```sql
SELECT 
    MONTH(OrderDate) AS Thang,
    SUM(TotalAmount) AS DoanhThu
FROM Orders
WHERE YEAR(OrderDate) = 2024 
    AND MONTH(OrderDate) IN (1, 2)
    AND Status = 'Completed'
GROUP BY MONTH(OrderDate)
ORDER BY Thang;
```

---

### Câu 4.3: Ngày bán nhiều nhất

**Yêu cầu:** Tìm ngày có doanh thu cao nhất.

**Đáp án:**
```sql
SELECT 
    OrderDate AS 'Ngày',
    COUNT(*) AS SoDon,
    SUM(TotalAmount) AS DoanhThu
FROM Orders
WHERE Status = 'Completed'
GROUP BY OrderDate
ORDER BY DoanhThu DESC
LIMIT 1;
```

---

## BÀI 5: TRUY VẤN NÂNG CAO

### Câu 5.1: Sản phẩm bán chạy nhất mỗi danh mục

**Yêu cầu:** Tìm sản phẩm bán chạy nhất trong mỗi danh mục.

**Đáp án:**
```sql
SELECT 
    c.CategoryName,
    p.ProductName,
    p.Price,
    SUM(od.Quantity) AS TongBan
FROM Categories c
INNER JOIN Products p ON c.CategoryID = p.CategoryID
INNER JOIN OrderDetails od ON p.ProductID = od.ProductID
GROUP BY c.CategoryID, c.CategoryName, p.ProductID, p.ProductName, p.Price
HAVING SUM(od.Quantity) = (
    SELECT MAX(TongBan)
    FROM (
        SELECT SUM(od2.Quantity) AS TongBan
        FROM OrderDetails od2
        INNER JOIN Products p2 ON od2.ProductID = p2.ProductID
        WHERE p2.CategoryID = p.CategoryID
        GROUP BY p2.ProductID
    ) AS SubQuery
)
ORDER BY c.CategoryName;
```

---

### Câu 5.2: Tỷ lệ mua lại

**Yêu cầu:** Tính tỷ lệ khách hàng có nhiều hơn 1 đơn hàng (khách mua lại).

**Đáp án:**
```sql
SELECT 
    CONCAT(ROUND(
        COUNT(DISTINCT CustomerID) * 100.0 / (SELECT COUNT(*) FROM Customers),
        2
    ), '%') AS TyLeMuaLai
FROM (
    SELECT CustomerID, COUNT(*) AS SoDon
    FROM Orders
    GROUP BY CustomerID
    HAVING COUNT(*) > 1
) AS ReturningCustomers;
```

---

### Câu 5.3: Giỏ hàng phổ biến

**Yêu cầu:** Tìm các cặp sản phẩm thường được mua cùng nhau trong 1 đơn hàng.

**Đáp án:**
```sql
SELECT 
    od1.ProductID AS SanPham1,
    od2.ProductID AS SanPham2,
    COUNT(*) AS SoLanMuaCung
FROM OrderDetails od1
INNER JOIN OrderDetails od2 
    ON od1.OrderID = od2.OrderID 
    AND od1.ProductID < od2.ProductID
GROUP BY od1.ProductID, od2.ProductID
ORDER BY SoLanMuaCung DESC
LIMIT 5;
```

---

### Câu 5.4: Lợi nhuận ước tính

**Yêu cầu:** Tính lợi nhuận ước tính (giả sử chi phí = 60% giá bán).

**Đáp án:**
```sql
SELECT 
    p.ProductName AS 'Sản phẩm',
    p.Price AS 'Giá bán',
    SUM(od.Quantity) AS 'Số lượng bán',
    SUM(od.Quantity * od.UnitPrice) AS 'Doanh thu',
    SUM(od.Quantity * od.UnitPrice) * 0.4 AS 'Lợi nhuận ước tính'
FROM Products p
INNER JOIN OrderDetails od ON p.ProductID = od.ProductID
GROUP BY p.ProductID, p.ProductName, p.Price
ORDER BY `Lợi nhuận ước tính` DESC;
```

---

### Câu 5.5: Dashboard tổng hợp

**Yêu cầu:** Tạo báo cáo tổng hợp với các chỉ số chính.

**Đáp án:**
```sql
SELECT 
    (SELECT COUNT(*) FROM Orders WHERE Status = 'Completed') AS TongDonThanhCong,
    (SELECT COUNT(*) FROM Customers) AS TongKhachHang,
    (SELECT SUM(TotalAmount) FROM Orders WHERE Status = 'Completed') AS TongDoanhThu,
    (SELECT AVG(TotalAmount) FROM Orders WHERE Status = 'Completed') AS DonHangTBA,
    (SELECT COUNT(DISTINCT ProductID) FROM OrderDetails) AS SanPhamDaBan;
```

---

## TÓM TẮT ĐỀ THI

### Các kỹ thuật cần nắm vững

| Bài | Kỹ thuật |
|-----|----------|
| 1 | GROUP BY, HAVING, ORDER BY, LIMIT |
| 2 | JOIN nhiều bảng, NOT IN, COALESCE |
| 3 | INNER JOIN, LEFT JOIN, GROUP BY |
| 4 | MONTH(), YEAR(), DATE functions |
| 5 | Subquery, HAVING với subquery, self-join |

### Checklist ôn tập

```
□ SELECT với AS đổi tên
□ WHERE với các toán tử
□ ORDER BY ASC/DESC
□ GROUP BY + HAVING
□ INNER JOIN / LEFT JOIN / RIGHT JOIN
□ COUNT, SUM, AVG, MAX, MIN
□ MONTH(), YEAR() functions
□ Subquery trong FROM, WHERE, HAVING
□ LIMIT / TOP cho phân trang
□ CASE WHEN cho tính toán có điều kiện
□ COALESCE cho giá trị NULL
```
