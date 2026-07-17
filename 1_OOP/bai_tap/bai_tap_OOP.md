# PHẦN 1: OOP - BÀI TẬP BỔ SUNG

---

## GIỚI THIỆU

Tài liệu này cung cấp **20 bài tập OOP** từ cơ bản đến nâng cao, được chia thành 4 nhóm:

- **Bài 1-5:** Tạo class đơn giản, constructor, getter/setter
- **Bài 6-10:** Kế thừa (Inheritance)
- **Bài 11-15:** Interface và Abstract class
- **Bài 16-20:** Polymorphism, đa hình

Mỗi bài gồm: **Đề bài** → **Hướng dẫn** → **Đáp án code**

---

## NHÓM 1: CLASS CƠ BẢN, CONSTRUCTOR, GETTER/SETTER

### Bài 1: Tạo class SinhVien

**Đề bài:**

Tạo class `SinhVien` với các thuộc tính:
- `maSV` (String): Mã sinh viên
- `hoTen` (String): Họ tên
- `diemTB` (double): Điểm trung bình

Yêu cầu:
1. Tạo constructor không tham số
2. Tạo constructor có tham số
3. Tạo getter/setter cho tất cả thuộc tính
4. Tạo method `xepLoai()` trả về:
   - "Giỏi" nếu diemTB >= 8.5
   - "Khá" nếu diemTB >= 7.0
   - "Trung bình" nếu diemTB >= 5.0
   - "Yếu" nếu diemTB < 5.0

**Hướng dẫn:**
- Sử dụng `private` cho tất cả thuộc tính (đóng gói)
- Tạo 2 constructor: default và parameterized
- Dùng `public` cho getter/setter
- Method `xepLoai()` trả về String

**Đáp án:**

```java
public class SinhVien {
    // Thuộc tính (private - đóng gói)
    private String maSV;
    private String hoTen;
    private double diemTB;
    
    // Constructor không tham số
    public SinhVien() {
        this.maSV = "";
        this.hoTen = "";
        this.diemTB = 0.0;
    }
    
    // Constructor có tham số
    public SinhVien(String maSV, String hoTen, double diemTB) {
        this.maSV = maSV;
        this.hoTen = hoTen;
        this.diemTB = diemTB;
    }
    
    // Getter và Setter
    public String getMaSV() {
        return maSV;
    }
    
    public void setMaSV(String maSV) {
        this.maSV = maSV;
    }
    
    public String getHoTen() {
        return hoTen;
    }
    
    public void setHoTen(String hoTen) {
        this.hoTen = hoTen;
    }
    
    public double getDiemTB() {
        return diemTB;
    }
    
    public void setDiemTB(double diemTB) {
        this.diemTB = diemTB;
    }
    
    // Method xếp loại
    public String xepLoai() {
        if (diemTB >= 8.5) {
            return "Giỏi";
        } else if (diemTB >= 7.0) {
            return "Khá";
        } else if (diemTB >= 5.0) {
            return "Trung bình";
        } else {
            return "Yếu";
        }
    }
    
    // Main để test
    public static void main(String[] args) {
        // Test constructor có tham số
        SinhVien sv1 = new SinhVien("SV001", "Nguyễn Văn A", 8.5);
        System.out.println(sv1.getHoTen() + " - " + sv1.xepLoai());
        
        // Test constructor không tham số + setter
        SinhVien sv2 = new SinhVien();
        sv2.setMaSV("SV002");
        sv2.setHoTen("Trần Thị B");
        sv2.setDiemTB(6.5);
        System.out.println(sv2.getHoTen() + " - " + sv2.xepLoai());
    }
}
```

**Output kỳ vọng:**
```
Nguyễn Văn A - Giỏi
Trần Thị B - Trung bình
```

---

### Bài 2: Tạo class HinhChuNhat

**Đề bài:**

Tạo class `HinhChuNhat` với:
- `chieuDai` (double)
- `chieuRong` (double)

Yêu cầu:
1. Constructor đầy đủ tham số
2. Getter/setter
3. Method `tinhDienTich()` trả về diện tích
4. Method `tinhChuVi()` trả về chu vi
5. Method `laHinhVuong()` trả về true nếu là hình vuông (dài = rộng)

**Hướng dẫn:**
- Diện tích = dài × rộng
- Chu vi = (dài + rộng) × 2

**Đáp án:**

```java
public class HinhChuNhat {
    private double chieuDai;
    private double chieuRong;
    
    public HinhChuNhat(double chieuDai, double chieuRong) {
        this.chieuDai = chieuDai;
        this.chieuRong = chieuRong;
    }
    
    public double getChieuDai() {
        return chieuDai;
    }
    
    public void setChieuDai(double chieuDai) {
        this.chieuDai = chieuDai;
    }
    
    public double getChieuRong() {
        return chieuRong;
    }
    
    public void setChieuRong(double chieuRong) {
        this.chieuRong = chieuRong;
    }
    
    public double tinhDienTich() {
        return chieuDai * chieuRong;
    }
    
    public double tinhChuVi() {
        return 2 * (chieuDai + chieuRong);
    }
    
    public boolean laHinhVuong() {
        return chieuDai == chieuRong;
    }
    
    public static void main(String[] args) {
        HinhChuNhat hcn1 = new HinhChuNhat(5, 3);
        System.out.println("Diện tích: " + hcn1.tinhDienTich());
        System.out.println("Chu vi: " + hcn1.tinhChuVi());
        System.out.println("Là hình vuông? " + hcn1.laHinhVuong());
        
        HinhChuNhat hcn2 = new HinhChuNhat(4, 4);
        System.out.println("Là hình vuông? " + hcn2.laHinhVuong());
    }
}
```

---

### Bài 3: Tạo class NhanVien

**Đề bài:**

Tạo class `NhanVien` với:
- `maNV` (String)
- `tenNV` (String)
- `luongCoBan` (double)
- `soNgayLam` (int)

