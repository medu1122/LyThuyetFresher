# ĐỆ QUY (RECURSION) TRONG JAVA

## 📖 MỤC LỤC
1. [Giới thiệu](#1-giới-thiệu)
2. [Cấu trúc đệ quy](#2-cấu-trúc-đệ-quy)
3. [Các ví dụ cơ bản](#3-các-ví-dụ-cơ-bản)
4. [Đệ quy trong thực tế](#4-đệ-quy-trong-thực-tế)
5. [So sánh đệ quy và vòng lặp](#5-so-sánh-đệ-quy-và-vòng-lặp)

---

## 1. Giới thiệu

### 📝 Định nghĩa

**Đệ quy (Recursion)** là kỹ thuật khi một phương thức **gọi chính nó** để giải quyết một bài toán nhỏ hơn của cùng bài toán đó.

```
┌─────────────────────────────────────────────────────────────┐
│                      ĐỆ QUY                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────────────────────────────────────────────┐  │
│   │                                                     │  │
│   │   function giaiQuyet(baiToan) {                    │  │
│   │       if (baiToan don gian) {                      │  │
│   │           // Base case - trường hợp dừng           │  │
│   │           return ketQua;                            │  │
│   │       } else {                                      │  │
│   │           // Recursive case                         │  │
│   │           baiToanNhoHon = chiaNho(baiToan);         │  │
│   │           return giaiQuyet(baiToanNhoHon);          │  │
│   │       }                                             │  │
│   │   }                                                 │  │
│   │                                                     │  │
│   └─────────────────────────────────────────────────────┘  │
│                                                             │
│   Ví dụ: Tính giai thừa 5! = 5 × 4 × 3 × 2 × 1          │
│                                                             │
│   5! = 5 × 4!                                             │
│   4! = 4 × 3!                                             │
│   3! = 3 × 2!                                             │
│   2! = 2 × 1!                                             │
│   1! = 1  ← Base case                                    │
│                                                             │
│   5! = 5 × 4 × 3 × 2 × 1 = 120                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🎯 Hai thành phần quan trọng

```
┌─────────────────────────────────────────────────────────────┐
│              HAI THÀNH PHẦN CỦA ĐỆ QUY                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1️⃣ BASE CASE (Trường hợp cơ sở)                        │
│   ────────────────────────────────────────                  │
│   • Điều kiện dừng của đệ quy                             │
│   • Trả về kết quả trực tiếp (không gọi đệ quy)          │
│   • Không có base case → Đệ quy vô hạn → STACK OVERFLOW! │
│                                                             │
│   2️⃣ RECURSIVE CASE (Trường hợp đệ quy)                  │
│   ──────────────────────────────────────                   │
│   • Gọi chính hàm với tham số nhỏ hơn                     │
│   • Tiến về base case                                      │
│   • Thu thập kết quả từ các lời gọi con                   │
│                                                             │
│   Ví dụ: Tính n!                                          │
│   ────────────────────────                                  │
│   Base case: n = 0 hoặc n = 1 → return 1                   │
│   Recursive: n! = n × (n-1)!                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Cấu trúc đệ quy

### 📊 Minh họa Call Stack

```
┌─────────────────────────────────────────────────────────────┐
│              CALL STACK KHI GỌI factorial(5)              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   factorial(5)                                             │
│       │                                                    │
│       ├── Gọi factorial(4)                                │
│       │       │                                            │
│       │       ├── Gọi factorial(3)                        │
│       │       │       │                                    │
│       │       │       ├── Gọi factorial(2)                │
│       │       │       │       │                            │
│       │       │       │       ├── Gọi factorial(1)        │
│       │       │       │       │       │                    │
│       │       │       │       │       ├── factorial(1)=1   │
│       │       │       │       │       │   (Base case!)    │
│       │       │       │       │       │                    │
│       │       │       │       │       ▼                    │
│       │       │       │       │   return 1                 │
│       │       │       │       │                            │
│       │       │       │       │   return 2 × 1 = 2         │
│       │       │       │       │                            │
│       │       │       │       ▼                            │
│       │       │       │   return 3 × 2 = 6                │
│       │       │       │                                    │
│       │       │       ▼                                    │
│       │       │   return 4 × 6 = 24                       │
│       │       │                                            │
│       │       ▼                                            │
│       │   return 5 × 24 = 120                              │
│       │                                                    │
│       ▼                                                    │
│   Kết quả: 120                                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 🔧 Cấu trúc chuẩn

```java
public class RecursionTemplate {
    
    /*
     * CẤU TRÚC CHUẨN CỦA HÀM ĐỆ QUY:
     * 
     * return_type recursiveMethod(params) {
     *     // 1. BASE CASE - Điều kiện dừng
     *     if (isSimpleCase) {
     *         return simpleAnswer;
     *     }
     *     
     *     // 2. RECURSIVE CASE - Gọi đệ quy
     *     // Chia bài toán thành phần nhỏ hơn
     *     smallerProblem = transform(params);
     *     
     *     // 3. Thu thập kết quả và trả về
     *     result = recursiveMethod(smallerProblem);
     *     return combine(params, result);
     * }
     */
    
    // Ví dụ minh họa:
    public static int sum(int n) {
        // Base case: n = 0
        if (n == 0) {
            return 0;
        }
        
        // Recursive case: sum(n) = n + sum(n-1)
        return n + sum(n - 1);
    }
}
```

---

## 3. Các ví dụ cơ bản

### 🔧 3.1. Giai thừa (Factorial)

```java
public class Factorial {
    
    // ═══════════════════════════════════════════════════════
    // ĐỆ QUY
    // ═══════════════════════════════════════════════════════
    public static long factorial(int n) {
        // Base case
        if (n <= 1) {
            return 1;
        }
        
        // Recursive case: n! = n × (n-1)!
        return n * factorial(n - 1);
    }
    
    // ═══════════════════════════════════════════════════════
    // ĐỆ QUY (CÓ IN RA QUÁ TRÌNH)
    // ═══════════════════════════════════════════════════════
    public static long factorialVerbose(int n) {
        System.out.println("Gọi factorial(" + n + ")");
        
        // Base case
        if (n <= 1) {
            System.out.println("  → factorial(" + n + ") = 1 (base case)");
            return 1;
        }
        
        // Recursive case
        long result = n * factorialVerbose(n - 1);
        System.out.println("  → factorial(" + n + ") = " + n + " × " + result/n + " = " + result);
        
        return result;
    }
    
    // ═══════════════════════════════════════════════════════
    // VÒNG LẶP (Phiên bản không đệ quy)
    // ═══════════════════════════════════════════════════════
    public static long factorialLoop(int n) {
        long result = 1;
        for (int i = 2; i <= n; i++) {
            result *= i;
        }
        return result;
    }
    
    public static void main(String[] args) {
        System.out.println("=== FACTORIAL ĐỆ QUY ===\n");
        long result = factorialVerbose(5);
        System.out.println("\nKết quả: 5! = " + result);
    }
}
```

### 🔧 3.2. Fibonacci

```java
public class Fibonacci {
    
    // ═══════════════════════════════════════════════════════
    // ĐỆ QUY (Có debug)
    // ═══════════════════════════════════════════════════════
    public static int fibonacci(int n) {
        System.out.println("Gọi fibonacci(" + n + ")");
        
        // Base cases
        if (n == 0) {
            System.out.println("  → fibonacci(0) = 0 (base case)");
            return 0;
        }
        if (n == 1) {
            System.out.println("  → fibonacci(1) = 1 (base case)");
            return 1;
        }
        
        // Recursive case
        int result = fibonacci(n - 1) + fibonacci(n - 2);
        System.out.println("  → fibonacci(" + n + ") = fibonacci(" + (n-1) + ") + fibonacci(" + (n-2) + ") = " + result);
        
        return result;
    }
    
    // ═══════════════════════════════════════════════════════
    // MEMOIZATION (Tối ưu đệ quy Fibonacci)
    // ═══════════════════════════════════════════════════════
    public static long fibonacciMemo(int n, long[] memo) {
        if (n <= 1) {
            return n;
        }
        
        // Kiểm tra cache
        if (memo[n] != 0) {
            return memo[n];
        }
        
        // Tính và lưu vào cache
        memo[n] = fibonacciMemo(n - 1, memo) + fibonacciMemo(n - 2, memo);
        return memo[n];
    }
    
    // ═══════════════════════════════════════════════════════
    // VÒNG LẶP (Tối ưu nhất)
    // ═══════════════════════════════════════════════════════
    public static long fibonacciLoop(int n) {
        if (n <= 1) return n;
        
        long prev = 0, curr = 1;
        for (int i = 2; i <= n; i++) {
            long next = prev + curr;
            prev = curr;
            curr = next;
        }
        return curr;
    }
    
    public static void main(String[] args) {
        System.out.println("=== FIBONACCI ĐỆ QUY ===\n");
        System.out.println("fibonacci(5) = " + fibonacci(5));
        
        System.out.println("\n=== SO SÁNH HIỆU SUẤT ===");
        
        // Đệ quy thường - chậm với số lớn
        long start = System.currentTimeMillis();
        // fibonacci(45);  // Quá chậm nếu không memoize
        long end = System.currentTimeMillis();
        
        // Memoization
        long[] memo = new long[100];
        start = System.currentTimeMillis();
        long fib45Memo = fibonacciMemo(45, memo);
        end = System.currentTimeMillis();
        System.out.println("fibonacci(45) với memo: " + fib45Memo + " (Time: " + (end-start) + "ms)");
        
        // Vòng lặp
        start = System.currentTimeMillis();
        long fib45Loop = fibonacciLoop(45);
        end = System.currentTimeMillis();
        System.out.println("fibonacci(45) vòng lặp: " + fib45Loop + " (Time: " + (end-start) + "ms)");
    }
}
```

### 🔧 3.3. Tổng dãy số

```java
public class SumSeries {
    
    // ═══════════════════════════════════════════════════════
    // TỔNG TỪ 1 ĐẾN N
    // ═══════════════════════════════════════════════════════
    public static int sumToN(int n) {
        // Base case
        if (n == 1) {
            return 1;
        }
        
        // Recursive case
        return n + sumToN(n - 1);
    }
    
    // ═══════════════════════════════════════════════════════
    // TỔNG CÁC PHẦN TỬ MẢNG
    // ═══════════════════════════════════════════════════════
    public static int sumArray(int[] arr, int index) {
        // Base case
        if (index >= arr.length) {
            return 0;
        }
        
        // Recursive case
        return arr[index] + sumArray(arr, index + 1);
    }
    
    // ═══════════════════════════════════════════════════════
    // TỔNG CÁC SỐ CHIA HẾT CHO 3 TRONG KHOẢNG [1, n]
    // ═══════════════════════════════════════════════════════
    public static int sumDivisibleBy3(int n) {
        // Base case
        if (n < 3) {
            return 0;
        }
        
        // Recursive case
        if (n % 3 == 0) {
            return n + sumDivisibleBy3(n - 1);
        }
        return sumDivisibleBy3(n - 1);
    }
    
    public static void main(String[] args) {
        System.out.println("=== TỔNG DÃY SỐ ===");
        
        System.out.println("sumToN(5) = " + sumToN(5));  // 1+2+3+4+5 = 15
        System.out.println("sumToN(10) = " + sumToN(10)); // 55
        
        int[] arr = {1, 2, 3, 4, 5};
        System.out.println("sumArray({1,2,3,4,5}) = " + sumArray(arr, 0));  // 15
        
        System.out.println("sumDivisibleBy3(10) = " + sumDivisibleBy3(10));  // 3+6+9 = 18
    }
}
```

### 🔧 3.4. Đảo ngược chuỗi

```java
public class ReverseString {
    
    // ═══════════════════════════════════════════════════════
    // ĐẢO NGƯỢC CHUỖI
    // ═══════════════════════════════════════════════════════
    public static String reverse(String str) {
        // Base case: chuỗi rỗng hoặc 1 ký tự
        if (str == null || str.length() <= 1) {
            return str;
        }
        
        // Recursive case
        // "Hello" = 'H' + "ello"
        // reverse("ello") = "olle"
        // Kết quả: "olle" + "H" = "olleH"
        return reverse(str.substring(1)) + str.charAt(0);
    }
    
    // ═══════════════════════════════════════════════════════
    // ĐẢO NGƯỢC MẢNG
    // ═══════════════════════════════════════════════════════
    public static void reverseArray(int[] arr, int left, int right) {
        // Base case
        if (left >= right) {
            return;
        }
        
        // Hoán đổi
        int temp = arr[left];
        arr[left] = arr[right];
        arr[right] = temp;
        
        // Recursive case
        reverseArray(arr, left + 1, right - 1);
    }
    
    // ═══════════════════════════════════════════════════════
    // ĐẾM SỐ CHỮ SỐ
    // ═══════════════════════════════════════════════════════
    public static int countDigits(int n) {
        // Base case
        if (n < 10) {
            return 1;
        }
        
        // Recursive case
        return 1 + countDigits(n / 10);
    }
    
    // ═══════════════════════════════════════════════════════
    // TÍNH TỔNG CÁC CHỮ SỐ
    // ═══════════════════════════════════════════════════════
    public static int sumDigits(int n) {
        // Base case
        if (n == 0) {
            return 0;
        }
        
        // Recursive case
        return (n % 10) + sumDigits(n / 10);
    }
    
    public static void main(String[] args) {
        System.out.println("=== ĐẢO NGƯỢC ===");
        System.out.println("reverse(\"Hello\") = " + reverse("Hello"));  // olleH
        
        int[] arr = {1, 2, 3, 4, 5};
        reverseArray(arr, 0, arr.length - 1);
        System.out.println("reverseArray({1,2,3,4,5}) = " + java.util.Arrays.toString(arr));
        
        System.out.println("\n=== ĐẾM/TỔNG CHỮ SỐ ===");
        System.out.println("countDigits(12345) = " + countDigits(12345));  // 5
        System.out.println("sumDigits(12345) = " + sumDigits(12345));    // 15
    }
}
```

---

## 4. Đệ quy trong thực tế

### 🔧 4.1. Tìm kiếm nhị phân đệ quy

```java
public class BinarySearchRecursive {
    
    public static int binarySearch(int[] arr, int target, int left, int right) {
        // Base case: không tìm thấy
        if (left > right) {
            return -1;
        }
        
        int mid = left + (right - left) / 2;
        
        // Base case: tìm thấy
        if (arr[mid] == target) {
            return mid;
        }
        
        // Recursive cases
        if (arr[mid] < target) {
            return binarySearch(arr, target, mid + 1, right);  // Tìm bên phải
        }
        return binarySearch(arr, target, left, mid - 1);       // Tìm bên trái
    }
    
    public static void main(String[] args) {
        int[] arr = {1, 3, 5, 7, 9, 11, 13, 15};
        System.out.println("Tìm 7: " + binarySearch(arr, 7, 0, arr.length - 1));  // 3
        System.out.println("Tìm 6: " + binarySearch(arr, 6, 0, arr.length - 1));  // -1
    }
}
```

### 🔧 4.2. Tính lũy thừa

```java
public class Power {
    
    // ═══════════════════════════════════════════════════════
    // TÍNH a^n
    // ═══════════════════════════════════════════════════════
    public static double power(double a, int n) {
        // Base cases
        if (n == 0) return 1;
        if (n == 1) return a;
        if (n < 0) return 1 / power(a, -n);
        
        // Recursive case
        return a * power(a, n - 1);
    }
    
    // ═══════════════════════════════════════════════════════
    // TỐI ƯU: Tính a^n trong O(log n)
    // ═══════════════════════════════════════════════════════
    public static double powerFast(double a, int n) {
        // Base case
        if (n == 0) return 1;
        if (n == 1) return a;
        if (n < 0) return 1 / powerFast(a, -n);
        
        // Recursive case
        double half = powerFast(a, n / 2);
        
        if (n % 2 == 0) {
            return half * half;
        }
        return half * half * a;
    }
    
    public static void main(String[] args) {
        System.out.println("=== LŨY THỪA ===");
        System.out.println("2^10 = " + power(2, 10));       // 1024
        System.out.println("2^10 (fast) = " + powerFast(2, 10));  // 1024
        System.out.println("2^30 = " + powerFast(2, 30));   // 1073741824
    }
}
```

### 🔧 4.3. Tháp Hà Nội (Hanoi)

```java
public class TowerOfHanoi {
    
    // ═══════════════════════════════════════════════════════
    // DI CHUYỂN N ĐĨA TỪ A SANG C, DÙNG B LÀM TRUNG GIAN
    // ═══════════════════════════════════════════════════════
    public static void towerOfHanoi(int n, char from, char to, char aux) {
        // Base case: chỉ có 1 đĩa
        if (n == 1) {
            System.out.println("Di chuyển đĩa 1 từ " + from + " → " + to);
            return;
        }
        
        // Bước 1: Di chuyển n-1 đĩa từ A → B (dùng C làm trung gian)
        towerOfHanoi(n - 1, from, aux, to);
        
        // Bước 2: Di chuyển đĩa lớn nhất từ A → C
        System.out.println("Di chuyển đĩa " + n + " từ " + from + " → " + to);
        
        // Bước 3: Di chuyển n-1 đĩa từ B → C (dùng A làm trung gian)
        towerOfHanoi(n - 1, aux, to, from);
    }
    
    public static void main(String[] args) {
        System.out.println("=== THÁP HÀ NỘI (3 đĩa) ===\n");
        towerOfHanoi(3, 'A', 'C', 'B');
        System.out.println("\nSố bước cho 3 đĩa: 2³ - 1 = 7");
    }
}
```

---

## 5. So sánh đệ quy và vòng lặp

### 📊 Bảng so sánh

| Tiêu chí | Đệ quy | Vòng lặp |
|----------|---------|-----------|
| **Cú pháp** | Ngắn gọn, dễ đọc | Dài hơn |
| **Hiệu suất** | Chậm hơn (gọi hàm) | Nhanh hơn |
| **Bộ nhớ** | Tốn Stack (nhiều call) | Ít hơn |
| **Stack Overflow** | Có thể xảy ra | Không |
| **Dễ debug** | Khó hơn | Dễ hơn |

### 📝 Khi nào nên dùng đệ quy?

```
┌─────────────────────────────────────────────────────────────┐
│              KHI NÀO NÊN DÙNG ĐỆ QUY?                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ✅ NÊN DÙNG ĐỆ QUY KHI:                                 │
│   • Bài toán tự nhiên chia thành bài toán con             │
│   • Cần code ngắn gọn, dễ đọc                            │
│   • Độ sâu đệ quy không quá lớn (n < 1000)               │
│   • Đã có memoization để tối ưu                          │
│                                                             │
│   Ví dụ: Binary search, DFS, Tree traversal, Fibonacci    │
│                                                             │
│   ❌ KHÔNG NÊN DÙNG ĐỆ QUY KHI:                           │
│   • Độ sâu lớn (gây Stack Overflow)                     │
│   • Cần hiệu suất cao nhất                               │
│   • Không có base case rõ ràng                           │
│                                                             │
│   Ví dụ: Đếm từ 1 đến 1,000,000                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Tóm tắt công thức

```
┌─────────────────────────────────────────────────────────────┐
│                    CÔNG THỨC ĐỆ QUY                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Factorial:      factorial(n) = n × factorial(n-1)       │
│   Fibonacci:      fib(n) = fib(n-1) + fib(n-2)            │
│   Tổng:           sum(n) = n + sum(n-1)                    │
│   Lũy thừa:       power(a,n) = a × power(a, n-1)          │
│   Đảo chuỗi:      reverse(s) = reverse(s[1:]) + s[0]     │
│   Binary search:  chia đôi, gọi đệ quy 1 nửa             │
│                                                             │
│   ═══════════════════════════════════════════════════════  │
│                                                             │
│   LUÔN LUÔN CÓ:                                            │
│   1. Base case (điều kiện dừng)                          │
│   2. Recursive case (gọi chính nó với tham số nhỏ hơn)   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

**📝 Ghi nhớ:**
1. **Đệ quy** = Hàm gọi chính nó
2. **Base case** = Điều kiện dừng (rất quan trọng!)
3. **Recursive case** = Gọi với tham số nhỏ hơn
4. Không có base case → Stack Overflow!
5. Đệ quy có thể tối ưu bằng **memoization**

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
