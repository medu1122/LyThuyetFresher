# THUẬT TOÁN TÌM KIẾM

## Mục lục
1. [Linear Search (Tìm kiếm tuyến tính)](#1-linear-search-tìm-kiếm-tuyến-tính)
2. [Binary Search (Tìm kiếm nhị phân)](#2-binary-search-tìm-kiếm-nhị-phân)
3. [So sánh Linear Search vs Binary Search](#3-so-sánh-linear-search-vs-binary-search)

---

## 1. Linear Search (Tìm kiếm tuyến tính)

### Ý tưởng

Duyệt **từ đầu đến cuối** mảng, so sánh từng phần tử với giá trị cần tìm.

```
Mảng: [4, 2, 7, 1, 9, 3]
Tìm: 7

Duyệt từng phần tử:
  [4] ≠ 7 → tiếp tục
  [2] ≠ 7 → tiếp tục
  [7] = 7 → TÌM THẤY tại vị trí 2 ✓

Số phép so sánh: 3
```

### Code Linear Search

```java
public class LinearSearch {
    
    // Trả về vị trí tìm thấy, -1 nếu không tìm thấy
    public static int linearSearch(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) {
                return i;  // Tìm thấy, trả về chỉ số
            }
        }
        return -1;  // Không tìm thấy
    }
    
    // Trả về số lần xuất hiện
    public static int countOccurrences(int[] arr, int target) {
        int count = 0;
        for (int value : arr) {
            if (value == target) {
                count++;
            }
        }
        return count;
    }
    
    // Tìm tất cả vị trí xuất hiện
    public static ArrayList<Integer> findAllPositions(int[] arr, int target) {
        ArrayList<Integer> positions = new ArrayList<>();
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) {
                positions.add(i);
            }
        }
        return positions;
    }
    
    public static void main(String[] args) {
        int[] arr = {4, 2, 7, 1, 9, 3, 7, 5};
        
        // Tìm một giá trị
        int result = linearSearch(arr, 7);
        System.out.println("Tìm 7: " + (result >= 0 ? "Tìm thấy tại vị trí " + result : "Không tìm thấy"));
        
        result = linearSearch(arr, 10);
        System.out.println("Tìm 10: " + (result >= 0 ? "Tìm thấy tại vị trí " + result : "Không tìm thấy"));
        
        // Đếm số lần xuất hiện
        System.out.println("Số lần 7 xuất hiện: " + countOccurrences(arr, 7));
        
        // Tìm tất cả vị trí
        System.out.println("Vị trí xuất hiện của 7: " + findAllPositions(arr, 7));
    }
}
```

**Output:**
```
Tìm 7: Tìm thấy tại vị trí 2
Tìm 10: Không tìm thấy
Số lần 7 xuất hiện: 2
Vị trí xuất hiện của 7: [2, 6]
```

### Độ phức tạp

| Trường hợp | Số phép so sánh | Độ phức tạp |
|------------|-----------------|-------------|
| Best (đầu tiên) | 1 | O(1) |
| Average | n/2 | O(n) |
| Worst (cuối cùng/không có) | n | O(n) |

---

## 2. Binary Search (Tìm kiếm nhị phân)

### Ý tưởng

**Yêu cầu:** Mảng **đã sắp xếp**!

Chia đôi mảng, so sánh với phần tử giữa, loại bỏ nửa không chứa giá trị cần tìm.

```
Mảng đã sắp xếp: [1, 3, 5, 7, 9, 11, 13, 15]
Tìm: 9

Bước 1: mid = (0 + 7) / 2 = 3 → arr[3] = 7
        9 > 7 → Tìm nửa bên PHẢI [9, 11, 13, 15]
        left = 4
        
        [1, 3, 5, 7, | 9, 11, 13, 15]
                      ↑ mid = 7
                      loại bỏ ←

Bước 2: mid = (4 + 7) / 2 = 5 → arr[5] = 11
        9 < 11 → Tìm nửa bên TRÁI [9]
        right = 4
        
        [1, 3, 5, 7, 9, | 11, 13, 15]
                          ↑
                          loại bỏ →

Bước 3: mid = (4 + 4) / 2 = 4 → arr[4] = 9
        9 == 9 → TÌM THẤY tại vị trí 4 ✓

Số phép so sánh: 3
(Linear Search cần 5)
```

### Minh họa bằng sơ đồ

```
Tìm 9 trong [1, 3, 5, 7, 9, 11, 13, 15]

         Bước 1                    Bước 2                    Bước 3
      ┌───────────┐            ┌───────────┐            ┌───────────┐
      │ 1 3 5 7 9 │ 11 13 15 │ │ 1 3 5 7 9 │ 11 13 15 │ │ 1 3 5 7 9 │ 11 13 15 │
      │     ↑     │          │ │     ↑     │          │ │     ↑     │          │
      │    mid=7  │          │ │   mid=11  │          │ │   mid=9   │          │
      │           │          │ │           │          │ │   TÌM THẤY│          │
      └───────────┘          │ │ loại phải │          │ │           │          │
          9>7, đi phải       └───────────┘          └───────────┘
```

### Code Binary Search

```java
public class BinarySearch {
    
    // Cách 1: Dùng vòng lặp (Iterative)
    public static int binarySearch(int[] arr, int target) {
        int left = 0;
        int right = arr.length - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;  // Tránh tràn số
            
            System.out.println("So sánh với arr[" + mid + "] = " + arr[mid]);
            
            if (arr[mid] == target) {
                return mid;  // Tìm thấy
            } else if (arr[mid] < target) {
                left = mid + 1;  // Tìm bên phải
            } else {
                right = mid - 1; // Tìm bên trái
            }
        }
        
        return -1;  // Không tìm thấy
    }
    
    // Cách 2: Dùng đệ quy (Recursive)
    public static int binarySearchRecursive(int[] arr, int target, int left, int right) {
        if (left > right) {
            return -1;  // Không tìm thấy
        }
        
        int mid = left + (right - left) / 2;
        System.out.println("So sánh với arr[" + mid + "] = " + arr[mid]);
        
        if (arr[mid] == target) {
            return mid;  // Tìm thấy
        } else if (arr[mid] < target) {
            return binarySearchRecursive(arr, target, mid + 1, right);
        } else {
            return binarySearchRecursive(arr, target, left, mid - 1);
        }
    }
    
    // Cách 3: Dùng thư viện Java (Arrays.binarySearch)
    public static int binarySearchLibrary(int[] arr, int target) {
        int result = Arrays.binarySearch(arr, target);
        return result >= 0 ? result : -1;
    }
    
    public static void main(String[] args) {
        int[] sortedArr = {1, 3, 5, 7, 9, 11, 13, 15};
        
        System.out.println("=== Binary Search (Iterative) ===");
        System.out.println("Tìm 9:");
        int result = binarySearch(sortedArr, 9);
        System.out.println("Kết quả: " + result);
        
        System.out.println("\n=== Binary Search (Recursive) ===");
        System.out.println("Tìm 7:");
        result = binarySearchRecursive(sortedArr, 7, 0, sortedArr.length - 1);
        System.out.println("Kết quả: " + result);
        
        System.out.println("\n=== Tìm giá trị không tồn tại ===");
        System.out.println("Tìm 8:");
        result = binarySearch(sortedArr, 8);
        System.out.println("Kết quả: " + result);
    }
}
```

**Output:**
```
=== Binary Search (Iterative) ===
Tìm 9:
So sánh với arr[3] = 7
So sánh với arr[5] = 11
So sánh với arr[4] = 9
Kết quả: 4

=== Binary Search (Recursive) ===
Tìm 7:
So sánh với arr[3] = 7
Kết quả: 3

=== Tìm giá trị không tồn tại ===
Tìm 8:
So sánh với arr[3] = 7
So sánh với arr[5] = 11
So sánh với arr[3] = 7
Kết quả: -1
```

### Binary Search với các biến thể

```java
// Tìm phần tử nhỏ nhất thỏa điều kiện
// Ví dụ: Tìm số nhỏ nhất >= target
public static int findFirstGreaterOrEqual(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    int result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] >= target) {
            result = mid;
            right = mid - 1;  // Tìm bên trái để tìm nhỏ nhất
        } else {
            left = mid + 1;
        }
    }
    
    return result;
}

// Tìm phần tử lớn nhất thỏa điều kiện
// Ví dụ: Tìm số lớn nhất <= target
public static int findLastLessOrEqual(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    int result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] <= target) {
            result = mid;
            left = mid + 1;  // Tìm bên phải để tìm lớn nhất
        } else {
            right = mid - 1;
        }
    }
    
    return result;
}
```

---

## 3. So sánh Linear Search vs Binary Search

### Bảng so sánh

| Tiêu chí | Linear Search | Binary Search |
|----------|---------------|---------------|
| **Điều kiện** | Không cần | Mảng phải sắp xếp |
| **Best Case** | O(1) (phần tử đầu tiên) | O(1) (phần tử giữa) |
| **Average Case** | O(n) | O(log n) |
| **Worst Case** | O(n) | O(log n) |
| **Số phép so sánh (n=1000)** | ~500 trung bình | ~10 |
| **Số phép so sánh (n=1,000,000)** | ~500,000 trung bình | ~20 |

### Minh họa số phép so sánh

```
Mảng 1,000,000 phần tử:

Linear Search:
  Best:     1 lần
  Average:  500,000 lần
  Worst:    1,000,000 lần
  ─────────────────────
  ████████████████████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░

Binary Search:
  Best:     1 lần
  Average:  20 lần
  Worst:    20 lần
  ─────────────────────
  █░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░

→ Binary Search NHANH HƠN 25,000 LẦN!
```

### Khi nào dùng thuật toán nào?

```
Linear Search:
✅ Dùng khi:
   - Mảng chưa sắp xếp
   - Mảng nhỏ (n < 50)
   - Tìm kiếm một lần duy nhất
   - Dữ liệu streaming (không thể sắp xếp trước)

❌ Không dùng khi:
   - Mảng lớn và đã sắp xếp (nên dùng Binary Search)
   - Tìm kiếm nhiều lần trên cùng mảng

Binary Search:
✅ Dùng khi:
   - Mảng đã sắp xếp
   - Tìm kiếm nhiều lần (sort một lần, search nhiều lần)
   - Mảng lớn

❌ Không dùng khi:
   - Mảng chưa sắp xếp (phải sort trước)
   - Mảng nhỏ (Linear đã đủ nhanh)
```

### Ví dụ thực tế

```java
public class SearchComparison {
    
    public static void main(String[] args) {
        // Mảng đã sắp xếp
        int[] sortedArr = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
        
        System.out.println("=== Mảng đã sắp xếp ===");
        System.out.println("Linear Search tìm 7: " + linearSearch(sortedArr, 7));
        System.out.println("Binary Search tìm 7: " + binarySearch(sortedArr, 7));
        
        // Mảng chưa sắp xếp
        int[] unsortedArr = {5, 2, 8, 1, 9, 3, 7, 4, 6, 10};
        
        System.out.println("\n=== Mảng chưa sắp xếp ===");
        System.out.println("Linear Search tìm 7: " + linearSearch(unsortedArr, 7));
        // Binary Search KHÔNG hoạt động đúng trên mảng chưa sắp xếp!
    }
    
    public static int linearSearch(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) return i;
        }
        return -1;
    }
    
    public static int binarySearch(int[] arr, int target) {
        int left = 0, right = arr.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (arr[mid] == target) return mid;
            else if (arr[mid] < target) left = mid + 1;
            else right = mid - 1;
        }
        return -1;
    }
}
```

### Độ phức tạp trực quan

```
Với n = 1,000 phần tử:

Linear:  ████████████████████████████████████ (1000 lần)
Binary:  ████ (10 lần)

Với n = 1,000,000 phần tử:

Linear:  ████████████████████████████████████ (1,000,000 lần)
Binary:  █████ (20 lần)

log₂(1,000,000) ≈ 20
log₂(1,000) ≈ 10
```

---

## Tóm tắt

### Công thức Binary Search

```
1. left = 0, right = n - 1
2. while (left <= right)
3.     mid = left + (right - left) / 2
4.     if (arr[mid] == target) return mid
5.     if (arr[mid] < target) left = mid + 1
6.     else right = mid - 1
7. return -1
```

### Điều kiện quan trọng

```
Linear Search:  ✅ Mảng bất kỳ
Binary Search:   ❌ Phải SẮP XẾP!

LUÔN LUÔN kiểm tra mảng đã sắp xếp chưa
trước khi dùng Binary Search!
```

### Checklist cho phỏng vấn

- [ ] Biết ý tưởng Linear Search: duyệt từ đầu đến cuối
- [ ] Biết ý tưởng Binary Search: chia đôi, loại bỏ nửa không cần
- [ ] Code được Binary Search bằng vòng lặp
- [ ] Code được Binary Search bằng đệ quy
- [ ] Biết điều kiện mảng phải sắp xếp
- [ ] Biết độ phức tạp: Linear O(n), Binary O(log n)
- [ ] Biết cách tránh tràn số: `mid = left + (right - left) / 2`