Yêu cầu:
1. Constructor
2. Getter/setter
3. Method `tinhLuong()` = lương cơ bản × số ngày làm
4. Method `tinhThuong()`: 
   - Nếu số ngày làm >= 25: thưởng 20% lương
   - Nếu >= 20: thưởng 10% lương
   - Ngược lại: không thưởng

**Đáp án:**

```java
public class NhanVien {
    private String maNV;
    private String tenNV;
    private double luongCoBan;
    private int soNgayLam;
    
    public NhanVien(String maNV, String tenNV, double luongCoBan, int soNgayLam) {
        this.maNV = maNV;
        this.tenNV = tenNV;
        this.luongCoBan = luongCoBan;
        this.soNgayLam = soNgayLam;
    }
    
    // Getter/Setter
    public String getMaNV() { return maNV; }
    public void setMaNV(String maNV) { this.maNV = maNV; }
    
    public String getTenNV() { return tenNV; }
    public void setTenNV(String tenNV) { this.tenNV = tenNV; }
    
    public double getLuongCoBan() { return luongCoBan; }
    public void setLuongCoBan(double luongCoBan) { this.luongCoBan = luongCoBan; }
    
    public int getSoNgayLam() { return soNgayLam; }
    public void setSoNgayLam(int soNgayLam) { this.soNgayLam = soNgayLam; }
    
    public double tinhLuong() {
        return luongCoBan * soNgayLam;
    }
    
    public double tinhThuong() {
        double luong = tinhLuong();
        if (soNgayLam >= 25) {
            return luong * 0.2;
        } else if (soNgayLam >= 20) {
            return luong * 0.1;
        }
        return 0;
    }
    
    public static void main(String[] args) {
        NhanVien nv1 = new NhanVien("NV001", "Nguyễn A", 100000, 26);
        System.out.println("Lương: " + nv1.tinhLuong());
        System.out.println("Thưởng: " + nv1.tinhThuong());
        
        NhanVien nv2 = new NhanVien("NV002", "Trần B", 100000, 22);
        System.out.println("Lương: " + nv2.tinhLuong());
        System.out.println("Thưởng: " + nv2.tinhThuong());
    }
}
```

---

### Bài 4: Tạo class PhanSo

**Đề bài:**

Tạo class `PhanSo` với:
- `tuSo` (int)
- `mauSo` (int) - không được bằng 0

Yêu cầu:
1. Constructor với validation (mẫu số không bằng 0)
2. Getter/setter với validation
3. Method `cong(PhanSo other)` - cộng hai phân số
4. Method `tru(PhanSo other)` - trừ hai phân số
5. Method `hienThi()` - hiển thị phân số dạng "a/b"

**Hướng dẫn:**
- a/b + c/d = (a*d + b*c) / (b*d)
- a/b - c/d = (a*d - b*c) / (b*d)

**Đáp án:**

```java
public class PhanSo {
    private int tuSo;
    private int mauSo;
    
    public PhanSo(int tuSo, int mauSo) {
        if (mauSo == 0) {
            throw new IllegalArgumentException("Mẫu số không được bằng 0");
        }
        this.tuSo = tuSo;
        this.mauSo = mauSo;
    }
    
    public int getTuSo() { return tuSo; }
    public int getMauSo() { return mauSo; }
    
    public void setTuSo(int tuSo) { this.tuSo = tuSo; }
    
    public void setMauSo(int mauSo) {
        if (mauSo == 0) {
            throw new IllegalArgumentException("Mẫu số không được bằng 0");
        }
        this.mauSo = mauSo;
    }
    
    public PhanSo cong(PhanSo other) {
        int tuMoi = this.tuSo * other.mauSo + this.mauSo * other.tuSo;
        int mauMoi = this.mauSo * other.mauSo;
        return new PhanSo(tuMoi, mauMoi);
    }
    
    public PhanSo tru(PhanSo other) {
        int tuMoi = this.tuSo * other.mauSo - this.mauSo * other.tuSo;
        int mauMoi = this.mauSo * other.mauSo;
        return new PhanSo(tuMoi, mauMoi);
    }
    
    public void hienThi() {
        System.out.println(tuSo + "/" + mauSo);
    }
    
    public static void main(String[] args) {
        PhanSo ps1 = new PhanSo(1, 2);
        PhanSo ps2 = new PhanSo(1, 4);
        
        PhanSo tong = ps1.cong(ps2);
        System.out.print("1/2 + 1/4 = ");
        tong.hienThi();  // Output: 6/8
        
        PhanSo hieu = ps1.tru(ps2);
        System.out.print("1/2 - 1/4 = ");
        hieu.hienThi();  // Output: 2/8
    }
}
```

---

### Bài 5: Tạo class Sach

**Đề bài:**

Tạo class `Sach` với:
- `maSach` (String)
- `tenSach` (String)
- `tacGia` (String)
- `gia` (double)
- `soLuong` (int)

Yêu cầu:
1. Constructor
2. Getter/setter
3. Method `tinhTongGiaTri()` = giá × số lượng
4. Method `giamGia(double phanTram)`: giảm giá theo phần trăm

**Đáp án:**

```java
public class Sach {
    private String maSach;
    private String tenSach;
    private String tacGia;
    private double gia;
    private int soLuong;
    
    public Sach(String maSach, String tenSach, String tacGia, double gia, int soLuong) {
        this.maSach = maSach;
        this.tenSach = tenSach;
        this.tacGia = tacGia;
        this.gia = gia;
        this.soLuong = soLuong;
    }
    
    // Getters
    public String getMaSach() { return maSach; }
    public String getTenSach() { return tenSach; }
    public String getTacGia() { return tacGia; }
    public double getGia() { return gia; }
    public int getSoLuong() { return soLuong; }
    
    // Setters
    public void setMaSach(String maSach) { this.maSach = maSach; }
    public void setTenSach(String tenSach) { this.tenSach = tenSach; }
    public void setTacGia(String tacGia) { this.tacGia = tacGia; }
    public void setGia(double gia) { this.gia = gia; }
    public void setSoLuong(int soLuong) { this.soLuong = soLuong; }
    
    public double tinhTongGiaTri() {
        return gia * soLuong;
    }
    
    public void giamGia(double phanTram) {
        double mucGiam = gia * phanTram / 100;
        gia = gia - mucGiam;
    }
    
    public static void main(String[] args) {
        Sach s = new Sach("S001", "Đắc Nhân Tâm", "Dale Carnegie", 150000, 5);
        System.out.println("Tổng giá trị: " + s.tinhTongGiaTri());
        
        s.giamGia(10);  // Giảm 10%
        System.out.println("Giá sau giảm: " + s.getGia());
    }
}
```

