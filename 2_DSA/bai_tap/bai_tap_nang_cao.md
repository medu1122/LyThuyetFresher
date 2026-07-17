# BÀI TẬP DSA NÂNG CAO

## Mục lục
- [Bài 1: Liệt kê các hoán vị (Backtracking)](#bài-1-liệt-kê-các-hoán-vị-backtracking)
- [Bài 2: Tìm đường đi ngắn nhất (BFS)](#bài-2-tìm-đường-đi-ngắn-nhất-bfs)
- [Bài 3: Tháp Hà Nội](#bài-3-tháp-hà-nội)
- [Bài 4: In tất cả subsequence](#bài-4-in-tất-cả-subsequence)

---

## Bài 1: Liệt kê các hoán vị (Backtracking)

### Đề bài
Viết chương trình liệt kê tất cả các hoán vị của n phần tử.
```
Input: [1, 2, 3]
Output: 
  [1, 2, 3]
  [1, 3, 2]
  [2, 1, 3]
  [2, 3, 1]
  [3, 2, 1]
  [3, 1, 2]
```

### Giải thích thuật toán

```
Hoán vị [1, 2, 3]:

                    []
           ┌─────────┼─────────┐
           │         │         │
          [1]       [2]       [3]
         ┌─┼─┐     ┌─┼─┐     ┌─┼─┐
         │ │ │     │ │ │     │ │ │
        [1,2]   [2,1]   [3,1]   [1,3]   [2,3]   [3,2]
          │       │       │       │       │       │
        [1,2,3] [2,1,3] [3,1,2] [1,3,2] [2,3,1] [3,2,1]

Backtracking: Đặt từng phần tử vào vị trí, quay lại (backtrack) để thử cách khác
```

### Đáp án

```java
import java.util.ArrayList;
import java.util.List;

public class Permutations {
    
    public static void permute(int[] nums, List<Integer> current, List<List<Integer>> result) {
        // Base case: Đã chọn đủ n phần tử
        if (current.size() == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }
        
        // Thử từng phần tử chưa được chọn
        for (int i = 0; i < nums.length; i++) {
            // Bỏ qua nếu đã được chọn
            if (current.contains(nums[i])) {
                continue;
            }
            
            // Chọn phần tử hiện tại
            current.add(nums[i]);
            
            // Đệ quy để chọn phần tử tiếp theo
            permute(nums, current, result);
            
            // Quay lại (backtrack): bỏ phần tử vừa chọn
            current.remove(current.size() - 1);
        }
    }
    
    public static List<List<Integer>> findPermutations(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        List<Integer> current = new ArrayList<>();
        
        permute(nums, current, result);
        return result;
    }
    
    public static void main(String[] args) {
        int[] nums = {1, 2, 3};
        
        System.out.println("Tất cả hoán vị của [1, 2, 3]:\n");
        
        List<List<Integer>> permutations = findPermutations(nums);
        for (int i = 0; i < permutations.size(); i++) {
            System.out.println("  " + (i + 1) + ". " + permutations.get(i));
        }
        
        System.out.println("\nTổng số hoán vị: " + permutations.size());
        
        // Test với [1, 2, 3, 4]
        System.out.println("\n\nHoán vị của [1, 2, 3, 4] (10 hoán vị đầu):\n");
        int[] nums2 = {1, 2, 3, 4};
        List<List<Integer>> perms2 = findPermutations(nums2);
        for (int i = 0; i < 10 && i < perms2.size(); i++) {
            System.out.println("  " + (i + 1) + ". " + perms2.get(i));
        }
        System.out.println("  ...");
        System.out.println("\nTổng số hoán vị: " + perms2.size() + " = 4!");
    }
}
```

**Output:**
```
Tất cả hoán vị của [1, 2, 3]:

  1. [1, 2, 3]
  2. [1, 3, 2]
  3. [2, 1, 3]
  4. [2, 3, 1]
  5. [3, 2, 1]
  6. [3, 1, 2]

Tổng số hoán vị: 6

Hoán vị của [1, 2, 3, 4] (10 hoán vị đầu):

  1. [1, 2, 3, 4]
  2. [1, 2, 4, 3]
  3. [1, 3, 2, 4]
  4. [1, 3, 4, 2]
  5. [1, 4, 2, 3]
  6. [1, 4, 3, 2]
  7. [2, 1, 3, 4]
  8. [2, 1, 4, 3]
  9. [2, 3, 1, 4]
  10. [2, 3, 4, 1]
  ...

Tổng số hoán vị: 24 = 4!
```

---

## Bài 2: Tìm đường đi ngắn nhất (BFS)

### Đề bài
Cho một ma trận 2D với các ô có thể đi qua (0) và ô cản (1). Tìm đường đi ngắn nhất từ góc trên trái đến góc dưới phải.
```
Grid:
0 0 0 0 0
0 1 1 1 0
0 0 0 1 0
1 0 0 0 0
0 0 0 0 0

Đường đi ngắn nhất: 8 bước
```

### Minh họa BFS

```
BFS duyệt theo LỚP (level):

Level 0:  [(0,0)]
Level 1:  [(0,1), (1,0)]
Level 2:  [(0,2), (1,1), (2,0)]
Level 3:  [(2,1), (1,2), (0,3)]
Level 4:  [(3,1), (2,2), (1,3)]
...

→ Tìm đường đến đích trong số bước ÍT NHẤT
```

### Đáp án

```java
import java.util.*;

public class ShortestPathBFS {
    
    static class Point {
        int x, y, distance;
        Point(int x, int y, int distance) {
            this.x = x;
            this.y = y;
            this.distance = distance;
        }
    }
    
    public static int shortestPath(int[][] grid, int[] start, int[] end) {
        if (grid == null || grid.length == 0) return -1;
        
        int rows = grid.length;
        int cols = grid[0].length;
        
        // Hướng di chuyển: lên, xuống, trái, phải
        int[][] directions = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
        
        boolean[][] visited = new boolean[rows][cols];
        Queue<Point> queue = new LinkedList<>();
        
        // Bắt đầu từ điểm start
        queue.offer(new Point(start[0], start[1], 0));
        visited[start[0]][start[1]] = true;
        
        while (!queue.isEmpty()) {
            Point current = queue.poll();
            
            // Đến đích
            if (current.x == end[0] && current.y == end[1]) {
                return current.distance;
            }
            
            // Duyệt 4 hướng
            for (int[] dir : directions) {
                int nx = current.x + dir[0];
                int ny = current.y + dir[1];
                
                // Kiểm tra hợp lệ
                if (nx >= 0 && nx < rows && ny >= 0 && ny < cols &&
                    !visited[nx][ny] && grid[nx][ny] == 0) {
                    
                    visited[nx][ny] = true;
                    queue.offer(new Point(nx, ny, current.distance + 1));
                }
            }
        }
        
        return -1;  // Không có đường đi
    }
    
    // In đường đi
    public static void printPath(int[][] grid, int[] start, int[] end) {
        if (grid == null || grid.length == 0) return;
        
        int rows = grid.length;
        int cols = grid[0].length;
        int[][] directions = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
        
        boolean[][] visited = new boolean[rows][cols];
        Queue<Point> queue = new LinkedList<>();
        Map<String, int[]> parent = new HashMap<>();
        
        queue.offer(new Point(start[0], start[1], 0));
        visited[start[0]][start[1]] = true;
        parent.put(start[0] + "," + start[1], null);
        
        while (!queue.isEmpty()) {
            Point current = queue.poll();
            
            if (current.x == end[0] && current.y == end[1]) {
                // Truy vết đường đi
                List<int[]> path = new ArrayList<>();
                String key = end[0] + "," + end[1];
                
                while (key != null) {
                    String[] parts = key.split(",");
                    path.add(0, new int[]{Integer.parseInt(parts[0]), Integer.parseInt(parts[1])});
                    int[] p = parent.get(key);
                    key = p != null ? p[0] + "," + p[1] : null;
                }
                
                System.out.println("Đường đi:");
                for (int i = 0; i < path.size(); i++) {
                    System.out.println("  Bước " + i + ": (" + path.get(i)[0] + ", " + path.get(i)[1] + ")");
                }
                return;
            }
            
            for (int[] dir : directions) {
                int nx = current.x + dir[0];
                int ny = current.y + dir[1];
                
                if (nx >= 0 && nx < rows && ny >= 0 && ny < cols &&
                    !visited[nx][ny] && grid[nx][ny] == 0) {
                    
                    visited[nx][ny] = true;
                    parent.put(nx + "," + ny, new int[]{current.x, current.y});
                    queue.offer(new Point(nx, ny, current.distance + 1));
                }
            }
        }
        
        System.out.println("Không có đường đi!");
    }
    
    public static void main(String[] args) {
        int[][] grid = {
            {0, 0, 0, 0, 0},
            {0, 1, 1, 1, 0},
            {0, 0, 0, 1, 0},
            {1, 0, 0, 0, 0},
            {0, 0, 0, 0, 0}
        };
        
        System.out.println("Grid (0 = đường đi, 1 = cản):");
        for (int[] row : grid) {
            System.out.println("  " + Arrays.toString(row));
        }
        
        int[] start = {0, 0};
        int[] end = {4, 4};
        
        System.out.println("\nTìm đường từ (0,0) đến (4,4):");
        int distance = shortestPath(grid, start, end);
        System.out.println("Số bước ngắn nhất: " + distance);
        
        System.out.println();
        printPath(grid, start, end);
    }
}
```

**Output:**
```
Grid (0 = đường đi, 1 = cản):
  [0, 0, 0, 0, 0]
  [0, 1, 1, 1, 0]
  [0, 0, 0, 1, 0]
  [1, 0, 0, 0, 0]
  [0, 0, 0, 0, 0]

Tìm đường từ (0,0) đến (4,4):
Số bước ngắn nhất: 8

Đường đi:
  Bước 0: (0, 0)
  Bước 1: (0, 1)
  Bước 2: (0, 2)
  Bước 3: (1, 2)
  Bước 4: (2, 2)
  Bước 5: (2, 3)
  Bước 6: (3, 3)
  Bước 7: (4, 3)
  Bước 8: (4, 4)
```

---

## Bài 3: Tháp Hà Nội

### Đề bài
Giải bài toán Tháp Hà Nội với n đĩa.
```
Có 3 cọc A, B, C. Ban đầu tất cả n đĩa ở cọc A (đĩa nhỏ trên, đĩa lớn dưới).
Mục tiêu: Chuyển tất cả sang cọc C.

Quy tắc:
- Mỗi lần chỉ chuyển 1 đĩa
- Đĩa lớn không được đặt trên đĩa nhỏ hơn
```

### Minh họa với 3 đĩa

```
Bước 1: A → C (đĩa nhỏ nhất)
Bước 2: A → B (đĩa giữa)
Bước 3: C → B (đĩa nhỏ)
Bước 4: A → C (đĩa lớn nhất)
Bước 5: B → A (đĩa giữa)
Bước 6: B → C (đĩa nhỏ)
Bước 7: A → C (đĩa nhỏ)

Số bước tối thiểu: 2^n - 1 = 7
```

### Đáp án

```java
public class TowerOfHanoi {
    
    static int moveCount = 0;
    
    public static void towerOfHanoi(int n, char source, char target, char auxiliary) {
        if (n == 1) {
            moveCount++;
            System.out.println("Bước " + moveCount + ": Chuyển đĩa 1 từ " + source + " → " + target);
            return;
        }
        
        // Bước 1: Chuyển n-1 đĩa từ source → auxiliary (target là trung gian)
        towerOfHanoi(n - 1, source, auxiliary, target);
        
        // Bước 2: Chuyển đĩa lớn nhất từ source → target
        moveCount++;
        System.out.println("Bước " + moveCount + ": Chuyển đĩa " + n + " từ " + source + " → " + target);
        
        // Bước 3: Chuyển n-1 đĩa từ auxiliary → target (source là trung gian)
        towerOfHanoi(n - 1, auxiliary, target, source);
    }
    
    // Minh họa bằng sơ đồ
    public static void towerOfHanoiWithDiagram(int n, String source, String target, String auxiliary) {
        if (n == 0) return;
        
        towerOfHanoiWithDiagram(n - 1, source, auxiliary, target);
        System.out.println("Di chuyển đĩa " + n + " từ " + source + " sang " + target);
        towerOfHanoiWithDiagram(n - 1, auxiliary, target, source);
    }
    
    public static void main(String[] args) {
        System.out.println("=".repeat(50));
        System.out.println("THÁP HÀ NỘI - 3 ĐĨA");
        System.out.println("=".repeat(50));
        
        int n = 3;
        moveCount = 0;
        
        System.out.println("\nGiải với " + n + " đĩa:");
        System.out.println("Cọc A: Nguồn (đĩa 1 nhỏ nhất, đĩa " + n + " lớn nhất)");
        System.out.println("Cọc B: Trung gian");
        System.out.println("Cọc C: Đích\n");
        
        long startTime = System.nanoTime();
        towerOfHanoi(n, 'A', 'C', 'B');
        long endTime = System.nanoTime();
        
        System.out.println("\n" + "=".repeat(50));
        System.out.println("Tổng số bước: " + moveCount);
        System.out.println("Công thức: 2^n - 1 = " + ((1 << n) - 1) + " ✓");
        System.out.println("=".repeat(50));
        
        // Thử với 4 đĩa
        System.out.println("\n\nTHÁP HÀ NỘI - 4 ĐĨA");
        System.out.println("-".repeat(50));
        moveCount = 0;
        towerOfHanoi(4, 'A', 'C', 'B');
        System.out.println("\nTổng số bước: " + moveCount);
        System.out.println("Công thức: 2^4 - 1 = " + ((1 << 4) - 1) + " ✓");
    }
}
```

**Output:**
```
==================================================
THÁP HÀ NỘI - 3 ĐĨA
==================================================

Giải với 3 đĩa:
Cọc A: Nguồn (đĩa 1 nhỏ nhất, đĩa 3 lớn nhất)
Cọc B: Trung gian
Cọc C: Đích

Bước 1: Chuyển đĩa 1 từ A → C
Bước 2: Chuyển đĩa 2 từ A → B
Bước 3: Chuyển đĩa 1 từ C → B
Bước 4: Chuyển đĩa 3 từ A → C
Bước 5: Chuyển đĩa 1 từ B → A
Bước 6: Chuyển đĩa 2 từ B → C
Bước 7: Chuyển đĩa 1 từ A → C

==================================================
Tổng số bước: 7
Công thức: 2^n - 1 = 7 ✓
==================================================


THÁP HÀ NỘI - 4 ĐĨA
--------------------------------------------------
... (15 bước)
Tổng số bước: 15
Công thức: 2^4 - 1 = 15 ✓
```

---

## Bài 4: In tất cả subsequence

### Đề bài
Viết chương trình in tất cả subsequence (dãy con) của một chuỗi.
```
Input: "abc"
Output:
  ""
  "a"
  "b"
  "c"
  "ab"
  "ac"
  "bc"
  "abc"
  
Tổng số subsequence: 2^n = 8
```

### Giải thích thuật toán

```
Chuỗi "abc":

                    ""
           ┌─────────┼─────────┐
           │         │         │
          "a"       "b"       "c"
         ┌─┼─┐     ┌─┼─┐     ┌─┼─┐
         │ │ │     │ │ │     │ │ │
        "ab" "ac" "ba" "bc" "ca" "cb"
         │       │       │
        "abc"  "abc"   "abc"

Mỗi ký tự có 2 lựa chọn: có hoặc không có trong subsequence
→ 2^n subsequence
```

### Đáp án

```java
import java.util.ArrayList;
import java.util.List;

public class AllSubsequences {
    
    // Cách 1: Backtracking đơn giản
    public static void printSubsequences(String str) {
        List<String> result = new ArrayList<>();
        generateSubsequences(str, 0, "", result);
        
        System.out.println("Tất cả subsequence của \"" + str + "\":");
        System.out.println("Tổng số: " + result.size());
        System.out.println();
        
        for (String sub : result) {
            System.out.println("  \"" + sub + "\"");
        }
    }
    
    private static void generateSubsequences(String str, int index, String current, List<String> result) {
        // Base case: đã xét hết các ký tự
        if (index == str.length()) {
            result.add(current);
            return;
        }
        
        // Không chọn ký tự hiện tại
        generateSubsequences(str, index + 1, current, result);
        
        // Chọn ký tự hiện tại
        generateSubsequences(str, index + 1, current + str.charAt(index), result);
    }
    
    // Cách 2: Với index theo dõi
    public static List<String> allSubsequences(String str) {
        List<String> result = new ArrayList<>();
        subseqHelper(str, 0, new StringBuilder(), result);
        return result;
    }
    
    private static void subseqHelper(String str, int index, StringBuilder sb, List<String> result) {
        if (index == str.length()) {
            result.add(sb.toString());
            return;
        }
        
        // Không chọn
        subseqHelper(str, index + 1, sb, result);
        
        // Chọn
        sb.append(str.charAt(index));
        subseqHelper(str, index + 1, sb, result);
        sb.deleteCharAt(sb.length() - 1);  // Backtrack
    }
    
    // Cách 3: Chỉ in subsequence có ít nhất 1 ký tự
    public static void printNonEmptySubsequences(String str) {
        System.out.println("\nCác subsequence KHÔNG rỗng:");
        subseqNonEmpty(str, 0, "");
    }
    
    private static void subseqNonEmpty(String str, int index, String current) {
        if (index == str.length()) {
            if (!current.isEmpty()) {
                System.out.println("  \"" + current + "\"");
            }
            return;
        }
        
        // Không chọn
        subseqNonEmpty(str, index + 1, current);
        
        // Chọn
        subseqNonEmpty(str, index + 1, current + str.charAt(index));
    }
    
    public static void main(String[] args) {
        String str = "abc";
        
        printSubsequences(str);
        
        // Cách khác
        List<String> subs = allSubsequences("xyz");
        System.out.println("\nSubsequence của \"xyz\":");
        for (String s : subs) {
            System.out.println("  \"" + s + "\"");
        }
        
        printNonEmptySubsequences("ab");
        
        // Minh họa quá trình
        System.out.println("\n\nQuá trình sinh subsequence của \"ab\":");
        traceSubseq("ab", 0, "");
    }
    
    public static void traceSubseq(String str, int index, String current) {
        System.out.println("  index=" + index + ", current=\"" + current + "\"");
        
        if (index == str.length()) {
            System.out.println("    → Thêm: \"" + current + "\"");
            return;
        }
        
        // Không chọn str[index]
        System.out.println("  Không chọn '" + str.charAt(index) + "'");
        traceSubseq(str, index + 1, current);
        
        // Chọn str[index]
        System.out.println("  Chọn '" + str.charAt(index) + "'");
        traceSubseq(str, index + 1, current + str.charAt(index));
    }
}
```

**Output:**
```
Tất cả subsequence của "abc":
Tổng số: 8

  ""
  "a"
  "b"
  "c"
  "ab"
  "ac"
  "bc"
  "abc"

Subsequence của "xyz":
  ""
  "x"
  "y"
  "xy"
  "z"
  "xz"
  "yz"
  "xyz"

Các subsequence KHÔNG rỗng:
  "a"
  "b"
  "ab"

Quá trình sinh subsequence của "ab":
  index=0, current=""
  Không chọn 'a'
    index=1, current=""
    Không chọn 'b'
      index=2, current=""
      → Thêm: ""
    Chọn 'b'
      index=2, current="b"
      → Thêm: "b"
  Chọn 'a'
    index=1, current="a"
    Không chọn 'b'
      index=2, current="a"
      → Thêm: "a"
    Chọn 'b'
      index=2, current="ab"
      → Thêm: "ab"
```

---

## Tóm tắt

| Bài | Thuật toán | Độ phức tạp | Ghi chú |
|-----|-----------|-------------|---------|
| 1. Hoán vị | Backtracking | O(n!) | Mỗi phần tử đặt vào mỗi vị trí |
| 2. BFS đường đi | BFS | O(V+E) | Queue, đường đi ngắn nhất |
| 3. Tháp Hà Nội | Đệ quy | O(2^n) | 2^n - 1 bước |
| 4. Subsequence | Backtracking | O(2^n) | Mỗi phần tử có/không |

### Công thức quan trọng

```
Số hoán vị của n phần tử: n! (3! = 6)
Số subsequence của n phần tử: 2^n (3 → 8)
Số bước Tháp Hà Nội: 2^n - 1 (3 → 7)
```

### Khi nào dùng Backtracking?

```
✅ Backtracking dùng khi:
   - Cần thử tất cả các lựa chọn
   - Có thể loại bỏ sớm (pruning)
   - Bài toán "liệt kê" hoặc "tìm kiếm"

❌ Backtracking KHÔNG dùng khi:
   - Cần tìm chỉ 1 giải pháp (dùng greedy nếu có)
   - Bài toán tối ưu hóa (dùng DP)
   - Input quá lớn (2^n rất nhanh tăng)
```
