# BÀI TẬP DSA TRUNG BÌNH

## Mục lục
- [Bài 1: Sắp xếp mảng (3 thuật toán)](#bài-1-sắp-xếp-mảng-3-thuật-toán)
- [Bài 2: Tìm kiếm nhị phân](#bài-2-tìm-kiếm-nhị-phân)
- [Bài 3: Đệ quy - Tính tổng dãy số](#bài-3-đệ-quy---tính-tổng-dãy-số)
- [Bài 4: Đệ quy - Tính lũy thừa](#bài-4-đệ-quy---tính-lũy-thừa)
- [Bài 5: Tìm phần tử trùng lặp](#bài-5-tìm-phần-tử-trùng-lặp)
- [Bài 6: Gộp 2 mảng đã sắp xếp](#bài-6-gộp-2-mảng-đã-sắp-xếp)
- [Bài 7: Kiểm tra mảng đối xứng](#bài-7-kiểm-tra-mảng-đối-xứng)

---

## Bài 1: Sắp xếp mảng (3 thuật toán)

### Đề bài
Viết chương trình sắp xếp mảng bằng cả 3 thuật toán:
1. Bubble Sort
2. Selection Sort
3. Insertion Sort

### Đáp án

```java
import java.util.Arrays;

public class SortComparison {
    
    // ========== BUBBLE SORT ==========
    public static void bubbleSort(int[] arr) {
        int n = arr.length;
        for (int i = 0; i < n - 1; i++) {
            boolean swapped = false;
            for (int j = 0; j < n - 1 - i; j++) {
                if (arr[j] > arr[j + 1]) {
                    // Đổi chỗ
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                    swapped = true;
                }
            }
            if (!swapped) break;  // Đã sắp xếp xong
        }
    }
    
    // ========== SELECTION SORT ==========
    public static void selectionSort(int[] arr) {
        int n = arr.length;
        for (int i = 0; i < n - 1; i++) {
            int minIdx = i;
            for (int j = i + 1; j < n; j++) {
                if (arr[j] < arr[minIdx]) {
                    minIdx = j;
                }
            }
            // Đổi chỗ
            int temp = arr[minIdx];
            arr[minIdx] = arr[i];
            arr[i] = temp;
        }
    }
    
    // ========== INSERTION SORT ==========
    public static void insertionSort(int[] arr) {
        int n = arr.length;
        for (int i = 1; i < n; i++) {
            int key = arr[i];
            int j = i - 1;
            
            while (j >= 0 && arr[j] > key) {
                arr[j + 1] = arr[j];
                j--;
            }
            arr[j + 1] = key;
        }
    }
    
    public static void main(String[] args) {
        int[] arr1 = {64, 34, 25, 12, 22, 11, 90};
        int[] arr2 = arr1.clone();
        int[] arr3 = arr1.clone();
        
        System.out.println("Mảng ban đầu: " + Arrays.toString(arr1));
        System.out.println();
        
        // Bubble Sort
        bubbleSort(arr1);
        System.out.println("Bubble Sort: " + Arrays.toString(arr1));
        
        // Selection Sort
        selectionSort(arr2);
        System.out.println("Selection Sort: " + Arrays.toString(arr2));
        
        // Insertion Sort
        insertionSort(arr3);
        System.out.println("Insertion Sort: " + Arrays.toString(arr3));
    }
}
```

**Output:**
```
Mảng ban đầu: [64, 34, 25, 12, 22, 11, 90]

Bubble Sort: [11, 12, 22, 25, 34, 64, 90]
Selection Sort: [11, 12, 22, 25, 34, 64, 90]
Insertion Sort: [11, 12, 22, 25, 34, 64, 90]
```

---

## Bài 2: Tìm kiếm nhị phân

### Đề bài
Viết chương trình tìm kiếm nhị phân (cả cách lặp và đệ quy) trên mảng đã sắp xếp.

### Đáp án

```java
import java.util.Arrays;

public class BinarySearch {
    
    // Cách 1: Vòng lặp
    public static int binarySearchIterative(int[] arr, int target) {
        int left = 0;
        int right = arr.length - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            
            System.out.println("So sánh với arr[" + mid + "] = " + arr[mid]);
            
            if (arr[mid] == target) {
                return mid;
            } else if (arr[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        
        return -1;
    }
    
    // Cách 2: Đệ quy
    public static int binarySearchRecursive(int[] arr, int target, int left, int right) {
        if (left > right) {
            return -1;
        }
        
        int mid = left + (right - left) / 2;
        System.out.println("So sánh với arr[" + mid + "] = " + arr[mid]);
        
        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            return binarySearchRecursive(arr, target, mid + 1, right);
        } else {
            return binarySearchRecursive(arr, target, left, mid - 1);
        }
    }
    
    public static void main(String[] args) {
        int[] sortedArr = {1, 3, 5, 7, 9, 11, 13, 15, 17, 19};
        
        System.out.println("Mảng đã sắp xếp: " + Arrays.toString(sortedArr));
        System.out.println("\n=== Tìm 11 (có trong mảng) ===");
        int result = binarySearchIterative(sortedArr, 11);
        System.out.println("Kết quả: vị trí " + result);
        
        System.out.println("\n=== Tìm 8 (không có trong mảng) ===");
        result = binarySearchIterative(sortedArr, 8);
        System.out.println("Kết quả: " + result);
        
        System.out.println("\n=== Dùng đệ quy - Tìm 15 ===");
        result = binarySearchRecursive(sortedArr, 15, 0, sortedArr.length - 1);
        System.out.println("Kết quả: vị trí " + result);
    }
}
```

**Output:**
```
Mảng đã sắp xếp: [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]

=== Tìm 11 (có trong mảng) ===
So sánh với arr[4] = 9
So sánh với arr[7] = 15
So sánh với arr[5] = 11
Kết quả: vị trí 5

=== Tìm 8 (không có trong mảng) ===
So sánh với arr[4] = 9
So sánh với arr[1] = 3
So sánh với arr[2] = 5
So sánh với arr[3] = 7
Kết quả: -1

=== Dùng đệ quy - Tìm 15 ===
So sánh với arr[4] = 9
So sánh với arr[7] = 15
Kết quả: vị trí 7
```

---

## Bài 3: Đệ quy - Tính tổng dãy số

### Đề bài
Viết chương trình tính tổng 1 + 2 + 3 + ... + n bằng đệ quy.

### Đáp án

```java
public class SumRecursion {
    
    // Đệ quy
    public static int sumRecursive(int n) {
        // Base case
        if (n == 1) {
            return 1;
        }
        // Recursive case
        return n + sumRecursive(n - 1);
    }
    
    // Vòng lặp (để so sánh)
    public static int sumLoop(int n) {
        int sum = 0;
        for (int i = 1; i <= n; i++) {
            sum += i;
        }
        return sum;
    }
    
    public static void main(String[] args) {
        int n = 10;
        
        System.out.println("Tính tổng 1 + 2 + ... + " + n);
        System.out.println("Đệ quy: sum(" + n + ") = " + sumRecursive(n));
        System.out.println("Vòng lặp: sum(" + n + ") = " + sumLoop(n));
        
        // Minh họa quá trình
        System.out.println("\nQuá trình đệ quy:");
        printSumSteps(n);
    }
    
    public static void printSumSteps(int n) {
        if (n == 1) {
            System.out.println("sum(1) = 1");
            return;
        }
        System.out.println("sum(" + n + ") = " + n + " + sum(" + (n - 1) + ")");
        printSumSteps(n - 1);
    }
}
```

**Output:**
```
Tính tổng 1 + 2 + ... + 10
Đệ quy: sum(10) = 55
Vòng lặp: sum(10) = 55

Quá trình đệ quy:
sum(10) = 10 + sum(9)
sum(9) = 9 + sum(8)
sum(8) = 8 + sum(7)
sum(7) = 7 + sum(6)
sum(6) = 6 + sum(5)
sum(5) = 5 + sum(4)
sum(4) = 4 + sum(3)
sum(3) = 3 + sum(2)
sum(2) = 2 + sum(1)
sum(1) = 1
```

---

## Bài 4: Đệ quy - Tính lũy thừa

### Đề bài
Viết chương trình tính a^n (a mũ n) bằng đệ quy.
```
2^10 = 1024
3^5 = 243
```

### Đáp án

```java
public class PowerRecursion {
    
    // Cách 1: Đệ quy đơn giản
    public static double powerSimple(double a, int n) {
        if (n == 0) return 1;
        return a * powerSimple(a, n - 1);
    }
    
    // Cách 2: Đệ quy chia đôi (tối ưu hơn)
    // a^n = (a^(n/2))^2 nếu n chẵn
    // a^n = a * (a^(n/2))^2 nếu n lẻ
    public static double powerOptimized(double a, int n) {
        if (n == 0) return 1;
        if (n < 0) return 1 / powerOptimized(a, -n);
        
        double half = powerOptimized(a, n / 2);
        
        if (n % 2 == 0) {
            return half * half;
        } else {
            return a * half * half;
        }
    }
    
    // Vòng lặp để so sánh
    public static double powerLoop(double a, int n) {
        double result = 1;
        for (int i = 0; i < Math.abs(n); i++) {
            result *= a;
        }
        return n >= 0 ? result : 1 / result;
    }
    
    public static void main(String[] args) {
        System.out.println("So sánh các cách tính lũy thừa:");
        System.out.println();
        
        // Test 2^10
        System.out.println("2^10:");
        System.out.println("  Đệ quy đơn giản: " + powerSimple(2, 10));
        System.out.println("  Đệ quy tối ưu: " + powerOptimized(2, 10));
        System.out.println("  Vòng lặp: " + powerLoop(2, 10));
        
        // Test 3^5
        System.out.println("\n3^5:");
        System.out.println("  Đệ quy đơn giản: " + powerSimple(3, 5));
        System.out.println("  Đệ quy tối ưu: " + powerOptimized(3, 5));
        System.out.println("  Vòng lặp: " + powerLoop(3, 5));
        
        // Test 2^-3
        System.out.println("\n2^-3:");
        System.out.println("  Đệ quy tối ưu: " + powerOptimized(2, -3));
        System.out.println("  Vòng lặp: " + powerLoop(2, -3));
    }
}
```

**Output:**
```
So sánh các cách tính lũy thừa:

2^10:
  Đệ quy đơn giản: 1024.0
  Đệ quy tối ưu: 1024.0
  Vòng lặp: 1024.0

3^5:
  Đệ quy đơn giản: 243.0
  Đệ quy tối ưu: 243.0
  Vòng lặp: 243.0

2^-3:
  Đệ quy tối ưu: 0.125
  Vòng lặp: 0.125
```

---

## Bài 5: Tìm phần tử trùng lặp

### Đề bài
Viết chương trình tìm phần tử xuất hiện nhiều lần nhất trong mảng.
```
Input: [1, 2, 3, 2, 4, 3, 3, 5]
Output: 3 xuất hiện 3 lần
```

### Đáp án

```java
import java.util.*;

public class FindDuplicate {
    
    // Cách 1: Dùng HashMap
    public static void findMostFrequent(int[] arr) {
        Map<Integer, Integer> countMap = new HashMap<>();
        
        // Đếm số lần xuất hiện
        for (int num : arr) {
            countMap.put(num, countMap.getOrDefault(num, 0) + 1);
        }
        
        // Tìm phần tử có số lần xuất hiện nhiều nhất
        int mostFrequent = arr[0];
        int maxCount = 0;
        
        for (Map.Entry<Integer, Integer> entry : countMap.entrySet()) {
            System.out.println("  " + entry.getKey() + " xuất hiện " + entry.getValue() + " lần");
            if (entry.getValue() > maxCount) {
                maxCount = entry.getValue();
                mostFrequent = entry.getKey();
            }
        }
        
        System.out.println("\nPhần tử xuất hiện nhiều nhất: " + mostFrequent + " (" + maxCount + " lần)");
    }
    
    // Cách 2: Dùng TreeMap (tự động sắp xếp)
    public static void findAllDuplicates(int[] arr) {
        Map<Integer, Integer> treeMap = new TreeMap<>();
        
        for (int num : arr) {
            treeMap.put(num, treeMap.getOrDefault(num, 0) + 1);
        }
        
        System.out.println("Sắp xếp theo key:");
        for (Map.Entry<Integer, Integer> entry : treeMap.entrySet()) {
            if (entry.getValue() > 1) {
                System.out.println("  " + entry.getKey() + " xuất hiện " + entry.getValue() + " lần");
            }
        }
    }
    
    public static void main(String[] args) {
        int[] arr = {1, 2, 3, 2, 4, 3, 3, 5, 3};
        
        System.out.println("Mảng: " + Arrays.toString(arr));
        System.out.println("\n=== Tìm phần tử xuất hiện nhiều nhất ===");
        findMostFrequent(arr);
        
        System.out.println("\n=== Tìm tất cả phần tử trùng lặp ===");
        findAllDuplicates(arr);
    }
}
```

**Output:**
```
Mảng: [1, 2, 3, 2, 4, 3, 3, 5, 3]

=== Tìm phần tử xuất hiện nhiều nhất ===
  1 xuất hiện 1 lần
  2 xuất hiện 2 lần
  3 xuất hiện 4 lần
  4 xuất hiện 1 lần
  5 xuất hiện 1 lần

Phần tử xuất hiện nhiều nhất: 3 (4 lần)

=== Tìm tất cả phần tử trùng lặp ===
  2 xuất hiện 2 lần
  3 xuất hiện 4 lần
```

---

## Bài 6: Gộp 2 mảng đã sắp xếp

### Đề bài
Viết chương trình gộp 2 mảng đã sắp xếp thành 1 mảng đã sắp xếp.
```
Input: arr1 = [1, 3, 5, 7] và arr2 = [2, 4, 6, 8]
Output: [1, 2, 3, 4, 5, 6, 7, 8]
```

### Đáp án

```java
import java.util.Arrays;

public class MergeSortedArrays {
    
    // Cách 1: Dùng 2 con trỏ
    public static int[] mergeSorted(int[] arr1, int[] arr2) {
        int n1 = arr1.length;
        int n2 = arr2.length;
        int[] merged = new int[n1 + n2];
        
        int i = 0, j = 0, k = 0;
        
        // So sánh và gộp
        while (i < n1 && j < n2) {
            if (arr1[i] <= arr2[j]) {
                merged[k++] = arr1[i++];
            } else {
                merged[k++] = arr2[j++];
            }
        }
        
        // Copy phần còn lại của arr1
        while (i < n1) {
            merged[k++] = arr1[i++];
        }
        
        // Copy phần còn lại của arr2
        while (j < n2) {
            merged[k++] = arr2[j++];
        }
        
        return merged;
    }
    
    public static void main(String[] args) {
        int[] arr1 = {1, 3, 5, 7, 9};
        int[] arr2 = {2, 4, 6, 8, 10, 12};
        
        System.out.println("Mảng 1: " + Arrays.toString(arr1));
        System.out.println("Mảng 2: " + Arrays.toString(arr2));
        
        int[] merged = mergeSorted(arr1, arr2);
        System.out.println("Mảng sau khi gộp: " + Arrays.toString(merged));
        
        // Test với mảng có giá trị trùng
        int[] arr3 = {1, 3, 3, 5};
        int[] arr4 = {3, 3, 4, 6};
        
        System.out.println("\nMảng 3: " + Arrays.toString(arr3));
        System.out.println("Mảng 4: " + Arrays.toString(arr4));
        
        merged = mergeSorted(arr3, arr4);
        System.out.println("Mảng sau khi gộp: " + Arrays.toString(merged));
    }
}
```

**Output:**
```
Mảng 1: [1, 3, 5, 7, 9]
Mảng 2: [2, 4, 6, 8, 10, 12]
Mảng sau khi gộp: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 12]

Mảng 3: [1, 3, 3, 5]
Mảng 4: [3, 3, 4, 6]
Mảng sau khi gộp: [1, 3, 3, 3, 3, 4, 5, 6]
```

---

## Bài 7: Kiểm tra mảng đối xứng

### Đề bài
Viết chương trình kiểm tra một mảng có phải là mảng đối xứng (palindrome) hay không.
```
Mảng đối xứng: [1, 2, 3, 2, 1] → true
Mảng không đối xứng: [1, 2, 3, 4, 5] → false
```

### Đáp án

```java
import java.util.Arrays;

public class ArrayPalindrome {
    
    // Cách 1: So sánh từ 2 phía
    public static boolean isPalindrome(int[] arr) {
        int left = 0;
        int right = arr.length - 1;
        
        while (left < right) {
            if (arr[left] != arr[right]) {
                return false;
            }
            left++;
            right--;
        }
        
        return true;
    }
    
    // Cách 2: Đảo ngược và so sánh
    public static boolean isPalindromeReverse(int[] arr) {
        int[] reversed = new int[arr.length];
        
        // Đảo ngược
        for (int i = 0; i < arr.length; i++) {
            reversed[i] = arr[arr.length - 1 - i];
        }
        
        // So sánh
        return Arrays.equals(arr, reversed);
    }
    
    public static void main(String[] args) {
        int[][] testCases = {
            {1, 2, 3, 2, 1},      // Đối xứng
            {1, 2, 3, 4, 5},      // Không đối xứng
            {1, 1, 1, 1, 1},      // Đối xứng
            {1},                   // Đối xứng (1 phần tử)
            {},                    // Đối xứng (rỗng)
            {1, 2, 2, 1},          // Đối xứng
            {1, 2, 3, 3, 2, 1}    // Đối xứng
        };
        
        for (int i = 0; i < testCases.length; i++) {
            int[] arr = testCases[i];
            System.out.println("Mảng " + (i + 1) + ": " + Arrays.toString(arr));
            System.out.println("  So sánh 2 phía: " + isPalindrome(arr));
            System.out.println("  Đảo ngược: " + isPalindromeReverse(arr));
            System.out.println();
        }
    }
}
```

**Output:**
```
Mảng 1: [1, 2, 3, 2, 1]
  So sánh 2 phía: true
  Đảo ngược: true

Mảng 2: [1, 2, 3, 4, 5]
  So sánh 2 phía: false
  Đảo ngược: false

Mảng 3: [1, 1, 1, 1, 1]
  So sánh 2 phía: true
  Đảo ngược: true

Mảng 4: [1]
  So sánh 2 phía: true
  Đảo ngược: true

Mảng 5: []
  So sánh 2 phía: true
  Đảo ngược: true

Mảng 6: [1, 2, 2, 1]
  So sánh 2 phía: true
  Đảo ngược: true

Mảng 7: [1, 2, 3, 3, 2, 1]
  So sánh 2 phía: true
  Đảo ngược: true
```

---

## Tóm tắt đáp án

| Bài | Phương pháp | Độ phức tạp | Ghi chú |
|-----|-------------|-------------|---------|
| 1. Sắp xếp | 3 thuật toán | O(n²) mỗi cách | So sánh cách implement |
| 2. Binary Search | Lặp & Đệ quy | O(log n) | Mảng phải sắp xếp |
| 3. Tổng dãy | Đệ quy | O(n) | Base case n=1 |
| 4. Lũy thừa | Đệ quy chia đôi | O(log n) | Tối ưu hơn |
| 5. Trùng lặp | HashMap | O(n) | Đếm tần suất |
| 6. Gộp mảng | 2 con trỏ | O(n+m) | Merge Sort con |
| 7. Mảng đối xứng | So sánh 2 phía | O(n/2) | Palindrome array |