---

## NHÓM 2: KẾ THỪA (INHERITANCE)

### Bài 6: Kế thừa Person → SinhVienChinhQuy

**Đề bài:**

Tạo class `Person` (lớp cha):
- `hoTen` (String)
- `tuoi` (int)
- Constructor và getter/setter

Tạo class `SinhVienChinhQuy` kế thừa `Person`:
- Thêm `maSV` (String)
- Thêm `diemTB` (double)
- Thêm method `xepLoai()` (giống bài 1)

**Hướng dẫn:**
- Dùng `extends` để kế thừa
- Dùng `super()` để gọi constructor cha

**Đáp án:**

```java
// Lớp cha
public class Person {
    protected String hoTen;  // protected để lớp con truy cập được
    protected int tuoi;
    
    public Person(String hoTen, int tuoi) {
        this.hoTen = hoTen;
        this.tuoi = tuoi;
    }
    
    public String getHoTen() { return hoTen; }
    public void setHoTen(String hoTen) { this.hoTen = hoTen; }
    
    public int getTuoi() { return tuoi; }
    public void setTuoi(int tuoi) { this.tuoi = tuoi; }
}

// Lớp con kế thừa Person
public class SinhVienChinhQuy extends Person {
    private String maSV;
    private double diemTB;
    
    public SinhVienChinhQuy(String hoTen, int tuoi, String maSV, double diemTB) {
        super(hoTen, tuoi);  // Gọi constructor của lớp cha
        this.maSV = maSV;
        this.diemTB = diemTB;
    }
    
    public String getMaSV() { return maSV; }
    public void setMaSV(String maSV) { this.maSV = maSV; }
    
    public double getDiemTB() { return diemTB; }
    public void setDiemTB(double diemTB) { this.diemTB = diemTB; }
    
    public String xepLoai() {
        if (diemTB >= 8.5) return "Giỏi";
        if (diemTB >= 7.0) return "Khá";
        if (diemTB >= 5.0) return "Trung bình";
        return "Yếu";
    }
    
    public static void main(String[] args) {
        SinhVienChinhQuy sv = new SinhVienChinhQuy("Nguyễn Văn A", 20, "SV001", 8.0);
        System.out.println("Họ tên: " + sv.getHoTen());  // Có thể truy cập từ lớp cha
        System.out.println("Mã SV: " + sv.getMaSV());
        System.out.println("Xếp loại: " + sv.xepLoai());
    }
}
```

---

### Bài 7: Kế thừa Animal → Dog, Cat

**Đề bài:**

Tạo class `Animal` (lớp cha):
- `ten` (String)
- `tuoi` (int)
- Constructor
- Method `keu()` - in ra "Animal is making sound"

Tạo class `Dog` kế thừa `Animal`:
- Override `keu()` - in ra "Gow gow!"

Tạo class `Cat` kế thừa `Animal`:
- Override `keu()` - in ra "Meo meo!"

**Hướng dẫn:**
- Dùng `@Override` để đánh dấu ghi đè

**Đáp án:**

```java
public class Animal {
    protected String ten;
    protected int tuoi;
    
    public Animal(String ten, int tuoi) {
        this.ten = ten;
        this.tuoi = tuoi;
    }
    
    public void keu() {
        System.out.println("Animal is making sound");
    }
}

public class Dog extends Animal {
    public Dog(String ten, int tuoi) {
        super(ten, tuoi);
    }
    
    @Override
    public void keu() {
        System.out.println(ten + " đang kêu: Gow gow!");
    }
}

public class Cat extends Animal {
    public Cat(String ten, int tuoi) {
        super(ten, tuoi);
    }
    
    @Override
    public void keu() {
        System.out.println(ten + " đang kêu: Meo meo!");
    }
    
    public static void main(String[] args) {
        Animal a = new Animal("Animal", 1);
        Dog d = new Dog("Buddy", 3);
        Cat c = new Cat("Tom", 2);
        
        a.keu();  // Animal is making sound
        d.keu();  // Buddy đang kêu: Gow gow!
        c.keu();  // Tom đang kêu: Meo meo!
    }
}
```

---

### Bài 8: Kế thừa Shape → Circle, Rectangle

**Đề bài:**

Tạo class `Shape` (lớp cha):
- `mauSac` (String)
- Constructor
- Method `tinhDienTich()` - trả về 0 (default)

Tạo class `Circle` kế thừa `Shape`:
- `banKinh` (double)
- Override `tinhDienTich()` = π × r²

Tạo class `Rectangle` kế thừa `Shape`:
- `chieuDai`, `chieuRong` (double)
- Override `tinhDienTich()` = dài × rộng

**Đáp án:**

```java
public class Shape {
    protected String mauSac;
    
    public Shape(String mauSac) {
        this.mauSac = mauSac;
    }
    
    public double tinhDienTich() {
        return 0;  // Default
    }
}

public class Circle extends Shape {
    private double banKinh;
    
    public Circle(String mauSac, double banKinh) {
        super(mauSac);
        this.banKinh = banKinh;
    }
    
    @Override
    public double tinhDienTich() {
        return Math.PI * banKinh * banKinh;
    }
}

public class Rectangle extends Shape {
    private double chieuDai;
    private double chieuRong;
    
    public Rectangle(String mauSac, double chieuDai, double chieuRong) {
        super(mauSac);
        this.chieuDai = chieuDai;
        this.chieuRong = chieuRong;
    }
    
    @Override
    public double tinhDienTich() {
        return chieuDai * chieuRong;
    }
    
    public static void main(String[] args) {
        Shape s1 = new Circle("Đỏ", 5);
        Shape s2 = new Rectangle("Xanh", 4, 6);
        
        System.out.println("Diện tích hình tròn: " + s1.tinhDienTich());
        System.out.println("Diện tích hình chữ nhật: " + s2.tinhDienTich());
    }
}
```

