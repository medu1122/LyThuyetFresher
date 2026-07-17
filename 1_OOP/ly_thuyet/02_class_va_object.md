# CLASS VÀ OBJECT - LẬP TRÌNH HƯỚNG ĐỐI TƯỢNG

## 📖 MỤC LỤC
1. [Tổng quan](#tổng-quan)
2. [Class (Lớp)](#1-class-lớp)
3. [Object (Đối tượng)](#2-object-đối-tượng)
4. [Thuộc tính và Phương thức](#3-thuộc-tính-và-phương-thức)
5. [So sánh Class vs Object](#so-sánh-class-vs-object)

---

## Tổng quan

Trong lập trình hướng đối tượng (OOP), **Class** và **Object** là hai khái niệm nền tảng và quan trọng nhất.

```
┌─────────────────────────────────────────────────────────────┐
│                    CLASS vs OBJECT                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│    CLASS                           OBJECT                   │
│    ──────                          ──────                   │
│    • Bản thiết kế (Blueprint)       • Thực thể cụ thể        │
│    • Không chiếm bộ nhớ            • Chiếm bộ nhớ           │
│    • Định nghĩa 1 lần              • Tạo ra nhiều lần       │
│                                                             │
│    ┌───────────────────┐            ┌───────────────────┐   │
│    │     CLASS         │──────────▶│     OBJECT        │   │
│    │  (Bản vẽ nhà)     │            │  (Ngôi nhà thật)   │   │
│    │                   │            │                   │   │
│    │  - Màu sắc         │            │  - Có màu thật     │   │
│    │  - Kích thước      │            │  - Có kích thước   │   │
│    │  - Cấu trúc        │            │  - Có địa chỉ     │   │
│    └───────────────────┘            └───────────────────┘   │
│                                                             │
│    Ví dụ:                           Ví dụ:                  │
│    Class SinhVien                   sv1 = new SinhVien()    │
│                                     sv2 = new SinhVien()    │
│                                     sv3 = new SinhVien()    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 1. CLASS (Lớp)

### 📝 Định nghĩa

**Class** là một **bản thiết kế (blueprint)** hoặc **khuôn mẫu** dùng để tạo ra các đối tượng. Nó định nghĩa:
- **Thuộc tính (Attributes)**: Các đặc điểm của đối tượng
- **Phương thức (Methods)**: Các hành vi/hành động của đối tượng

### 🔧 Cú pháp định nghĩa Class trong Java

```java
[access_modifier] class ClassName {
    // ═══════════════════════════════════════════════
    // THUỘC TÍNH (Fields/Attributes)
    // ═══════════════════════════════════════════════
    access_modifier data_type attributeName;
    access_modifier data_type attributeName = default_value;
    
    // ═══════════════════════════════════════════════
    // PHƯƠNG THỨC (Methods)
    // ═══════════════════════════════════════════════
    access_modifier return_type methodName(parameters) {
        // code
    }
    
    // ═══════════════════════════════════════════════
    // CONSTRUCTOR
    // ═══════════════════════════════════════════════
    ClassName(parameters) {
        // code khởi tạo
    }
}
```

### 📌 Access Modifiers (Phạm vi truy cập)

| Modifier | Trong Class | Trong Package | Lớp Con | Mọi nơi |
|----------|-------------|---------------|---------|---------|
| `private` | ✅ | ❌ | ❌ | ❌ |
| `default` (không ghi) | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

### 🔧 Ví dụ Class đầy đủ

```java
// ═══════════════════════════════════════════════════════════
// Định nghĩa Class SinhVien
// ═══════════════════════════════════════════════════════════
public class SinhVien {
    
    // ═══════════════════════════════════════════════
    // 1. THUỘC TÍNH (Attributes)
    // ═══════════════════════════════════════════════
    
    // Private - chỉ truy cập trong class
    private String maSV;           // Mã sinh viên
    private String hoTen;          // Họ tên
    private int namSinh;           // Năm sinh
    private double diemTrungBinh;   // Điểm trung bình
    
    // Static - thuộc về class, không phải object
    public static String tenTruong = "Đại học Bách Khoa";
    private static int soLuongSinhVien = 0;
    
    // ═══════════════════════════════════════════════
    // 2. CONSTRUCTOR
    // ═══════════════════════════════════════════════
    
    // Constructor không tham số (Default)
    public SinhVien() {
        this.maSV = "";
        this.hoTen = "";
        this.namSinh = 2000;
        this.diemTrungBinh = 0.0;
        soLuongSinhVien++;
    }
    
    // Constructor có tham số (Parameterized)
    public SinhVien(String maSV, String hoTen, int namSinh, double diemTB) {
        this.maSV = maSV;
        this.hoTen = hoTen;
        this.namSinh = namSinh;
        this.setDiemTrungBinh(diemTB);  // Dùng setter để validate
        soLuongSinhVien++;
    }
    
    // ═══════════════════════════════════════════════
    // 3. PHƯƠNG THỨC (Methods)
    // ═══════════════════════════════════════════════
    
    // Getter methods
    public String getMaSV() {
        return maSV;
    }
    
    public String getHoTen() {
        return hoTen;
    }
    
    public int getNamSinh() {
        return namSinh;
    }
    
    public double getDiemTrungBinh() {
        return diemTrungBinh;
    }
    
    // Setter với validation
    public void setDiemTrungBinh(double diem) {
        if (diem >= 0 && diem <= 10) {
            this.diemTrungBinh = diem;
        } else {
            System.out.println("Điểm phải từ 0 đến 10!");
        }
    }
    
    // Phương thức tính tuổi
    public int tinhTuoi() {
        return 2026 - this.namSinh;
    }
    
    // Phương thức xếp loại
    public String xepLoai() {
        if (diemTrungBinh >= 8.5) return "Giỏi";
        if (diemTrungBinh >= 7.0) return "Khá";
        if (diemTrungBinh >= 5.0) return "Trung bình";
        return "Yếu";
    }
    
    // Phương thức hiển thị thông tin
    public void hienThiThongTin() {
        System.out.println("═══════════════════════════════════");
        System.out.println("Mã SV: " + maSV);
        System.out.println("Họ tên: " + hoTen);
        System.out.println("Năm sinh: " + namSinh + " (Tuổi: " + tinhTuoi() + ")");
        System.out.println("Điểm TB: " + diemTrungBinh);
        System.out.println("Xếp loại: " + xepLoai());
        System.out.println("═══════════════════════════════════");
    }
    
    // Static method - truy cập trực tiếp qua class
    public static int getSoLuongSinhVien() {
        return soLuongSinhVien;
    }
}
```

---

## 2. OBJECT (Đối tượng)

### 📝 Định nghĩa

**Object** là một **thực thể cụ thể** được tạo ra từ Class. Khi tạo Object, hệ thống sẽ **cấp phát bộ nhớ** cho object đó.

### 🔧 Cách tạo Object

```java
// ═══════════════════════════════════════════════════════════
// CÚ PHÁP TẠO OBJECT
// ═══════════════════════════════════════════════════════════

ClassName objectName = new ClassName();

// Ví dụ:
SinhVien sv1 = new SinhVien();
SinhVien sv2 = new SinhVien("SV001", "Nguyễn Văn A", 2004, 8.5);
```

### 🔧 Giải thích `new`

```
┌─────────────────────────────────────────────────────────────┐
│                    new ClassName()                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│    new ────────────▶ 1. Cấp phát bộ nhớ cho object         │
│                      2. Gọi constructor để khởi tạo         │
│                      3. Trả về tham chiếu (reference)       │
│                                                             │
│    ┌─────────────────────────────────────────────────┐     │
│    │                    new                          │     │
│    │              ┌──────────────┐                   │     │
│    │              │  CONSTRUCTOR │                   │     │
│    │              └──────┬───────┘                   │     │
│    │                     │                           │     │
│    │                     ▼                           │     │
│    │         ┌───────────────────────┐               │     │
│    │         │     OBJECT           │               │     │
│    │         │  maSV: "SV001"       │               │     │
│    │         │  hoTen: "Nguyễn A"   │               │     │
│    │         │  namSinh: 2004        │               │     │
│    │         │  diemTB: 8.5          │               │     │
│    │         └───────────────────────┘               │     │
│    │                     │                           │     │
│    │                     ▼                           │     │
│    │              reference variable                  │     │
│    └─────────────────────────────────────────────────┘     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📌 Ví dụ tạo và sử dụng Object

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("=== TẠO VÀ SỬ DỤNG OBJECT ===\n");
        
        // ──────────────────────────────────────────────
        // CÁCH 1: Tạo object bằng constructor không tham số
        // ──────────────────────────────────────────────
        SinhVien sv1 = new SinhVien();
        
        // Gán giá trị qua setter
        sv1.setDiemTrungBinh(7.5);
        
        // Gọi phương thức
        sv1.hienThiThongTin();
        
        System.out.println("\n");
        
        // ──────────────────────────────────────────────
        // CÁCH 2: Tạo object bằng constructor có tham số
        // ──────────────────────────────────────────────
        SinhVien sv2 = new SinhVien("SV001", "Nguyễn Văn A", 2004, 8.5);
        SinhVien sv3 = new SinhVien("SV002", "Trần Thị B", 2003, 9.0);
        SinhVien sv4 = new SinhVien("SV003", "Lê Văn C", 2005, 6.0);
        
        // Hiển thị thông tin
        sv2.hienThiThongTin();
        sv3.hienThiThongTin();
        sv4.hienThiThongTin();
        
        // ──────────────────────────────────────────────
        // TRUY CẬP THUỘC TÍNH/PHƯƠNG THỨC
        // ──────────────────────────────────────────────
        System.out.println("\n=== TRUY CẬP QUA OBJECT ===");
        
        // Gọi getter
        System.out.println("Tên SV2: " + sv2.getHoTen());
        System.out.println("Điểm TB SV3: " + sv3.getDiemTrungBinh());
        
        // Gọi phương thức
        System.out.println("Tuổi SV2: " + sv2.tinhTuoi());
        System.out.println("Xếp loại SV3: " + sv3.xepLoai());
        
        // ──────────────────────────────────────────────
        // TRUY CẬP STATIC MEMBER
        // ──────────────────────────────────────────────
        System.out.println("\n=== STATIC MEMBER ===");
        System.out.println("Tên trường: " + SinhVien.tenTruong);
        System.out.println("Số lượng SV: " + SinhVien.getSoLuongSinhVien());
        // Hoặc dùng object: sv1.tenTruong (không khuyến khích)
        
        // ──────────────────────────────────────────────
        // SO SÁNH 2 OBJECTS
        // ──────────────────────────────────────────────
        System.out.println("\n=== SO SÁNH OBJECTS ===");
        SinhVien sv5 = new SinhVien("SV001", "Nguyễn Văn A", 2004, 8.5);
        
        // == so sánh reference (địa chỉ)
        System.out.println("sv2 == sv5 (reference): " + (sv2 == sv5));  // false
        
        // Cần so sánh nội dung → override equals() method
        System.out.println("sv2 có cùng mã với sv5: " + sv2.getMaSV().equals(sv5.getMaSV()));
    }
}
```

---

## 3. THUỘC TÍNH VÀ PHƯƠNG THỨC

### 📊 Phân loại theo cách khai báo

```
┌─────────────────────────────────────────────────────────────┐
│         PHÂN LOẠI THUỘC TÍNH & PHƯƠNG THỨC                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   THUỘC TÍNH                                                │
│   ──────────                                                │
│   ┌─────────────────────────────────────────────────────┐  │
│   │  Instance Variable (Non-static)                       │  │
│   │  • Mỗi object có bản sao riêng                       │  │
│   │  • Truy cập qua object: objectName.variable          │  │
│   │  Ví dụ: sv1.maSV, sv2.diemTB                         │  │
│   └─────────────────────────────────────────────────────┘  │
│   ┌─────────────────────────────────────────────────────┐  │
│   │  Static Variable (Class Variable)                    │  │
│   │  • Chung cho tất cả objects                          │  │
│   │  • Truy cập qua class: ClassName.variable             │  │
│   │  Ví dụ: SinhVien.tenTruong                           │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   PHƯƠNG THỨC                                              │
│   ──────────                                                │
│   ┌─────────────────────────────────────────────────────┐  │
│   │  Instance Method (Non-static)                         │  │
│   │  • Có thể truy cập instance variables               │  │
│   │  • Có thể truy cập static variables                  │  │
│   │  • Truy cập qua object: objectName.method()           │  │
│   │  Ví dụ: sv1.hienThiThongTin()                         │  │
│   └─────────────────────────────────────────────────────┘  │
│   ┌─────────────────────────────────────────────────────┐  │
│   │  Static Method                                       │  │
│   │  • Không thể truy cập instance variables            │  │
│   │  • Chỉ có thể truy cập static variables              │  │
│   │  • Truy cập qua class: ClassName.method()            │  │
│   │  Ví dụ: SinhVien.getSoLuongSinhVien()                │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔧 Ví dụ Static vs Instance

```java
public class Counter {
    // Static variable - chung cho tất cả objects
    public static int instanceCount = 0;
    
    // Instance variable - riêng cho mỗi object
    public String name;
    
    public Counter(String name) {
        this.name = name;
        instanceCount++;  // Tăng biến static
    }
    
    // Instance method - có thể gọi cả static và instance
    public void display() {
        System.out.println("Name: " + this.name);
        System.out.println("Instance count: " + instanceCount);  // ✅ OK
    }
    
    // Static method - chỉ có thể gọi static
    public static void displayCount() {
        System.out.println("Total instances: " + instanceCount);
        // System.out.println("Name: " + name);  // ❌ Lỗi! Không thể truy cập instance variable
    }
}

public class Main {
    public static void main(String[] args) {
        Counter c1 = new Counter("Object 1");
        Counter c2 = new Counter("Object 2");
        Counter c3 = new Counter("Object 3");
        
        // Static: truy cập qua class
        Counter.displayCount();  // Output: Total instances: 3
        
        // Instance: truy cập qua object
        c1.display();
        // Output:
        // Name: Object 1
        // Instance count: 3
    }
}
```

### 📊 Bảng tóm tắt

| Tiêu chí | Instance Variable | Static Variable |
|----------|-------------------|-----------------|
| **Khai báo** | `int age;` | `static int age;` |
| **Bộ nhớ** | Mỗi object có bản sao riêng | Chung cho class, chỉ có 1 bản |
| **Truy cập** | `object.var` | `ClassName.var` |
| **Thời điểm tạo** | Khi object được tạo | Khi class được nạp |
| **Sử dụng cho** | Dữ liệu riêng của object | Dữ liệu dùng chung |

| Tiêu chí | Instance Method | Static Method |
|----------|-----------------|---------------|
| **Khai báo** | `void display(){}` | `static void display(){}` |
| **`this`** | Có | Không |
| **Truy cập biến** | Instance + Static | Chỉ Static |
| **Gọi được từ** | Static method | Static method |

---

## SO SÁNH CLASS VS OBJECT

| Tiêu chí | CLASS | OBJECT |
|----------|-------|--------|
| **Định nghĩa** | Bản thiết kế, khuôn mẫu | Thực thể cụ thể |
| **Bộ nhớ** | Không chiếm bộ nhớ | Chiếm bộ nhớ khi tạo |
| **Từ khóa** | `class` | `new` |
| **Số lượng** | 1 định nghĩa | Nhiều instances |
| **Tồn tại** | Trong thời gian biên dịch | Trong thời gian chạy |
| **Ví dụ thực tế** | Bản vẽ kiến trúc | Ngôi nhà thực tế |
| **Khái niệm** | Logic, template | Vật chất, thực thể |

---

## 💡 Ví dụ tổng hợp

```java
public class HinhTron {
    // Thuộc tính (Instance variables)
    private double banKinh;
    
    // Static constant
    public static final double PI = 3.14159;
    
    // Constructor
    public HinhTron(double banKinh) {
        this.banKinh = banKinh;
    }
    
    // Phương thức tính diện tích (Instance method)
    public double tinhDienTich() {
        return PI * banKinh * banKinh;
    }
    
    // Phương thức tính chu vi (Instance method)
    public double tinhChuVi() {
        return 2 * PI * banKinh;
    }
    
    // Static method - tính diện tích trực tiếp
    public static double tinhDienTich(double banKinh) {
        return PI * banKinh * banKinh;
    }
}

public class Main {
    public static void main(String[] args) {
        // Tạo objects
        HinhTron h1 = new HinhTron(5);
        HinhTron h2 = new HinhTron(10);
        
        // Gọi instance methods qua object
        System.out.println("Hình 1 - Bán kính 5:");
        System.out.println("Diện tích: " + h1.tinhDienTich());
        System.out.println("Chu vi: " + h1.tinhChuVi());
        
        // Gọi static method qua class
        System.out.println("\nTính trực tiếp (static):");
        System.out.println("Diện tích (r=7): " + HinhTron.tinhDienTich(7));
    }
}
```

---

**📝 Ghi nhớ:**
1. **Class** = Blueprint (bản thiết kế)
2. **Object** = Instance (thực thể từ blueprint)
3. **`new`** = Tạo object + cấp phát bộ nhớ
4. **Instance var/method** = Thuộc về object, truy cập qua `object.xxx`
5. **Static var/method** = Thuộc về class, truy cập qua `ClassName.xxx`

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
