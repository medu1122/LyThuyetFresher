# CHUẨN HÓA (NORMALIZATION)

## Mục lục
1. [Tại sao cần chuẩn hóa?](#1-tại-sao-cần-chuẩn-hóa)
2. [1NF - First Normal Form](#2-1nf---first-normal-form)
3. [2NF - Second Normal Form](#3-2nf---second-normal-form)
4. [3NF - Third Normal Form](#4-3nf---third-normal-form)
5. [DELETE vs TRUNCATE vs DROP](#5-delete-vs-truncate-vs-drop)
6. [Khi nào cần Denormalize?](#6-khi-nào-cần-denormalize)

---

## 1. Tại sao cần chuẩn hóa?

### Vấn đề khi không chuẩn hóa

```
Bảng NHANVIEN không chuẩn hóa:

┌──────┬─────────┬──────────────────────┬──────────────────┐
│ MaNV │ HoTen   │ DuAn                   │ PhongBan         │
├──────┼─────────┼──────────────────────┼──────────────────┤
│ 1    │ Nguyen A│ DuAnA, DuAnB          │ Phòng IT        │
│ 2    │ Tran B  │ DuAnC                 │ Phòng HR        │
│ 3    │ Le C    │ DuAnA, DuAnB, DuAnC   │ Phòng IT        │
└──────┴─────────┴──────────────────────┴──────────────────┘

❌ Vấn đề:
1. Lặp dữ liệu (Nguyen A và Le C cùng phòng IT)
2. Khó cập nhật (đổi tên phòng IT → phải sửa nhiều dòng)
3. Dữ liệu không nhất quán (Nguyen A ghi "Phòng IT", Le C ghi "IT")
4. Xóa dữ liệu bị mất thông tin (xóa Le C → mất thông tin DuAnC)
```

### Lợi ích của chuẩn hóa

```
✅ Giảm lặp dữ liệu
✅ Dễ cập nhật, dễ bảo trì
✅ Dữ liệu nhất quán
✅ Loại bỏ anomaly (bất thường) khi INSERT, UPDATE, DELETE
```

---

## 2. 1NF - First Normal Form

### Định nghĩa

```
Bảng đạt 1NF khi:
✅ Mỗi ô chỉ chứa GIÁ TRỊ ĐƠN (atomic/indivisible)
✅ Mỗi cột chứa cùng một KIỂU DỮ LIỆU
✅ Mỗi dòng là DUY NHẤT (có Primary Key)
```

### Ví dụ chưa đạt 1NF

```sql
-- ❌ KHÔNG ĐẠT 1NF: Cột DuAn chứa nhiều giá trị
CREATE TABLE NhanVien_Bad (
    MaNV INT PRIMARY KEY,
    HoTen VARCHAR(50),
    DuAn VARCHAR(100),      -- Chứa nhiều giá trị: "DuAnA, DuAnB"
    PhongBan VARCHAR(50)
);

INSERT INTO NhanVien_Bad VALUES (1, 'Nguyen A', 'DuAnA, DuAnB', 'IT');
INSERT INTO NhanVien_Bad VALUES (2, 'Tran B', 'DuAnC', 'HR');

-- ❌ Không thể truy vấn "ai làm DuAnA"? (Cần LIKE, khó)
SELECT * FROM NhanVien_Bad WHERE DuAn LIKE '%DuAnA%';
```

### Cách đạt 1NF

```sql
-- ✅ ĐẠT 1NF: Mỗi ô chỉ một giá trị, tách thành nhiều dòng
CREATE TABLE NhanVien_DuAn (
    MaNV INT,
    HoTen VARCHAR(50),
    PhongBan VARCHAR(50),
    DuAn VARCHAR(50),
    PRIMARY KEY (MaNV, DuAn)  -- Composite Key vì MaNV+DuAn mới xác định dòng
);

INSERT INTO NhanVien_DuAn VALUES (1, 'Nguyen A', 'IT', 'DuAnA');
INSERT INTO NhanVien_DuAn VALUES (1, 'Nguyen A', 'IT', 'DuAnB');
INSERT INTO NhanVien_DuAn VALUES (2, 'Tran B', 'HR', 'DuAnC');

-- ✅ Dễ truy vấn hơn
SELECT * FROM NhanVien_DuAn WHERE DuAn = 'DuAnA';
```

### Minh họa 1NF

```
TRƯỚC (Không đạt 1NF):
┌──────┬─────────┬────────────────┐
│ MaNV │ HoTen   │ DuAn           │
├──────┼─────────┼────────────────┤
│ 1    │ Nguyen A│ DuAnA, DuAnB   │  ← Nhiều giá trị!
│ 2    │ Tran B  │ DuAnC          │
└──────┴─────────┴────────────────┘

SAU (Đạt 1NF):
┌──────┬─────────┬────────┐
│ MaNV │ HoTen   │ DuAn   │
├──────┼─────────┼────────┤
│ 1    │ Nguyen A│ DuAnA  │
│ 1    │ Nguyen A│ DuAnB  │  ← Tách thành nhiều dòng
│ 2    │ Tran B  │ DuAnC  │
└──────┴─────────┴────────┘
```

---

## 3. 2NF - Second Normal Form

### Định nghĩa

```
Đạt 2NF khi:
✅ Đạt 1NF trước
✅ Không có thuộc tính phụ thuộc vào MỘT PHẦN của Primary Key (Partial Dependency)
   → Nghĩa là: Mọi cột không thuộc Primary Key phải phụ thuộc vào TOÀN BỘ Primary Key
```

### Ví dụ chưa đạt 2NF

```sql
-- ❌ KHÔNG ĐẠT 2NF: PhongBan chỉ phụ thuộc MaNV, không phụ thuộc DuAn
CREATE TABLE NhanVien_DuAn_Bad (
    MaNV INT,
    DuAn VARCHAR(50),
    HoTen VARCHAR(50),      -- Phụ thuộc MaNV
    PhongBan VARCHAR(50),   -- Phụ thuộc MaNV (không phụ thuộc DuAn!)
    PRIMARY KEY (MaNV, DuAn)
);

-- ❌ Vấn đề: PhongBan chỉ phụ thuộc MaNV, không phụ thuộc DuAn
-- → Thông tin phòng ban bị LẶP cho mỗi dòng của cùng nhân viên
INSERT INTO NhanVien_DuAn_Bad VALUES (1, 'DuAnA', 'Nguyen A', 'IT');
INSERT INTO NhanVien_DuAn_Bad VALUES (1, 'DuAnB', 'Nguyen A', 'IT');  -- Lặp IT!
```

### Cách đạt 2NF - Tách bảng

```sql
-- ✅ ĐẠT 2NF: Tách thành 2 bảng

-- Bảng 1: Nhân viên (MaNV là Primary Key)
CREATE TABLE NhanVien (
    MaNV INT PRIMARY KEY,
    HoTen VARCHAR(50),
    PhongBan VARCHAR(50)    -- Phụ thuộc đầy đủ vào MaNV ✓
);

-- Bảng 2: Phân công (MaNV + DuAn là Primary Key)
CREATE TABLE PhanCong (
    MaNV INT,
    DuAn VARCHAR(50),
    PRIMARY KEY (MaNV, DuAn),
    FOREIGN KEY (MaNV) REFERENCES NhanVien(MaNV)
);

INSERT INTO NhanVien VALUES (1, 'Nguyen A', 'IT');
INSERT INTO NhanVien VALUES (2, 'Tran B', 'HR');

INSERT INTO PhanCong VALUES (1, 'DuAnA');
INSERT INTO PhanCong VALUES (1, 'DuAnB');
INSERT INTO PhanCong VALUES (2, 'DuAnC');
```

### Minh họa 2NF

```
TRƯỚC (Đạt 1NF, không đạt 2NF):
┌──────┬────────┬─────────┬──────────┐
│ MaNV │ DuAn   │ HoTen   │ PhongBan │  ← MaNV + DuAn là PK
├──────┼────────┼─────────┼──────────┤
│ 1    │ DuAnA  │ Nguyen A│ IT       │  ✓ HoTen phụ thuộc MaNV
│ 1    │ DuAnB  │ Nguyen A│ IT       │  ✗ IT lặp! PhongBan chỉ phụ thuộc MaNV
│ 2    │ DuAnC  │ Tran B  │ HR       │
└──────┴────────┴─────────┴──────────┘
→ PhongBan chỉ phụ thuộc MaNV (một phần PK) → GÂY LẶP DỮ LIỆU

SAU (Đạt 2NF - Tách bảng):
┌──────────────────┐    ┌──────────────────┐
│    NhanVien      │    │    PhanCong      │
├──────────────────┤    ├──────────────────┤
│ PK MaNV          │◄───│ FK MaNV          │
│ HoTen            │    │ PK DuAn          │
│ PhongBan ✓      │    │                  │
└──────────────────┘    └──────────────────┘
→ Mỗi thông tin chỉ xuất hiện MỘT LẦN
```

---

## 4. 3NF - Third Normal Form

### Định nghĩa

```
Đạt 3NF khi:
✅ Đạt 2NF trước
✅ Không có thuộc tính phụ thuộc TRANSITIVE vào Primary Key
   → Nghĩa là: A → B → C, nhưng C không phụ thuộc A trực tiếp
```

### Ví dụ chưa đạt 3NF

```sql
-- ❌ KHÔNG ĐẠT 3NF: PhongBan phụ thuộc MaNV, nhưng PhongTruong phụ thuộc PhongBan
CREATE TABLE NhanVien_Bad (
    MaNV INT PRIMARY KEY,
    HoTen VARCHAR(50),
    PhongBan VARCHAR(50),    -- Phụ thuộc MaNV
    PhongTruong VARCHAR(50)   -- Phụ thuộc PhongBan (transitive!)
);

-- MaNV → PhongBan → PhongTruong (PhongTruong gián tiếp phụ thuộc MaNV)

-- ❌ Vấn đề:
-- 1. Lặp dữ liệu: Mỗi nhân viên cùng phòng đều lặp PhongTruong
-- 2. Xóa hết nhân viên phòng IT → mất thông tin Trưởng phòng IT
INSERT INTO NhanVien_Bad VALUES (1, 'Nguyen A', 'IT', 'Tran XYZ');  -- Lặp IT, XYZ
INSERT INTO NhanVien_Bad VALUES (2, 'Le B', 'IT', 'Tran XYZ');     -- Lặp IT, XYZ
INSERT INTO NhanVien_Bad VALUES (3, 'Tran C', 'HR', 'Nguyen ABC'); -- Lặp HR, ABC
```

### Cách đạt 3NF - Tách bảng

```sql
-- ✅ ĐẠT 3NF: Tách thành 2 bảng

-- Bảng 1: Phòng ban
CREATE TABLE PhongBan (
    PhongBanID INT PRIMARY KEY,
    PhongBan VARCHAR(50),
    PhongTruong VARCHAR(50)    -- Phụ thuộc trực tiếp vào PhongBanID ✓
);

-- Bảng 2: Nhân viên
CREATE TABLE NhanVien (
    MaNV INT PRIMARY KEY,
    HoTen VARCHAR(50),
    PhongBanID INT,            -- Foreign Key
    FOREIGN KEY (PhongBanID) REFERENCES PhongBan(PhongBanID)
);

INSERT INTO PhongBan VALUES (1, 'IT', 'Tran XYZ');
INSERT INTO PhongBan VALUES (2, 'HR', 'Nguyen ABC');

INSERT INTO NhanVien VALUES (1, 'Nguyen A', 1);
INSERT INTO NhanVien VALUES (2, 'Le B', 1);
INSERT INTO NhanVien VALUES (3, 'Tran C', 2);
```

### Minh họa 3NF

```
TRƯỚC (Đạt 2NF, không đạt 3NF):
┌──────┬─────────┬───────────┬──────────────┐
│ MaNV │ HoTen   │ PhongBan  │ PhongTruong   │  ← MaNV là PK
├──────┼─────────┼───────────┼──────────────┤
│ 1    │ Nguyen A│ IT        │ Tran XYZ      │  
│ 2    │ Le B    │ IT        │ Tran XYZ      │  ← Lặp Tran XYZ!
│ 3    │ Tran C  │ HR        │ Nguyen ABC    │
└──────┴─────────┴───────────┴──────────────┘
→ MaNV → PhongBan → PhongTruong (transitive dependency)

SAU (Đạt 3NF - Tách bảng):
┌────────────────────┐    ┌────────────────────┐
│      PhongBan      │    │      NhanVien      │
├────────────────────┤    ├────────────────────┤
│ PK PhongBanID      │◄───│ FK PhongBanID      │
│ PhongBan           │    │ PK MaNV            │
│ PhongTruong ✓     │    │ HoTen             │
└────────────────────┘    └────────────────────┘
→ Loại bỏ phụ thuộc transitive
```

---

## 5. DELETE vs TRUNCATE vs DROP

### So sánh chi tiết

| Tiêu chí | DELETE | TRUNCATE | DROP |
|----------|--------|----------|------|
| **Xóa gì?** | Xóa dòng | Xóa TOÀN BỘ dòng | Xóa TOÀN BỘ bảng |
| **Cú pháp** | DELETE FROM table | TRUNCATE TABLE table | DROP TABLE table |
| **WHERE** | Có thể dùng WHERE | **KHÔNG** được dùng WHERE | Không có WHERE |
| **ROLLBACK** | ✅ Có thể ROLLBACK | ✅ Có thể ROLLBACK* | ❌ **KHÔNG** thể ROLLBACK |
| **Tốc độ** | Chậm (xóa từng dòng) | **Nhanh** (deallocate pages) | Nhanh |
| **RESET identity** | Không | ✅ Reset về giá trị ban đầu | Xóa luôn |
| **Trigger** | ✅ Kích hoạt DELETE trigger | ❌ Không kích hoạt | ❌ Không |
| **FOREIGN KEY** | Kiểm tra ràng buộc | ❌ Lỗi nếu có FK | Xóa luôn |

### Ví dụ

```sql
-- ==================== DELETE ====================
-- Xóa có điều kiện
DELETE FROM Employees WHERE Age > 65;

-- Xóa tất cả dòng (có thể ROLLBACK)
DELETE FROM Employees;  -- 8 rows deleted

-- Có thể khôi phục:
-- BEGIN TRANSACTION;
-- DELETE FROM Employees;
-- ROLLBACK;  -- Dữ liệu vẫn còn!

-- ==================== TRUNCATE ====================
-- Xóa nhanh toàn bộ (không thể ROLLBACK trong một số DB)
TRUNCATE TABLE Employees;  -- Xóa toàn bộ dữ liệu

-- Reset AUTO_INCREMENT:
-- ID tiếp theo sẽ bắt đầu từ 1

-- ==================== DROP ====================
-- Xóa hoàn toàn bảng (cấu trúc + dữ liệu)
DROP TABLE Employees;  -- Bảng không còn tồn tại!

-- ❌ Không thể ROLLBACK!
-- DROP TABLE Employees;
-- ROLLBACK;  -- LỖI! Bảng đã bị xóa vĩnh viễn

-- Xóa cả database
DROP DATABASE CompanyDB;
```

### Minh họa

```
DELETE vs TRUNCATE vs DROP:

DELETE                    TRUNCATE               DROP
┌─────────────────┐     ┌─────────────────┐   ┌─────────────────┐
│ ┌───┬───────┐  │     │ ┌───┬───────┐  │   │ ┌───┬───────┐  │
│ │ 1 │ An    │  │     │ │ 1 │ An    │  │   │ │   │       │  │
│ │ 2 │ Binh  │──┼──X──│ │ 2 │ Binh  │──┼──X─│ │   │       │  │
│ │ 3 │ Chi   │  │     │ │ 3 │ Chi   │  │   │ │   │       │  │
│ └───┴───────┘  │     │ └───┴───────┘  │   │ └───┴───────┘  │
│                 │     │  Xóa toàn bộ   │   │ Xóa cấu trúc   │
│  Xóa từng dòng │     │  (nhanh)       │   │ + dữ liệu      │
└─────────────────┘     └─────────────────┘   └─────────────────┘
```

### Lưu ý quan trọng

```sql
-- ⚠️ TRUNCATE không xóa được nếu có FOREIGN KEY tham chiếu
-- Phải xóa/chuyển các bảng con trước

-- ⚠️ DROP xóa luôn cấu trúc bảng
-- Sau khi DROP, phải CREATE lại bảng

-- ⚠️ Xóa database:
DROP DATABASE CompanyDB;  -- Xóa toàn bộ database!
```

---

## 6. Khi nào cần Denormalize?

### Denormalize là gì?

```
CHUẨN HÓA:   Tách bảng → Giảm lặp → Cập nhật dễ dàng → Đọc chậm
DENORMALIZE: Gộp bảng  → Tăng lặp  → Cập nhật phức tạp  → Đọc NHANH
```

### Khi nào denormalize?

```
✅ NÊN DENORMALIZE KHI:

1. Ứng dụng đọc NHIỀU, ghi ÍT
   Ví dụ: Báo cáo, dashboard, data warehouse

2. Cần TỐC ĐỘ truy vấn NHANH
   Ví dụ: Website thương mại điện tử (đọc sản phẩm nhanh)

3. Bảng tra cứu (lookup table) nhỏ
   Ví dụ: Bảng quốc gia, bảng loại sản phẩm

4. Cần đơn giản hóa truy vấn
   Ví dụ: Report đơn giản, không cần JOIN phức tạp
```

### Ví dụ denormalize

```sql
-- ❌ CHUẨN HÓA: Nhiều JOIN
SELECT o.OrderID, c.CustomerName, p.ProductName, od.Quantity
FROM Orders o
JOIN Customers c ON o.CustomerID = c.CustomerID
JOIN OrderDetails od ON o.OrderID = od.OrderID
JOIN Products p ON od.ProductID = p.ProductID
WHERE o.OrderDate = '2024-01-15';

-- ✅ DENORMALIZE: Gộp vào một bảng (bảng tổng hợp)
CREATE TABLE DailySalesReport (
    OrderID INT,
    CustomerName VARCHAR(100),   -- Từ bảng Customers
    ProductName VARCHAR(100),   -- Từ bảng Products
    Quantity INT,
    OrderDate DATE,
    PRIMARY KEY (OrderID, ProductID)
);

-- → Truy vấn đơn giản hơn, không cần JOIN
-- → Nhưng: Cập nhật phức tạp hơn, dữ liệu lặp
```

---

## Tóm tắt chuẩn hóa

### Các dạng chuẩn

| Dạng chuẩn | Yêu cầu | Vấn đề giải quyết |
|------------|---------|-------------------|
| **1NF** | Mỗi ô một giá trị đơn | Loại bỏ nhóm lặp |
| **2NF** | 1NF + Không phụ thuộc một phần PK | Loại bỏ phụ thuộc một phần |
| **3NF** | 2NF + Không phụ thuộc transitive | Loại bỏ phụ thuộc gián tiếp |

### Checklist cho phỏng vấn

```
□ 1NF: Mỗi ô chỉ có giá trị đơn (atomic)
□ 2NF: Không phụ thuộc một phần Primary Key
□ 3NF: Không phụ thuộc transitive (A → B → C)
□ DELETE: Xóa dòng, có WHERE, có ROLLBACK
□ TRUNCATE: Xóa toàn bộ, nhanh, không trigger
□ DROP: Xóa bảng, không ROLLBACK, xóa luôn cấu trúc
```

### Sơ đồ quyết định

```
Bảng có vấn đề?
        │
        ▼
Có lặp dữ liệu trong 1 ô?
    │           │
   Có          Không
    │           │
    ▼           ▼
1NF?        Thuộc tính phụ thuộc
    │        một phần PK?
  Có          │        │
    │        Có      Không
    ▼         │        │
    OK      2NF?    Thuộc tính phụ thuộc
             │      transitive?
            Có       │      │
              │     Có    Không
              ▼       │      │
             OK     3NF?  OK
                      │
                    Có
                      │
                      ▼
                     OK
```