---

### Bài 9: Kế thừa NhanVien → NhanVienFullTime, NhanVienPartTime

**Đề bài:**

Tạo class `NhanVien` (lớp cha):
- `hoTen` (String)
- `luongCoBan` (double)
- Constructor
- Method `tinhLuong()` - trả về lương cơ bản

Tạo `NhanVienFullTime` kế thừa `NhanVien`:
- Thêm `soNgayLam` (int)
- Override: lương = lương cơ bản × số ngày

Tạo `NhanVienPartTime` kế thừa `NhanVien`:
- Thêm `soGioLam` (int)
- Override: lương = số giờ × 50,000

**Đáp án:**

```java
public class NhanVien {
    protected String hoTen;
    protected double luongCoBan;
    
    public NhanVien(String hoTen, double luongCoBan) {
        this.hoTen = hoTen;
        this.luongCoBan = luongCoBan;
    }
    
    public double tinhLuong() {
        return luongCoBan;
    }
}

public class NhanVienFullTime extends NhanVien {
    private int soNgayLam;
    
    public NhanVienFullTime(String hoTen, double luongCoBan, int soNgayLam) {
        super(hoTen, luongCoBan);
        this.soNgayLam = soNgayLam;
    }
    
    @Override
    public double tinhLuong() {
        return luongCoBan * soNgayLam;
    }
}

public class NhanVienPartTime extends NhanVien {
    private int soGioLam;
    
    public NhanVienPartTime(String hoTen, double luongCoBan, int soGioLam) {
        super(hoTen, luongCoBan);
        this.soGioLam = soGioLam;
    }
    
    @Override
    public double tinhLuong() {
        return soGioLam * 50000;
    }
    
    public static void main(String[] args) {
        NhanVien nv1 = new NhanVienFullTime("Nguyễn A", 100000, 22);
        NhanVien nv2 = new NhanVienPartTime("Trần B", 0, 40);
        
        System.out.println("Lương NV FullTime: " + nv1.tinhLuong());
        System.out.println("Lương NV PartTime: " + nv2.tinhLuong());
    }
}
```

---

### Bài 10: Kế thừa Media → Book, Video

**Đề bài:**

Tạo class `Media` (lớp cha):
- `tieuDe` (String)
- `gia` (double)
- Constructor
- Method `hienThi()`

Tạo `Book` kế thừa `Media`:
- Thêm `tacGia` (String)
- Override `hienThi()`: hiển thị đầy đủ thông tin

Tạo `Video` kế thừa `Media`:
- Thêm `thoiLuong` (int - phút)
- Override `hienThi()`: hiển thị đầy đủ thông tin

**Đáp án:**

```java
public class Media {
    protected String tieuDe;
    protected double gia;
    
    public Media(String tieuDe, double gia) {
        this.tieuDe = tieuDe;
        this.gia = gia;
    }
    
    public void hienThi() {
        System.out.println("Media: " + tieuDe + " - Giá: " + gia);
    }
}

public class Book extends Media {
    private String tacGia;
    
    public Book(String tieuDe, double gia, String tacGia) {
        super(tieuDe, gia);
        this.tacGia = tacGia;
    }
    
    @Override
    public void hienThi() {
        System.out.println("Sách: " + tieuDe);
        System.out.println("  Tác giả: " + tacGia);
        System.out.println("  Giá: " + gia + " VND");
    }
}

public class Video extends Media {
    private int thoiLuong;
    
    public Video(String tieuDe, double gia, int thoiLuong) {
        super(tieuDe, gia);
        this.thoiLuong = thoiLuong;
    }
    
    @Override
    public void hienThi() {
        System.out.println("Video: " + tieuDe);
        System.out.println("  Thời lượng: " + thoiLuong + " phút");
        System.out.println("  Giá: " + gia + " VND");
    }
    
    public static void main(String[] args) {
        Media m1 = new Book("Đắc Nhân Tâm", 150000, "Dale Carnegie");
        Media m2 = new Video("Học Java", 200000, 120);
        
        m1.hienThi();
        System.out.println();
        m2.hienThi();
    }
}
```

---

## NHÓM 3: INTERFACE VÀ ABSTRACT CLASS

### Bài 11: Interface Payable

**Đề bài:**

Tạo interface `Payable` với method:
- `double tinhLuong()` - tính lương

Tạo class `Employee` implements `Payable`:
- `ten` (String)
- `luongCoBan` (double)
- Implement `tinhLuong()`

Tạo class `Freelancer` implements `Payable`:
- `ten` (String)
- `soGio` (int)
- `donGia` (double)
- Implement `tinhLuong()` = số giờ × đơn giá

**Hướng dẫn:**
- Interface dùng `implements`
- Method trong interface luôn là `public`

**Đáp án:**

```java
public interface Payable {
    double tinhLuong();
}

public class Employee implements Payable {
    private String ten;
    private double luongCoBan;
    
    public Employee(String ten, double luongCoBan) {
        this.ten = ten;
        this.luongCoBan = luongCoBan;
    }
    
    @Override
    public double tinhLuong() {
        return luongCoBan;
    }
}

public class Freelancer implements Payable {
    private String ten;
    private int soGio;
    private double donGia;
    
    public Freelancer(String ten, int soGio, double donGia) {
        this.ten = ten;
        this.soGio = soGio;
        this.donGia = donGia;
    }
    
    @Override
    public double tinhLuong() {
        return soGio * donGia;
    }
    
    public static void main(String[] args) {
        Payable p1 = new Employee("Nguyễn A", 15000000);
        Payable p2 = new Freelancer("Trần B", 80, 200000);
        
        System.out.println("Lương Employee: " + p1.tinhLuong());
        System.out.println("Lương Freelancer: " + p2.tinhLuong());
    }
}
```

