# HỆ ĐIỀU HÀNH

## 📖 MỤC LỤC
1. [Process và Thread](#1-process-và-thread)
2. [Quản lý bộ nhớ](#2-quản-lý-bộ-nhớ)

---

## 1. Process và Thread

### 📝 Process là gì?

**Process** là một chương trình đang được **thực thi** trong bộ nhớ. Mỗi process có không gian địa chỉ riêng (isolated).

```
┌─────────────────────────────────────────────────────────────┐
│                        PROCESS                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Process = Chương trình đang chạy                       │
│                                                             │
│   Mỗi Process có:                                        │
│   ├── PID (Process ID) - Định danh duy nhất            │
│   ├── Program Counter                                    │
│   ├── Stack (dữ liệu tạm)                              │
│   ├── Heap (bộ nhớ động)                               │
│   ├── Data (biến toàn cục)                             │
│   └── Code (mã nguồn)                                  │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   Process 1                    Process 2                   │
│   ┌─────────────┐            ┌─────────────┐               │
│   │ Stack      │            │ Stack      │               │
│   ├─────────────┤            ├─────────────┤               │
│   │ Heap       │            │ Heap       │               │
│   ├─────────────┤            ├─────────────┤               │
│   │ Data       │            │ Data       │               │
│   ├─────────────┤            ├─────────────┤               │
│   │ Code       │            │ Code       │               │
│   └─────────────┘            └─────────────┘               │
│   ┌─────────────┐            ┌─────────────┐               │
│   │   OS Kernel │            │   OS Kernel │               │
│   └─────────────┘            └─────────────┘               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📝 Thread là gì?

**Thread** là đơn vị nhỏ nhất của quá trình xử lý, chia sẻ tài nguyên (memory, code) với các threads khác trong cùng process.

```
┌─────────────────────────────────────────────────────────────┐
│                          THREAD                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Thread = Đơn vị nhỏ nhất của process                   │
│                                                             │
│   Mỗi Thread có:                                          │
│   ├── Thread ID                                            │
│   ├── Program Counter                                     │
│   ├── Register Set                                        │
│   └── Stack riêng                                         │
│                                                             │
│   Chia sẻ trong Process:                                  │
│   ├── Code                                                │
│   ├── Data                                                │
│   └── Heap                                                │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   Process (Ví dụ: Chrome)                                 │
│   ┌─────────────────────────────────────────────────┐    │
│   │ Process: Chrome.exe                               │    │
│   │                                                 │    │
│   │   Thread 1: Tab 1 (YouTube)                   │    │
│   │   Thread 2: Tab 2 (Gmail)                     │    │
│   │   Thread 3: Tab 3 (Facebook)                   │    │
│   │   Thread 4: UI Thread                          │    │
│   │   Thread 5: Download Thread                    │    │
│   │                                                 │    │
│   │   Chia sẻ: Code, Data, Heap                  │    │
│   └─────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 So sánh Process và Thread

| Tiêu chí | Process | Thread |
|-----------|---------|--------|
| **Tài nguyên** | Isolated (cô lập) | Chia sẻ với process |
| **Tạo mới** | Chậm (ms) | Nhanh (µs) |
| **Giao tiếp** | IPC phức tạp | Chia sẻ bộ nhớ |
| **Độc lập** | Hoàn toàn độc lập | Phụ thuộc process |
| **Context Switch** | Chậm | Nhanh |
| **Crash** | Không ảnh hưởng process khác | Có thể crash cả process |

### 📝 Multi-threading

```
┌─────────────────────────────────────────────────────────────┐
│                 MULTI-THREADING                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Single-threaded:                                        │
│   Thread 1 ████████████████░░░░░░░░░░░░░░░░░            │
│                                                             │
│   Multi-threaded:                                          │
│   Thread 1 ████████░░░░░████████████░░░░░░░░░            │
│   Thread 2 ░░░░████████████░░░░░████████████░░            │
│   Thread 3 ░░░░░░░░░░░████████████░░░░░░░░░░░            │
│                                                             │
│   ───────────────────────────────────────────────────────  │
│   Multi-threaded tận dụng CPU đa lõi hiệu quả hơn!   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Quản lý bộ nhớ

### 📝 Các vùng nhớ trong Process

```
┌─────────────────────────────────────────────────────────────┐
│              BỘ NHỚ PROCESS (4GB)                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   0xFFFFFFFF ┌─────────────────┐                          │
│              │     Stack        │ ← Local vars, params     │
│              │   (Giảm xuống)  │    function calls       │
│              ├─────────────────┤                          │
│              │       ▼         │                          │
│              │                 │                          │
│              │       ▲         │                          │
│              ├─────────────────┤                          │
│              │      Heap         │ ← Dynamic allocation    │
│              │   (Tăng lên)     │    (malloc, new)       │
│              ├─────────────────┤                          │
│              │      Data        │ ← Global variables      │
│              ├─────────────────┤                          │
│              │      Code        │ ← Program instructions  │
│   0x00000000 └─────────────────┘                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📝 Stack vs Heap

| Tiêu chí | Stack | Heap |
|-----------|-------|------|
| **Kích thước** | Cố định (thường 1-8MB) | Thay đổi được |
| **Quản lý** | Tự động (compile) | Thủ công (malloc/free) |
| **Tốc độ** | Nhanh | Chậm hơn |
| **Thread** | Mỗi thread có stack riêng | Chia sẻ giữa threads |
| **Lỗi** | Stack overflow | Memory leak |

### 📝 Ví dụ

```java
public class MemoryExample {
    
    // Data Segment - Global variable
    static int globalVar = 10;
    
    public static void main(String[] args) {
        // Stack - Local variable
        int localVar = 20;
        
        // Heap - Dynamic allocation
        int[] array = new int[1000];  // array trên Stack, data trên Heap
        
        // Khi function kết thúc:
        // - localVar (Stack) → Tự động giải phóng
        // - array (Heap) → Cần garbage collector (Java) hoặc free() (C)
    }
}
```

---

## Tóm tắt

```
┌─────────────────────────────────────────────────────────────┐
│                    TÓM TẮT                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   PROCESS: Chương trình đang chạy, isolated memory        │
│   THREAD: Đơn vị nhỏ nhất, chia sẻ memory              │
│                                                             │
│   Multi-threading:                                        │
│   • Tận dụng CPU đa lõi                                  │
│   • Tiết kiệm tài nguyên                                  │
│   • Nhanh hơn process                                      │
│                                                             │
│   BỘ NHỚ:                                                │
│   • Stack: Tự động, nhanh, nhỏ                           │
│   • Heap: Động, lớn, cần quản lý thủ công              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

**📝 Ghi nhớ:**
1. **Process** = program đang chạy, isolated memory
2. **Thread** = đơn vị nhỏ nhất, chia sẻ memory trong process
3. **Stack** = tự động, nhanh, nhỏ
4. **Heap** = động, lớn, cần quản lý

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
