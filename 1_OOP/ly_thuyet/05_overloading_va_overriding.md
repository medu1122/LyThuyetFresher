# OVERLOADING VÀ OVERRIDING

## 📖 MỤC LỤC
1. [Tổng quan](#tổng-quan)
2. [Overloading (Nạp chồng)](#1-overloading-nạp-chồng)
3. [Overriding (Ghi đè)](#2-overriding-ghi-đè)
4. [So sánh Overloading vs Overriding](#3-so-sánh-overloading-vs-overriding)
5. [Ví dụ tổng hợp](#4-ví-dụ-tổng-hợp)

---

## Tổng quan

Trong lập trình hướng đối tượng, **Overloading** và **Overriding** là hai khái niệm quan trọng về đa hình (Polymorphism).

```
┌─────────────────────────────────────────────────────────────┐
│                    POLYMORPHISM                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │                  POLYMORPHISM                        │  │
│   │                                                     │  │
│   │    "Một tên, nhiều hình thức hoạt động"              │  │
│   │                                                     │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   ┌────────────────────────┐   ┌────────────────────────┐  │
│   │   COMPILE TIME         │   │     RUNTIME            │  │
│   │   (Static Binding)     │   │    (Dynamic Binding)    │  │
│   │                        │   │                         │  │
│   │   OVERLOADING          │   │     OVERRIDING          │  │
│   │   ────────────         │   │     ────────────         │  │
│   │   • Cùng tên           │   │     • Cùng signature    │  │
│   │   • Khác tham số       │   │     • Lớp khác nhau     │  │
│   │   • Quyết định lúc     │   │     • Quyết định lúc    │  │
│   │     COMPILE            │   │       RUN TIME          │  │
│   │   • Java: methods,     │   │     • Virtual method    │  │
│   │     constructors       │   │       invocation         │  │
│   └────────────────────────┘   └────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 1. OVERLOADING (Nạp chồng)

### 📝 Định nghĩa

**Overloading** (Nạp chồng) xảy ra khi trong **cùng một class** có **nhiều phương thức cùng tên** nhưng **khác nhau về tham số** (khác số lượng, khác kiểu, hoặc khác thứ tự).

**Quyết định gọi phương thức nào xảy ra tại thời điểm COMPILE.**

### 🎯 Điều kiện để Overloading

```
┌─────────────────────────────────────────────────────────────┐
│           ĐIỀU KIỆN OVERLOADING                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Cùng một Class:       ✅ Bắt buộc                          │
│   Cùng tên method:      ✅ Bắt buộc                          │
│   Khác tham số:         ✅ Bắt buộc                          │
│   Khác kiểu trả về:     ❌ Không bắt buộc (nhưng được)       │
│   Khác access modifier: ❌ Không quan trọng                  │
│                                                             │
│   → Chỉ cần: CÙNG CLASS + CÙNG TÊN + KHÁC THAM SỐ           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔧 Các loại Overloading

#### 1.1. Khác số lượng tham số

```java
public class Calculator {
    
    // Method 1: Không tham số
    public int add() {
        return 0;
    }
    
    // Method 2: 2 tham số
    public int add(int a, int b) {
        return a + b;
    }
    
    // Method 3: 3 tham số
    public int add(int a, int b, int c) {
        return a + b + c;
    }
}

// Sử dụng:
Calculator calc = new Calculator();
calc.add();           // Gọi method 1
calc.add(1, 2);       // Gọi method 2
calc.add(1, 2, 3);    // Gọi method 3
```

#### 1.2. Khác kiểu tham số

```java
public class Printer {
    
    // Method 1: In số nguyên
    public void print(int value) {
        System.out.println("Integer: " + value);
    }
    
    // Method 2: In chuỗi
    public void print(String value) {
        System.out.println("String: " + value);
    }
    
    // Method 3: In số thực
    public void print(double value) {
        System.out.println("Double: " + value);
    }
    
    // Method 4: In boolean
    public void print(boolean value) {
        System.out.println("Boolean: " + value);
    }
}

// Sử dụng:
Printer printer = new Printer();
printer.print(42);           // Integer: 42
printer.print("Hello");      // String: Hello
printer.print(3.14);         // Double: 3.14
printer.print(true);         // Boolean: true
```

#### 1.3. Khác thứ tự tham số

```java
public class Person {
    
    // Method 1: name trước, age sau
    public void introduce(String name, int age) {
        System.out.println("Tôi tên " + name + ", " + age + " tuổi");
    }
    
    // Method 2: age trước, name sau
    public void introduce(int age, String name) {
        System.out.println("Tôi tên " + name + ", " + age + " tuổi");
    }
}

// Sử dụng:
Person p = new Person();
p.introduce("Nguyễn A", 25);    // Tôi tên Nguyễn A, 25 tuổi
p.introduce(25, "Nguyễn A");    // Tôi tên Nguyễn A, 25 tuổi
```

#### 1.4. Constructor Overloading

```java
public class Student {
    private String name;
    private int age;
    private double gpa;
    
    // Constructor 1: Default
    public Student() {
        this.name = "Unknown";
        this.age = 18;
        this.gpa = 0.0;
    }
    
    // Constructor 2: name, age
    public Student(String name, int age) {
        this.name = name;
        this.age = age;
        this.gpa = 0.0;
    }
    
    // Constructor 3: name, age, gpa
    public Student(String name, int age, double gpa) {
        this.name = name;
        this.age = age;
        this.gpa = gpa;
    }
}

// Sử dụng:
Student s1 = new Student();                      // Constructor 1
Student s2 = new Student("A", 20);              // Constructor 2
Student s3 = new Student("B", 21, 3.5);         // Constructor 3
```

### 📊 Minh họa Compile Time Resolution

```
┌─────────────────────────────────────────────────────────────┐
│           OVERLOADING - COMPILE TIME RESOLUTION             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Compiler quyết định gọi method nào:                      │
│                                                             │
│   Calculator calc = new Calculator();                        │
│   calc.add(1, 2);                                           │
│                                                             │
│   ↓                                                         │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │  Bước 1: Tìm tất cả methods tên "add" trong class    │  │
│   │  Bước 2: Kiểm tra số lượng & kiểu tham số          │  │
│   │  Bước 3: Chọn method phù hợp nhất                   │  │
│   │  Bước 4: Thay thế tại compile time                   │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │   add()              → Không match (0 tham số)       │  │
│   │   add(int, int)      → ✅ MATCH!                      │  │
│   │   add(int, int, int) → Không match (3 tham số)       │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   Kết quả: Gọi add(int, int) tại COMPILE TIME              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. OVERRIDING (Ghi đè)

### 📝 Định nghĩa

**Overriding** (Ghi đè) xảy ra khi lớp **con (subclass)** định nghĩa lại **phương thức đã có trong lớp cha (parent)** với cùng **signature** (tên, tham số, kiểu trả về).

**Quyết định gọi phương thức nào xảy ra tại thời điểm RUN TIME.**

### 🎯 Điều kiện để Overriding

```
┌─────────────────────────────────────────────────────────────┐
│           ĐIỀU KIỆN OVERRIDING                             │
├─────────────────────────────────────────────────────────────┤
                                                             │
│   Cùng tên method:        ✅ Bắt buộc                        │
│   Cùng tham số:           ✅ Bắt buộc                        │
│   Cùng kiểu trả về:       ✅ Bắt buộc                        │
│   Lớp khác nhau:          ✅ Bắt buộc (inheritance)          │
│   Access modifier:         ✅ Phải >= lớp cha                │
│   Exception:               ⚠️ Phải <= hoặc same             │
│                                                             │
│   ══════════════════════════════════════════════════════   │
│   Lưu ý:                                                    │
│   • Static method không thể override (sẽ bị hide)         │
│   • Private method không thể override                      │
│   • Final method không thể override                        │
│   ══════════════════════════════════════════════════════   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔧 Ví dụ Overriding

```java
// ═══════════════════════════════════════════════════════════
// PARENT CLASS - Animal
// ═══════════════════════════════════════════════════════════

public class Animal {
    protected String name;
    
    public Animal(String name) {
        this.name = name;
    }
    
    // Phương thức để overriding
    public void makeSound() {
        System.out.println(name + " đang phát ra âm thanh!");
    }
    
    // Phương thức thông thường
    public void eat() {
        System.out.println(name + " đang ăn...");
    }
    
    // Getter
    public String getName() {
        return name;
    }
}

// ═══════════════════════════════════════════════════════════
// CHILD CLASS - Dog (Overriding makeSound)
// ═══════════════════════════════════════════════════════════

class Dog extends Animal {
    
    public Dog(String name) {
        super(name);
    }
    
    // ═══════════════════════════════════════════════
    // OVERRIDING - Ghi đè phương thức của lớp cha
    // ═══════════════════════════════════════════════
    @Override
    public void makeSound() {
        System.out.println(name + " nói: G�AU! G�AU!");
    }
    
    // Thêm phương thức riêng
    public void fetch() {
        System.out.println(name + " đang đi lấy bóng!");
    }
}

// ═══════════════════════════════════════════════════════════
// CHILD CLASS - Cat (Overriding makeSound)
// ═══════════════════════════════════════════════════════════

class Cat extends Animal {
    
    public Cat(String name) {
        super(name);
    }
    
    @Override
    public void makeSound() {
        System.out.println(name + " nói: MEOW! MEOW!");
    }
    
    public void scratch() {
        System.out.println(name + " đang cào mèo!");
    }
}

// ═══════════════════════════════════════════════════════════
// CHILD CLASS - Bird (Overriding makeSound)
// ═══════════════════════════════════════════════════════════

class Bird extends Animal {
    
    public Bird(String name) {
        super(name);
    }
    
    @Override
    public void makeSound() {
        System.out.println(name + " hót: CHÍP! CHÍP!");
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("=== OVERRIDING DEMO ===\n");
        
        // ──────────────────────────────────────────────
        // Tạo objects
        // ──────────────────────────────────────────────
        Animal generic = new Animal("Động vật");
        Dog dog = new Dog("Buddy");
        Cat cat = new Cat("Whiskers");
        Bird bird = new Bird("Tweety");
        
        // ──────────────────────────────────────────────
        // Gọi trực tiếp
        // ──────────────────────────────────────────────
        System.out.println("--- Gọi trực tiếp ---");
        generic.makeSound();  // Animal: Động vật đang phát ra âm thanh!
        dog.makeSound();       // Dog: Buddy nói: G�AU! G�AU!
        cat.makeSound();       // Cat: Whiskers nói: MEOW! MEOW!
        bird.makeSound();       // Bird: Tweety hót: CHÍP! CHÍP!
        
        // ──────────────────────────────────────────────
        // POLYMORPHISM - Gọi qua tham chiếu lớp cha
        // ──────────────────────────────────────────────
        System.out.println("\n--- Polymorphism ---");
        
        Animal[] animals = new Animal[4];
        animals[0] = generic;
        animals[1] = dog;      // Upcasting ngầm định
        animals[2] = cat;      // Upcasting ngầm định
        animals[3] = bird;     // Upcasting ngầm định
        
        for (Animal animal : animals) {
            // Tại RUNTIME, JVM quyết định gọi phương thức nào
            animal.makeSound();
        }
        
        // ──────────────────────────────────────────────
        // Ví dụ với Method Parameter
        // ──────────────────────────────────────────────
        System.out.println("\n--- Method với Parameter ---");
        
        makeAnimalSpeak(generic);  // Animal
        makeAnimalSpeak(dog);      // Dog
        makeAnimalSpeak(cat);      // Cat
    }
    
    // Phương thức nhận Animal nhưng thực tế có thể là Dog, Cat...
    public static void makeAnimalSpeak(Animal animal) {
        System.out.print(animal.getName() + ": ");
        animal.makeSound();  // Gọi phương thức của object thực tế
    }
}
```

**Output:**

```
=== OVERRIDING DEMO ===

--- Gọi trực tiếp ---
Động vật đang phát ra âm thanh!
Buddy nói: G�AU! G�AU!
Whiskers nói: MEOW! MEOW!
Tweety hót: CHÍP! CHÍP!

--- Polymorphism ---
Động vật đang phát ra âm thanh!
Buddy nói: G�AU! G�AU!
Whiskers nói: MEOW! MEOW!
Tweety hót: CHÍP! CHÍP!

--- Method với Parameter ---
Động vật: Động vật đang phát ra âm thanh!
Buddy: Buddy nói: G�AU! G�AU!
Whiskers: Whiskers nói: MEOW! MEOW!
```

### 📊 Minh họa Runtime Polymorphism

```
┌─────────────────────────────────────────────────────────────┐
│           OVERRIDING - RUNTIME POLYMORPHISM                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Animal[] animals = new Animal[4];                         │
│   animals[0] = generic;    // Object: Animal               │
│   animals[1] = dog;        // Object: Dog                   │
│   animals[2] = cat;        // Object: Cat                   │
│   animals[3] = bird;       // Object: Bird                  │
│                                                             │
│   for (Animal animal : animals) {                            │
│       animal.makeSound();  // ← Gọi method của object?     │
│   }                                                         │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │                 MEMORY                               │  │
│   │                                                      │  │
│   │   animals[0] ────▶ ┌────────────────────┐            │  │
│   │   (Animal ref)    │    Animal Object    │            │  │
│   │                   │  makeSound() {      │            │  │
│   │                   │    "Âm thanh!" }     │            │  │
│   │                   └────────────────────┘            │  │
│   │                                                      │  │
│   │   animals[1] ────▶ ┌────────────────────┐            │  │
│   │   (Animal ref)    │    Dog Object       │            │  │
│   │                   │  makeSound() {      │            │  │
│   │                   │    "G�AU G�AU!" }     │            │  │
│   │                   └────────────────────┘            │  │
│   │                                                      │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   Kết quả:                                                  │
│   • animals[0].makeSound() → Animal version (COMPILE)      │
│   • animals[1].makeSound() → Dog version (RUNTIME) ⭐       │
│   • animals[2].makeSound() → Cat version (RUNTIME) ⭐       │
│   • animals[3].makeSound() → Bird version (RUNTIME) ⭐      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔧 Overriding với Access Modifier

```java
public class Parent {
    // public method
    public void publicMethod() {
        System.out.println("Parent: publicMethod");
    }
    
    // protected method
    protected void protectedMethod() {
        System.out.println("Parent: protectedMethod");
    }
}

class Child extends Parent {
    
    // ✅ Overriding với public (>= protected)
    @Override
    public void protectedMethod() {
        System.out.println("Child: protectedMethod (overridden)");
    }
    
    // ❌ Lỗi! Không thể giảm access modifier
    // @Override
    // void protectedMethod() {  // default < protected ❌
    //     System.out.println("Lỗi!");
    // }
}
```

### 🔧 Super keyword trong Overriding

```java
public class Parent {
    public void display() {
        System.out.println("Parent display()");
    }
}

class Child extends Parent {
    @Override
    public void display() {
        // Gọi phương thức của lớp cha
        super.display();
        
        // Thêm code của lớp con
        System.out.println("Child display()");
    }
}

// Sử dụng:
Child c = new Child();
c.display();

// Output:
// Parent display()
// Child display()
```

---

## 3. SO SÁNH OVERLOADING VS OVERRIDING

### 📊 Bảng so sánh đầy đủ

| Tiêu chí | Overloading | Overriding |
|----------|-------------|------------|
| **Tên gọi khác** | Compile-time Polymorphism | Runtime Polymorphism |
| **Binding** | Static (Early binding) | Dynamic (Late binding) |
| **Quyết định** | Tại COMPILE TIME | Tại RUN TIME |
| **Vị trí** | Trong cùng Class | Giữa Class cha và Class con |
| **Tên method** | Cùng tên | Cùng tên |
| **Tham số** | **Khác nhau** | **Giống nhau** |
| **Kiểu trả về** | Có thể khác | Phải giống hoặc covariant |
| **Access modifier** | Không quan trọng | Phải >= lớp cha |
| **Exception** | Không giới hạn | Phải <= hoặc same |
| **Từ khóa `@Override`** | Không cần | Nên dùng |
| **static/final/private** | Không ảnh hưởng | Không thể override |

### 📝 Sơ đồ so sánh

```
┌─────────────────────────────────────────────────────────────┐
│                  OVERLOADING vs OVERRIDING                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   OVERLOADING                    OVERRIDING                 │
│   ────────────                   ──────────                 │
│                                                             │
│   class Calculator {              class Animal {            │
│       int add(int a, int b) {          void makeSound() {    │
│           return a + b;                   print("...");      │
│       }                               }                     │
│                                        }                    │
│       int add(int a, int b, int c) {                        │
│           return a + b + c;       class Dog extends Animal {│
│       }                               @Override             │
│                                        void makeSound() {    │
│       double add(double a,              print("G�AU!");       │
│                    double b) {         }                    │
│           return a + b;               }                    │
│       }                               }                    │
│   }                                                              │
│                                                             │
│   ┌──────────────────────┐       ┌──────────────────────┐   │
│   │  Calculator c = new  │       │  Animal a = new Dog();│   │
│   │  Calculator();        │       │                       │   │
│   │  c.add(1, 2);  // 3   │       │  a.makeSound();       │   │
│   │  c.add(1, 2, 3); // 6  │       │  // Gọi Dog version! │   │
│   │  c.add(1.0, 2.0); // 3│       │                       │   │
│   └──────────────────────┘       └──────────────────────┘   │
│                                                             │
│   Compile Time: ✅                  Runtime: ⭐              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. VÍ DỤ TỔNG HỢP

```java
// ═══════════════════════════════════════════════════════════
// VÍ DỤ TỔNG HỢP - Hệ thống hình học
// ═══════════════════════════════════════════════════════════

// ──────────────────────────────────────────────
// OVERLOADING - Cùng class, khác tham số
// ──────────────────────────────────────────────
public class Geometry {
    
    // Tính diện tích hình vuông
    public double calculateArea(double side) {
        return side * side;
    }
    
    // Tính diện tích hình chữ nhật (OVERLOADING)
    public double calculateArea(double length, double width) {
        return length * width;
    }
    
    // Tính diện tích hình tròn (OVERLOADING)
    public double calculateArea(double radius, boolean isCircle) {
        if (isCircle) {
            return Math.PI * radius * radius;
        }
        return radius * radius;
    }
}

// ──────────────────────────────────────────────
// OVERRIDING - Lớp con ghi đè
// ──────────────────────────────────────────────
public class Shape {
    protected String color;
    
    public Shape(String color) {
        this.color = color;
    }
    
    public void draw() {
        System.out.println("Drawing a " + color + " shape");
    }
    
    public double getArea() {
        return 0;
    }
}

class Circle extends Shape {
    private double radius;
    
    public Circle(String color, double radius) {
        super(color);
        this.radius = radius;
    }
    
    // OVERRIDING - Ghi đè draw()
    @Override
    public void draw() {
        System.out.println("Drawing a " + color + " circle");
    }
    
    // OVERRIDING - Ghi đè getArea()
    @Override
    public double getArea() {
        return Math.PI * radius * radius;
    }
}

class Rectangle extends Shape {
    private double width, height;
    
    public Rectangle(String color, double width, double height) {
        super(color);
        this.width = width;
        this.height = height;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing a " + color + " rectangle");
    }
    
    @Override
    public double getArea() {
        return width * height;
    }
}

// ──────────────────────────────────────────────
// MAIN - Demo
// ──────────────────────────────────────────────
public class Main {
    public static void main(String[] args) {
        System.out.println("=== OVERLOADING DEMO ===");
        
        Geometry geo = new Geometry();
        System.out.println("Hình vuông (cạnh 5): " + geo.calculateArea(5));
        System.out.println("HCN (5x3): " + geo.calculateArea(5, 3));
        System.out.println("Hình tròn (r=5): " + geo.calculateArea(5, true));
        
        System.out.println("\n=== OVERRIDING DEMO ===");
        
        Shape[] shapes = new Shape[3];
        shapes[0] = new Shape("Red");
        shapes[1] = new Circle("Blue", 5);
        shapes[2] = new Rectangle("Green", 4, 6);
        
        for (Shape shape : shapes) {
            shape.draw();
            System.out.println("Area: " + shape.getArea());
            System.out.println();
        }
    }
}
```

**Output:**

```
=== OVERLOADING DEMO ===
Hình vuông (cạnh 5): 25.0
HCN (5x3): 15.0
Hình tròn (r=5): 78.53981633974483

=== OVERRIDING DEMO ===
Drawing a Red shape
Area: 0

Drawing a Blue circle
Area: 78.53981633974483

Drawing a Green rectangle
Area: 24.0
```

---

## Tóm tắt quan trọng

```
┌─────────────────────────────────────────────────────────────┐
│                    GHI NHỚ QUAN TRỌNG                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   OVERLOADING (Nạp chồng)                                   │
│   ────────────────────────                                  │
│   📍 Trong cùng một Class                                   │
│   📍 Khác SỐ LƯỢNG / KIỂU tham số                          │
│   📍 Quyết định tại COMPILE TIME                           │
│   📍 Java quyết định gọi method nào                        │
│                                                             │
│   OVERRIDING (Ghi đè)                                       │
│   ──────────────────                                        │
│   📍 Giữa Class cha và Class con                            │
│   📍 Cùng SIGNATURE (tên, tham số)                          │
│   📍 Quyết định tại RUN TIME (Virtual Method Invocation)   │
│   📍 Object thực tế quyết định method nào được gọi        │
│                                                             │
│   ┌─────────────────────────────────────────────────────┐   │
│   │  COMPILE TIME vs RUNTIME                            │   │
│   │                                                     │   │
│   │  Overloading: Compiler biết gọi method nào ✅      │   │
│   │  Overriding:   Compiler không biết, JVM quyết định ⭐ │   │
│   │                                                     │   │
│   └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

**📝 Ghi nhớ:**

| Overloading | Overriding |
|-------------|------------|
| Compile time | Runtime |
| Cùng class | Cha - Con |
| Khác tham số | Cùng signature |
| Tên method giống nhau | Tên method giống nhau |
| Compiler quyết định | JVM quyết định |

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