---

### Bài 12: Abstract class Shape với area()

**Đề bài:**

Tạo abstract class `Shape`:
- `mauSac` (String) - protected
- Constructor
- Abstract method `double tinhDienTich()`

Tạo class `Triangle` extends `Shape`:
- `canhDay`, `chieuCao` (double)
- Implement `tinhDienTich()` = ½ × cạnh đáy × chiều cao

Tạo class `Square` extends `Shape`:
- `canh` (double)
- Implement `tinhDienTich()` = cạnh²

**Đáp án:**

```java
public abstract class Shape {
    protected String mauSac;
    
    public Shape(String mauSac) {
        this.mauSac = mauSac;
    }
    
    public abstract double tinhDienTich();
}

public class Triangle extends Shape {
    private double canhDay;
    private double chieuCao;
    
    public Triangle(String mauSac, double canhDay, double chieuCao) {
        super(mauSac);
        this.canhDay = canhDay;
        this.chieuCao = chieuCao;
    }
    
    @Override
    public double tinhDienTich() {
        return 0.5 * canhDay * chieuCao;
    }
}

public class Square extends Shape {
    private double canh;
    
    public Square(String mauSac, double canh) {
        super(mauSac);
        this.canh = canh;
    }
    
    @Override
    public double tinhDienTich() {
        return canh * canh;
    }
    
    public static void main(String[] args) {
        Shape s1 = new Triangle("Đỏ", 10, 5);
        Shape s2 = new Square("Xanh", 4);
        
        System.out.println("Diện tích tam giác: " + s1.tinhDienTich());
        System.out.println("Diện tích hình vuông: " + s2.tinhDienTich());
    }
}
```

---

### Bài 13: Interface Comparable cho SinhVien

**Đề bài:**

Tạo class `SinhVien` implements `Comparable<SinhVien>`:
- `hoTen` (String)
- `diemTB` (double)
- Constructor
- Implement `compareTo(SinhVien other)`: so sánh theo diemTB giảm dần

Tạo class `DanhSachSinhVien`:
- Có ArrayList<SinhVien>
- Method `them(SinhVien sv)`
- Method `sapXep()` - sắp xếp danh sách
- Method `hienThi()`

**Hướng dẫn:**
- `Comparable` cho phép so sánh tự nhiên của đối tượng
- `compareTo()` trả về: âm (nhỏ hơn), 0 (bằng), dương (lớn hơn)

**Đáp án:**

```java
import java.util.ArrayList;
import java.util.Collections;

public class SinhVien implements Comparable<SinhVien> {
    private String hoTen;
    private double diemTB;
    
    public SinhVien(String hoTen, double diemTB) {
        this.hoTen = hoTen;
        this.diemTB = diemTB;
    }
    
    public String getHoTen() { return hoTen; }
    public double getDiemTB() { return diemTB; }
    
    @Override
    public int compareTo(SinhVien other) {
        // So sánh theo điểm TB giảm dần
        if (this.diemTB < other.diemTB) return 1;   // this lớn hơn → đứng trước
        if (this.diemTB > other.diemTB) return -1;  // this nhỏ hơn → đứng sau
        return 0;
    }
    
    @Override
    public String toString() {
        return hoTen + " - " + diemTB;
    }
}

public class DanhSachSinhVien {
    private ArrayList<SinhVien> danhSach;
    
    public DanhSachSinhVien() {
        danhSach = new ArrayList<>();
    }
    
    public void them(SinhVien sv) {
        danhSach.add(sv);
    }
    
    public void sapXep() {
        Collections.sort(danhSach);  // Dùng Comparable
    }
    
    public void hienThi() {
        for (SinhVien sv : danhSach) {
            System.out.println(sv);
        }
    }
    
    public static void main(String[] args) {
        DanhSachSinhVien ds = new DanhSachSinhVien();
        ds.them(new SinhVien("Nguyễn A", 8.5));
        ds.them(new SinhVien("Trần B", 7.0));
        ds.them(new SinhVien("Lê C", 9.0));
        
        System.out.println("Trước khi sắp xếp:");
        ds.hienThi();
        
        ds.sapXep();
        System.out.println("\nSau khi sắp xếp (theo điểm giảm dần):");
        ds.hienThi();
    }
}
```

---

### Bài 14: Abstract class Employee với method trừu tượng

**Đề bài:**

Tạo abstract class `Employee`:
- `hoTen` (String)
- Constructor
- Abstract method `double tinhLuong()`
- Method `hienThi()` - hiển thị thông tin (có gọi tinhLuong)

Tạo `NhanVien` extends `Employee`:
- `luongCung` (double)
- Implement `tinhLuong()` = lương cứng

Tạo `Sales` extends `Employee`:
- `luongCoBan` (double)
- `hoaHong` (double)
- Implement `tinhLuong()` = lương cơ bản + hoa hồng

**Đáp án:**

```java
public abstract class Employee {
    protected String hoTen;
    
    public Employee(String hoTen) {
        this.hoTen = hoTen;
    }
    
    public abstract double tinhLuong();
    
    public void hienThi() {
        System.out.println("Nhân viên: " + hoTen);
        System.out.println("Lương: " + tinhLuong() + " VND");
    }
}

public class NhanVien extends Employee {
    private double luongCung;
    
    public NhanVien(String hoTen, double luongCung) {
        super(hoTen);
        this.luongCung = luongCung;
    }
    
    @Override
    public double tinhLuong() {
        return luongCung;
    }
}

public class Sales extends Employee {
    private double luongCoBan;
    private double hoaHong;
    
    public Sales(String hoTen, double luongCoBan, double hoaHong) {
        super(hoTen);
        this.luongCoBan = luongCoBan;
        this.hoaHong = hoaHong;
    }
    
    @Override
    public double tinhLuong() {
        return luongCoBan + hoaHong;
    }
    
    public static void main(String[] args) {
        Employee nv = new NhanVien("Nguyễn A", 10000000);
        Employee sales = new Sales("Trần B", 8000000, 5000000);
        
        nv.hienThi();
        System.out.println();
        sales.hienThi();
    }
}
```

