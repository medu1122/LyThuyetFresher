# Thuật toán sắp xếp

## Mục lục

1. [Bubble Sort](#1-bubble-sort)
2. [Selection Sort](#2-selection-sort)
3. [Insertion Sort](#3-insertion-sort)
4. [So sánh độ phức tạp](#4-so-sánh-độ-phức-tạp)

---

## Sơ đồ minh họa

![Thuật toán sắp xếp](../../assets/svg/sorting-algorithms.svg)

---

## 1. Bubble Sort

### Ý tưởng

So sánh **hai phần tử liền kề** và **đổi chỗ** nếu chúng sai thứ tự. Lặp lại cho đến khi không còn đổi chỗ.

### Minh họa

```
Mang ban dau: [5, 2, 9, 1, 5, 6]

Round 1:
  [5, 2, 9, 1, 5, 6] -> so sanh 5 va 2 -> doi -> [2, 5, 9, 1, 5, 6]
  [2, 5, 9, 1, 5, 6] -> so sanh 5 va 9 -> giu nguyen
  [2, 5, 9, 1, 5, 6] -> so sanh 9 va 1 -> doi -> [2, 5, 1, 9, 5, 6]
  [2, 5, 1, 9, 5, 6] -> so sanh 9 va 5 -> doi -> [2, 5, 1, 5, 9, 6]
  [2, 5, 1, 5, 9, 6] -> so sanh 9 va 6 -> doi -> [2, 5, 1, 5, 6, 9]

Round 2:
  [2, 5, 1, 5, 6, 9] -> so sanh 2 va 5 -> giu
  [2, 5, 1, 5, 6, 9] -> so sanh 5 va 1 -> doi -> [2, 1, 5, 5, 6, 9]
  ...

Ket qua: [1, 2, 5, 5, 6, 9]
```

### Code

```java
public class BubbleSort {

    public static void bubbleSort(int[] arr) {
        int n = arr.length;
        boolean swapped;

        for (int i = 0; i < n - 1; i++) {
            swapped = false;

            for (int j = 0; j < n - 1 - i; j++) {
                if (arr[j] > arr[j + 1]) {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                    swapped = true;
                }
            }

            if (!swapped) {
                break;
            }

            System.out.println("Round " + (i + 1) + ": " + Arrays.toString(arr));
        }
    }

    public static void main(String[] args) {
        int[] arr = {5, 2, 9, 1, 5, 6};
        System.out.println("Mang ban dau: " + Arrays.toString(arr));
        bubbleSort(arr);
        System.out.println("Ket qua: " + Arrays.toString(arr));
    }
}
```

**Output:**

```
Mang ban dau: [5, 2, 9, 1, 5, 6]
Round 1: [2, 5, 1, 5, 6, 9]
Round 2: [2, 1, 5, 5, 6, 9]
Round 3: [1, 2, 5, 5, 6, 9]
Ket qua: [1, 2, 5, 5, 6, 9]
```

---

## 2. Selection Sort

### Ý tưởng

Tìm **phần tử nhỏ nhất** trong phần chưa sắp xếp, **đưa lên đầu** (đổi chỗ với vị trí đầu tiên của phần chưa sắp xếp).

### Minh họa

```
Mang ban dau: [5, 2, 9, 1, 5, 6]

Round 1: Tim min trong [5, 2, 9, 1, 5, 6]
  Min = 1 tai vi tri 3
  Doi arr[0] va arr[3]
  [1, 2, 9, 5, 5, 6]

Round 2: Tim min trong [2, 9, 5, 5, 6]
  Min = 2 tai vi tri 1
  Khong can doi
  [1, 2, 9, 5, 5, 6]

Round 3: Tim min trong [9, 5, 5, 6]
  Min = 5 tai vi tri 3
  Doi arr[2] va arr[3]
  [1, 2, 5, 9, 5, 6]

...

Ket qua: [1, 2, 5, 5, 6, 9]
```

### Code

```java
public class SelectionSort {

    public static void selectionSort(int[] arr) {
        int n = arr.length;

        for (int i = 0; i < n - 1; i++) {
            int minIdx = i;
            for (int j = i + 1; j < n; j++) {
                if (arr[j] < arr[minIdx]) {
                    minIdx = j;
                }
            }

            int temp = arr[minIdx];
            arr[minIdx] = arr[i];
            arr[i] = temp;

            System.out.println("Round " + (i + 1) + ": " + Arrays.toString(arr));
        }
    }

    public static void main(String[] args) {
        int[] arr = {5, 2, 9, 1, 5, 6};
        System.out.println("Mang ban dau: " + Arrays.toString(arr));
        selectionSort(arr);
        System.out.println("Ket qua: " + Arrays.toString(arr));
    }
}
```

**Output:**

```
Mang ban dau: [5, 2, 9, 1, 5, 6]
Round 1: [1, 2, 9, 5, 5, 6]
Round 2: [1, 2, 9, 5, 5, 6]
Round 3: [1, 2, 5, 9, 5, 6]
Round 4: [1, 2, 5, 5, 9, 6]
Round 5: [1, 2, 5, 5, 6, 9]
Ket qua: [1, 2, 5, 5, 6, 9]
```

---

## 3. Insertion Sort

### Ý tưởng

Với mỗi phần tử, **chèn nó vào đúng vị trí** trong phần mảng đã sắp xếp (bên trái).

### Minh họa

```
Mang ban dau: [5, 2, 9, 1, 5, 6]

Buoc 1: Chen arr[1] = 2 vao [5]
  Da sap xep: [5]
  Chen 2: [2, 5, 9, 1, 5, 6]

Buoc 2: Chen arr[2] = 9 vao [2, 5]
  Da sap xep: [2, 5]
  9 > 5 -> giu nguyen: [2, 5, 9, 1, 5, 6]

Buoc 3: Chen arr[3] = 1 vao [2, 5, 9]
  Da sap xep: [2, 5, 9]
  Chen 1 vao dau: [1, 2, 5, 9, 5, 6]

Buoc 4: Chen arr[4] = 5 vao [1, 2, 5, 9]
  Da sap xep: [1, 2, 5, 9]
  Chen 5 giua 2 va 9: [1, 2, 5, 5, 9, 6]

...

Ket qua: [1, 2, 5, 5, 6, 9]
```

### Code

```java
public class InsertionSort {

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

            System.out.println("Buoc " + i + ": " + Arrays.toString(arr));
        }
    }

    public static void main(String[] args) {
        int[] arr = {5, 2, 9, 1, 5, 6};
        System.out.println("Mang ban dau: " + Arrays.toString(arr));
        insertionSort(arr);
        System.out.println("Ket qua: " + Arrays.toString(arr));
    }
}
```

**Output:**

```
Mang ban dau: [5, 2, 9, 1, 5, 6]
Buoc 1: [2, 5, 9, 1, 5, 6]
Buoc 2: [2, 5, 9, 1, 5, 6]
Buoc 3: [1, 2, 5, 9, 5, 6]
Buoc 4: [1, 2, 5, 5, 9, 6]
Buoc 5: [1, 2, 5, 5, 6, 9]
Ket qua: [1, 2, 5, 5, 6, 9]
```

---

## 4. So sánh độ phức tạp

### Bảng so sánh

| Thuat toan | Best | Average | Worst | Bo nho | On dinh |
|------------|------|---------|-------|--------|---------|
| **Bubble Sort** | O(n) | O(n^2) | O(n^2) | O(1) | Co |
| **Selection Sort** | O(n^2) | O(n^2) | O(n^2) | O(1) | Khong |
| **Insertion Sort** | O(n) | O(n^2) | O(n^2) | O(1) | Co |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | Co |
| **Quick Sort** | O(n log n) | O(n log n) | O(n^2) | O(log n) | Khong |

### Giải thích độ phức tạp

```
O(n^2) = n^2 phep so sanh
  n = 10   -> 100 phep so sanh
  n = 100  -> 10,000 phep so sanh
  n = 1000 -> 1,000,000 phep so sanh

O(n log n)
  n = 10   -> ~33 phep so sanh
  n = 100  -> ~664 phep so sanh
  n = 1000 -> ~10,000 phep so sanh
```

### Khi nào nên dùng thuật toán nào?

**Bubble Sort:**
- Ban yeu: Code don gian, de hieu
- Nhuoc diem: Cham O(n^2) trong hau het truong hop
- Su dung: Hoc tap, minh hoa, mang nho gan nhu da sap xep

**Selection Sort:**
- Ban yeu: So lan doi cho it (toi da n-1 lan)
- Nhuoc diem: Luon O(n^2)
- Su dung: Mang nho, khi so lan ghi bo nho quan trong

**Insertion Sort:**
- Ban yeu: Hieu qua voi mang nho, O(n) neu mang da sap xep
- Nhuoc diem: O(n^2) voi mang ngau nhien lon
- Su dung: Mang nho (n < 50), mang gan nhu da sap xep, streaming data

**Merge Sort:**
- Ban yeu: On dinh, O(n log n) trong moi truong hop
- Nhuoc diem: Ton nhieu bo nho O(n)
- Su dung: Can on dinh, du lieu lon

**Quick Sort:**
- Ban yeu: Nhanh trung binh, khong ton bo nho nhieu
- Nhuoc diem: Khong on dinh, worst case O(n^2)
- Su dung: Thuc te thuong duoc dung nhat

---

## Tóm tắt nhanh

### Cách nhớ

```
BUBBLE SORT:
  "Noi bot" -> Phan tu lon nhat noi len cuoi
  So sanh tung cap lien ke

SELECTION SORT:
  "Chon" phan tu nho nhat, dua ve dau
  Tim min trong phan chua sap xep

INSERTION SORT:
  "Chen" tung phan tu vao dung vi tri
  Giong nhu sap xep bai tren tay
```

### Checklist cho phỏng vấn

- [ ] Biet y tuong tung thuat toan
- [ ] Code duoc bang vong for
- [ ] Biet do phuc tap O(n^2)
- [ ] Biet thuat toan nao on dinh (stable)
- [ ] Biet khi nao Insertion Sort tot hon (mang nho/gan sap xep)
- [ ] Biet Quick Sort va Merge Sort (O(n log n))

---

*[ Quay ve README chinh ](../README.md)
