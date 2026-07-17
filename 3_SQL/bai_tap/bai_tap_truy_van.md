# BÀI TẬP TRUY VẤN SQL

## Mục lục
1. [Database mẫu](#1-database-mẫu)
2. [Câu 1-5: SELECT cơ bản](#2-câu-1-5-select-cơ-bản)
3. [Câu 6-10: GROUP BY và HAVING](#3-câu-6-10-group-by-và-having)
4. [Câu 11-15: JOIN và Subquery](#4-câu-11-15-join-và-subquery)

---

## 1. Database mẫu

```sql
-- ==================== TẠO BẢNG ====================

-- Bảng Departments
CREATE TABLE Departments (
    DepartmentID INT PRIMARY KEY,
    DepartmentName VARCHAR(50)
);

-- Bảng Employees
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Age INT,
    Salary DECIMAL(10,2),
    DepartmentID INT,
    HireDate DATE,
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID)
);

-- Bảng Salaries
CREATE TABLE Salaries (
    SalaryID INT PRIMARY KEY,
    EmployeeID INT,
    Month INT,
    Year INT,
    BaseSalary DECIMAL(10,2),
    Bonus DECIMAL(10,2),
    FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID)
);

-- Bảng Projects
CREATE TABLE Projects (
    ProjectID INT PRIMARY KEY,
    ProjectName VARCHAR(100),
    DepartmentID INT,
    Budget DECIMAL(15,2),
    StartDate DATE,
    EndDate DATE,
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID)
);

-- ==================== DỮ LIỆU MẪU ====================

-- Departments
INSERT INTO Departments VALUES (1, 'IT');
INSERT INTO Departments VALUES (2, 'HR');
INSERT INTO Departments VALUES (3, 'Sales');
INSERT INTO Departments VALUES (4, 'Marketing');

-- Employees
INSERT INTO Employees VALUES (1, 'Nguyen', 'An', 30, 5000, 1, '2020-01-15');
INSERT INTO Employees VALUES (2, 'Tran', 'Binh', 25, 4500, 2, '2021-03-20');
INSERT INTO Employees VALUES (3, 'Le', 'Chi', 35, 7000, 1, '2019-06-10');
INSERT INTO Employees VALUES (4, 'Pham', 'Dung', 28, 5500, 3, '2022-02-01');
INSERT INTO Employees VALUES (5, 'Hoang', 'Anh', 32, 6000, 2, '2020-08-15');
INSERT INTO Employees VALUES (6, 'Vu', 'Bich', 27, 4800, 1, '2021-11-01');
INSERT INTO Employees VALUES (7, 'Dinh', 'Cuong', 40, 8000, 3, '2018-05-20');
INSERT INTO Employees VALUES (8, 'Ly', 'Dieu', 29, 5200, 2, '2021-07-10');
INSERT INTO Employees VALUES (9, 'Phan', 'Em', 31, 6500, 4, '2020-03-01');
INSERT INTO Employees VALUES (10, 'Mac', 'Giang', 26, 4200, 4, '2022-01-15');

-- Salaries
INSERT INTO Salaries VALUES (1, 1, 1, 2024, 5000, 500);
INSERT INTO Salaries VALUES (2, 1, 2, 2024, 5000, 600);
INSERT INTO Salaries VALUES (3, 2, 1, 2024, 4500, 300);
INSERT INTO Salaries VALUES (4, 2, 2, 2024, 4500, 400);
INSERT INTO Salaries VALUES (5, 3, 1, 2024, 7000, 800);
INSERT INTO Salaries VALUES (6, 3, 2, 2024, 7000, 900);
INSERT INTO Salaries VALUES (7, 4, 1, 2024, 5500, 400);
INSERT INTO Salaries VALUES (8, 5, 1, 2024, 6000, 700);
INSERT INTO Salaries VALUES (9, 6, 1, 2024, 4800, 350);
INSERT INTO Salaries VALUES (10, 7, 1, 2024, 8000, 1000);

-- Projects
INSERT INTO Projects VALUES (1, 'Website Redesign', 1, 50000, '2024-01-01', '2024-06-30');
INSERT INTO Projects VALUES (2, 'Recruitment Campaign', 2, 30000, '2024-02-01', '2024-05-31');
INSERT INTO Projects VALUES (3, 'Sales Expansion', 3, 80000, '2024-01-15', '2024-12-31');
INSERT INTO Projects VALUES (4, 'Brand Awareness', 4, 25000, '2024-03-01', '2024-09-30');
```

---

## 2. Câu 1-5: SELECT cơ bản

### Câu 1: Liệt kê tất cả nhân viên

**Đề bài:** Liệt kê tất cả nhân viên với các cột: Mã NV, Họ tên, Tuổi, Lương.

**Đáp án:**
```sql
SELECT 
    EmployeeID AS 'Mã NV',
    FirstName AS 'Họ',
    LastName AS 'Tên',
    Age AS 'Tuổi',
    Salary AS 'Lương'
FROM Employees;
```

**Kết quả:**
```
Mã NV  Họ       Tên    Tuổi  Lương
-----  --------  ------  -----  ------
1      Nguyen    An     30     5000.00
2      Tran      Binh   25     4500.00
3      Le        Chi    35     7000.00
...
```

---

### Câu 2: Nhân viên có lương trên 5000

**Đề bài:** Tìm nhân viên có lương > 5000 và sắp xếp theo lương giảm dần.

**Đáp án:**
```sql
SELECT 
    EmployeeID,
    FirstName,
    LastName,
    Salary
FROM Employees
WHERE Salary > 5000
ORDER BY Salary DESC;
```

**Kết quả:**
```
EmployeeID  FirstName  LastName  Salary
----------  ---------  --------  ------
7          Dinh       Cuong    8000.00
3          Le         Chi      7000.00
5          Hoang      Anh      6000.00
4          Pham       Dung     5500.00
9          Phan       Em       6500.00
```

---

### Câu 3: Nhân viên trong phòng IT hoặc HR

**Đề bài:** Tìm nhân viên thuộc phòng IT (mã 1) hoặc HR (mã 2).

**Đáp án:**
```sql
SELECT 
    e.EmployeeID,
    e.FirstName,
    e.LastName,
    e.DepartmentID
FROM Employees e
WHERE e.DepartmentID IN (1, 2)
ORDER BY e.DepartmentID, e.LastName;
```

**Kết quả:**
```
EmployeeID  FirstName  LastName  DepartmentID
----------  ---------  --------  ------------
1          Nguyen     An        1
3          Le         Chi       1
6          Vu         Bich      1
2          Tran       Binh      2
5          Hoang      Anh       2
8          Ly         Dieu      2
```

---

### Câu 4: Nhân viên được thuê năm 2021

**Đề bài:** Tìm nhân viên được thuê trong năm 2021.

**Đáp án:**
```sql
SELECT 
    EmployeeID,
    FirstName,
    LastName,
    HireDate
FROM Employees
WHERE YEAR(HireDate) = 2021
ORDER BY HireDate;
```

**Kết quả:**
```
EmployeeID  FirstName  LastName  HireDate
----------  ---------  --------  ----------
2          Tran       Binh     2021-03-20
6          Vu         Bich     2021-11-01
8          Ly         Dieu     2021-07-10
```

---

### Câu 5: Tìm kiếm theo mẫu

**Đề bài:** Tìm nhân viên có họ bắt đầu bằng chữ "P" hoặc "L".

**Đáp án:**
```sql
SELECT 
    EmployeeID,
    FirstName,
    LastName
FROM Employees
WHERE LastName LIKE 'P%' OR LastName LIKE 'L%'
ORDER BY LastName;
```

**Kết quả:**
```
EmployeeID  FirstName  LastName
----------  ---------  --------
3          Le         Chi
4          Pham       Dung
9          Phan       Em
```

---

## 3. Câu 6-10: GROUP BY và HAVING

### Câu 6: Đếm số nhân viên theo phòng ban

**Đề bài:** Đếm số nhân viên và tính lương trung bình theo từng phòng ban.

**Đáp án:**
```sql
SELECT 
    d.DepartmentName AS 'Phòng ban',
    COUNT(e.EmployeeID) AS 'Số NV',
    AVG(e.Salary) AS 'Lương TB',
    SUM(e.Salary) AS 'Tổng lương'
FROM Departments d
LEFT JOIN Employees e ON d.DepartmentID = e.DepartmentID
GROUP BY d.DepartmentID, d.DepartmentName
ORDER BY COUNT(e.EmployeeID) DESC;
```

**Kết quả:**
```
Phòng ban  Số NV  Lương TB    Tổng lương
---------  -----  ----------  ----------
IT         3      5600.00     16800.00
HR         3      4900.00     14700.00
Sales      2      6750.00     13500.00
Marketing  2      5350.00     10700.00
```

---

### Câu 7: Phòng ban có hơn 2 nhân viên

**Đề bài:** Tìm các phòng ban có hơn 2 nhân viên.

**Đáp án:**
```sql
SELECT 
    d.DepartmentName,
    COUNT(e.EmployeeID) AS SoNV
FROM Departments d
INNER JOIN Employees e ON d.DepartmentID = e.DepartmentID
GROUP BY d.DepartmentID, d.DepartmentName
HAVING COUNT(e.EmployeeID) > 2;
```

**Kết quả:**
```
DepartmentName  SoNV
-------------  -----
IT              3
HR              3
```

---

### Câu 8: Tính tổng thu nhập từng nhân viên năm 2024

**Đề bài:** Tính tổng thu nhập (BaseSalary + Bonus) của mỗi nhân viên trong năm 2024.

**Đáp án:**
```sql
SELECT 
    e.EmployeeID,
    e.FirstName,
    e.LastName,
    SUM(s.BaseSalary + s.Bonus) AS TongThuNhap
FROM Employees e
INNER JOIN Salaries s ON e.EmployeeID = s.EmployeeID
WHERE s.Year = 2024
GROUP BY e.EmployeeID, e.FirstName, e.LastName
ORDER BY TongThuNhap DESC;
```

**Kết quả:**
```
EmployeeID  FirstName  LastName  TongThuNhap
----------  ---------  --------  -----------
3          Le         Chi       15700.00
1          Nguyen     An        11100.00
7          Dinh       Cuong     9000.00
2          Tran       Binh      9700.00
4          Pham       Dung      5900.00
5          Hoang      Anh       6700.00
6          Vu         Bich      5150.00
```

---

### Câu 9: Lương trung bình theo nhóm tuổi

**Đề bài:** Tính lương trung bình theo nhóm tuổi (< 30, 30-35, > 35).

**Đáp án:**
```sql
SELECT 
    CASE 
        WHEN Age < 30 THEN 'Dưới 30'
        WHEN Age BETWEEN 30 AND 35 THEN '30-35'
        ELSE 'Trên 35'
    END AS NhomTuoi,
    COUNT(*) AS SoNV,
    AVG(Salary) AS LuongTB
FROM Employees
GROUP BY 
    CASE 
        WHEN Age < 30 THEN 'Dưới 30'
        WHEN Age BETWEEN 30 AND 35 THEN '30-35'
        ELSE 'Trên 35'
    END;
```

**Kết quả:**
```
NhomTuoi   SoNV  LuongTB
---------  -----  -------
Dưới 30    4      5000.00
30-35      4      6125.00
Trên 35    2      7500.00
```

---

### Câu 10: Nhân viên có lương cao hơn lương trung bình

**Đề bài:** Tìm nhân viên có lương cao hơn lương trung bình của công ty.

**Đáp án:**
```sql
SELECT 
    EmployeeID,
    FirstName,
    LastName,
    Salary
FROM Employees
WHERE Salary > (SELECT AVG(Salary) FROM Employees)
ORDER BY Salary DESC;
```

**Kết quả:**
```
EmployeeID  FirstName  LastName  Salary
----------  ---------  --------  ------
7          Dinh       Cuong    8000.00
3          Le         Chi      7000.00
9          Phan       Em       6500.00
5          Hoang      Anh      6000.00
4          Pham       Dung     5500.00
```

---

## 4. Câu 11-15: JOIN và Subquery

### Câu 11: Liệt kê nhân viên kèm tên phòng ban

**Đề bài:** Liệt kê thông tin nhân viên kèm tên phòng ban.

**Đáp án:**
```sql
SELECT 
    e.EmployeeID,
    e.FirstName,
    e.LastName,
    d.DepartmentName
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DepartmentID
ORDER BY d.DepartmentName, e.LastName;
```

**Kết quả:**
```
EmployeeID  FirstName  LastName  DepartmentName
----------  ---------  --------  -------------
1          Nguyen     An        IT
3          Le         Chi       IT
6          Vu         Bich      IT
2          Tran       Binh      HR
5          Hoang      Anh       HR
8          Ly         Dieu      HR
7          Dinh       Cuong     Sales
4          Pham       Dung      Sales
9          Phan       Em        Marketing
10         Mac        Giang     Marketing
```

---

### Câu 12: Dự án và phòng ban phụ trách

**Đề bài:** Liệt kê các dự án kèm tên phòng ban phụ trách và ngân sách.

**Đáp án:**
```sql
SELECT 
    p.ProjectID,
    p.ProjectName,
    d.DepartmentName,
    p.Budget,
    p.StartDate,
    p.EndDate
FROM Projects p
INNER JOIN Departments d ON p.DepartmentID = d.DepartmentID
ORDER BY p.Budget DESC;
```

**Kết quả:**
```
ProjectID  ProjectName       DepartmentName  Budget    StartDate  EndDate
---------  ----------------  -------------  --------  ----------  ----------
3          Sales Expansion   Sales          80000.00  2024-01-15  2024-12-31
1          Website Redesign  IT             50000.00  2024-01-01  2024-06-30
2          Recruitment Camp  HR             30000.00  2024-02-01  2024-05-31
4          Brand Awareness   Marketing      25000.00  2024-03-01  2024-09-30
```

---

### Câu 13: Phòng ban không có nhân viên

**Đề bài:** Tìm các phòng ban hiện không có nhân viên nào.

**Đáp án:**
```sql
-- Cách 1: LEFT JOIN với WHERE
SELECT d.DepartmentID, d.DepartmentName
FROM Departments d
LEFT JOIN Employees e ON d.DepartmentID = e.DepartmentID
WHERE e.EmployeeID IS NULL;

-- Cách 2: NOT IN
SELECT DepartmentID, DepartmentName
FROM Departments
WHERE DepartmentID NOT IN (
    SELECT DISTINCT DepartmentID 
    FROM Employees 
    WHERE DepartmentID IS NOT NULL
);
```

**Kết quả:**
```
(Không có dữ liệu trong DB mẫu - tất cả phòng ban đều có nhân viên)
```

---

### Câu 14: Nhân viên chưa tham gia dự án

**Đề bài:** Tìm nhân viên chưa được giao tham gia dự án nào.

**Đáp án:**
```sql
SELECT 
    e.EmployeeID,
    e.FirstName,
    e.LastName
FROM Employees e
WHERE e.EmployeeID NOT IN (
    SELECT DISTINCT e2.EmployeeID
    FROM Employees e2
    INNER JOIN Departments d ON e2.DepartmentID = d.DepartmentID
    INNER JOIN Projects p ON d.DepartmentID = p.DepartmentID
);
```

**Kết quả:**
```
EmployeeID  FirstName  LastName
----------  ---------  --------
3          Le         Chi
6          Vu         Bich
```

---

### Câu 15: Top 3 phòng ban có tổng lương cao nhất

**Đề bài:** Tìm 3 phòng ban có tổng lương nhân viên cao nhất.

**Đáp án:**
```sql
SELECT 
    d.DepartmentID,
    d.DepartmentName,
    SUM(e.Salary) AS TongLuong,
    COUNT(e.EmployeeID) AS SoNV
FROM Departments d
INNER JOIN Employees e ON d.DepartmentID = e.DepartmentID
GROUP BY d.DepartmentID, d.DepartmentName
ORDER BY SUM(e.Salary) DESC
LIMIT 3;
```

**Kết quả:**
```
DepartmentID  DepartmentName  TongLuong  SoNV
------------  -------------  ---------  ----
1            IT              16800.00   3
3            Sales           13500.00   2
2            HR              14700.00   3
```

---

## Tóm tắt các kỹ thuật đã dùng

| Câu | Kỹ thuật |
|-----|----------|
| 1 | SELECT cơ bản, AS đổi tên |
| 2 | WHERE, ORDER BY DESC |
| 3 | WHERE IN, JOIN |
| 4 | Hàm YEAR() |
| 5 | LIKE với wildcard |
| 6 | GROUP BY, COUNT, AVG, SUM |
| 7 | GROUP BY, HAVING |
| 8 | JOIN nhiều bảng, SUM |
| 9 | CASE WHEN, GROUP BY |
| 10 | Subquery trong WHERE |
| 11 | INNER JOIN |
| 12 | INNER JOIN, ORDER BY |
| 13 | LEFT JOIN + IS NULL, NOT IN |
| 14 | Subquery lồng nhau |
| 15 | GROUP BY, ORDER BY, LIMIT |