---

### Bài 15: Interface Drawable cho các hình

**Đề bài:**

Tạo interface `Drawable`:
- `void draw()` - vẽ hình

Tạo class `HinhTron` implements `Drawable`:
- `banKinh` (double)
- Implement `draw()` - in ra thông tin hình tròn

Tạo class `HinhChuNhat` implements `Drawable`:
- `chieuDai`, `chieuRong` (double)
- Implement `draw()` - in ra thông tin hình chữ nhật

Tạo class `VeHinh`:
- Có ArrayList<Drawable>
- Method `them(Drawable d)`
- Method `veTatCa()` - gọi draw() cho mỗi hình

**Đáp án:**

```java
public interface Drawable {
    void draw();
}

public class HinhTron implements Drawable {
    private double banKinh;
    
    public HinhTron(double banKinh) {
        this.banKinh = banKinh;
    }
    
    @Override
    public void draw() {
        System.out.println("===== Hình Tròn =====");
        System.out.println("Bán kính: " + banKinh);
        System.out.println("Diện tích: " + (Math.PI * banKinh * banKinh));
    }
}

public class HinhChuNhat implements Drawable {
    private double chieuDai;
    private double chieuRong;
    
    public HinhChuNhat(double chieuDai, double chieuRong) {
        this.chieuDai = chieuDai;
        this.chieuRong = chieuRong;
    }
    
    @Override
    public void draw() {
        System.out.println("===== Hình Chữ Nhật =====");
        System.out.println("Chiều dài: " + chieuDai);
        System.out.println("Chiều rộng: " + chieuRong);
        System.out.println("Diện tích: " + (chieuDai * chieuRong));
    }
}

import java.util.ArrayList;

public class VeHinh {
    private ArrayList<Drawable> danhSach = new ArrayList<>();
    
    public void them(Drawable d) {
        danhSach.add(d);
    }
    
    public void veTatCa() {
        for (Drawable d : danhSach) {
            d.draw();
            System.out.println();
        }
    }
    
    public static void main(String[] args) {
        VeHinh ve = new VeHinh();
        ve.them(new HinhTron(5));
        ve.them(new HinhChuNhat(4, 6));
        
        ve.veTatCa();
    }
}
```

---

## NHÓM 4: POLYMORPHISM - ĐA HÌNH

### Bài 16: Polymorphism với Animal

**Đề bài:**

Tạo class `Animal`:
- `ten` (String)
- Method `makeSound()` - in "Some sound"

Tạo `Dog`, `Cat`, `Bird` kế thừa `Animal`:
- Override `makeSound()` riêng

Tạo class `Zoo`:
- ArrayList<Animal>
- Method `them(Animal a)`
- Method `lamKeuTatCa()` - gọi makeSound() cho mỗi con

**Hướng dẫn:**
- Polymorphism: cùng method nhưng hành vi khác nhau tùy object

**Đáp án:**

```java
public class Animal {
    protected String ten;
    
    public Animal(String ten) {
        this.ten = ten;
    }
    
    public void makeSound() {
        System.out.println("Some sound");
    }
}

public class Dog extends Animal {
    public Dog(String ten) {
        super(ten);
    }
    
    @Override
    public void makeSound() {
        System.out.println(ten + " says: Gow gow!");
    }
}

public class Cat extends Animal {
    public Cat(String ten) {
        super(ten);
    }
    
    @Override
    public void makeSound() {
        System.out.println(ten + " says: Meo meo!");
    }
}

public class Bird extends Animal {
    public Bird(String ten) {
        super(ten);
    }
    
    @Override
    public void makeSound() {
        System.out.println(ten + " says: Chip chip!");
    }
}

import java.util.ArrayList;

public class Zoo {
    private ArrayList<Animal> animals = new ArrayList<>();
    
    public void them(Animal a) {
        animals.add(a);
    }
    
    public void lamKeuTatCa() {
        for (Animal a : animals) {
            a.makeSound();  // Polymorphism: mỗi con kêu khác nhau
        }
    }
    
    public static void main(String[] args) {
        Zoo zoo = new Zoo();
        zoo.them(new Dog("Buddy"));
        zoo.them(new Cat("Tom"));
        zoo.them(new Bird("Tweety"));
        
        System.out.println("Tất cả tiếng kêu trong sở thú:");
        zoo.lamKeuTatCa();
    }
}
```

**Output:**
```
Tất cả tiếng kêu trong sở thú:
Buddy says: Gow gow!
Tom says: Meo meo!
Tweety says: Chip chip!
```

---

### Bài 17: Polymorphism với Shape - tính tổng diện tích

**Đề bài:**

Tạo abstract class `Shape`:
- Abstract method `tinhDienTich()`
- Concrete method `toString()`

Tạo `Circle`, `Rectangle`, `Triangle` (như bài 12)

Tạo class `TinhToan`:
- ArrayList<Shape>
- Method `them(Shape s)`
- Method `tongDienTich()` - tính tổng diện tích tất cả các hình

**Đáp án:**

