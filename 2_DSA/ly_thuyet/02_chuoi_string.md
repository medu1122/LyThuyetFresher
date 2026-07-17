# CHUỖI (STRING) TRONG JAVA

## Mục lục
1. [Khai báo String và các cách khởi tạo](#1-khai-báo-string-và-các-cách-khởi-tạo)
2. [Các phương thức quan trọng](#2-các-phương-thức-quan-trọng)
3. [So sánh String](#3-so-sánh-string)
4. [String vs StringBuilder vs StringBuffer](#4-string-vs-stringbuilder-vs-stringbuffer)
5. [Ví dụ thực tế](#5-ví-dụ-thực-tế)

---

## 1. Khai báo String và các cách khởi tạo

### Các cách khởi tạo String

```java
// Cách 1: Khai báo trực tiếp (Literal) - dùng String Pool
String s1 = "Hello";

// Cách 2: Dùng từ khóa new - tạo object mới trong Heap
String s2 = new String("Hello");

// Cách 3: Khởi tạo từ mảng char
char[] chars = {'H', 'e', 'l', 'l', 'o'};
String s3 = new String(chars);

// Cách 4: Khởi tạo từ mảng byte
byte[] bytes = {72, 101, 108, 108, 111};
String s4 = new String(bytes, StandardCharsets.UTF_8);

// Cách 5: String rỗng
String empty1 = "";
String empty2 = new String();
```

### String Pool là gì?

```java
String s1 = "Hello";       // Đặt vào String Pool
String s2 = "Hello";       // Tham chiếu đến cùng object trong String Pool
String s3 = new String("Hello");  // Tạo object mới trong Heap

System.out.println(s1 == s2);  // true  - cùng tham chiếu
System.out.println(s1 == s3);  // false - khác tham chiếu
System.out.println(s1.equals(s3)); // true - cùng giá trị
```

**Giải thích:**
- Khi dùng literal `"Hello"`, JVM kiểm tra String Pool trước
- Nếu đã tồn tại, tái sử dụng; nếu chưa, tạo mới trong Pool
- Khi dùng `new String()`, luôn tạo object mới trong Heap

---

## 2. Các phương thức quan trọng

### 2.1. length() - Lấy độ dài chuỗi

```java
String str = "Hello World";
int length = str.length();  // 11
```

### 2.2. charAt() - Lấy ký tự tại vị trí

```java
String str = "Hello";
char c = str.charAt(0);  // 'H'
char c2 = str.charAt(4); // 'o'
// char c3 = str.charAt(10); // StringIndexOutOfBoundsException
```

### 2.3. substring() - Trích xuất chuỗi con

```java
String str = "Hello World";

// substring(int beginIndex) - từ vị trí đến cuối
String sub1 = str.substring(6);    // "World"

// substring(int begin, int end) - từ begin đến end-1
String sub2 = str.substring(0, 5); // "Hello"
String sub3 = str.substring(6, 11); // "World"
```

### 2.4. indexOf() - Tìm vị trí

```java
String str = "Hello World, Hello";

// Tìm ký tự
int pos1 = str.indexOf('o');      // 4 - vị trí đầu tiên
int pos2 = str.indexOf('o', 5);   // 8 - tìm từ vị trí 5

// Tìm chuỗi
int pos3 = str.indexOf("World");   // 6
int pos4 = str.indexOf("Hello");   // 0 - vị trí đầu tiên
int pos5 = str.indexOf("Java");    // -1 - không tìm thấy

// Tìm từ cuối
int pos6 = str.lastIndexOf("Hello"); // 13
```

### 2.5. equals() - So sánh nội dung

```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");
String s4 = "hello";

System.out.println(s1.equals(s2));   // true
System.out.println(s1.equals(s3));   // true
System.out.println(s1.equals(s4));   // false - phân biệt hoa thường

// So sánh không phân biệt hoa thường
System.out.println(s1.equalsIgnoreCase(s4)); // true
```

### 2.6. toUpperCase() và toLowerCase()

```java
String str = "Hello World";

String upper = str.toUpperCase();  // "HELLO WORLD"
String lower = str.toLowerCase();  // "hello world"
```

### 2.7. trim() - Xóa khoảng trắng thừa

```java
String str = "   Hello World   ";
String trimmed = str.trim();  // "Hello World"

// trim() chỉ xóa khoảng trắng đầu và cuối
// Không xóa khoảng trắng ở giữa
```

**Lưu ý:** Trong Java 11+, dùng `strip()` thay vì `trim()` vì xử lý Unicode tốt hơn.

```java
String str = "   Hello World   ";
String stripped = str.strip();   // "Hello World"
```

### 2.8. split() - Tách chuỗi

```java
String str = "apple,banana,orange";

// Tách theo dấu phẩy
String[] fruits = str.split(",");
// Result: ["apple", "banana", "orange"]

// Tách với giới hạn số phần tử
String[] limited = str.split(",", 2);
// Result: ["apple", "banana,orange"]

// Tách theo khoảng trắng
String text = "Hello   World";
String[] words = text.split("\\s+");  // Dùng regex cho nhiều khoảng trắng
// Result: ["Hello", "World"]
```

### 2.9. replace() - Thay thế

```java
String str = "Hello World";

// Thay thế ký tự
String r1 = str.replace('o', 'x');     // "Hellx Wxrld"

// Thay thế chuỗi
String r2 = str.replace("World", "Java"); // "Hello Java"

// Thay thế tất cả (regex)
String r3 = str.replaceAll("\\d", "#"); // Thay số bằng #

// Thay thế ký tự đầu tiên
String r4 = str.replaceFirst("o", "x"); // "Hellx World"
```

### 2.10. contains() - Kiểm tra chuỗi con

```java
String str = "Hello World";

System.out.println(str.contains("World"));   // true
System.out.println(str.contains("Java"));    // false
System.out.println(str.contains(""));        // true - luôn true
```

### 2.11. startsWith() và endsWith()

```java
String str = "Hello World";

System.out.println(str.startsWith("Hello"));  // true
System.out.println(str.startsWith("World"));  // false
System.out.println(str.endsWith("World"));    // true
System.out.println(str.startsWith("lo", 3));  // true - bắt đầu từ index 3
```

### 2.12. isEmpty() và isBlank()

```java
String s1 = "";
String s2 = "   ";
String s3 = "Hello";

System.out.println(s1.isEmpty());  // true - độ dài = 0
System.out.println(s2.isEmpty());  // false - có khoảng trắng
System.out.println(s2.isBlank());  // true - chỉ có khoảng trắng (Java 11+)
System.out.println(s3.isEmpty());  // false
```

---

## 3. So sánh String

### So sánh bằng == vs equals()

```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

// == so sánh THAM CHIẾU (địa chỉ bộ nhớ)
System.out.println(s1 == s2);  // true  - cùng trỏ đến String Pool
System.out.println(s1 == s3);  // false - s3 tạo object mới

// equals() so sánh NỘI DUNG
System.out.println(s1.equals(s3));  // true - cùng giá trị
```

### So sánh với compareTo()

```java
String s1 = "Apple";
String s2 = "Banana";
String s3 = "Apple";

System.out.println(s1.compareTo(s2));  // âm (-1) - Apple < Banana
System.out.println(s2.compareTo(s1));  // dương (1) - Banana > Apple
System.out.println(s1.compareTo(s3));  // 0 - bằng nhau
```

**Quy tắc compareTo():**
- Trả về 0: Hai chuỗi bằng nhau
- Trả về < 0: Chuỗi 1 nhỏ hơn chuỗi 2
- Trả về > 0: Chuỗi 1 lớn hơn chuỗi 2

---

## 4. String vs StringBuilder vs StringBuffer

### So sánh hiệu năng

```java
// String - Không thay đổi được (Immutable)
String str = "Hello";
str = str + " World";  // Tạo object mới, str cũ bị GC
// ❌ Chậm khi nối nhiều lần

// StringBuilder - Có thể thay đổi (Mutable), Không đồng bộ
StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");   // Thay đổi trực tiếp
sb.insert(5, ",");
sb.delete(5, 6);
// ✅ Nhanh, KHÔNG thread-safe

// StringBuffer - Có thể thay đổi (Mutable), Có đồng bộ
StringBuffer sbf = new StringBuffer("Hello");
sbf.append(" World");  // Thread-safe
// ✅ An toàn trong đa luồng, nhưng CHẬM hơn StringBuilder
```

### Bảng so sánh

| Đặc điểm | String | StringBuilder | StringBuffer |
|----------|--------|---------------|--------------|
| Mutable | Không | Có | Có |
| Thread-safe | Không | Không | Có |
| Hiệu năng | Chậm (khi nối nhiều) | Nhanh nhất | Chậm hơn Builder |
| Khi nào dùng | Chuỗi cố định | 1 luồng, thao tác nối | Nhiều luồng |

### Ví dụ sử dụng StringBuilder

```java
// Nối chuỗi nhiều lần - DÙNG StringBuilder
StringBuilder sb = new StringBuilder();
for (int i = 1; i <= 1000; i++) {
    sb.append(i).append(",");
}
String result = sb.toString();

// Đảo ngược chuỗi
String original = "Hello";
String reversed = new StringBuilder(original).reverse().toString();
// Result: "olleH"

// Xóa ký tự
StringBuilder sb2 = new StringBuilder("Hello World");
sb2.delete(5, 11);   // Xóa từ index 5 đến 11
System.out.println(sb2);  // "Hello"
```

---

## 5. Ví dụ thực tế

### Ví dụ 1: Đếm số từ trong chuỗi

```java
public static int countWords(String str) {
    if (str == null || str.isBlank()) {
        return 0;
    }
    String[] words = str.trim().split("\\s+");
    return words.length;
}

// Test
System.out.println(countWords("Hello World"));        // 2
System.out.println(countWords("   Java   Python   ")); // 2
```

### Ví dụ 2: Đảo ngược chuỗi

```java
// Cách 1: Dùng StringBuilder
public static String reverseString(String str) {
    return new StringBuilder(str).reverse().toString();
}

// Cách 2: Dùng mảng char
public static String reverseStringManual(String str) {
    char[] chars = str.toCharArray();
    int left = 0, right = chars.length - 1;
    
    while (left < right) {
        char temp = chars[left];
        chars[left] = chars[right];
        chars[right] = temp;
        left++;
        right--;
    }
    
    return new String(chars);
}

// Test
System.out.println(reverseString("Hello"));       // "olleH"
System.out.println(reverseString("Java Python")); // "nohtyP avaJ"
```

### Ví dụ 3: Kiểm tra palindrome

```java
public static boolean isPalindrome(String str) {
    String cleaned = str.toLowerCase().replaceAll("[^a-z0-9]", "");
    String reversed = new StringBuilder(cleaned).reverse().toString();
    return cleaned.equals(reversed);
}

// Test
System.out.println(isPalindrome("A man a plan a canal Panama")); // true
System.out.println(isPalindrome("Hello"));                       // false
System.out.println(isPalindrome("Racecar"));                     // true
```

### Ví dụ 4: Chuyển đổi format

```java
public static String toTitleCase(String str) {
    if (str == null || str.isBlank()) {
        return str;
    }
    
    String[] words = str.toLowerCase().split("\\s+");
    StringBuilder result = new StringBuilder();
    
    for (String word : words) {
        if (word.length() > 0) {
            result.append(Character.toUpperCase(word.charAt(0)));
            result.append(word.substring(1));
            result.append(" ");
        }
    }
    
    return result.toString().trim();
}

// Test
System.out.println(toTitleCase("hello world"));  // "Hello World"
System.out.println(toTitleCase("java programming")); // "Java Programming"
```

### Ví dụ 5: Trích xuất thông tin từ chuỗi

```java
// Ví dụ: Trích xuất email
public static String extractEmail(String text) {
    // Regex cho email đơn giản
    String regex = "[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}";
    Pattern pattern = Pattern.compile(regex);
    Matcher matcher = pattern.matcher(text);
    
    if (matcher.find()) {
        return matcher.group();
    }
    return null;
}

// Test
String text = "Liên hệ: contact@company.com hoặc info@demo.org";
System.out.println(extractEmail(text));  // "contact@company.com"
```

### Ví dụ 6: Mã hóa Caesar Cipher đơn giản

```java
public static String caesarCipher(String text, int shift) {
    StringBuilder result = new StringBuilder();
    
    for (char c : text.toCharArray()) {
        if (Character.isLetter(c)) {
            char base = Character.isUpperCase(c) ? 'A' : 'a';
            int offset = (c - base + shift) % 26;
            result.append((char) (base + offset));
        } else {
            result.append(c);
        }
    }
    
    return result.toString();
}

// Test
System.out.println(caesarCipher("ABC", 3));  // "DEF"
System.out.println(caesarCipher("XYZ", 3));  // "ABC"
```

---

## Tóm tắt các phương thức String thường dùng

| Phương thức | Mô tả | Ví dụ |
|-------------|-------|-------|
| `length()` | Lấy độ dài | `"Hello".length()` → 5 |
| `charAt(i)` | Ký tự tại i | `"Hello".charAt(1)` → 'e' |
| `substring(i,j)` | Chuỗi con | `"Hello".substring(1,4)` → "ell" |
| `indexOf(s)` | Vị trí chuỗi | `"Hello".indexOf("l")` → 2 |
| `equals(s)` | So sánh | `"a".equals("a")` → true |
| `toUpperCase()` | IN HOA | `"hi".toUpperCase()` → "HI" |
| `toLowerCase()` | in thường | `"HI".toLowerCase()` → "hi" |
| `trim()` | Xóa khoảng trắng | `" hi ".trim()` → "hi" |
| `split(s)` | Tách chuỗi | `"a,b".split(",")` → ["a","b"] |
| `replace(a,b)` | Thay thế | `"aabb".replace("b","c")` → "aacc" |
| `contains(s)` | Có chứa? | `"abc".contains("b")` → true |
| `isEmpty()` | Rỗng? | `"".isEmpty()` → true |

**Nguyên tắc quan trọng:**
- So sánh chuỗi: **LUÔN DÙNG `equals()`**
- Nối chuỗi nhiều lần: **DÙNG `StringBuilder`**
- Xử lý đa luồng: **DÙNG `StringBuffer`**
