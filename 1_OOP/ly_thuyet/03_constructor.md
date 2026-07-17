# CONSTRUCTOR - HÀM TẠO TRONG JAVA

## 📖 MỤC LỤC
1. [Tổng quan Constructor](#tổng-quan-constructor)
2. [Các loại Constructor](#các-loại-constructor)
3. [This Keyword](#this-keyword)
4. [Quy tắc quan trọng](#quy-tắc-quan-trọng)
5. [Ví dụ tổng hợp](#ví-dụ-tổng-hợp)

---

## Tổng quan Constructor

### 📝 Định nghĩa

**Constructor** là một **phương thức đặc biệt** được gọi **tự động** khi một object được tạo bằng từ khóa `new`. Mục đích của nó là **khởi tạo (initialize) các thuộc tính** của object.

### 🎯 Đặc điểm của Constructor

```
┌─────────────────────────────────────────────────────────────┐
│                   CONSTRUCTOR                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ✅ Có tên TRÙNG VỚI tên Class                             │
│   ✅ KHÔNG có kiểu trả về (không void, không int,...)        │
│   ✅ Được gọi TỰ ĐỘNG khi dùng new                          │
│   ✅ Dùng để khởi tạo giá trị ban đầu                       │
│   ⚠️ Có thể nạp chồng (overloading)                        │
│   ⚠️ Nếu không khai báo, compiler sẽ tạo default constructor│
│                                                             │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                                                     │   │
│   │   public class SinhVien {                          │   │
│   │       String name;                                  │   │
│   │                                                     │   │
│   │       // 👇 ĐÂY LÀ CONSTRUCTOR                      │   │
│   │       public SinhVien() {                           │   │
│   │           name = "Unknown";                         │   │
│   │       }                                             │   │
│   │   }                                                 │   │
│   │                                                     │   │
│   │   // Gọi constructor khi tạo object:               │   │
│   │   SinhVien sv = new SinhVien();  // ← Constructor   │   │
│   │                                                     │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔧 Constructor vs Method thường

| Tiêu chí | Constructor | Method thường |
|----------|-------------|---------------|
| **Tên** | Trùng với tên Class | Tùy ý đặt |
| **Kiểu trả về** | Không có | Có (void, int, String...) |
| **Mục đích** | Khởi tạo object | Thực hiện hành động |
| **Gọi** | Tự động khi `new` | Qua object.method() |
| **Override** | Không | Có |

---

## Các loại Constructor

### 1. Default Constructor (Constructor không tham số)

```java
public class Student {
    private String name;
    private int age;
    
    // ═══════════════════════════════════════════════
    // DEFAULT CONSTRUCTOR
    // Compiler sẽ tự tạo nếu không khai báo gì
    // ═══════════════════════════════════════════════
    public Student() {
        // Khởi tạo với giá trị mặc định
        this.name = "No Name";
        this.age = 0;
        System.out.println("Default Constructor được gọi!");
    }
    
    public void display() {
        System.out.println("Name: " + name + ", Age: " + age);
    }
}

// Sử dụng:
Student s1 = new Student();  // Gọi default constructor
s1.display();
// Output:
// Default Constructor được gọi!
// Name: No Name, Age: 0
```

### 2. Parameterized Constructor (Constructor có tham số)

```java
public class Student {
    private String name;
    private int age;
    private double gpa;
    
    // ═══════════════════════════════════════════════
    // PARAMETERIZED CONSTRUCTOR
    // Cho phép khởi tạo với giá trị tùy chỉnh
    // ═══════════════════════════════════════════════
    
    // Constructor 1: name và age
    public Student(String name, int age) {
        this.name = name;
        this.age = age;
        this.gpa = 0.0;  // Giá trị mặc định
    }
    
    // Constructor 2: name, age, gpa
    public Student(String name, int age, double gpa) {
        this.name = name;
        this.age = age;
        this.gpa = gpa;
    }
    
    // Constructor 3: chỉ name
    public Student(String name) {
        this.name = name;
        this.age = 18;   // Giá trị mặc định
        this.gpa = 0.0;
    }
    
    public void display() {
        System.out.println("Name: " + name + ", Age: " + age + ", GPA: " + gpa);
    }
}

// Sử dụng:
Student s1 = new Student("Nguyễn A", 20);
Student s2 = new Student("Trần B", 21, 3.5);
Student s3 = new Student("Lê C");

s1.display();  // Name: Nguyễn A, Age: 20, GPA: 0.0
s2.display();  // Name: Trần B, Age: 21, GPA: 3.5
s3.display();  // Name: Lê C, Age: 18, GPA: 0.0
```

### 3. Copy Constructor (Constructor sao chép)

```java
public class Point {
    private int x;
    private int y;
    
    // ═══════════════════════════════════════════════
    // PARAMETERIZED CONSTRUCTOR
    // ═══════════════════════════════════════════════
    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
    
    // ═══════════════════════════════════════════════
    // COPY CONSTRUCTOR
    // Tạo object mới từ object đã có
    // ═══════════════════════════════════════════════
    public Point(Point other) {
        this.x = other.x;
        this.y = other.y;
    }
    
    public void display() {
        System.out.println("Point(" + x + ", " + y + ")");
    }
}

// Sử dụng:
Point p1 = new Point(10, 20);
Point p2 = new Point(p1);  // Copy từ p1

System.out.println("p1: ");
p1.display();  // Point(10, 20)

System.out.println("p2 (copy từ p1): ");
p2.display();  // Point(10, 20)

// ⚠️ p1 và p2 là 2 objects khác nhau
p1.display();
p2.display();
```

---

## This Keyword

### 📝 Định nghĩa

`this` là một **tham chiếu (reference)** trỏ đến **object hiện tại** của class. Nó được sử dụng để:

```
┌─────────────────────────────────────────────────────────────┐
│                      THIS KEYWORD                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1. Phân biệt biến instance và tham số cùng tên            │
│   2. Gọi constructor khác trong cùng class                 │
│   3. Truyền object hiện tại như tham số                    │
│   4. Truy cập phương thức của object hiện tại              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔧 Sử dụng 1: Phân biệt biến instance và tham số

```java
public class Person {
    private String name;    // Instance variable
    private int age;        // Instance variable
    
    // ⚠️ Parameter cùng tên với instance variable
    public Person(String name, int age) {
        // Dùng this.name để phân biệt
        this.name = name;      // this.name = instance variable
                                // name    = tham số
        
        this.age = age;         // this.age = instance variable
                                // age     = tham số
    }
    
    // Nếu không dùng this:
    // name = name;  // ← Cả 2 đều tham chiếu đến tham số!
    //                  Kết quả: instance variable không được gán
    
    public void display() {
        System.out.println("Name: " + this.name);  // Có thể bỏ this
        System.out.println("Age: " + this.age);    // nhưng nên dùng
    }
}
```

**Minh họa:**

```
┌─────────────────────────────────────────────────────────────┐
│           this phân biệt INSTANCE vs PARAMETER              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Person(String name, int age) {                            │
│       │                │                                    │
│       │                └── Tham số (local)                   │
│       │                                                   │
│       └── Instance variable (class level)                   │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐    │
│   │            INSTANCE VARIABLE                        │    │
│   │   this.name ────────▶ ["Nguyễn Văn A"]             │    │
│   │   this.age  ────────▶ [25]                         │    │
│   └─────────────────────────────────────────────────────┘    │
│                          │                                   │
│   ┌─────────────────────────────────────────────────────┐    │
│   │            LOCAL VARIABLE (Parameter)                │    │
│   │   name ─────────────▶ ["Trần Thị B"]               │    │
│   │   age  ─────────────▶ [22]                         │    │
│   └─────────────────────────────────────────────────────┘    │
│                                                             │
│   this.name = name;  // Gán "Trần Thị B" vào instance       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔧 Sử dụng 2: Gọi constructor khác (Constructor Chaining)

```java
public class Employee {
    private String name;
    private int age;
    private double salary;
    private String department;
    
    // ═══════════════════════════════════════════════
    // CONSTRUCTOR 1: Đầy đủ tham số
    // ═══════════════════════════════════════════════
    public Employee(String name, int age, double salary, String department) {
        this.name = name;
        this.age = age;
        this.salary = salary;
        this.department = department;
    }
    
    // ═══════════════════════════════════════════════
    // CONSTRUCTOR 2: name, age, salary
    // Gọi Constructor 1 với department mặc định
    // ═══════════════════════════════════════════════
    public Employee(String name, int age, double salary) {
        this(name, age, salary, "General");  // Gọi constructor 1
        // ⚠️ this() phải là dòng đầu tiên!
    }
    
    // ═══════════════════════════════════════════════
    // CONSTRUCTOR 3: name, age
    // Gọi Constructor 2
    // ═══════════════════════════════════════════════
    public Employee(String name, int age) {
        this(name, age, 5000000);  // Gọi constructor 2
    }
    
    // ═══════════════════════════════════════════════
    // CONSTRUCTOR 4: Không tham số
    // Gọi Constructor 3
    // ═══════════════════════════════════════════════
    public Employee() {
        this("Unknown", 18);  // Gọi constructor 3
    }
    
    public void display() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Salary: " + salary);
        System.out.println("Department: " + department);
    }
}
```

**Minh họa Constructor Chaining:**

```
┌─────────────────────────────────────────────────────────────┐
│                  CONSTRUCTOR CHAINING                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Employee()                                                 │
│       │                                                      │
│       ├── this("Unknown", 18) ──▶ Employee(name, age)       │
│       │                                   │                  │
│       │                                   ├── this(name,     │
│       │                                   │   age, 5000000)  │
│       │                                   │         │       │
│       │                                   │         ├──     │
│       │                                   │         │       │
│       │                                   │         ▼       │
│       │                                   │   Employee(name,│
│       │                                   │   age, salary,   │
│       │                                   │   department)   │
│       │                                   │         │       │
│       │                                   │         └──     │
│       │                                   │             │   │
│       └── (tiếp tục xử lý)                │             ▼   │
│                                            │    [Đây là nơi  │
│                                            │    xử lý thực  │
│                                            │    sự cuối)     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔧 Sử dụng 3: Truyền object hiện tại như tham số

```java
public class Person {
    private String name;
    private int age;
    
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    // Truyền this như tham số cho method khác
    public boolean isOlderThan(Person other) {
        return this.age > other.age;
    }
    
    // Truyền this cho method của class khác
    public void printTo(Printer printer) {
        printer.print(this);  // Truyền chính mình cho printer
    }
}

public class Printer {
    public void print(Person p) {
        System.out.println("Printing: " + p.name + ", " + p.age);
    }
}

// Sử dụng:
Person p1 = new Person("A", 25);
Person p2 = new Person("B", 30);
Printer printer = new Printer();

p1.isOlderThan(p2);    // false
p1.printTo(printer);   // Printing: A, 25
```

---

## Quy tắc quan trọng

### 📊 Tóm tắt các quy tắc

```
┌─────────────────────────────────────────────────────────────┐
│                  QUY TẮC CONSTRUCTOR                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1️⃣  Constructor phải cùng tên với Class                   │
│   2️⃣  Constructor KHÔNG có kiểu trả về                    │
│   3️⃣  Một class có thể có nhiều constructors (overloading)│
│   4️⃣  Constructor đầu tiên được gọi phải là this() hoặc   │
│       super() (nếu có)                                      │
│   5️⃣  this() và super() phải là dòng đầu tiên              │
│   6️⃣  Nếu không khai báo constructor, compiler tạo default │
│   7️⃣  Constructor không thể bị override                   │
│   8️⃣  Constructor có thể gọi constructor khác qua this() │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### ⚠️ Lỗi thường gặp

```java
public class Example {
    private int value;
    
    // ❌ SAI: Constructor không có kiểu trả về
    // public int Example() { ... }
    
    // ✅ ĐÚNG
    public Example(int value) {
        this.value = value;
    }
    
    // ❌ SAI: this() phải là dòng đầu tiên
    // public Example() {
    //     System.out.println("Xin chào");
    //     this("Unknown");  // ❌ Lỗi!
    // }
    
    // ✅ ĐÚNG
    public Example() {
        this("Unknown");  // ✅ Dòng đầu tiên
        System.out.println("Xin chào");
    }
}
```

---

## Ví dụ tổng hợp

```java
// ═══════════════════════════════════════════════════════════
// VÍ DỤ TỔNG HỢP: Quản lý Sách
// ═══════════════════════════════════════════════════════════

public class Book {
    // ──────────────────────────────────────────────
    // THUỘC TÍNH
    // ──────────────────────────────────────────────
    private String title;
    private String author;
    private double price;
    private int quantity;
    
    // Static - đếm số sách
    private static int bookCount = 0;
    
    // ──────────────────────────────────────────────
    // CONSTRUCTORS
    // ──────────────────────────────────────────────
    
    // Constructor 1: Đầy đủ tham số
    public Book(String title, String author, double price, int quantity) {
        this.title = title;
        this.author = author;
        this.price = price;
        this.quantity = quantity;
        bookCount++;
    }
    
    // Constructor 2: title, author, price
    public Book(String title, String author, double price) {
        this(title, author, price, 1);  // Gọi constructor 1
    }
    
    // Constructor 3: title, author
    public Book(String title, String author) {
        this(title, author, 0.0);  // Gọi constructor 2
    }
    
    // Constructor 4: Default
    public Book() {
        this("Unknown Title", "Unknown Author");  // Gọi constructor 3
    }
    
    // ──────────────────────────────────────────────
    // PHƯƠNG THỨC
    // ──────────────────────────────────────────────
    
    // Tính tổng giá trị
    public double getTotalValue() {
        return price * quantity;
    }
    
    // Hiển thị thông tin
    public void display() {
        System.out.println("═══════════════════════════");
        System.out.println("Tiêu đề: " + title);
        System.out.println("Tác giả: " + author);
        System.out.println("Giá: " + price + " VND");
        System.out.println("Số lượng: " + quantity);
        System.out.println("Tổng giá trị: " + getTotalValue() + " VND");
        System.out.println("═══════════════════════════");
    }
    
    // Static getter
    public static int getBookCount() {
        return bookCount;
    }
}

// ═══════════════════════════════════════════════════════════
// CLASS SỬ DỤNG
// ═══════════════════════════════════════════════════════════

public class Library {
    public static void main(String[] args) {
        System.out.println("=== VÍ DỤ CONSTRUCTOR ===\n");
        
        // Tạo sách với đầy đủ tham số
        Book book1 = new Book("Đắc Nhân Tâm", "Dale Carnegie", 150000, 5);
        book1.display();
        
        System.out.println();
        
        // Tạo sách với 3 tham số
        Book book2 = new Book("Nhà Giả Kim", "Paulo Coelho", 120000);
        book2.display();
        
        System.out.println();
        
        // Tạo sách với 2 tham số
        Book book3 = new Book("Tội Ác Và Hình Phạt", "Dostoevsky");
        book3.display();
        
        System.out.println();
        
        // Tạo sách default
        Book book4 = new Book();
        book4.display();
        
        System.out.println();
        
        // Số lượng sách
        System.out.println("Tổng số sách đã tạo: " + Book.getBookCount());
    }
}
```

**Output:**

```
=== VÍ DỤ CONSTRUCTOR ===

═══════════════════════════
Tiêu đề: Đắc Nhân Tâm
Tác giả: Dale Carnegie
Giá: 150000.0 VND
Số lượng: 5
Tổng giá trị: 750000.0 VND
═══════════════════════════

═══════════════════════════
Tiêu đề: Nhà Giả Kim
Tác giả: Paulo Coelho
Giá: 120000.0 VND
Số lượng: 1
Tổng giá trị: 120000.0 VND
═══════════════════════════

═══════════════════════════
Tiêu đề: Tội Ác Và Hình Phạt
Tác giả: Dostoevsky
Giá: 0.0 VND
Số lượng: 1
Tổng giá trị: 0.0 VND
═══════════════════════════

═══════════════════════════
Tiêu đề: Unknown Title
Tác giả: Unknown Author
Giá: 0.0 VND
Số lượng: 1
Tổng giá trị: 0.0 VND
═══════════════════════════

Tổng số sách đã tạo: 4
```

---

## Bảng tóm tắt

| Loại | Mô tả | Ví dụ |
|------|-------|-------|
| **Default** | Không tham số, giá trị mặc định | `new Student()` |
| **Parameterized** | Có tham số, khởi tạo tùy chỉnh | `new Student("A", 20)` |
| **Copy** | Tạo bản sao từ object khác | `new Student(otherStudent)` |

| `this` usage | Mô tả |
|--------------|-------|
| `this.variable` | Phân biệt instance var với parameter |
| `this()` | Gọi constructor khác trong class |
| `this.method()` | Gọi method trên object hiện tại |
| `return this` | Trả về object hiện tại |

---

**📝 Ghi nhớ:**
1. Constructor = phương thức đặc biệt để khởi tạo object
2. Constructor trùng tên với class, không có kiểu trả về
3. `this` dùng để phân biệt biến instance với tham số cùng tên
4. `this()` dùng để gọi constructor khác (phải là dòng đầu tiên)
5. Constructor chaining giúp tái sử dụng code

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