```java
public abstract class Shape {
    public abstract double tinhDienTich();
    
    @Override
    public String toString() {
        return this.getClass().getSimpleName() + " có diện tích: " + tinhDienTich();
    }
}

public class Circle extends Shape {
    private double banKinh;
    
    public Circle(double banKinh) {
        this.banKinh = banKinh;
    }
    
    @Override
    public double tinhDienTich() {
        return Math.PI * banKinh * banKinh;
    }
}

public class Rectangle extends Shape {
    private double chieuDai;
    private double chieuRong;
    
    public Rectangle(double chieuDai, double chieuRong) {
        this.chieuDai = chieuDai;
        this.chieuRong = chieuRong;
    }
    
    @Override
    public double tinhDienTich() {
        return chieuDai * chieuRong;
    }
}

public class Triangle extends Shape {
    private double canhDay;
    private double chieuCao;
    
    public Triangle(double canhDay, double chieuCao) {
        this.canhDay = canhDay;
        this.chieuCao = chieuCao;
    }
    
    @Override
    public double tinhDienTich() {
        return 0.5 * canhDay * chieuCao;
    }
}

import java.util.ArrayList;

public class TinhToan {
    private ArrayList<Shape> shapes = new ArrayList<>();
    
    public void them(Shape s) {
        shapes.add(s);
    }
    
    public double tongDienTich() {
        double tong = 0;
        for (Shape s : shapes) {
            tong += s.tinhDienTich();  // Polymorphism
        }
        return tong;
    }
    
    public static void main(String[] args) {
        TinhToan t = new TinhToan();
        t.them(new Circle(5));
        t.them(new Rectangle(4, 6));
        t.them(new Triangle(10, 5));
        
        System.out.println("Tổng diện tích: " + t.tongDienTich());
    }
}
```

---

### Bài 18: Polymorphism với Payment

**Đề bài:**

Tạo interface `Payment`:
- `void thanhToan(double soTien)`

Tạo `CashPayment` implements `Payment`:
- Implement: in "Thanh toán tiền mặt: X VND"

Tạo `CardPayment` implements `Payment`:
- `soTaiKhoan` (String)
- Implement: in "Thanh toán qua thẻ X: X VND"

Tạo `OnlinePayment` implements `Payment`:
- `email` (String)
- Implement: in "Thanh toán online qua email X: X VND"

Tạo class `QuanLyThanhToan`:
- ArrayList<Payment>
- Method `them(Payment p)`
- Method `thanhToanTatCa(double soTien)` - gọi thanhToan cho mỗi payment

**Đáp án:**

```java
public interface Payment {
    void thanhToan(double soTien);
}

public class CashPayment implements Payment {
    @Override
    public void thanhToan(double soTien) {
        System.out.println("Thanh toán tiền mặt: " + soTien + " VND");
    }
}

public class CardPayment implements Payment {
    private String soTaiKhoan;
    
    public CardPayment(String soTaiKhoan) {
        this.soTaiKhoan = soTaiKhoan;
    }
    
    @Override
    public void thanhToan(double soTien) {
        System.out.println("Thanh toán qua thẻ " + soTaiKhoan + ": " + soTien + " VND");
    }
}

public class OnlinePayment implements Payment {
    private String email;
    
    public OnlinePayment(String email) {
        this.email = email;
    }
    
    @Override
    public void thanhToan(double soTien) {
        System.out.println("Thanh toán online qua email " + email + ": " + soTien + " VND");
    }
}

import java.util.ArrayList;

public class QuanLyThanhToan {
    private ArrayList<Payment> payments = new ArrayList<>();
    
    public void them(Payment p) {
        payments.add(p);
    }
    
    public void thanhToanTatCa(double soTien) {
        System.out.println("=== Thanh toán đơn hàng " + soTien + " VND ===");
        for (Payment p : payments) {
            p.thanhToan(soTien);  // Polymorphism
        }
    }
    
    public static void main(String[] args) {
        QuanLyThanhToan ql = new QuanLyThanhToan();
        ql.them(new CashPayment());
        ql.them(new CardPayment("1234-5678-9012"));
        ql.them(new OnlinePayment("user@email.com"));
        
        ql.thanhToanTatCa(500000);
    }
}
```

**Output:**
```
=== Thanh toán đơn hàng 500000.0 VND ===
Thanh toán tiền mặt: 500000.0 VND
Thanh toán qua thẻ 1234-5678-9012: 500000.0 VND
Thanh toán online qua email user@email.com: 500000.0 VND
```

---

### Bài 19: Polymorphism với Employee - tính tổng lương

**Đề bài:**

Tạo abstract class `Employee`:
- `hoTen` (String)
- Abstract method `double tinhLuong()`

Tạo `Developer` extends `Employee`:
- `luongCung` (double)
- Implement `tinhLuong()` = lương cứng

Tạo `Tester` extends `Employee`:
- `luongCung` (double)
- `soBug` (int) - số bug đã fix
- `bonusPerBug` (double)
- Implement `tinhLuong()` = lương cứng + số bug × bonus

Tạo `Manager` extends `Employee`:
- `luongCung` (double)
- `soNhanVien` (int)
- `bonusPerNV` (double)
- Implement `tinhLuong()` = lương cứng + số NV × bonus

Tạo class `CongTy`:
- ArrayList<Employee>
- Method `them(Employee e)`
- Method `tongLuong()` - tính tổng lương

**Đáp án:**

```java
public abstract class Employee {
    protected String hoTen;
    
    public Employee(String hoTen) {
        this.hoTen = hoTen;
    }
    
    public abstract double tinhLuong();
}

public class Developer extends Employee {
    private double luongCung;
    
    public Developer(String hoTen, double luongCung) {
        super(hoTen);
        this.luongCung = luongCung;
    }
    
    @Override
    public double tinhLuong() {
        return luongCung;
    }
}

public class Tester extends Employee {
    private double luongCung;
    private int soBug;
    private double bonusPerBug;
    
    public Tester(String hoTen, double luongCung, int soBug, double bonusPerBug) {
        super(hoTen);
        this.luongCung = luongCung;
        this.soBug = soBug;
        this.bonusPerBug = bonusPerBug;
    }
    
    @Override
    public double tinhLuong() {
        return luongCung + soBug * bonusPerBug;
    }
}

public class Manager extends Employee {
    private double luongCung;
    private int soNhanVien;
    private double bonusPerNV;
    
    public Manager(String hoTen, double luongCung, int soNhanVien, double bonusPerNV) {
        super(hoTen);
        this.luongCung = luongCung;
        this.soNhanVien = soNhanVien;
        this.bonusPerNV = bonusPerNV;
    }
    
    @Override
    public double tinhLuong() {
        return luongCung + soNhanVien * bonusPerNV;
    }
}

import java.util.ArrayList;

public class CongTy {
    private ArrayList<Employee> employees = new ArrayList<>();
    
    public void them(Employee e) {
        employees.add(e);
    }
    
    public double tongLuong() {
        double tong = 0;
        for (Employee e : employees) {
            tong += e.tinhLuong();  // Polymorphism
        }
        return tong;
    }
    
    public static void main(String[] args) {
        CongTy cty = new CongTy();
        cty.them(new Developer("Nguyễn A", 20000000));
        cty.them(new Tester("Trần B", 15000000, 50, 100000));
        cty.them(new Manager("Lê C", 25000000, 10, 500000));
        
        System.out.println("Tổng lương công ty: " + cty.tongLuong() + " VND");
    }
}
```

