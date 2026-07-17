# List: ArrayList vs LinkedList

## Mục lục

1. [So sánh ArrayList và LinkedList](#1-so-sánh-arraylist-và-linkedlist)
2. [ArrayList](#2-arraylist)
3. [LinkedList](#3-linkedlist)
4. [Khi nào nên dùng cái nào?](#4-khi-nào-nên-dùng-cái-nào)

---

## 1. So sánh ArrayList và LinkedList

### Cấu trúc bên trong

![So sánh ArrayList vs LinkedList](../../assets/svg/arraylist-linkedlist.svg)

### So sánh chi tiết

| Tieu chi | ArrayList | LinkedList |
|----------|-----------|------------|
| **Cau truc** | Mang dong | Danh sach lien ket doi |
| **Truy cap phan tu** | O(1) | O(n) |
| **Them/Xoa dau** | O(n) | O(1) |
| **Them/Xoa cuoi** | O(1) amortized | O(1) |
| **Them/Xoa giua** | O(n) | O(1) neu co iterator |
| **Bo nho** | It hon | Nhieu hon (can luu con tro) |

---

## 2. ArrayList

### Khai báo và khoi tao

```java
import java.util.ArrayList;

ArrayList<Integer> list = new ArrayList<>();

ArrayList<String> names = new ArrayList<>(10);

ArrayList<Integer> list2 = new ArrayList<>(Arrays.asList(1, 2, 3));
```

### Them phan tu

```java
ArrayList<String> fruits = new ArrayList<>();

fruits.add("Apple");           // ["Apple"]
fruits.add("Banana");          // ["Apple", "Banana"]
fruits.add("Orange");         // ["Apple", "Banana", "Orange"]

fruits.add(1, "Mango");      // ["Apple", "Mango", "Banana", "Orange"]
```

### Truy cap phan tu

```java
ArrayList<String> fruits = new ArrayList<>();
fruits.add("Apple");
fruits.add("Banana");
fruits.add("Orange");

String first = fruits.get(0);      // "Apple"
String last = fruits.get(fruits.size() - 1);  // "Orange"

// Duyet danh sach
for (int i = 0; i < fruits.size(); i++) {
    System.out.println(fruits.get(i));
}

for (String fruit : fruits) {
    System.out.println(fruit);
}
```

### Cap nhat phan tu

```java
ArrayList<Integer> numbers = new ArrayList<>();
numbers.add(10);
numbers.add(20);
numbers.add(30);

numbers.set(1, 25);  // [10, 25, 30]
```

### Xoa phan tu

```java
ArrayList<String> fruits = new ArrayList<>();
fruits.add("Apple");
fruits.add("Banana");
fruits.add("Orange");
fruits.add("Mango");

fruits.remove(1);              // ["Apple", "Orange", "Mango"]
fruits.remove("Orange");        // ["Apple", "Mango"]
fruits.clear();                 // []
```

### Tim kiem

```java
ArrayList<String> fruits = new ArrayList<>();
fruits.add("Apple");
fruits.add("Banana");
fruits.add("Orange");

boolean hasApple = fruits.contains("Apple");    // true
boolean hasGrape = fruits.contains("Grape");    // false

int pos = fruits.indexOf("Banana");              // 1
int notFound = fruits.indexOf("Grape");         // -1
```

### Sap xep

```java
ArrayList<Integer> numbers = new ArrayList<>();
numbers.add(5);
numbers.add(2);
numbers.add(8);
numbers.add(1);

Collections.sort(numbers);                       // [1, 2, 5, 8]
Collections.sort(numbers, Collections.reverseOrder());  // [8, 5, 2, 1]
```

---

## 3. LinkedList

### Khai bao va khoi tao

```java
import java.util.LinkedList;

LinkedList<String> list = new LinkedList<>();
LinkedList<Integer> queue = new LinkedList<>();
```

### Them phan tu

```java
LinkedList<String> list = new LinkedList<>();

list.add("A");              // [A]
list.add("B");              // [A, B]
list.addFirst("0");         // [0, A, B]
list.addLast("C");          // [0, A, B, C]
list.add(2, "X");          // [0, A, X, B, C]
```

### Truy cap phan tu

```java
LinkedList<String> list = new LinkedList<>();
list.add("A");
list.add("B");
list.add("C");

String first = list.getFirst();    // "A"
String last = list.getLast();     // "C"
String item = list.get(1);       // "B"

for (String s : list) {
    System.out.println(s);
}
```

### Xoa phan tu

```java
LinkedList<String> list = new LinkedList<>();
list.add("A");
list.add("B");
list.add("C");
list.add("D");

list.removeFirst();                // [B, C, D]
list.removeLast();                // [B, C]
list.remove(1);                  // [B, D]
list.remove("B");                 // [D]
```

### Xu ly nhu Queue (Hang doi)

```java
LinkedList<Integer> queue = new LinkedList<>();

queue.offer(1);                   // [1]
queue.offer(2);                   // [1, 2]
queue.offer(3);                   // [1, 2, 3]

int first = queue.poll();         // 1, list = [2, 3]
int peek = queue.peek();          // 2, list = [2, 3]
```

### Xu ly nhu Stack (Ngan xep)

```java
LinkedList<Integer> stack = new LinkedList<>();

stack.push(1);                    // [1]
stack.push(2);                   // [2, 1]
stack.push(3);                   // [3, 2, 1]

int top = stack.pop();            // 3, list = [2, 1]
int peek = stack.peek();          // 2, list = [2, 1]
```

---

## 4. Khi nào nên dùng cái nào?

### Nen dung ArrayList khi:

1. **Thuong xuyen truy cap theo chi so** (random access)
   - Vi du: Danh sach sinh vien, can hien thi sv thu 50

2. **It khi THEM/XOA o dau hoac giua danh sach**
   - Vi du: Doc file, xu ly log

3. **Duyet tuan tu** la chu yeu
   - Vi du: for-each, iterator

4. **Can tiet kiem bo nho hon**

### Nen dung LinkedList khi:

1. **Thuong xuyen THEM/XOA o dau danh sach**
   - Vi du: Xu ly hang doi (queue), undo/redo

2. **Thuong xuyen THEM/XOA o giua** (co iterator)
   - Vi du: Chen phan tu vao danh sach da duyet

3. **Can xu dung nhu STACK hoac QUEUE**
   - Vi du: BFS, duyet cay

4. **Lam viec voi DANH SACH LON** ma khong can truy cap ngau nhien

### Vi du thuc te

```java
// TRUONG HOP 1: ArrayList tot hon
ArrayList<Student> students = new ArrayList<>();
for (Student s : students) {
    process(s.getName());  // Random access - TOT
}

// TRUONG HOP 2: LinkedList tot hon
LinkedList<Action> history = new LinkedList<>();
history.addFirst(newAction);          // Them dau - RAT NHANH O(1)
history.removeFirst();                // Xoa dau - RAT NHANH O(1)

// TRUONG HOP 3: ArrayList tot hon
for (int i = 0; i < arrList.size(); i++) {
    process(arrList.get(i));  // O(1) moi lan
}
// LinkedList cham hon vi phai nhay qua cac node
```

---

## Code vi du hoan chinh

```java
import java.util.*;

public class ListComparison {
    public static void main(String[] args) {

        // ========== ArrayList ==========
        System.out.println("=== ArrayList ===");
        ArrayList<String> arrayList = new ArrayList<>();

        arrayList.add("Apple");
        arrayList.add("Banana");
        arrayList.add("Orange");
        System.out.println("Sau khi them: " + arrayList);

        // Truy cap - NHANH O(1)
        System.out.println("Phan tu thu 1: " + arrayList.get(1));

        arrayList.set(1, "Mango");
        System.out.println("Sau khi sua: " + arrayList);

        // Xoa dau - CHAM O(n)
        arrayList.remove(0);
        System.out.println("Sau khi xoa dau: " + arrayList);

        // ========== LinkedList ==========
        System.out.println("\n=== LinkedList ===");
        LinkedList<String> linkedList = new LinkedList<>();

        linkedList.add("Apple");
        linkedList.add("Banana");
        linkedList.add("Orange");
        System.out.println("Sau khi them: " + linkedList);

        // Them vao dau - NHANH O(1)
        linkedList.addFirst("Grape");
        System.out.println("Sau khi them dau: " + linkedList);

        // Truy cap - CHAM O(n)
        System.out.println("Phan tu thu 2: " + linkedList.get(2));

        // Xoa dau - NHANH O(1)
        linkedList.removeFirst();
        System.out.println("Sau khi xoa dau: " + linkedList);

        // Xu ly nhu Queue
        System.out.println("\n=== Xu ly nhu Queue ===");
        LinkedList<Integer> queue = new LinkedList<>();
        queue.offer(1);
        queue.offer(2);
        queue.offer(3);
        System.out.println("Queue: " + queue);
        System.out.println("Poll: " + queue.poll());

        // Xu ly nhu Stack
        System.out.println("\n=== Xu ly nhu Stack ===");
        LinkedList<Integer> stack = new LinkedList<>();
        stack.push(10);
        stack.push(20);
        stack.push(30);
        System.out.println("Stack: " + stack);
        System.out.println("Pop: " + stack.pop());
    }
}
```

**Output:**

```
=== ArrayList ===
Sau khi them: [Apple, Banana, Orange]
Phan tu thu 1: Banana
Sau khi sua: [Apple, Mango, Orange]
Sau khi xoa dau: [Mango, Orange]

=== LinkedList ===
Sau khi them: [Apple, Banana, Orange]
Sau khi them dau: [Grape, Apple, Banana, Orange]
Phan tu thu 2: Banana
Sau khi xoa dau: [Apple, Banana, Orange]

=== Xu ly nhu Queue ===
Queue: [1, 2, 3]
Poll: 1

=== Xu ly nhu Stack ===
Stack: [30, 20, 10]
Pop: 30
```

---

*[ Quay ve README chinh ](../README.md)
