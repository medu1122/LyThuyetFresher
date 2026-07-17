# BÀI TẬP DSA CƠ BẢN

## Mục lục
- [Bài 1: Kiểm tra số nguyên tố](#bài-1-kiểm-tra-số-nguyên-tố)
- [Bài 2: Kiểm tra số chính phương](#bài-2-kiểm-tra-số-chính-phương)
- [Bài 3: Tính giai thừa](#bài-3-tính-giai-thừa)
- [Bài 4: Dãy Fibonacci](#bài-4-dãy-fibonacci)
- [Bài 5: Đảo ngược số nguyên](#bài-5-đảo-ngược-số-nguyên)
- [Bài 6: Đảo ngược chuỗi](#bài-6-đảo-ngược-chuỗi)
- [Bài 7: Kiểm tra chuỗi đối xứng (Palindrome)](#bài-7-kiểm-tra-chuỗi-đối-xứng-palindrome)
- [Bài 8: Tìm số lớn nhất/nhỏ nhất trong mảng](#bài-8-tìm-số-lớn-nhấtnhỏ-nhất-trong-mảng)
- [Bài 9: Đếm số lần xuất hiện của ký tự](#bài-9-đếm-số-lần-xuất-hiện-của-ký-tự)
- [Bài 10: FizzBuzz](#bài-10-fizzbuzz)

---

## Bài 1: Kiểm tra số nguyên tố

### Đề bài
Viết chương trình kiểm tra một số nguyên có phải là số nguyên tố hay không.
Số nguyên tố là số chỉ chia hết cho 1 và chính nó.

### Gợi ý
- Số nguyên tố phải lớn hơn 1
- Kiểm tra từ 2 đến √n
- Nếu chia hết cho bất kỳ số nào trong khoảng đó → không phải số nguyên tố

### Đáp án

```java
public class PrimeNumber {
    
    public static boolean isPrime(int n) {
        // Số nguyên tố phải > 1
        if (n <= 1) {
            return false;
        }
        
        // Kiểm tra từ 2 đến √n
        for (int i = 2; i <= Math.sqrt(n); i++) {
            if (n % i == 0) {
                return false;  // Chia hết → không phải số nguyên tố
            }
        }
        
        return true;  // Không chia hết cho số nào → là số nguyên tố
    }
    
    public static void main(String[] args) {
        int[] numbers = {1, 2, 3, 4, 5, 10, 11, 13, 17, 19, 25};
        
        for (int n : numbers) {
            System.out.println(n + " là số nguyên tố: " + isPrime(n));
        }
    }
}
```

**Output:**
```
1 là số nguyên tố: false
2 là số nguyên tố: true
3 là số nguyên tố: true
4 là số nguyên tố: false
5 là số nguyên tố: true
10 là số nguyên tố: false
11 là số nguyên tố: true
13 là số nguyên tố: true
17 là số nguyên tố: true
19 là số nguyên tố: true
25 là số nguyên tố: false
```

---

## Bài 2: Kiểm tra số chính phương

### Đề bài
Viết chương trình kiểm tra một số có phải là số chính phương hay không.
Số chính phương là số có căn bậc hai là một số nguyên (1, 4, 9, 16, 25, ...).

### Gợi ý
- Tính căn bậc hai của n
- Kiểm tra xem `sqrt(n) * sqrt(n)` có bằng n không
- Hoặc kiểm tra xem `(int)sqrt(n)` có bằng sqrt(n) không

### Đáp án

```java
public class PerfectSquare {
    
    public static boolean isPerfectSquare(int n) {
        if (n < 0) {
            return false;
        }
        
        int sqrt = (int) Math.sqrt(n);
        return sqrt * sqrt == n;
    }
    
    public static void main(String[] args) {
        int[] numbers = {1, 2, 4, 9, 15, 16, 25, 26, 36, 49, 50};
        
        for (int n : numbers) {
            System.out.println(n + " là số chính phương: " + isPerfectSquare(n));
        }
    }
}
```

**Output:**
```
1 là số chính phương: true
2 là số chính phương: false
4 là số chính phương: true
9 là số chính phương: true
15 là số chính phương: false
16 là số chính phương: true
25 là số chính phương: true
26 là số chính phương: false
36 là số chính phương: true
49 là số chính phương: true
50 là số chính phương: false
```

---

## Bài 3: Tính giai thừa

### Đề bài
Viết chương trình tính giai thừa của một số nguyên dương bằng cả đệ quy và vòng lặp.
```
n! = n × (n-1) × (n-2) × ... × 1
```

### Gợi ý
- Base case: 0! = 1 và 1! = 1
- Recursive case: n! = n × (n-1)!

### Đáp án

```java
public class Factorial {
    
    // Cách 1: Đệ quy
    public static long factorialRecursive(int n) {
        if (n <= 1) {
            return 1;
        }
        return n * factorialRecursive(n - 1);
    }
    
    // Cách 2: Vòng lặp
    public static long factorialLoop(int n) {
        long result = 1;
        for (int i = 2; i <= n; i++) {
            result *= i;
        }
        return result;
    }
    
    public static void main(String[] args) {
        int n = 10;
        
        System.out.println("Tính " + n + "! bằng đệ quy: " + factorialRecursive(n));
        System.out.println("Tính " + n + "! bằng vòng lặp: " + factorialLoop(n));
        
        // In bảng giai thừa
        System.out.println("\nBảng giai thừa:");
        for (int i = 0; i <= 10; i++) {
            System.out.println(i + "! = " + factorialLoop(i));
        }
    }
}
```

**Output:**
```
Tính 10! bằng đệ quy: 3628800
Tính 10! bằng vòng lặp: 3628800

Bảng giai thừa:
0! = 1
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120
6! = 720
7! = 5040
8! = 40320
9! = 362880
10! = 3628800
```

---

## Bài 4: Dãy Fibonacci

### Đề bài
Viết chương trình in n số Fibonacci đầu tiên.
```
F(0) = 0, F(1) = 1
F(n) = F(n-1) + F(n-2)
Dãy: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ...
```

### Gợi ý
- In 2 số đầu tiên (0, 1)
- Mỗi số tiếp theo = tổng 2 số trước đó

### Đáp án

```java
import java.util.Arrays;

public class Fibonacci {
    
    // Cách 1: Vòng lặp (khuyến khích)
    public static void printFibonacciLoop(int n) {
        if (n <= 0) return;
        
        long[] fib = new long[n];
        fib[0] = 0;
        System.out.print(fib[0]);
        
        if (n > 1) {
            fib[1] = 1;
            System.out.print(", " + fib[1]);
        }
        
        for (int i = 2; i < n; i++) {
            fib[i] = fib[i - 1] + fib[i - 2];
            System.out.print(", " + fib[i]);
        }
        System.out.println();
    }
    
    // Cách 2: Đệ quy (chậm hơn)
    public static long fibonacciRecursive(int n) {
        if (n <= 1) return n;
        return fibonacciRecursive(n - 1) + fibonacciRecursive(n - 2);
    }
    
    public static void main(String[] args) {
        int n = 15;
        
        System.out.println(n + " số Fibonacci đầu tiên (vòng lặp):");
        printFibonacciLoop(n);
        
        System.out.println("\nDãy Fibonacci (đệ quy):");
        for (int i = 0; i < n; i++) {
            System.out.print(fibonacciRecursive(i) + " ");
        }
    }
}
```

**Output:**
```
15 số Fibonacci đầu tiên (vòng lặp):
0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377

Dãy Fibonacci (đệ quy):
0 1 1 2 3 5 8 13 21 34 55 89 144 233 377
```

---

## Bài 5: Đảo ngược số nguyên

### Đề bài
Viết chương trình đảo ngược một số nguyên.
```
Input: 12345 → Output: 54321
Input: 1000 → Output: 1
Input: -321 → Output: -123
```

### Gợi ý
- Tách từng chữ số bằng phép chia lấy dư `% 10`
- Ghép các chữ số lại bằng phép nhân và cộng
- Xử lý trường hợp số âm

### Đáp án

```java
public class ReverseNumber {
    
    public static int reverseNumber(int n) {
        boolean isNegative = n < 0;
        
        if (isNegative) {
            n = -n;  // Chuyển thành số dương
        }
        
        int reversed = 0;
        while (n > 0) {
            int digit = n % 10;  // Lấy chữ số cuối
            reversed = reversed * 10 + digit;  // Ghép vào kết quả
            n = n / 10;  // Bỏ chữ số cuối
        }
        
        return isNegative ? -reversed : reversed;
    }
    
    public static void main(String[] args) {
        int[] numbers = {12345, 1000, -321, 0, 999};
        
        for (int n : numbers) {
            System.out.println(n + " → " + reverseNumber(n));
        }
    }
}
```

**Output:**
```
12345 → 54321
1000 → 1
-321 → -123
0 → 0
999 → 999
```

---

## Bài 6: Đảo ngược chuỗi

### Đề bài
Viết chương trình đảo ngược một chuỗi.
```
Input: "Hello" → Output: "olleH"
Input: "Java Programming" → Output: "gnimmargorP avaJ"
```

### Gợi ý
- Cách 1: Dùng StringBuilder
- Cách 2: Dùng mảng char
- Cách 3: Dùng đệ quy

### Đáp án

```java
public class ReverseString {
    
    // Cách 1: Dùng StringBuilder
    public static String reverseWithStringBuilder(String str) {
        return new StringBuilder(str).reverse().toString();
    }
    
    // Cách 2: Dùng mảng char
    public static String reverseWithCharArray(String str) {
        char[] chars = str.toCharArray();
        int left = 0;
        int right = chars.length - 1;
        
        while (left < right) {
            // Đổi chỗ hai ký tự
            char temp = chars[left];
            chars[left] = chars[right];
            chars[right] = temp;
            left++;
            right--;
        }
        
        return new String(chars);
    }
    
    // Cách 3: Dùng đệ quy
    public static String reverseRecursive(String str) {
        if (str.isEmpty()) {
            return str;
        }
        return reverseRecursive(str.substring(1)) + str.charAt(0);
    }
    
    public static void main(String[] args) {
        String str = "Hello World";
        
        System.out.println("Chuỗi gốc: \"" + str + "\"");
        System.out.println("Đảo (StringBuilder): \"" + reverseWithStringBuilder(str) + "\"");
        System.out.println("Đảo (CharArray): \"" + reverseWithCharArray(str) + "\"");
        System.out.println("Đảo (Đệ quy): \"" + reverseRecursive(str) + "\"");
    }
}
```

**Output:**
```
Chuỗi gốc: "Hello World"
Đảo (StringBuilder): "dlroW olleH"
Đảo (CharArray): "dlroW olleH"
Đảo (Đệ quy): "dlroW olleH"
```

---

## Bài 7: Kiểm tra chuỗi đối xứng (Palindrome)

### Đề bài
Viết chương trình kiểm tra một chuỗi có phải là Palindrome hay không.
Palindrome là chuỗi đọc xuôi và ngược đều giống nhau.
```
"racecar" → true
"hello" → false
"A man a plan a canal Panama" → true (bỏ qua khoảng trắng và hoa thường)
```

### Gợi ý
- So sánh ký tự ở vị trí i với ký tự ở vị trí n-1-i
- Hoặc đảo ngược chuỗi và so sánh với chuỗi gốc
- Cần xử lý hoa/thường và loại bỏ ký tự đặc biệt

### Đáp án

```java
public class Palindrome {
    
    // Cách 1: Dùng StringBuilder
    public static boolean isPalindrome(String str) {
        // Loại bỏ khoảng trắng và chuyển về chữ thường
        String cleaned = str.toLowerCase().replaceAll("[^a-z0-9]", "");
        
        String reversed = new StringBuilder(cleaned).reverse().toString();
        return cleaned.equals(reversed);
    }
    
    // Cách 2: Dùng vòng lặp (không dùng StringBuilder)
    public static boolean isPalindromeManual(String str) {
        String cleaned = str.toLowerCase().replaceAll("[^a-z0-9]", "");
        
        int left = 0;
        int right = cleaned.length() - 1;
        
        while (left < right) {
            if (cleaned.charAt(left) != cleaned.charAt(right)) {
                return false;
            }
            left++;
            right--;
        }
        
        return true;
    }
    
    public static void main(String[] args) {
        String[] strings = {
            "racecar",
            "hello",
            "A man a plan a canal Panama",
            "Was it a car or a cat I saw",
            "Madam",
            "Java",
            "12321",
            "12345"
        };
        
        for (String s : strings) {
            System.out.println("\"" + s + "\" là Palindrome: " + isPalindrome(s));
        }
    }
}
```

**Output:**
```
"racecar" là Palindrome: true
"hello" là Palindrome: false
"A man a plan a canal Panama" là Palindrome: true
"Was it a car or a cat I saw" là Palindrome: true
"Madam" là Palindrome: true
"Java" là Palindrome: false
"12321" là Palindrome: true
"12345" là Palindrome: false
```

---

## Bài 8: Tìm số lớn nhất/nhỏ nhất trong mảng

### Đề bài
Viết chương trình tìm số lớn nhất và nhỏ nhất trong một mảng số nguyên.

### Gợi ý
- Giả sử phần tử đầu tiên là max/min
- Duyệt mảng, so sánh và cập nhật nếu tìm thấy giá trị lớn hơn/nhỏ hơn

### Đáp án

```java
import java.util.Arrays;

public class MaxMinArray {
    
    public static int findMax(int[] arr) {
        if (arr == null || arr.length == 0) {
            throw new IllegalArgumentException("Mảng rỗng!");
        }
        
        int max = arr[0];
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > max) {
                max = arr[i];
            }
        }
        return max;
    }
    
    public static int findMin(int[] arr) {
        if (arr == null || arr.length == 0) {
            throw new IllegalArgumentException("Mảng rỗng!");
        }
        
        int min = arr[0];
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] < min) {
                min = arr[i];
            }
        }
        return min;
    }
    
    public static int[] findMaxMin(int[] arr) {
        int max = arr[0];
        int min = arr[0];
        
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > max) {
                max = arr[i];
            }
            if (arr[i] < min) {
                min = arr[i];
            }
        }
        
        return new int[]{min, max};
    }
    
    public static void main(String[] args) {
        int[] numbers = {64, 25, 12, 22, 11, 90, 45, 33};
        
        System.out.println("Mảng: " + Arrays.toString(numbers));
        System.out.println("Số lớn nhất: " + findMax(numbers));
        System.out.println("Số nhỏ nhất: " + findMin(numbers));
        
        int[] result = findMaxMin(numbers);
        System.out.println("Min = " + result[0] + ", Max = " + result[1]);
    }
}
```

**Output:**
```
Mảng: [64, 25, 12, 22, 11, 90, 45, 33]
Số lớn nhất: 90
Số nhỏ nhất: 11
Min = 11, Max = 90
```

---

## Bài 9: Đếm số lần xuất hiện của ký tự

### Đề bài
Viết chương trình đếm số lần xuất hiện của mỗi ký tự trong một chuỗi.
```
Input: "hello"
Output: h=1, e=1, l=2, o=1
```

### Gợi ý
- Dùng HashMap<Character, Integer> để đếm
- Duyệt từng ký tự trong chuỗi
- Tăng counter hoặc thêm mới vào map

### Đáp án

```java
import java.util.HashMap;
import java.util.Map;

public class CountCharacters {
    
    public static Map<Character, Integer> countChars(String str) {
        Map<Character, Integer> charCount = new HashMap<>();
        
        for (char c : str.toCharArray()) {
            // Nếu ký tự đã có, tăng giá trị lên 1
            // Nếu chưa có, thêm vào với giá trị 1
            charCount.put(c, charCount.getOrDefault(c, 0) + 1);
        }
        
        return charCount;
    }
    
    public static void main(String[] args) {
        String str = "Hello World";
        
        System.out.println("Chuỗi: \"" + str + "\"");
        System.out.println("Số lần xuất hiện của mỗi ký tự:");
        
        Map<Character, Integer> result = countChars(str);
        for (Map.Entry<Character, Integer> entry : result.entrySet()) {
            System.out.println("  '" + entry.getKey() + "' xuất hiện " + entry.getValue() + " lần");
        }
    }
}
```

**Output:**
```
Chuỗi: "Hello World"
Số lần xuất hiện của mỗi ký tự:
  H xuất hiện 1 lần
  e xuất hiện 1 lần
  l xuất hiện 3 lần
  o xuất hiện 2 lần
   xuất hiện 1 lần
  W xuất hiện 1 lần
  r xuất hiện 1 lần
  d xuất hiện 1 lần
```

---

## Bài 10: FizzBuzz

### Đề bài
Viết chương trình in các số từ 1 đến 100.
- Nếu chia hết cho 3 → in "Fizz"
- Nếu chia hết cho 5 → in "Buzz"
- Nếu chia hết cho cả 3 và 5 → in "FizzBuzz"
- Ngược lại → in số

### Gợi ý
- Kiểm tra chia hết cho 15 (3×5) trước
- Sau đó kiểm tra chia hết cho 3 hoặc 5

### Đáp án

```java
public class FizzBuzz {
    
    public static String fizzBuzz(int n) {
        if (n % 15 == 0) {  // Chia hết cho cả 3 và 5
            return "FizzBuzz";
        } else if (n % 3 == 0) {
            return "Fizz";
        } else if (n % 5 == 0) {
            return "Buzz";
        } else {
            return String.valueOf(n);
        }
    }
    
    public static void main(String[] args) {
        System.out.println("FizzBuzz từ 1 đến 30:");
        
        for (int i = 1; i <= 30; i++) {
            System.out.printf("%-10s", fizzBuzz(i));
            if (i % 5 == 0) {
                System.out.println();
            }
        }
    }
}
```

**Output:**
```
FizzBuzz từ 1 đến 30:
1         2         Fizz      4         Buzz      
Fizz      7         8         Fizz      Buzz      
11        Fizz      13        14        FizzBuzz  
16        17        Fizz      19        Buzz      
Fizz      22        23        Fizz      Buzz      
26        Fizz      28        29        FizzBuzz  
```

---

## Tóm tắt đáp án

| Bài | Phương pháp | Độ phức tạp |
|-----|-------------|-------------|
| 1. Số nguyên tố | Thử chia đến √n | O(√n) |
| 2. Số chính phương | Kiểm tra √n * √n = n | O(1) |
| 3. Giai thừa | Đệ quy hoặc vòng lặp | O(n) |
| 4. Fibonacci | Vòng lặp (đệ quy chậm) | O(n) |
| 5. Đảo số | % 10 và * 10 | O(log n) |
| 6. Đảo chuỗi | StringBuilder hoặc char[] | O(n) |
| 7. Palindrome | So sánh 2 phía | O(n) |
| 8. Max/Min | Duyệt mảng | O(n) |
| 9. Đếm ký tự | HashMap | O(n) |
| 10. FizzBuzz | Chia % | O(n) |
