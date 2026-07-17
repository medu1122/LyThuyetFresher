# CÂU LỆNH SQL CƠ BẢN

## Mục lục
1. [SELECT và SELECT DISTINCT](#1-select-và-select-distinct)
2. [WHERE với các toán tử](#2-where-với-các-toán-tử)
3. [ORDER BY](#3-order-by)
4. [GROUP BY và HAVING](#4-group-by-và-having)
5. [Các hàm tổng hợp](#5-các-hàm-tổng-hợp)
6. [LIMIT/TOP](#6-limittop)

---

## Database mẫu

Trong suốt bài học, ta sử dụng database mẫu:

```sql
-- Bảng Employees (Nhân viên)
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Age INT,
    Salary DECIMAL(10,2),
    DepartmentID INT,
    HireDate DATE
);

INSERT INTO Employees VALUES
(1, 'Nguyen', 'An', 30, 5000, 1, '2020-01-15'),
(2, 'Tran', 'Binh', 25, 4500, 2, '2021-03-20'),
(3, 'Le', 'Chi', 35, 7000, 1, '2019-06-10'),
(4, 'Pham', 'Dung', 28, 5500, 3, '2022-02-01'),
(5, 'Hoang', 'Anh', 32, 6000, 2, '2020-08-15'),
(6, 'Vu', 'Bich', 27, 4800, 1, '2021-11-01'),
(7, 'Dinh', 'Cuong', 40, 8000, 3, '2018-05-20'),
(8, 'Ly', 'Dieu', 29, 5200, 2, '2021-07-10');

-- Bảng Departments (Phòng ban)
CREATE TABLE Departments (
    DepartmentID INT PRIMARY KEY,
    DepartmentName VARCHAR(50),
    ManagerID INT
);

INSERT INTO Departments VALUES
(1, 'IT', 3),
(2, 'HR', 5),
(3, 'Sales', 7);
```

---

## 1. SELECT và SELECT DISTINCT

### Cú pháp cơ bản

```sql
-- Lấy tất cả cột
SELECT * FROM Employees;

-- Lấy cột cụ thể
SELECT FirstName, LastName, Salary FROM Employees;

-- Đổi tên cột khi hiển thị (AS)
SELECT FirstName AS 'Họ', LastName AS 'Tên', Salary AS 'Lương' FROM Employees;
```

**Kết quả:**
```
Họ        Tên     Lương
--------- ------ ---------
Nguyen    An      5000.00
Tran      Binh    4500.00
Le        Chi     7000.00
...
```

### SELECT DISTINCT

Loại bỏ các dòng trùng lặp.

```sql
-- Lấy tuổi không trùng lặp
SELECT DISTINCT Age FROM Employees;

-- Lấy các cặp tuổi và lương không trùng
SELECT DISTINCT Age, Salary FROM Employees;

-- Đếm số phòng ban không trùng
SELECT COUNT(DISTINCT DepartmentID) AS 'Số phòng ban' FROM Employees;
```

**So sánh:**
```
-- CÓ DISTINCT
┌─────┐
│  30 │  ← Chỉ một dòng
│  25 │
│  35 │  ← Chỉ một dòng
│  28 │
│  32 │
│  27 │
│  40 │
│  29 │
└─────┘

-- KHÔNG DISTINCT
┌─────┐
│  30 │  ← 2 lần (An và Anh đều 30 tuổi)
│  25 │
│  35 │
│  28 │
│  30 │  ← Trùng!
│  27 │
│  40 │
│  29 │
└─────┘
```

---

## 2. WHERE với các toán tử

### Các toán tử so sánh

```sql
-- So sánh bằng (=)
SELECT * FROM Employees WHERE DepartmentID = 1;

-- So sánh khác (<> hoặc !=)
SELECT * FROM Employees WHERE DepartmentID <> 1;  -- Không thuộc phòng 1

-- Lớn hơn (>)
SELECT * FROM Employees WHERE Salary > 5000;

-- Nhỏ hơn (<)
SELECT * FROM Employees WHERE Age < 30;

-- Lớn hơn hoặc bằng (>=)
SELECT * FROM Employees WHERE Age >= 30;

-- Nhỏ hơn hoặc bằng (<=)
SELECT * FROM Employees WHERE Salary <= 5000;
```

### BETWEEN - Trong khoảng

```sql
-- Lương từ 4500 đến 6000
SELECT * FROM Employees WHERE Salary BETWEEN 4500 AND 6000;

-- Tuổi từ 25 đến 35
SELECT * FROM Employees WHERE Age BETWEEN 25 AND 35;

-- Ngày trong khoảng
SELECT * FROM Employees WHERE HireDate BETWEEN '2020-01-01' AND '2021-12-31';
```

### IN - Trong danh sách

```sql
-- Nhân viên thuộc phòng 1 hoặc 2
SELECT * FROM Employees WHERE DepartmentID IN (1, 2);

-- Nhân viên tên An hoặc Binh
SELECT * FROM Employees WHERE FirstName IN ('An', 'Binh');

-- Tương đương với nhiều OR
-- WHERE DepartmentID = 1 OR DepartmentID = 2
```

### LIKE - Tìm kiếm theo mẫu

```sql
-- Bắt đầu bằng 'A'
SELECT * FROM Employees WHERE FirstName LIKE 'A%';

-- Kết thúc bằng 'n'
SELECT * FROM Employees WHERE FirstName LIKE '%n';

-- Chứa 'n'
SELECT * FROM Employees WHERE FirstName LIKE '%n%';

-- Ký tự thứ 2 là 'n'
SELECT * FROM Employees WHERE FirstName LIKE '_n%';

-- Bắt đầu bằng 'A' và có 3 ký tự
SELECT * FROM Employees WHERE FirstName LIKE 'A__';

-- KHÔNG bắt đầu bằng 'A'
SELECT * FROM Employees WHERE FirstName NOT LIKE 'A%';
```

**Ký tự đại diện trong LIKE:**
```
%    - Khớp với 0 hoặc nhiều ký tự
_    - Khớp với đúng 1 ký tự

'A%'   → An, Anh, Anh, ... (bắt đầu bằng A)
'%n'   → An, Binh, Cuong, ... (kết thúc bằng n)
'%n%'  → An, Binh, Dung, Cuong, ... (chứa n)
'_n%'  → An, Binh (ký tự thứ 2 là n)
```

### IS NULL / IS NOT NULL

```sql
-- Nhân viên chưa có quản lý (NULL)
SELECT * FROM Employees WHERE ManagerID IS NULL;

-- Nhân viên đã có quản lý
SELECT * FROM Employees WHERE ManagerID IS NOT NULL;
```

### Kết hợp điều kiện với AND, OR, NOT

```sql
-- AND: Cả hai điều kiện phải đúng
SELECT * FROM Employees 
WHERE Salary > 5000 AND Age < 30;

-- OR: Một trong hai điều kiện đúng
SELECT * FROM Employees 
WHERE DepartmentID = 1 OR DepartmentID = 2;

-- NOT: Phủ định điều kiện
SELECT * FROM Employees 
WHERE NOT DepartmentID = 1;

-- Kết hợp phức tạp
SELECT * FROM Employees 
WHERE (Salary > 5000 AND Age < 30) OR DepartmentID = 3;
```

---

## 3. ORDER BY

Sắp xếp kết quả theo một hoặc nhiều cột.

```sql
-- Sắp xếp tăng dần (mặc định - ASC)
SELECT * FROM Employees ORDER BY Salary;

-- Sắp xếp giảm dần (DESC)
SELECT * FROM Employees ORDER BY Salary DESC;

-- Sắp xếp theo nhiều cột
SELECT * FROM Employees ORDER BY DepartmentID, Salary DESC;

-- Sắp xếp theo vị trí cột
SELECT FirstName, LastName, Salary FROM Employees ORDER BY 3 DESC;  -- Theo cột thứ 3
```

**Ví dụ:**
```sql
-- Sắp xếp theo phòng ban (tăng), sau đó theo lương (giảm)
SELECT EmployeeID, FirstName, DepartmentID, Salary
FROM Employees
ORDER BY DepartmentID ASC, Salary DESC;
```

**Kết quả:**
```
EmployeeID  FirstName  DepartmentID  Salary
----------  ---------  ------------  ------
3          Chi        1             7000.00
1          Nguyen     1             5000.00
6          Vu         1             4800.00
5          Hoang      2             6000.00
2          Tran       2             4500.00
8          Ly         2             5200.00
7          Dinh       3             8000.00
4          Pham       3             5500.00
```

---

## 4. GROUP BY và HAVING

### GROUP BY - Nhóm dữ liệu

```sql
-- Đếm số nhân viên theo phòng ban
SELECT DepartmentID, COUNT(*) AS 'Số NV'
FROM Employees
GROUP BY DepartmentID;
```

**Kết quả:**
```
DepartmentID  Số NV
------------ ------
1            3
2            3
3            2
```

### HAVING - Lọc sau khi nhóm

```sql
-- Tìm các phòng ban có hơn 2 nhân viên
SELECT DepartmentID, COUNT(*) AS 'Số NV'
FROM Employees
GROUP BY DepartmentID
HAVING COUNT(*) > 2;
```

**Sự khác nhau giữa WHERE và HAVING:**

| WHERE | HAVING |
|-------|--------|
| Lọc **TRƯỚC KHI** nhóm | Lọc **SAU KHI** nhóm |
| Dùng cho cột thường | Dùng cho hàm tổng hợp |
| Loại bỏ dòng trước khi nhóm | Loại bỏ nhóm sau khi tính toán |

```sql
-- Ví dụ:
-- 1. Lọc nhân viên có lương > 4500 (WHERE)
-- 2. Nhóm theo phòng ban
-- 3. Chỉ hiển thị phòng có hơn 1 nhân viên (HAVING)

SELECT DepartmentID, COUNT(*) AS 'Số NV', AVG(Salary) AS 'Lương TB'
FROM Employees
WHERE Salary > 4500                    -- Lọc trước
GROUP BY DepartmentID
HAVING COUNT(*) > 1;                   -- Lọc sau nhóm
```

---

## 5. Các hàm tổng hợp

### COUNT - Đếm số dòng

```sql
-- Đếm tất cả dòng
SELECT COUNT(*) FROM Employees;

-- Đếm các dòng không NULL
SELECT COUNT(Salary) FROM Employees;

-- Đếm không trùng lặp
SELECT COUNT(DISTINCT DepartmentID) FROM Employees;
```

### SUM - Tính tổng

```sql
-- Tổng lương tất cả nhân viên
SELECT SUM(Salary) AS 'Tổng lương' FROM Employees;

-- Tổng lương theo phòng ban
SELECT DepartmentID, SUM(Salary) AS 'Tổng lương'
FROM Employees
GROUP BY DepartmentID;
```

### AVG - Tính trung bình

```sql
-- Lương trung bình
SELECT AVG(Salary) AS 'Lương TB' FROM Employees;

-- Lương trung bình theo phòng ban
SELECT DepartmentID, AVG(Salary) AS 'Lương TB'
FROM Employees
GROUP BY DepartmentID;
```

### MAX / MIN - Giá trị lớn nhất / nhỏ nhất

```sql
-- Lương cao nhất / thấp nhất
SELECT MAX(Salary) AS 'Lương cao nhất', MIN(Salary) AS 'Lương thấp nhất'
FROM Employees;

-- Nhân viên lương cao nhất
SELECT FirstName, LastName, Salary
FROM Employees
WHERE Salary = (SELECT MAX(Salary) FROM Employees);

-- Tuổi nhỏ nhất
SELECT MIN(Age) AS 'Tuổi nhỏ nhất' FROM Employees;
```

### Kết hợp nhiều hàm

```sql
SELECT 
    COUNT(*) AS 'Tổng NV',
    SUM(Salary) AS 'Tổng lương',
    AVG(Salary) AS 'Lương TB',
    MAX(Salary) AS 'Lương max',
    MIN(Salary) AS 'Lương min'
FROM Employees;
```

**Kết quả:**
```
Tổng NV  Tổng lương  Lương TB    Lương max  Lương min
-------  ----------  ----------  ----------  ----------
8        46000      5750.00     8000.00    4500.00
```

---

## 6. LIMIT/TOP

Giới hạn số dòng trả về.

### MySQL / PostgreSQL: LIMIT

```sql
-- Lấy 3 nhân viên đầu tiên
SELECT * FROM Employees LIMIT 3;

-- Lấy 3 nhân viên có lương cao nhất
SELECT * FROM Employees ORDER BY Salary DESC LIMIT 3;

-- Skip 2 dòng, lấy 3 dòng tiếp theo (phân trang)
SELECT * FROM Employees LIMIT 2 OFFSET 2;

-- Tương đương
SELECT * FROM Employees LIMIT 3 OFFSET 2;
```

### SQL Server: TOP

```sql
-- Lấy 3 nhân viên đầu tiên
SELECT TOP 3 * FROM Employees;

-- Lấy 3 nhân viên có lương cao nhất
SELECT TOP 3 * FROM Employees ORDER BY Salary DESC;

-- Phần trăm
SELECT TOP 25 PERCENT * FROM Employees;
```

### Oracle: ROWNUM / FETCH

```sql
-- Cách 1: ROWNUM
SELECT * FROM Employees WHERE ROWNUM <= 3;

-- Cách 2: FETCH (Oracle 12c+)
SELECT * FROM Employees ORDER BY Salary DESC FETCH FIRST 3 ROWS ONLY;

-- Với OFFSET
SELECT * FROM Employees ORDER BY Salary DESC 
OFFSET 0 ROWS FETCH NEXT 3 ROWS ONLY;
```

---

## Tóm tắt thứ tự thực hiện câu SELECT

```
1. FROM        - Xác định bảng
2. WHERE       - Lọc dòng (trước nhóm)
3. GROUP BY    - Nhóm dữ liệu
4. HAVING      - Lọc nhóm (sau nhóm)
5. SELECT      - Chọn cột
6. ORDER BY    - Sắp xếp
7. LIMIT/TOP  - Giới hạn số dòng
```

```sql
-- Thứ tự viết:
SELECT DepartmentID, COUNT(*) AS 'Số NV'
FROM Employees
WHERE Salary > 4000
GROUP BY DepartmentID
HAVING COUNT(*) >= 2
ORDER BY COUNT(*) DESC
LIMIT 5;
```

### Checklist câu lệnh SQL cơ bản

```
□ SELECT * hoặc SELECT cột
□ SELECT DISTINCT cho loại bỏ trùng
□ WHERE với các toán tử (=, <>, >, <, BETWEEN, IN, LIKE)
□ ORDER BY ASC/DESC
□ GROUP BY kết hợp HAVING
□ COUNT, SUM, AVG, MAX, MIN
□ LIMIT/TOP cho phân trang
```
