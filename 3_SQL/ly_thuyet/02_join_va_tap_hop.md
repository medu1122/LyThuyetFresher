# JOIN và Tập hợp

## Mục lục

1. [INNER JOIN](#1-inner-join)
2. [LEFT JOIN](#2-left-join)
3. [RIGHT JOIN](#3-right-join)
4. [FULL OUTER JOIN](#4-full-outer-join)
5. [UNION, INTERSECT, EXCEPT](#5-union-intersect-except)

---

## Database mẫu

```sql
-- Bang Employees
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    DepartmentID INT
);

INSERT INTO Employees VALUES
(1, 'Nguyen', 'An', 1),
(2, 'Tran', 'Binh', 2),
(3, 'Le', 'Chi', 1),
(4, 'Pham', 'Dung', 4),           -- Khong co phong ban
(5, 'Hoang', 'Anh', 2),
(6, 'Vu', 'Bich', NULL);          -- Chua co phong ban

-- Bang Departments
CREATE TABLE Departments (
    DepartmentID INT PRIMARY KEY,
    DepartmentName VARCHAR(50)
);

INSERT INTO Departments VALUES
(1, 'IT'),
(2, 'HR'),
(3, 'Sales'),
(5, 'Marketing');                  -- Khong co nhan vien
```

---

## Sơ đồ JOIN

![Sơ đồ các loại JOIN trong SQL](../../assets/svg/sql-joins.svg)

---

## 1. INNER JOIN

### Định nghĩa

Chỉ trả về các dòng có **GIÁ TRỊ KHỚP** ở cả hai bảng.

### Cú pháp và ví dụ

```sql
-- Cu phap day du
SELECT e.EmployeeID, e.FirstName, e.LastName, d.DepartmentName
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DepartmentID;

-- Viet tat (INNER co the bo)
SELECT e.EmployeeID, e.FirstName, d.DepartmentName
FROM Employees e
JOIN Departments d ON e.DepartmentID = d.DepartmentID;
```

**Kết quả:**

| EmployeeID | FirstName | LastName | DepartmentName |
|------------|-----------|----------|---------------|
| 1 | Nguyen | An | IT |
| 2 | Tran | Binh | HR |
| 3 | Le | Chi | IT |
| 5 | Hoang | Anh | HR |

**Bi loai:**

- Dung (DepartmentID = 4 - khong co phong ban nao)
- Bich (DepartmentID = NULL)

---

## 2. LEFT JOIN

### Định nghĩa

Trả về **TẤT CẢ** dòng từ bảng **TRÁI** (Employees), kết hợp với dòng khớp từ bảng **PHẢI** (Departments). Nếu không khớp, kết quả là NULL.

### Cú pháp và ví dụ

```sql
-- Lay tat ca nhan vien, ke ca khong co phong ban
SELECT e.EmployeeID, e.FirstName, e.LastName, d.DepartmentName
FROM Employees e
LEFT JOIN Departments d ON e.DepartmentID = d.DepartmentID;
```

**Kết quả:**

| EmployeeID | FirstName | LastName | DepartmentName |
|------------|-----------|----------|---------------|
| 1 | Nguyen | An | IT |
| 2 | Tran | Binh | HR |
| 3 | Le | Chi | IT |
| 4 | Pham | Dung | NULL |
| 5 | Hoang | Anh | HR |
| 6 | Vu | Bich | NULL |

### LEFT JOIN với WHERE để tìm dòng không khớp

```sql
-- Tim nhan vien CHUA CO phong ban
SELECT e.EmployeeID, e.FirstName, e.LastName
FROM Employees e
LEFT JOIN Departments d ON e.DepartmentID = d.DepartmentID
WHERE d.DepartmentID IS NULL;
```

**Kết quả:**

| EmployeeID | FirstName | LastName |
|------------|-----------|----------|
| 4 | Pham | Dung |
| 6 | Vu | Bich |

---

## 3. RIGHT JOIN

### Định nghĩa

Ngược lại với LEFT JOIN: trả về **TẤT CẢ** dòng từ bảng **PHẢI** (Departments), kết hợp với dòng khớp từ bảng **TRÁI** (Employees).

### Cú pháp và ví dụ

```sql
-- Lay tat ca phong ban, ke ca khong co nhan vien
SELECT e.EmployeeID, e.FirstName, e.LastName, d.DepartmentName
FROM Employees e
RIGHT JOIN Departments d ON e.DepartmentID = d.DepartmentID;
```

**Kết quả:**

| EmployeeID | FirstName | LastName | DepartmentName |
|------------|-----------|----------|---------------|
| 1 | Nguyen | An | IT |
| 3 | Le | Chi | IT |
| 2 | Tran | Binh | HR |
| 5 | Hoang | Anh | HR |
| NULL | NULL | NULL | Sales |
| NULL | NULL | NULL | Marketing |

### RIGHT JOIN với WHERE để tìm dòng không khớp

```sql
-- Tim phong ban KHONG CO nhan vien nao
SELECT d.DepartmentID, d.DepartmentName
FROM Employees e
RIGHT JOIN Departments d ON e.DepartmentID = d.DepartmentID
WHERE e.EmployeeID IS NULL;
```

**Kết quả:**

| DepartmentID | DepartmentName |
|--------------|----------------|
| 3 | Sales |
| 5 | Marketing |

---

## 4. FULL OUTER JOIN

### Định nghĩa

Trả về **TẤT CẢ** dòng từ **CẢ HAI** bảng. Nếu không có dòng khớp, kết quả là NULL.

### Cú pháp và ví dụ

```sql
-- Lay tat ca nhan vien va tat ca phong ban
SELECT e.EmployeeID, e.FirstName, d.DepartmentID, d.DepartmentName
FROM Employees e
FULL OUTER JOIN Departments d ON e.DepartmentID = d.DepartmentID;
```

**Kết quả:**

| EmployeeID | FirstName | DepartmentID | DepartmentName |
|------------|-----------|-------------|---------------|
| 1 | Nguyen | 1 | IT |
| 2 | Tran | 2 | HR |
| 3 | Le | 1 | IT |
| 4 | Pham | 4 | NULL |
| 5 | Hoang | 2 | HR |
| 6 | Vu | NULL | NULL |
| NULL | NULL | 3 | Sales |
| NULL | NULL | 5 | Marketing |

### FULL OUTER JOIN với WHERE (tìm dòng không khớp)

```sql
-- Tim nhan vien khong co phong ban HOAC phong ban khong co nhan vien
SELECT
    CASE
        WHEN e.EmployeeID IS NULL THEN 'Phong khong co nhan vien'
        WHEN d.DepartmentID IS NULL THEN 'Nhan vien khong co phong ban'
    END AS Loai,
    COALESCE(e.EmployeeID, d.DepartmentID) AS ID,
    COALESCE(e.FirstName, d.DepartmentName) AS Ten
FROM Employees e
FULL OUTER JOIN Departments d ON e.DepartmentID = d.DepartmentID
WHERE e.EmployeeID IS NULL OR d.DepartmentID IS NULL;
```

---

## 5. UNION, INTERSECT, EXCEPT

### UNION - Hợp hai tập hợp

Loại bỏ các dòng trùng lặp.

```sql
SELECT DepartmentID FROM Employees
UNION
SELECT DepartmentID FROM Departments;
```

**Kết quả:**

| DepartmentID |
|--------------|
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |
| NULL |

### UNION ALL - Hợp nhưng giữ trùng lặp

```sql
-- Giu tat ca dong, ke ca trung
SELECT DepartmentID FROM Employees
UNION ALL
SELECT DepartmentID FROM Departments;
```

### INTERSECT - Giao của hai tập hợp

Chỉ lấy các dòng xuất hiện trong **CẢ HAI** bảng.

```sql
-- Cac DepartmentID co trong ca Employees va Departments
SELECT DepartmentID FROM Employees
INTERSECT
SELECT DepartmentID FROM Departments;
```

**Kết quả:**

| DepartmentID |
|--------------|
| 1 |
| 2 |

### EXCEPT - Hiệu của hai tập hợp

Lấy các dòng có trong bảng đầu nhưng **KHÔNG** có trong bảng thứ hai.

```sql
-- DepartmentID co trong Employees nhung khong co trong Departments
SELECT DepartmentID FROM Employees
EXCEPT
SELECT DepartmentID FROM Departments;
```

**Kết quả:**

| DepartmentID |
|--------------|
| 4 |
| NULL |

---

## Tóm tắt so sánh JOIN

| Loại JOIN | Giữ lại bảng trái | Giữ lại bảng phải | Khi nào dùng |
|-----------|-------------------|-------------------|--------------|
| **INNER** | Khong | Khong | Chi lay dong khop |
| **LEFT** | Tat ca | Chi khop | Muon giu tat ca bang trai |
| **RIGHT** | Chi khop | Tat ca | Muon giu tat ca bang phai |
| **FULL** | Tat ca | Tat ca | Muon giu tat ca |

---

## Checklist JOIN

- [ ] INNER JOIN: Chi lay dong co trong ca hai bang
- [ ] LEFT JOIN: Giu tat ca bang TRAI
- [ ] RIGHT JOIN: Giu tat ca bang PHAI
- [ ] FULL JOIN: Giu tat ca hai bang
- [ ] ON vs WHERE: ON cho JOIN, WHERE cho loc
- [ ] NULL trong JOIN: Dong co NULL khong khop voi dong nao

---

*[ Quay ve README chinh ](../README.md)
