# STACK VÀ QUEUE TRONG JAVA

## Mục lục
1. [Stack (Ngăn xếp)](#1-stack-ngăn-xếp)
2. [Queue (Hàng đợi)](#2-queue-hàng-đợi)
3. [Ứng dụng thực tế](#3-ứng-dụng-thực-tế)

---

## 1. Stack (Ngăn xếp)

### Định nghĩa

**Stack (LIFO - Last In First Out):**
- Phần tử được thêm vào sau cùng sẽ được lấy ra đầu tiên
- Giống như chồng đĩa: đĩa đặt sau cùng nằm trên cùng → lấy ra trước

```
    ┌─────┐
    │  D  │  ← Top (phần tử trên cùng, được lấy ra trước)
    ├─────┤
    │  C  │
    ├─────┤
    │  B  │
    ├─────┤
    │  A  │  ← Bottom
    └─────┘
    
push(D) → pop() = D (LIFO)
```

### Các phương thức của Stack

| Phương thức | Mô tả |
|-------------|-------|
| `push(item)` | Thêm phần tử vào đỉnh stack |
| `pop()` | Lấy và xóa phần tử ở đỉnh stack |
| `peek()` | Xem phần tử ở đỉnh stack (không xóa) |
| `isEmpty()` | Kiểm tra stack có rỗng không |
| `search(item)` | Tìm vị trí của phần tử (1 = đỉnh) |

### Cách sử dụng Stack

```java
import java.util.Stack;

// Tạo Stack
Stack<Integer> stack = new Stack<>();

// Thêm phần tử vào đỉnh (push)
stack.push(10);          // [10]
stack.push(20);          // [10, 20]
stack.push(30);          // [10, 20, 30]

// Xem phần tử ở đỉnh (peek)
int top = stack.peek();  // 30 - không xóa

// Lấy và xóa phần tử ở đỉnh (pop)
int removed = stack.pop(); // 30 - [10, 20]

// Kiểm tra rỗng
boolean empty = stack.isEmpty(); // false

// Tìm vị trí
int pos = stack.search(10); // 2 (tính từ đỉnh, 1 = đỉnh)
```

### Ví dụ 1: Đảo ngược chuỗi bằng Stack

```java
import java.util.Stack;

public class StackReverseString {
    
    public static String reverseString(String input) {
        Stack<Character> stack = new Stack<>();
        
        // 1. Đẩy tất cả ký tự vào stack
        for (char c : input.toCharArray()) {
            stack.push(c);
        }
        
        // 2. Pop tất cả để lấy chuỗi đảo ngược
        StringBuilder result = new StringBuilder();
        while (!stack.isEmpty()) {
            result.append(stack.pop());
        }
        
        return result.toString();
    }
    
    public static void main(String[] args) {
        System.out.println(reverseString("Hello"));      // "olleH"
        System.out.println(reverseString("Java"));       // "avaJ"
        System.out.println(reverseString("ABCDE"));       // "EDCBA"
    }
}
```

### Ví dụ 2: Kiểm tra ngoặc cân bằng

**Bài toán:** Kiểm tra xem chuỗi ngoặc có hợp lệ không
- Ngoặc hợp lệ: `({[]})`, `()[]{}`, `[()]` 
- Ngoặc không hợp lệ: `([)]`, `{[}]`, `((())`

```java
import java.util.Stack;

public class BalancedBrackets {
    
    public static boolean isBalanced(String str) {
        Stack<Character> stack = new Stack<>();
        
        for (char c : str.toCharArray()) {
            // Nếu là ngoặc mở, đẩy vào stack
            if (c == '(' || c == '[' || c == '{') {
                stack.push(c);
            } 
            // Nếu là ngoặc đóng
            else if (c == ')' || c == ']' || c == '}') {
                // Stack rỗng = không hợp lệ
                if (stack.isEmpty()) {
                    return false;
                }
                
                // Lấy ngoặc mở tương ứng và kiểm tra
                char top = stack.pop();
                if (!isMatch(top, c)) {
                    return false;
                }
            }
        }
        
        // Stack rỗng = tất cả ngoặc đã được đóng
        return stack.isEmpty();
    }
    
    private static boolean isMatch(char open, char close) {
        return (open == '(' && close == ')') ||
               (open == '[' && close == ']') ||
               (open == '{' && close == '}');
    }
    
    public static void main(String[] args) {
        System.out.println(isBalanced("()"));        // true
        System.out.println(isBalanced("()[]{}"));    // true
        System.out.println(isBalanced("(]"));        // false
        System.out.println(isBalanced("([)]"));      // false
        System.out.println(isBalanced("{[()]}"));    // true
        System.out.println(isBalanced("((())"));     // false
    }
}
```

### Minh họa kiểm tra ngoặc

```
Input: "{[()]}"

Bước 1: Gặp '{' → push     Stack: [{]
Bước 2: Gặp '[' → push     Stack: {[-
Bước 3: Gặp '(' → push     Stack: {[(
Bước 4: Gặp ')' → pop '(' ✓ Stack: {[-
Bước 5: Gặp ']' → pop '[' ✓ Stack: {{
Bước 6: Gặp '}' → pop '{' ✓ Stack: []

→ Stack rỗng → Hợp lệ ✓

---

Input: "([)]"

Bước 1: Gặp '(' → push     Stack: [(]
Bước 2: Gặp '[' → push     Stack: ([-
Bước 3: Gặp ')' → pop '[' ✗ KHÔNG khớp!

→ Không hợp lệ ✗
```

---

## 2. Queue (Hàng đợi)

### Định nghĩa

**Queue (FIFO - First In First Out):**
- Phần tử được thêm vào trước sẽ được lấy ra trước
- Giống như hàng đợi mua vé: người đến trước được phục vụ trước

```
Đầu hàng (front)                          Cuối hàng (rear)
     ↓                                         ↓
  ┌─────┬─────┬─────┬─────┬─────┐
  │  A  │  B  │  C  │  D  │  E  │
  └─────┴─────┴─────┴─────┴─────┘
  ↑
  enqueue(E) → dequeue() = A (FIFO)
```

### Các phương thức của Queue

| Phương thức | Mô tả | Ném exception nếu rỗng |
|-------------|-------|------------------------|
| `offer(item)` | Thêm vào cuối | Không |
| `add(item)` | Thêm vào cuối | Có |
| `poll()` | Lấy và xóa từ đầu | Trả về null |
| `remove()` | Lấy và xóa từ đầu | Có |
| `peek()` | Xem phần tử đầu | Trả về null |
| `element()` | Xem phần tử đầu | Có |

### Các loại Queue trong Java

```java
import java.util.*;

// 1. Queue thông thường (FIFO)
Queue<Integer> queue = new LinkedList<>();

// 2. PriorityQueue - Ưu tiên (min-heap mặc định)
Queue<Integer> pq = new PriorityQueue<>();

// 3. PriorityQueue với max-heap
Queue<Integer> maxPq = new PriorityQueue<>(Collections.reverseOrder());

// 4. ArrayDeque - Nhanh hơn LinkedList
Queue<Integer> arrayDeque = new ArrayDeque<>();
```

### Ví dụ 1: Xử lý hàng đợi cơ bản

```java
import java.util.LinkedList;
import java.util.Queue;

public class QueueExample {
    
    public static void main(String[] args) {
        Queue<String> queue = new LinkedList<>();
        
        // Thêm người vào hàng đợi (enqueue)
        queue.offer("An");
        queue.offer("Bình");
        queue.offer("Chi");
        System.out.println("Hàng đợi: " + queue);
        // [An, Bình, Chi]
        
        // Xem người đầu tiên (peek)
        String first = queue.peek();
        System.out.println("Người đầu tiên: " + first);  // "An"
        
        // Phục vụ người đầu tiên (dequeue)
        String served = queue.poll();
        System.out.println("Phục vụ: " + served);      // "An"
        System.out.println("Hàng đợi: " + queue);
        // [Bình, Chi]
        
        // Thêm người mới
        queue.offer("Dung");
        System.out.println("Hàng đợi: " + queue);
        // [Bình, Chi, Dung]
        
        // Kiểm tra rỗng
        boolean empty = queue.isEmpty();  // false
        int size = queue.size();          // 3
    }
}
```

### Ví dụ 2: PriorityQueue - Hàng đợi ưu tiên

```java
import java.util.PriorityQueue;
import java.util.Collections;

public class PriorityQueueExample {
    
    public static void main(String[] args) {
        // PriorityQueue (min-heap) - số nhỏ được ưu tiên
        PriorityQueue<Integer> minPq = new PriorityQueue<>();
        minPq.offer(30);
        minPq.offer(10);
        minPq.offer(50);
        minPq.offer(20);
        
        System.out.println("Min PriorityQueue:");
        while (!minPq.isEmpty()) {
            System.out.print(minPq.poll() + " ");  // 10 20 30 50
        }
        
        System.out.println("\n\nMax PriorityQueue:");
        // PriorityQueue (max-heap)
        PriorityQueue<Integer> maxPq = new PriorityQueue<>(Collections.reverseOrder());
        maxPq.offer(30);
        maxPq.offer(10);
        maxPq.offer(50);
        maxPq.offer(20);
        
        while (!maxPq.isEmpty()) {
            System.out.print(maxPq.poll() + " ");  // 50 30 20 10
        }
    }
}
```

**Output:**
```
Min PriorityQueue:
10 20 30 50 

Max PriorityQueue:
50 30 20 10 
```

### Ví dụ 3: Xử lý công việc theo thứ tự ưu tiên

```java
import java.util.PriorityQueue;
import java.util.Comparator;

class Task {
    String name;
    int priority; // Số càng nhỏ = ưu tiên càng cao
    
    Task(String name, int priority) {
        this.name = name;
        this.priority = priority;
    }
    
    @Override
    public String toString() {
        return name + " (Priority: " + priority + ")";
    }
}

public class TaskQueue {
    
    public static void main(String[] args) {
        // PriorityQueue ưu tiên số nhỏ
        PriorityQueue<Task> taskQueue = new PriorityQueue<>(
            Comparator.comparingInt(t -> t.priority)
        );
        
        // Thêm công việc
        taskQueue.offer(new Task("Review code", 3));
        taskQueue.offer(new Task("Fix bug nghiêm trọng", 1));
        taskQueue.offer(new Task("Viết document", 5));
        taskQueue.offer(new Task("Test feature", 2));
        
        System.out.println("Thứ tự xử lý công việc:");
        while (!taskQueue.isEmpty()) {
            Task task = taskQueue.poll();
            System.out.println("→ " + task);
        }
    }
}
```

**Output:**
```
Thứ tự xử lý công việc:
→ Fix bug nghiêm trọng (Priority: 1)
→ Test feature (Priority: 2)
→ Review code (Priority: 3)
→ Viết document (Priority: 5)
```

---

## 3. Ứng dụng thực tế

### Stack Applications

```
1. Undo/Redo trong Editor
   - Mỗi thao tác được push vào stack
   - Undo = pop từ undo stack, push vào redo stack
   
2. Duyệt cây (DFS - Depth First Search)
   - Sử dụng stack để duyệt sâu
   
3. Đảo ngược
   - Đảo ngược chuỗi, đảo ngược số...
   
4. Kiểm tra cú pháp
   - Ngoặc (), [], {}
   - Tag HTML đóng/mở
   
5. Tính biểu thức toán học
   - Postfix/Prefix conversion
```

### Queue Applications

```
1. BFS (Breadth First Search) - Duyệt đồ thị theo chiều rộng
   
2. Xử lý tác vụ (Task Queue)
   - Queue tác vụ in máy in
   - Queue gửi email
   
3.模拟 thực tế
   - Hàng đợi khách hàng
   - Hàng đợi xử lý request
   
4. Buffer
   - Video streaming buffer
   - Print spooler
```

### Ví dụ: BFS - Tìm đường đi ngắn nhất đơn giản

```java
import java.util.*;

public class BFSPattern {
    
    static class Point {
        int x, y;
        Point(int x, int y) {
            this.x = x;
            this.y = y;
        }
    }
    
    public static void bfs(int[][] grid, int startX, int startY) {
        Queue<Point> queue = new LinkedList<>();
        boolean[][] visited = new boolean[grid.length][grid[0].length];
        
        // Bắt đầu từ điểm start
        queue.offer(new Point(startX, startY));
        visited[startX][startY] = true;
        
        int level = 0;
        
        while (!queue.isEmpty()) {
            System.out.println("Level " + level + ": ");
            int size = queue.size();
            
            for (int i = 0; i < size; i++) {
                Point p = queue.poll();
                System.out.print("(" + p.x + "," + p.y + ") ");
                
                // 4 hướng: lên, xuống, trái, phải
                int[][] directions = {{-1,0}, {1,0}, {0,-1}, {0,1}};
                
                for (int[] dir : directions) {
                    int nx = p.x + dir[0];
                    int ny = p.y + dir[1];
                    
                    if (nx >= 0 && nx < grid.length && 
                        ny >= 0 && ny < grid[0].length &&
                        !visited[nx][ny]) {
                        visited[nx][ny] = true;
                        queue.offer(new Point(nx, ny));
                    }
                }
            }
            System.out.println();
            level++;
        }
    }
    
    public static void main(String[] args) {
        // Grid 5x5, bắt đầu từ (0,0)
        int[][] grid = new int[5][5];
        bfs(grid, 0, 0);
    }
}
```

---

## Tóm tắt

### Stack (LIFO)
```
push()  → Thêm vào đỉnh
pop()   → Lấy từ đỉnh (xóa)
peek()  → Xem đỉnh (không xóa)
```

### Queue (FIFO)
```
offer() → Thêm vào cuối
poll()  → Lấy từ đầu (xóa)
peek()  → Xem đầu (không xóa)
```

### Độ phức tạp

| Thao tác | Stack | Queue |
|----------|-------|-------|
| Thêm | O(1) | O(1) |
| Xóa | O(1) | O(1) |
| Xem | O(1) | O(1) |

### Khi nào dùng?

| Data Structure | Use Case |
|----------------|----------|
| **Stack** | Undo, DFS, kiểm tra ngoặc, đảo ngược |
| **Queue** | BFS, xử lý task, hàng đợi |
| **PriorityQueue** | Lịch CPU, job scheduling, đường đi ngắn nhất (Dijkstra) |
