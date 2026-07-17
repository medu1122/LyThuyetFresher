# MẢNG (ARRAY) TRONG JAVA

## Mục lục
1. [Khai báo và khởi tạo mảng](#1-khai-báo-và-khởi-tạo-mảng)
2. [Truy cập phần tử và duyệt mảng](#2-truy-cập-phần-tử-và-duyệt-mảng)
3. [Thêm/Xóa phần tử (không dùng ArrayList)](#3-thêmxóa-phần-tử-không-dùng-arraylist)
4. [Tìm Max/Min](#4-tìm-maxmin)
5. [Đếm phần tử thỏa điều kiện](#5-đếm-phần-tử-thỏa-điều-kiện)
6. [Code mẫu đầy đủ](#6-code-mẫu-đầy-đủ)

---

## 1. Khai báo và khởi tạo mảng

### Cú pháp khai báo

```java
// Cách 1: Khai báo với kích thước cố định
int[] arr = new int[5];          // Mảng 5 phần tử, giá trị mặc định = 0

// Cách 2: Khai báo và khởi tạo trực tiếp
int[] arr = {1, 2, 3, 4, 5};     // Mảng đã có giá trị

// Cách 3: Khai báo kiểu khác
int arr[] = new int[5];          // Dấu [] có thể đặt sau tên biến

// Cách 4: Mảng String
String[] names = {"An", "Bình", "Chi"};

// Cách 5: Mảng 2 chiều
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6}
};
```

### Lưu ý quan trọng
- Chỉ số mảng bắt đầu từ **0**
- Kích thước mảng được cố định khi khởi tạo
- `arr.length` trả về số phần tử của mảng

---

## 2. Truy cập phần tử và duyệt mảng

### Truy cập phần tử

```java
int[] arr = {10, 20, 30, 40, 50};

System.out.println(arr[0]);   // 10 - phần tử đầu tiên
System.out.println(arr[4]);   // 50 - phần tử cuối cùng
System.out.println(arr[arr.length - 1]); // 50 - cách lấy phần tử cuối
```

### Duyệt mảng bằng vòng for

```java
int[] arr = {10, 20, 30, 40, 50};

// Duyệt với chỉ số
for (int i = 0; i < arr.length; i++) {
    System.out.println("arr[" + i + "] = " + arr[i]);
}
```

**Kết quả:**
```
arr[0] = 10
arr[1] = 20
arr[2] = 30
arr[3] = 40
arr[4] = 50
```

### Duyệt mảng bằng for-each (Enhanced for loop)

```java
int[] arr = {10, 20, 30, 40, 50};

// Duyệt không cần chỉ số
for (int value : arr) {
    System.out.println(value);
}
```

**Kết quả:**
```
10
20
30
40
50
```

### So sánh for và for-each

| Tiêu chí | for | for-each |
|----------|-----|----------|
| Truy cập chỉ số | Có | Không |
| Sửa phần tử qua chỉ số | Có | Không |
| Đọc giá trị | Có | Có |
| Code ngắn gọn | Dài hơn | Ngắn hơn |

---

## 3. Thêm/Xóa phần tử (không dùng ArrayList)

### Thêm phần tử vào cuối mảng

```java
public class ArrayExample {
    
    // Thêm phần tử vào cuối mảng
    public static int[] addElement(int[] arr, int value) {
        // Tạo mảng mới lớn hơn 1 phần tử
        int[] newArr = new int[arr.length + 1];
        
        // Copy tất cả phần tử cũ sang mảng mới
        for (int i = 0; i < arr.length; i++) {
            newArr[i] = arr[i];
        }
        
        // Thêm phần tử mới vào cuối
        newArr[newArr.length - 1] = value;
        
        return newArr;
    }
    
    // Chèn phần tử vào vị trí bất kỳ
    public static int[] insertElement(int[] arr, int value, int position) {
        int[] newArr = new int[arr.length + 1];
        
        for (int i = 0; i < position; i++) {
            newArr[i] = arr[i];
        }
        newArr[position] = value;
        for (int i = position; i < arr.length; i++) {
            newArr[i + 1] = arr[i];
        }
        
        return newArr;
    }
}
```

### Xóa phần tử tại vị trí

```java
public static int[] removeElement(int[] arr, int position) {
    int[] newArr = new int[arr.length - 1];
    
    for (int i = 0; i < position; i++) {
        newArr[i] = arr[i];
    }
    for (int i = position + 1; i < arr.length; i++) {
        newArr[i - 1] = arr[i];
    }
    
    return newArr;
}
```

### Ví dụ sử dụng

```java
public static void main(String[] args) {
    int[] arr = {1, 2, 3, 4, 5};
    
    // Thêm vào cuối
    arr = addElement(arr, 6);
    System.out.println("Sau khi thêm: " + Arrays.toString(arr));
    // Output: [1, 2, 3, 4, 5, 6]
    
    // Chèn vào vị trí 2
    arr = insertElement(arr, 100, 2);
    System.out.println("Sau khi chèn: " + Arrays.toString(arr));
    // Output: [1, 2, 100, 3, 4, 5, 6]
    
    // Xóa phần tử tại vị trí 1
    arr = removeElement(arr, 1);
    System.out.println("Sau khi xóa: " + Arrays.toString(arr));
    // Output: [1, 100, 3, 4, 5, 6]
}
```

---

## 4. Tìm Max/Min

### Tìm giá trị lớn nhất

```java
public static int findMax(int[] arr) {
    if (arr == null || arr.length == 0) {
        throw new IllegalArgumentException("Mảng rỗng!");
    }
    
    int max = arr[0];  // Giả sử phần tử đầu tiên là lớn nhất
    
    for (int i = 1; i < arr.length; i++) {
        if (arr[i] > max) {
            max = arr[i];
        }
    }
    
    return max;
}
```

### Tìm giá trị nhỏ nhất

```java
public static int findMin(int[] arr) {
    if (arr == null || arr.length == 0) {
        throw new IllegalArgumentException("Mảng rỗng!");
    }
    
    int min = arr[0];  // Giả sử phần tử đầu tiên là nhỏ nhất
    
    for (int i = 1; i < arr.length; i++) {
        if (arr[i] < min) {
            min = arr[i];
        }
    }
    
    return min;
}
```

### Tìm cả Max và Min cùng lúc

```java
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
    
    return new int[]{min, max};  // [min, max]
}
```

---

## 5. Đếm phần tử thỏa điều kiện

### Đếm số phần tử thỏa điều kiện

```java
public static int countIf(int[] arr, int condition) {
    int count = 0;
    for (int value : arr) {
        if (value > condition) {  // Đếm số lớn hơn condition
            count++;
        }
    }
    return count;
}
```

### Đếm số chẵn/lẻ

```java
public static int countEvenOdd(int[] arr) {
    int evenCount = 0;
    int oddCount = 0;
    
    for (int value : arr) {
        if (value % 2 == 0) {
            evenCount++;
        } else {
            oddCount++;
        }
    }
    
    System.out.println("Số chẵn: " + evenCount);
    System.out.println("Số lẻ: " + oddCount);
    
    return evenCount;
}
```

### Đếm số lần xuất hiện của một giá trị

```java
public static int countOccurrences(int[] arr, int target) {
    int count = 0;
    for (int value : arr) {
        if (value == target) {
            count++;
        }
    }
    return count;
}
```

### Sử dụng Stream API (Java 8+)

```java
import java.util.Arrays;

int[] arr = {1, 2, 3, 4, 5, 3, 6, 3};

// Đếm số lớn hơn 3
long count = Arrays.stream(arr)
                   .filter(x -> x > 3)
                   .count();

// Đếm số 3 xuất hiện bao nhiêu lần
long threeCount = Arrays.stream(arr)
                        .filter(x -> x == 3)
                        .count();
```

---

## 6. Code mẫu đầy đủ

```java
import java.util.Arrays;

public class ArrayComprehensive {
    
    public static void main(String[] args) {
        // Khởi tạo mảng
        int[] numbers = {64, 25, 12, 22, 11, 90, 45};
        
        System.out.println("=== Mảng ban đầu ===");
        System.out.println(Arrays.toString(numbers));
        
        // 1. Tìm Max/Min
        System.out.println("\n=== Tìm Max/Min ===");
        System.out.println("Giá trị lớn nhất: " + findMax(numbers));
        System.out.println("Giá trị nhỏ nhất: " + findMin(numbers));
        
        // 2. Đếm phần tử
        System.out.println("\n=== Đếm phần tử ===");
        System.out.println("Số phần tử > 30: " + countIf(numbers, 30));
        System.out.println("Số lần xuất hiện của 12: " + countOccurrences(numbers, 12));
        
        // 3. Thêm phần tử
        System.out.println("\n=== Thêm phần tử ===");
        numbers = addElement(numbers, 100);
        System.out.println("Sau khi thêm 100: " + Arrays.toString(numbers));
        
        // 4. Xóa phần tử
        System.out.println("\n=== Xóa phần tử ===");
        numbers = removeElement(numbers, 0);  // Xóa phần tử đầu tiên
        System.out.println("Sau khi xóa vị trí 0: " + Arrays.toString(numbers));
        
        // 5. Sắp xếp mảng (xem thêm phần sắp xếp)
        System.out.println("\n=== Sắp xếp ===");
        Arrays.sort(numbers);
        System.out.println("Sau khi sắp xếp: " + Arrays.toString(numbers));
    }
    
    // Các phương thức đã định nghĩa ở trên
    public static int findMax(int[] arr) {
        int max = arr[0];
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > max) max = arr[i];
        }
        return max;
    }
    
    public static int findMin(int[] arr) {
        int min = arr[0];
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] < min) min = arr[i];
        }
        return min;
    }
    
    public static int countIf(int[] arr, int condition) {
        int count = 0;
        for (int value : arr) {
            if (value > condition) count++;
        }
        return count;
    }
    
    public static int countOccurrences(int[] arr, int target) {
        int count = 0;
        for (int value : arr) {
            if (value == target) count++;
        }
        return count;
    }
    
    public static int[] addElement(int[] arr, int value) {
        int[] newArr = new int[arr.length + 1];
        for (int i = 0; i < arr.length; i++) {
            newArr[i] = arr[i];
        }
        newArr[newArr.length - 1] = value;
        return newArr;
    }
    
    public static int[] removeElement(int[] arr, int position) {
        int[] newArr = new int[arr.length - 1];
        for (int i = 0; i < position; i++) {
            newArr[i] = arr[i];
        }
        for (int i = position + 1; i < arr.length; i++) {
            newArr[i - 1] = arr[i];
        }
        return newArr;
    }
}
```

**Output:**
```
=== Mảng ban đầu ===
[64, 25, 12, 22, 11, 90, 45]
=== Tìm Max/Min ===
Giá trị lớn nhất: 90
Giá trị nhỏ nhất: 11
=== Đếm phần tử ===
Số phần tử > 30: 3
Số lần xuất hiện của 12: 1
=== Thêm phần tử ===
Sau khi thêm 100: [64, 25, 12, 22, 11, 90, 45, 100]
=== Xóa phần tử ===
Sau khi xóa vị trí 0: [25, 12, 22, 11, 90, 45, 100]
=== Sắp xếp ===
Sau khi sắp xếp: [11, 12, 22, 25, 45, 90, 100]
```

---

## Tóm tắt

| Thao tác | Độ phức tạp | Ghi chú |
|----------|-------------|---------|
| Truy cập phần tử | O(1) | Theo chỉ số |
| Tìm kiếm | O(n) | Duyệt tuần tự |
| Thêm/Xóa (cuối) | O(n) | Cần tạo mảng mới |
| Thêm/Xóa (đầu/giữa) | O(n) | Cần dời phần tử |
| Tìm Max/Min | O(n) | Duyệt một lần |

**Lưu ý:** Vì mảng có kích thước cố định, nên trong thực tế người ta thường dùng `ArrayList` để thêm/xóa phần tử dễ dàng hơn.
