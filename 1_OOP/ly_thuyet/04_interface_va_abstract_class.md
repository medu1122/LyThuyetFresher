# INTERFACE VÀ ABSTRACT CLASS

## 📖 MỤC LỤC
1. [Tổng quan](#tổng-quan)
2. [Abstract Class](#1-abstract-class-lớp-trừu-tượng)
3. [Interface](#2-interface-giao-diện)
4. [So sánh chi tiết](#3-so-sánh-chi-tiết)
5. [Khi nào dùng cái nào](#4-khi-nào-dùng-cái-nào)
6. [Ví dụ thực tế](#5-ví-dụ-thực-tế)

---

## Tổng quan

Trong Java, khi cần tạo một lớp có phương thức **chưa có implementation** (chỉ khai báo), ta có hai lựa chọn:
- **Abstract Class** (Lớp trừu tượng)
- **Interface** (Giao diện)

```
┌─────────────────────────────────────────────────────────────┐
│          ABSTRACTION TRONG JAVA                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│            ┌───────────────────────┐                       │
│            │    KHÔNG THỂ TẠO      │                       │
│            │    OBJECT TRỰC TIẾP   │                       │
│            └───────────┬───────────┘                       │
│                        │                                    │
│         ┌──────────────┴──────────────┐                    │
│         │                             │                     │
│         ▼                             ▼                     │
│  ┌─────────────────────┐    ┌─────────────────────┐       │
│  │   ABSTRACT CLASS    │    │      INTERFACE      │       │
│  │                     │    │                      │       │
│  │ • 0-100% abstract   │    │ • 100% abstract      │       │
│  │ • 1 class cha       │    │ • Nhiều interface   │       │
│  │ • Có constructor   │    │ • Không constructor │       │
│  │ • Variables: tất cả │    │ • Chỉ có constant  │       │
│  └─────────────────────┘    └─────────────────────┘       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 1. ABSTRACT CLASS (Lớp Trừu tượng)

### 📝 Định nghĩa

**Abstract Class** là một lớp được khai báo với từ khóa `abstract`, **không thể tạo object trực tiếp** từ nó. Nó có thể chứa:
- **Abstract methods**: Phương thức không có body, lớp con phải implement
- **Concrete methods**: Phương thức có body, có thể override

### 🔧 Cú pháp

```java
// Khai báo abstract class
public abstract class TenClass {
    
    // Abstract method (không có body)
    public abstract void methodName();
    
    // Concrete method (có body)
    public void concreteMethod() {
        // code implementation
    }
}
```

### 📌 Ví dụ Abstract Class

```java
// ═══════════════════════════════════════════════════════════
// ABSTRACT CLASS - Employee (Nhân viên)
// ═══════════════════════════════════════════════════════════

public abstract class Employee {
    // ──────────────────────────────────────────────
    // THUỘC TÍNH
    // ──────────────────────────────────────────────
    protected String name;
    protected String employeeId;
    protected double baseSalary;
    
    // ──────────────────────────────────────────────
    // CONSTRUCTOR
    // ──────────────────────────────────────────────
    public Employee(String name, String employeeId, double baseSalary) {
        this.name = name;
        this.employeeId = employeeId;
        this.baseSalary = baseSalary;
    }
    
    // ──────────────────────────────────────────────
    // CONCRETE METHOD - Có implementation
    // Các lớp con có thể dùng hoặc override
    // ──────────────────────────────────────────────
    public void displayInfo() {
        System.out.println("═══════════════════════════════════");
        System.out.println("Mã NV: " + employeeId);
        System.out.println("Tên: " + name);
        System.out.println("Lương cơ bản: " + baseSalary);
    }
    
    // ──────────────────────────────────────────────
    // ABSTRACT METHOD - Lớp con BẮT BUỘC phải implement
    // ──────────────────────────────────────────────
    
    // Tính lương thực nhận
    public abstract double calculateSalary();
    
    // Mô tả công việc
    public abstract String getJobDescription();
}

// ═══════════════════════════════════════════════════════════
// CONCRETE CLASS - FullTimeEmployee (Nhân viên toàn thời gian)
// ═══════════════════════════════════════════════════════════

class FullTimeEmployee extends Employee {
    private double bonus;
    
    public FullTimeEmployee(String name, String employeeId, 
                            double baseSalary, double bonus) {
        super(name, employeeId, baseSalary);
        this.bonus = bonus;
    }
    
    // Implement abstract method
    @Override
    public double calculateSalary() {
        return baseSalary + bonus;
    }
    
    // Implement abstract method
    @Override
    public String getJobDescription() {
        return "Nhân viên toàn thời gian - Làm việc 8h/ngày";
    }
    
    // Thêm method riêng
    public void work() {
        System.out.println(name + " đang làm việc...");
    }
}

// ═══════════════════════════════════════════════════════════
// CONCRETE CLASS - PartTimeEmployee (Nhân viên bán thời gian)
// ═══════════════════════════════════════════════════════════

class PartTimeEmployee extends Employee {
    private int hoursWorked;
    private double hourlyRate;
    
    public PartTimeEmployee(String name, String employeeId, 
                            double hourlyRate, int hoursWorked) {
        super(name, employeeId, 0);  // baseSalary = 0 cho part-time
        this.hourlyRate = hourlyRate;
        this.hoursWorked = hoursWorked;
    }
    
    @Override
    public double calculateSalary() {
        return hourlyRate * hoursWorked;
    }
    
    @Override
    public String getJobDescription() {
        return "Nhân viên bán thời gian - Làm việc theo giờ";
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("=== ABSTRACT CLASS DEMO ===\n");
        
        // ❌ KHÔNG THỂ tạo object từ Abstract Class
        // Employee emp = new Employee();  // Lỗi!
        
        // ✅ HOÀN TOÀN HỢP LỆ
        FullTimeEmployee ft = new FullTimeEmployee(
            "Nguyễn Văn A", "FT001", 15000000, 3000000
        );
        
        PartTimeEmployee pt = new PartTimeEmployee(
            "Trần Thị B", "PT001", 100000, 80
        );
        
        // Sử dụng
        ft.displayInfo();
        System.out.println("Lương thực nhận: " + ft.calculateSalary());
        System.out.println("Mô tả: " + ft.getJobDescription());
        
        System.out.println();
        
        pt.displayInfo();
        System.out.println("Lương thực nhận: " + pt.calculateSalary());
        System.out.println("Mô tả: " + pt.getJobDescription());
        
        // Polymorphism
        System.out.println("\n=== Polymorphism ===");
        Employee[] employees = new Employee[2];
        employees[0] = ft;
        employees[1] = pt;
        
        for (Employee emp : employees) {
            emp.displayInfo();
            System.out.println("Lương: " + emp.calculateSalary());
            System.out.println();
        }
    }
}
```

---

## 2. INTERFACE (Giao diện)

### 📝 Định nghĩa

**Interface** là một **hợp đồng (contract)** định nghĩa các phương thức mà lớp **BẮT BUỘC** phải implement. Interface:
- 100% abstract (trước Java 8)
- Lớp có thể implement **nhiều** interfaces (Multiple Inheritance)
- Không có constructor
- Không có instance variables

### 🔧 Cú pháp

```java
// Khai báo interface
public interface TenInterface {
    // Khai báo hằng số (implicitly: public static final)
    int CONSTANT_VALUE = 100;
    
    // Abstract method (implicitly: public abstract)
    void methodName();
    
    // Java 8+: Default method (có implementation)
    default void defaultMethod() {
        // code
    }
    
    // Java 8+: Static method
    static void staticMethod() {
        // code
    }
    
    // Java 9+: Private method
    private void helperMethod() {
        // code
    }
}
```

### 📌 Ví dụ Interface

```java
// ═══════════════════════════════════════════════════════════
// INTERFACE - Payable (Có thể thanh toán)
// ═══════════════════════════════════════════════════════════

public interface Payable {
    // ──────────────────────────────────────────────
    // HẰNG SỐ
    // ──────────────────────────────────────────────
    double TAX_RATE = 0.1;  // Tự động: public static final
    
    // ──────────────────────────────────────────────
    // ABSTRACT METHODS - BẮT BUỘC implement
    // ──────────────────────────────────────────────
    
    // Tính số tiền thanh toán
    double getPaymentAmount();
    
    // Lấy thông tin thanh toán
    String getPaymentDetails();
    
    // ──────────────────────────────────────────────
    // DEFAULT METHOD - Java 8+
    // Có implementation mặc định
    // ──────────────────────────────────────────────
    default double calculateTax() {
        return getPaymentAmount() * TAX_RATE;
    }
    
    default void printReceipt() {
        System.out.println("═══════════════════════════");
        System.out.println(getPaymentDetails());
        System.out.println("Số tiền: " + getPaymentAmount());
        System.out.println("Thuế (10%): " + calculateTax());
        System.out.println("═══════════════════════════");
    }
    
    // ──────────────────────────────────────────────
    // STATIC METHOD - Java 8+
    // ──────────────────────────────────────────────
    static void printHeader() {
        System.out.println("=== HÓA ĐƠN THANH TOÁN ===");
    }
}

// ═══════════════════════════════════════════════════════════
// INTERFACE - Printable (Có thể in)
// ═══════════════════════════════════════════════════════════

public interface Printable {
    void print();
    String getContent();
}

// ═══════════════════════════════════════════════════════════
// INVOICE implement Payable
// ═══════════════════════════════════════════════════════════

class Invoice implements Payable {
    private String invoiceId;
    private String description;
    private int quantity;
    private double unitPrice;
    
    public Invoice(String invoiceId, String description, 
                   int quantity, double unitPrice) {
        this.invoiceId = invoiceId;
        this.description = description;
        this.quantity = quantity;
        this.unitPrice = unitPrice;
    }
    
    // Implement các abstract methods từ Payable
    @Override
    public double getPaymentAmount() {
        return quantity * unitPrice;
    }
    
    @Override
    public String getPaymentDetails() {
        return "Hóa đơn #" + invoiceId + " - " + description;
    }
}

// ═══════════════════════════════════════════════════════════
// EMPLOYEE implement Payable
// ═══════════════════════════════════════════════════════════

class Employee implements Payable, Printable {
    private String name;
    private double salary;
    
    public Employee(String name, double salary) {
        this.name = name;
        this.salary = salary;
    }
    
    // Implement Payable
    @Override
    public double getPaymentAmount() {
        return salary;
    }
    
    @Override
    public String getPaymentDetails() {
        return "Lương nhân viên: " + name;
    }
    
    // Implement Printable
    @Override
    public void print() {
        System.out.println(getPaymentDetails() + ": " + getPaymentAmount());
    }
    
    @Override
    public String getContent() {
        return getPaymentDetails() + "\nSố tiền: " + getPaymentAmount();
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("=== INTERFACE DEMO ===\n");
        
        // Tạo objects
        Invoice invoice = new Invoice("INV001", "Máy tính", 2, 15000000);
        Employee emp = new Employee("Nguyễn Văn A", 20000000);
        
        // Sử dụng interface reference
        Payable payable1 = invoice;
        Payable payable2 = emp;
        
        // Gọi methods từ interface
        payable1.printReceipt();
        System.out.println();
        payable2.printReceipt();
        
        // Sử dụng default method
        System.out.println("\nThuế:");
        System.out.println("Invoice tax: " + payable1.calculateTax());
        System.out.println("Employee tax: " + payable2.calculateTax());
        
        // Static method
        System.out.println();
        Payable.printHeader();
        invoice.printReceipt();
    }
}
```

---

## 3. SO SÁNH CHI TIẾT

### 📊 Bảng so sánh

| Tiêu chí | Abstract Class | Interface |
|----------|---------------|-----------|
| **Từ khóa** | `abstract class` | `interface` |
| **Instantiation** | ❌ Không thể tạo object | ❌ Không thể tạo object |
| **Method** | Có abstract + concrete | Mặc định 100% abstract (trừ default/static) |
| **Variables** | Tất cả các loại | Chỉ `public static final` (constant) |
| **Constructor** | ✅ Có | ❌ Không |
| **Access modifiers** | Tất cả | Chỉ `public` |
| **Inheritance** | `extends` (1 class) | `implements` (nhiều interface) |
| **Multiple** | ❌ Không hỗ trợ | ✅ Hỗ trợ nhiều interface |
| **Override** | Không bắt buộc (nếu concrete) | ✅ Bắt buộc implement |
| **Speed** | Nhanh hơn | Chậm hơn (do virtual dispatch) |

### 📝 Chi tiết từng điểm

```
┌─────────────────────────────────────────────────────────────┐
│                   SO SÁNH ABSTRACT vs INTERFACE             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1️⃣ SỐ LƯỢNG KẾ THỪA                                       │
│   ────────────────────────                                  │
│                                                             │
│   Abstract Class:                                          │
│   class A {}                                                │
│   class B extends A {}   ✅ OK                               │
│   // class C extends A, B {}  ❌ Không hỗ trợ               │
│                                                             │
│   Interface:                                               │
│   interface A {}                                            │
│   interface B {}                                            │
│   interface C extends A, B {}  ✅ OK (interface có thể       │
│                                   extends nhiều interface)  │
│                                                             │
│   class D implements A, B {}  ✅ OK                          │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   2️⃣ ACCESS MODIFIERS                                      │
│   ────────────────────────                                  │
│                                                             │
│   Abstract Class:                                           │
│   abstract class Example {                                  │
│       private void a() {}    ✅ OK                           │
│       protected void b() {}  ✅ OK                          │
│       public void c() {}     ✅ OK                          │
│   }                                                         │
│                                                             │
│   Interface:                                               │
│   interface Example {                                       │
│       void a();           // → public abstract void a()      │
│   }                                                         │
│   // private void b() {}  ❌ Lỗi! (Java 8: private allowed) │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   3️⃣ VARIABLES                                             │
│   ────────────────────────                                  │
│                                                             │
│   Abstract Class:                                           │
│   abstract class Example {                                  │
│       int a = 10;              // Instance variable ✅    │
│       private int b = 20;      // Private ✅               │
│       public int c = 30;       // Public ✅                 │
│       static int d = 40;       // Static ✅                 │
│       final int e = 50;        // Final ✅                  │
│   }                                                         │
│                                                             │
│   Interface:                                               │
│   interface Example {                                       │
│       int a = 10;              // → public static final    │
│       // private int b = 20;   // ❌ Không được             │
│   }                                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. KHI NÀO DÙNG CÁI NÀO?

### 📊 Quyết định sử dụng

```
┌─────────────────────────────────────────────────────────────┐
│            KHI NÀO NÊN DÙNG ABSTRACT CLASS                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ✅ Khi cần chia sẻ code giữa các lớp có quan hệ "is-a"   │
│   ✅ Khi cần non-final variables                            │
│   ✅ Khi cần constructor để khởi tạo state                  │
│   ✅ Khi cần mix giữa abstract và concrete methods         │
│   ✅ Khi muốn truy cập modifiers khác (private, protected) │
│                                                             │
│   Ví dụ:                                                    │
│   • Animal → Dog, Cat (chung behavior và state)            │
│   • Employee → FullTime, PartTime (chung thuộc tính)       │
│   • Shape → Circle, Rectangle (chung tính toán)             │
│                                                             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              KHI NÀO NÊN DÙNG INTERFACE                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ✅ Khi định nghĩa "capabilities" (khả năng)               │
│   ✅ Khi cần đa kế thừa (multiple inheritance)              │
│   ✅ Khi không cần chia sẻ code                             │
│   ✅ Khi muốn tạo contract cho nhiều class không liên quan  │
│   ✅ Khi muốn đảm bảo implementation cụ thể                │
│                                                             │
│   Ví dụ:                                                    │
│   • Printable, Serializable (không liên quan nhau)         │
│   • Comparable, Cloneable                                    │
│   • Runnable (có thể chạy được)                             │
│   • Flyable (có thể bay) - Bird, Airplane đều implement    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔧 Ví dụ quyết định

```java
// ═══════════════════════════════════════════════════════════
// TÌNH HUỐNG 1: Dùng Abstract Class
// Con vật → Dog, Cat (Có quan hệ "is-a")
// ═══════════════════════════════════════════════════════════

abstract class Animal {
    protected String name;
    protected int age;
    
    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    // Concreate - tất cả động vật đều thở
    public void breathe() {
        System.out.println(name + " đang thở...");
    }
    
    // Abstract - mỗi loại kêu khác nhau
    public abstract void makeSound();
}

class Dog extends Animal {
    public Dog(String name, int age) {
        super(name, age);
    }
    
    @Override
    public void makeSound() {
        System.out.println(name + " nói: G�AU G�AU!");
    }
}

// ═══════════════════════════════════════════════════════════
// TÌNH HUỐNG 2: Dùng Interface
// Khả năng bay - nhiều loại không liên quan nhau
// ═══════════════════════════════════════════════════════════

interface Flyable {
    void fly();
}

class Bird extends Animal implements Flyable {
    public Bird(String name, int age) {
        super(name, age);
    }
    
    @Override
    public void makeSound() {
        System.out.println(name + " nói: CHÍP CHÍP!");
    }
    
    @Override
    public void fly() {
        System.out.println(name + " đang bay!");
    }
}

class Airplane implements Flyable {
    private String model;
    
    public Airplane(String model) {
        this.model = model;
    }
    
    @Override
    public void fly() {
        System.out.println(model + " đang bay!");
    }
}
```

---

## 5. VÍ DỤ THỰC TẾ

### 📝 Ví dụ: Hệ thống ngân hàng

```java
// ═══════════════════════════════════════════════════════════
// ABSTRACT CLASS - Tài khoản ngân hàng (có chung tính năng)
// ═══════════════════════════════════════════════════════════

abstract class BankAccount {
    protected String accountNumber;
    protected String holderName;
    protected double balance;
    
    public BankAccount(String accountNumber, String holderName, 
                       double initialBalance) {
        this.accountNumber = accountNumber;
        this.holderName = holderName;
        this.balance = initialBalance;
    }
    
    // Chung cho tất cả tài khoản
    public void displayBalance() {
        System.out.println("Số dư: " + balance);
    }
    
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Nạp thành công: " + amount);
        }
    }
    
    // Abstract - mỗi loại tài khoản tính lãi khác nhau
    public abstract void calculateInterest();
}

// ═══════════════════════════════════════════════════════════
// INTERFACE - Các tính năng mở rộng
// ═══════════════════════════════════════════════════════════

interface Transferable {
    void transfer(double amount, BankAccount recipient);
}

interface Withdrawable {
    boolean withdraw(double amount);
}

interface Loanable {
    void applyForLoan(double amount);
}

// ═══════════════════════════════════════════════════════════
// TÀI KHOẢN TIẾT KIỆM - Cụ thể
// ═══════════════════════════════════════════════════════════

class SavingsAccount extends BankAccount implements Withdrawable {
    private double interestRate = 0.05;  // 5%
    
    public SavingsAccount(String accountNumber, String holderName,
                          double initialBalance) {
        super(accountNumber, holderName, initialBalance);
    }
    
    @Override
    public void calculateInterest() {
        double interest = balance * interestRate;
        balance += interest;
        System.out.println("Lãi suất: " + (interestRate * 100) + "%");
        System.out.println("Tiền lãi: " + interest);
    }
    
    @Override
    public boolean withdraw(double amount) {
        if (amount <= balance) {
            balance -= amount;
            System.out.println("Rút thành công: " + amount);
            return true;
        }
        System.out.println("Số dư không đủ!");
        return false;
    }
}

// ═══════════════════════════════════════════════════════════
// TÀI KHOẢN THANH TOÁN - Cụ thể + Transferable
// ═══════════════════════════════════════════════════════════

class CheckingAccount extends BankAccount implements Transferable, Withdrawable {
    private double overdraftLimit = 5000000;  // Hạn mức thấu chi
    
    public CheckingAccount(String accountNumber, String holderName,
                          double initialBalance) {
        super(accountNumber, holderName, initialBalance);
    }
    
    @Override
    public void calculateInterest() {
        System.out.println("Tài khoản thanh toán không có lãi suất.");
    }
    
    @Override
    public boolean withdraw(double amount) {
        if (amount <= balance + overdraftLimit) {
            balance -= amount;
            System.out.println("Rút thành công: " + amount);
            return true;
        }
        System.out.println("Vượt quá hạn mức thấu chi!");
        return false;
    }
    
    @Override
    public void transfer(double amount, BankAccount recipient) {
        if (withdraw(amount)) {
            System.out.println("Chuyển " + amount + " đến " + 
                             recipient.accountNumber);
            // recipient.deposit(amount); // Bỏ comment để thực hiện
        }
    }
}
```

---

## Tóm tắt bằng sơ đồ

```
┌─────────────────────────────────────────────────────────────┐
│                   SUMMARY                                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌───────────────────┐         ┌───────────────────┐       │
│   │  ABSTRACT CLASS   │         │    INTERFACE      │       │
│   ├───────────────────┤         ├───────────────────┤       │
│   │ • "IS-A"          │         │ • "CAN-DO"        │       │
│   │ • Code sharing    │         │ • Capabilities    │       │
│   │ • State           │         │ • Contracts      │       │
│   │ • Single inher.   │         │ • Multiple impl.  │       │
│   │ • Constructor     │         │ • No constructor │       │
│   └───────────────────┘         └───────────────────┘       │
│                                                             │
│   ✅ Dùng Abstract Class khi:                              │
│      - Chia sẻ code và state                                │
│      - Cần constructor                                      │
│      - Mối quan hệ "is-a" chặt chẽ                         │
│                                                             │
│   ✅ Dùng Interface khi:                                    │
│      - Định nghĩa capabilities                              │
│      - Cần đa kế thừa                                      │
│      - Nhiều class không liên quan cùn implement           │
│                                                             │
│   💡 CÓ THỂ DÙNG CẢ HAI:                                   │
│      abstract class A {}                                    │
│      interface B {}                                         │
│      class C extends A implements B {}  ✅ OK                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

**📝 Ghi nhớ quan trọng:**

| Abstract Class | Interface |
|---------------|-----------|
| 1 class cha | Nhiều capability |
| Có constructor | Không constructor |
| Variables: tất cả | Variables: constant |
| Concrete + abstract methods | 100% abstract (trừ default) |
| `extends` | `implements` |
| Dùng khi CHIA SẺ CODE | Dùng khi ĐỊNH NGHĨA CONTRACT |

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
