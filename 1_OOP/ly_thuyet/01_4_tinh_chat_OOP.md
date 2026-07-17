# 4 Tính chất OOP

## Mục lục

1. [Tổng quan](#tổng-quan)
2. [Encapsulation (Đóng gói)](#1-encapsulation---đóng-gói)
3. [Inheritance (Kế thừa)](#2-inheritance---kế-thừa)
4. [Polymorphism (Đa hình)](#3-polymorphism---đa-hình)
5. [Abstraction (Trừu tượng)](#4-abstraction---trừu-tượng)
6. [So sánh tổng quan](#so-sánh-tổng-quan)

---

## Tổng quan

Lập trình hướng đối tượng (Object-Oriented Programming - OOP) là phương pháp lập trình dựa trên khái niệm **đối tượng** (Object), kết hợp giữa dữ liệu (thuộc tính) và hành vi (phương thức).

OOP có 4 tính chất cốt lõi:

![Sơ đồ 4 tính chất OOP](../../assets/svg/oop-4-properties.svg)

---

## 1. Encapsulation - Đóng gói

### Định nghĩa

**Encapsulation** là quá trình **gói gọn dữ liệu và phương thức vào bên trong một class**, đồng thời **ẩn đi thông tin chi tiết bên trong** và chỉ cung cấp giao diện (interface) để tương tác.

### Mục đích

- **Bảo vệ dữ liệu**: Ngăn chặn truy cập trực tiếp từ bên ngoài
- **Che giấu thông tin**: Chỉ hiển thị những gì cần thiết
- **Dễ bảo trì**: Thay đổi bên trong không ảnh hưởng bên ngoài
- **Tái sử dụng**: Class có thể được sử dụng lại dễ dàng

### Cách triển khai trong Java

```java
public class BankAccount {
    // ========== PRIVATE - Không cho phép truy cập trực tiếp ==========
    private String accountNumber;
    private String ownerName;
    private double balance;

    // ========== GETTER/SETTER - Quyền truy cập có kiểm soát ==========

    // Getter - Chỉ cho phép đọc
    public String getAccountNumber() {
        return accountNumber;
    }

    // Getter & Setter với validation
    public String getOwnerName() {
        return ownerName;
    }

    public void setOwnerName(String name) {
        if (name != null && !name.isEmpty()) {
            this.ownerName = name;
        }
    }

    public double getBalance() {
        return balance;
    }

    // ========== PHƯƠNG THỨC NGHIỆP VỤ ==========

    public void deposit(double amount) {
        if (amount > 0) {
            this.balance += amount;
            System.out.println("Nap thanh cong: " + amount);
        }
    }

    public void withdraw(double amount) {
        if (amount > 0 && amount <= this.balance) {
            this.balance -= amount;
            System.out.println("Rut thanh cong: " + amount);
        } else if (amount > this.balance) {
            System.out.println("So du khong du!");
        }
    }

    public BankAccount(String accountNumber, String ownerName, double initialBalance) {
        this.accountNumber = accountNumber;
        this.ownerName = ownerName;
        this.balance = initialBalance >= 0 ? initialBalance : 0;
    }
}
```

### Cách sử dụng

```java
public class Main {
    public static void main(String[] args) {
        BankAccount account = new BankAccount("123456789", "Nguyen Van A", 1000000);

        // Duoc phep: Truy cap qua getter
        System.out.println("So tai khoan: " + account.getAccountNumber());
        System.out.println("So du: " + account.getBalance());

        // Duoc phep: Goi phuong thuc nghiep vu
        account.deposit(500000);
        account.withdraw(200000);

        // Khong duoc phep: Truy cap truc tiep vao thuoc tinh private
        // account.balance = -1000000;  // Compiler Error!
    }
}
```

### Minh họa luồng dữ liệu

```
+------------------+
|  CLASS           |
|  BankAccount     |
+------------------+
| - accountNumber  |  <- PRIVATE
| - ownerName      |  <- PRIVATE
| - balance        |  <- PRIVATE
+------------------+
| + deposit()      |  <- PUBLIC API
| + withdraw()     |  <- PUBLIC API
| + getBalance()   |  <- PUBLIC API
+------------------+
        |
        v
  +------------+
  |  Objects   |
  |  (A, B, C) |
  +------------+
```

---

## 2. Inheritance - Kế thừa

### Định nghĩa

**Inheritance** là cơ chế cho phép một class **kế thừa thuộc tính và phương thức** từ một class khác. Class kế thừa gọi là **Subclass/Child**, class được kế thừa gọi là **Superclass/Parent**.

### Mục đích

- **Tái sử dụng code**: Không cần viết lại những gì đã có
- **Tạo mối quan hệ phân cấp**: Is-A relationship (A là một loại của B)
- **Dễ mở rộng**: Thêm tính năng mới vào class con
- **Bảo trì dễ dàng**: Thay đổi ở class cha, tất cả class con đều hưởng lợi

### Các loại kế thừa trong Java

![Sơ đồ các loại Inheritance](../../assets/svg/inheritance-types.svg)

### Ví dụ triển khai trong Java

```java
// LOP CHa (SUPERCLASS)
public class Animal {
    protected String name;
    protected int age;

    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public void makeSound() {
        System.out.println(name + " dang phat ra am thanh!");
    }

    public void displayInfo() {
        System.out.println("Ten: " + name + ", Tuoi: " + age);
    }
}
```

```java
// LOP CON (SUBCLASS) - Ke thua tu Animal
public class Dog extends Animal {
    private String breed;

    public Dog(String name, int age, String breed) {
        super(name, age);
        this.breed = breed;
    }

    @Override
    public void makeSound() {
        System.out.println(name + " noi: GAU! GAU!");
    }

    public void fetch() {
        System.out.println(name + " dang di lay bong!");
    }
}
```

```java
// LOP CON
public class Cat extends Animal {
    private boolean isIndoor;

    public Cat(String name, int age, boolean isIndoor) {
        super(name, age);
        this.isIndoor = isIndoor;
    }

    @Override
    public void makeSound() {
        System.out.println(name + " noi: MEOW! MEOW!");
    }

    public void scratch() {
        System.out.println(name + " dang cao meo!");
    }
}
```

### Cách sử dụng

```java
public class Main {
    public static void main(String[] args) {
        Dog myDog = new Dog("Buddy", 3, "Golden Retriever");
        Cat myCat = new Cat("Whiskers", 2, true);

        myDog.makeSound();      // Output: Buddy noi: GAU! GAU!
        myDog.displayInfo();    // Output: Ten: Buddy, Tuoi: 3
        myDog.fetch();          // Output: Buddy dang di lay bong!

        myCat.makeSound();      // Output: Whiskers noi: MEOW! MEOW!
        myCat.scratch();        // Output: Whiskers dang cao meo!
    }
}
```

### Lưu ý quan trọng

```java
// 1. KHONG the ke thua constructor truc tiep
//    -> Phai goi super() trong constructor cua lop con

// 2. KHONG the ke thua thanh vien private cua lop cha
//    -> Can getter/setter de truy cap

// 3. super keyword dung de:
//    - Goi constructor cua lop cha: super()
//    - Goi phuong thuc cua lop cha: super.methodName()

// 4. final class KHONG the bi ke thua
public final class Constants {
    // Khong the co class ke thua tu Constants
}
```

---

## 3. Polymorphism - Đa hình

### Định nghĩa

**Polymorphism** nghĩa là **"nhiều hình thức"**. Trong OOP, đa hình cho phép **cùng một phương thức có thể hoạt động khác nhau** tùy thuộc vào đối tượng đang gọi nó.

![Sơ đồ Polymorphism](../../assets/svg/polymorphism.svg)

### Hai loại Đa hình

| Loại | Tên | Đặc điểm | Thời điểm quyết định |
|------|-----|-----------|----------------------|
| **Compile Time** | Overloading (Nạp chồng) | Cùng tên, khác tham số | Compile Time |
| **Runtime** | Overriding (Ghi đè) | Cùng signature, khác class | Runtime |

### Overloading - Compile Time Polymorphism

```java
public class Calculator {
    // 1. Cong 2 so nguyen
    public int add(int a, int b) {
        return a + b;
    }

    // 2. Cong 2 so thuc (khac kieu tham so)
    public double add(double a, double b) {
        return a + b;
    }

    // 3. Cong 3 so nguyen (khac so luong tham so)
    public int add(int a, int b, int c) {
        return a + b + c;
    }

    // 4. Cong chuoi (khac kieu tham so)
    public String add(String a, String b) {
        return a + b;
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        Calculator calc = new Calculator();
        int result1 = calc.add(5, 3);              // -> add(int, int)
        double result2 = calc.add(5.5, 3.3);       // -> add(double, double)
        int result3 = calc.add(1, 2, 3);          // -> add(int, int, int)
        String result4 = calc.add("Hello", "World"); // -> add(String, String)
    }
}
```

### Overriding - Runtime Polymorphism

```java
// Lop cha
public class Shape {
    public void draw() {
        System.out.println("Drawing a shape...");
    }

    public double calculateArea() {
        return 0;
    }
}

// Lop con - Circle
public class Circle extends Shape {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    @Override
    public void draw() {
        System.out.println("Drawing a CIRCLE");
    }

    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

// Lop con - Rectangle
public class Rectangle extends Shape {
    private double width;
    private double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public void draw() {
        System.out.println("Drawing a RECTANGLE");
    }

    @Override
    public double calculateArea() {
        return width * height;
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        // Upcasting
        Shape shape1 = new Circle(5);
        Shape shape2 = new Rectangle(4, 6);

        // JVM quyet dinh goi phuong thuc nao tai Runtime
        shape1.draw();              // -> Circle.draw()
        shape2.draw();              // -> Rectangle.draw()
    }
}
```

---

## 4. Abstraction - Trừu tượng

### Định nghĩa

**Abstraction** là quá trình **ẩn đi chi tiết phức tạp và chỉ hiển thị những gì cần thiết** cho người dùng. Nó giúp tập trung vào **"cái gì"** thay vì **"làm thế nào"**.

### Hai cách triển khai trong Java

| Tiêu chí | Abstract Class | Interface |
|----------|---------------|-----------|
| Phương thức | 0-100% abstract | 100% abstract (trước JDK 8) |
| Số lượng | 1 class duy nhất | Nhiều interface |
| Constructor | Có | Không |
| Instance variable | Có | Chỉ có constant |
| Method cụ thể | Có | JDK 8+: default, static |

### Ví dụ với Abstract Class

```java
// ABSTRACT CLASS - Khong the tao doi tuong truc tiep
abstract class Vehicle {
    protected String brand;
    protected String model;
    protected int year;

    public Vehicle(String brand, String model, int year) {
        this.brand = brand;
        this.model = model;
        this.year = year;
    }

    // CONCRETE METHOD - Co implementation san
    public void displayInfo() {
        System.out.println("Hang: " + brand);
        System.out.println("Model: " + model);
    }

    // ABSTRACT METHOD - Lop con phai implement
    public abstract void start();
    public abstract void stop();
    public abstract void move();
}

// CONCRETE CLASS
class Car extends Vehicle {
    private int numberOfDoors;

    public Car(String brand, String model, int year, int doors) {
        super(brand, model, year);
        this.numberOfDoors = doors;
    }

    @Override
    public void start() {
        System.out.println(brand + " khoi dong dong co...");
    }

    @Override
    public void stop() {
        System.out.println(brand + " dung dong co...");
    }

    @Override
    public void move() {
        System.out.println(brand + " dang chay tren duong!");
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        // Khong the tao doi tuong tu Abstract Class
        // Vehicle v = new Vehicle();  // Compiler Error!

        Car myCar = new Car("Toyota", "Camry", 2024, 4);
        myCar.displayInfo();
        myCar.start();
        myCar.move();

        // Polymorphism voi Vehicle
        Vehicle[] garage = new Vehicle[2];
        garage[0] = new Car("BMW", "X5", 2024, 5);
        garage[1] = new Car("Honda", "Civic", 2023, 4);

        for (Vehicle v : garage) {
            v.start();
            v.move();
        }
    }
}
```

---

## So sánh tổng quan

| Tiêu chí | Encapsulation | Inheritance | Polymorphism | Abstraction |
|----------|---------------|-------------|--------------|-------------|
| **Khái niệm** | Goi gon du lieu va method | Ke thua tu lop cha | Nhieu hinh thuc | An chi tiet phuc tap |
| **Mục đích** | Bao ve du lieu | Tai su dung code | Linh hoat code | Don gian hoa |
| **Từ khóa** | `private`, `public` | `extends`, `implements` | `@Override` | `abstract`, `interface` |
| **Ví dụ đời thường** | Remote TV | Con thua huong gen cha me | Cung lam viec "noi" nhung nguoi khac nhau noi khac | Lai xe (biet lai, khong can biet dong co) |

---

## Tổng kết

### Ghi nhớ quan trọng

1. **Encapsulation** = Đóng gói → `private` + getter/setter
2. **Inheritance** = Kế thừa → `extends` (A là một loại của B)
3. **Polymorphism** = Đa hình → Overload (compile) / Override (runtime)
4. **Abstraction** = Trừu tượng → Abstract class / Interface

### Ví dụ thực tế

```java
// Mo ta mot ung dung ngan hang
public class BankSystem {
    public static void main(String[] args) {
        // ENCAPSULATION: Bao ve so du, chi cho phep nap/rut qua method
        // INHERITANCE: CheckingAccount thua huong tu BankAccount
        // POLYMORPHISM: calculateInterest() tinh khac nhau cho cac loai tai khoan
        // ABSTRACTION: Nguoi dung chi can biet gui/rut tien
    }
}
```

---

*[ Quay về README chính ](../README.md)