---

### Bài 20: Polymorphism với Logger - Project cuối cùng

**Đề bài:**

Tạo interface `Logger`:
- `void log(String message)`

Tạo `FileLogger` implements `Logger`:
- `void log(String message)` - in "[FILE] message"

Tạo `ConsoleLogger` implements `Logger`:
- `void log(String message)` - in "[CONSOLE] message"

Tạo `DatabaseLogger` implements `Logger`:
- `void log(String message)` - in "[DATABASE] message"

Tạo class `Application`:
- ArrayList<Logger>
- Method `addLogger(Logger l)`
- Method `logAll(String message)` - gọi log cho tất cả

**Đáp án:**

```java
public interface Logger {
    void log(String message);
}

public class FileLogger implements Logger {
    @Override
    public void log(String message) {
        System.out.println("[FILE] " + message);
    }
}

public class ConsoleLogger implements Logger {
    @Override
    public void log(String message) {
        System.out.println("[CONSOLE] " + message);
    }
}

public class DatabaseLogger implements Logger {
    @Override
    public void log(String message) {
        System.out.println("[DATABASE] " + message);
    }
}

import java.util.ArrayList;

public class Application {
    private ArrayList<Logger> loggers = new ArrayList<>();
    
    public void addLogger(Logger logger) {
        loggers.add(logger);
    }
    
    public void logAll(String message) {
        for (Logger logger : loggers) {
            logger.log(message);  // Polymorphism
        }
    }
    
    public static void main(String[] args) {
        Application app = new Application();
        
        // Thêm nhiều loại logger
        app.addLogger(new FileLogger());
        app.addLogger(new ConsoleLogger());
        app.addLogger(new DatabaseLogger());
        
        // Log một message - tất cả logger đều nhận được
        System.out.println("=== Application started ===");
        app.logAll("User logged in successfully");
        
        System.out.println("\n=== User performed action ===");
        app.logAll("User created a new post");
    }
}
```

**Output:**
```
=== Application started ===
[FILE] User logged in successfully
[CONSOLE] User logged in successfully
[DATABASE] User logged in successfully

=== User performed action ===
[FILE] User created a new post
[CONSOLE] User created a new post
[DATABASE] User created a new post
```

---

## TỔNG KẾT

```
┌─────────────────────────────────────────────────────────────────┐
│                    📝 TỔNG KẾT BÀI TẬP                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  NHÓM 1: CLASS CƠ BẢN                                         │
│  ├── Bài 1-5: Tạo class, constructor, getter/setter             │
│  └── Luyện tập: Đóng gói (encapsulation)                      │
│                                                                 │
│  NHÓM 2: KẾ THỪA                                              │
│  ├── Bài 6-10: extends, super(), override                      │
│  └── Luyện tập: Tái sử dụng code, quan hệ IS-A                 │
│                                                                 │
│  NHÓM 3: INTERFACE & ABSTRACT                                  │
│  ├── Bài 11-15: implements, extends (abstract)                 │
│  └── Luyện tập: Contract, abstraction                         │
│                                                                 │
│  NHÓM 4: POLYMORPHISM                                         │
│  ├── Bài 16-20: Đa hình, ArrayList<BaseClass>                 │
│  └── Luyện tập: Một interface, nhiều implementation           │
│                                                                 │
│  KEY CONCEPTS:                                                │
│  ✓ Encapsulation: private + getter/setter                     │
│  ✓ Inheritance: extends, super()                               │
│  ✓ Abstraction: abstract class, interface                     │
│  ✓ Polymorphism: cùng method, khác behavior                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## MẸO KHI LÀM BÀI TẬP OOP

```
┌─────────────────────────────────────────────────────────────────┐
│                    💡 MẸO KHI LÀM BÀI                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. ĐỌC KỸ ĐỀ BÀI                                            │
│     ├── Xác định class nào là cha, class nào là con          │
│     ├── Xác định relationship (IS-A, HAS-A)                  │
│     └── Xác định method nào là abstract/concrete             │
│                                                                 │
│  2. BẮT ĐẦU TỪ LỚP CHA                                       │
│     ├── Viết lớp cha trước                                    │
│     ├── Xác định method chung                                │
│     └── Sau đó viết lớp con kế thừa                          │
│                                                                 │
│  3. ĐẢM BẢO ENCAPSULATION                                    │
│     ├── Thuộc tính: private                                   │
│     ├── Getter/Setter: public                                 │
│     └── Constructor: public                                   │
│                                                                 │
│  4. DÙNG @Override KHI GHI ĐÈ                                │
│     └── Giúp compiler phát hiện lỗi                          │
│                                                                 │
│  5. TEST SAU KHI VIẾT XONG                                   │
│     └── Viết main() để test từng class                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

> **📝 Ghi chú:**
> - Tất cả code trên viết bằng **Java**
> - Bạn có thể chuyển sang ngôn ngữ khác (Python, C++, C#) nếu muốn
> - Hãy tự thực hành, không chỉ đọc đáp án
> - Thử thêm tính năng riêng để hiểu sâu hơn
