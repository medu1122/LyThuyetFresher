# GIT CƠ BẢN

## 📖 MỤC LỤC
1. [Git là gì?](#1-git-là-gì)
2. [Các lệnh cơ bản](#2-các-lệnh-cơ-bản)
3. [Làm việc với Branch](#3-làm-việc-với-branch)
4. [Remote Repository](#4-remote-repository)

---

## 1. Git là gì?

### 📝 Định nghĩa

**Git** là hệ thống quản lý phiên bản phân tán (Distributed Version Control System), dùng để theo dõi thay đổi trong mã nguồn và phối hợp làm việc nhóm.

```
┌─────────────────────────────────────────────────────────────┐
│                         GIT                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Git = Version Control System                            │
│   GitHub/GitLab = Nền tảng lưu trữ Git                  │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   ┌──────────────┐         ┌──────────────┐               │
│   │  Local Repo  │───────▶│ Remote Repo   │               │
│   │  (Máy tính)   │  push  │  (GitHub)    │               │
│   │               │◀──────│              │               │
│   │  Working Dir   │ pull  │               │               │
│   │  Staging Area │       │               │               │
│   │  Local Commit │       │               │               │
│   └──────────────┘       └──────────────┘               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📊 Git vs GitHub

| Git | GitHub |
|-----|--------|
| Công cụ (software) | Dịch vụ (platform) |
| Cài đặt trên máy | Truy cập qua web |
| Quản lý version local | Lưu trữ remote |
| Lệnh: git init, git add | Giao diện web |

---

## 2. Các lệnh cơ bản

### 📝 Git Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                    GIT WORKFLOW                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Working Directory          Staging Area           Repo   │
│   (Thư mục làm việc)      (Chờ commit)      (Kho lưu)  │
│                                                             │
│   file.java                 file.java              file.java │
│   ┌─────────┐               ┌─────────┐          ┌─────────┐│
│   │ modified│ git add ───▶ │ staged  │ git commit───▶│ commited││
│   │  files  │               │  files  │          │  files  ││
│   └─────────┘               └─────────┘          └─────────┘│
│                                                             │
│   git status                   git diff             git log │
│   git diff --staged                                 git reset│
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📝 Các lệnh cơ bản

```bash
# ═══════════════════════════════════════════════════════════
# KHỞI TẠO REPOSITORY
# ═══════════════════════════════════════════════════════════

git init                                    # Khởi tạo repo mới
git clone <url>                            # Clone repo từ remote

# ═══════════════════════════════════════════════════════════
# THEO DÕI THAY ĐỔI
# ═══════════════════════════════════════════════════════════

git status                                 # Xem trạng thái
git diff                                   # Xem thay đổi chưa staged
git diff --staged                         # Xem thay đổi đã staged

# ═══════════════════════════════════════════════════════════
# STAGING VÀ COMMIT
# ═══════════════════════════════════════════════════════════

git add <file>                            # Thêm file vào staging
git add .                                 # Thêm tất cả file
git commit -m "message"                  # Commit với message
git commit -am "message"                 # Add + commit (chỉ file đã track)

# ═══════════════════════════════════════════════════════════
# XEM LỊCH SỬ
# ═══════════════════════════════════════════════════════════

git log                                   # Xem lịch sử commit
git log --oneline                         # Xem ngắn gọn
git log -n 5                              # Xem 5 commit gần nhất

# ═══════════════════════════════════════════════════════════
# HOÀN TÁC
# ═══════════════════════════════════════════════════════════

git checkout -- <file>                   # Hủy thay đổi chưa staged
git reset HEAD <file>                   # Bỏ file khỏi staging
git reset --soft HEAD~1                 # Hủy commit, giữ staged
git reset --hard HEAD~1                 # Hủy commit, xóa luôn thay đổi
```

### 📝 Ví dụ chi tiết

```bash
# ═══════════════════════════════════════════════════════════
# VÍ DỤ THỰC TẾ
# ═══════════════════════════════════════════════════════════

# 1. Khởi tạo project mới
mkdir my-project
cd my-project
git init

# 2. Tạo file và theo dõi
echo "# My Project" > README.md
git status

# 3. Thêm vào staging
git add README.md
git status

# 4. Commit
git commit -m "Add README file"

# 5. Sửa file và xem thay đổi
echo "Hello World" >> README.md
git diff README.md

# 6. Commit thay đổi
git add README.md
git commit -m "Add hello world"

# 7. Xem lịch sử
git log --oneline
```

---

## 3. Làm việc với Branch

### 📝 Khái niệm Branch

```
┌─────────────────────────────────────────────────────────────┐
│                     GIT BRANCH                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   main (master)                                            │
│   │                                                        │
│   ├── feature/login ────────────────────────────────────   │
│   │           │                                           │
│   │           └── commit 1                                 │
│   │               commit 2                                 │
│   │               commit 3                                 │
│   │                                                        │
│   └── bugfix/homepage ──────────────────────────────────   │
│               commit 1                                     │
│               commit 2                                     │
│                                                             │
│   → Mỗi branch là một "dòng phát triển" riêng biệt    │
│   → Không ảnh hưởng đến branch khác                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📝 Các lệnh Branch

```bash
# ═══════════════════════════════════════════════════════════
# TẠO VÀ CHUYỂN BRANCH
# ═══════════════════════════════════════════════════════════

git branch                                # Xem danh sách branch
git branch <name>                        # Tạo branch mới
git checkout <branch>                   # Chuyển sang branch
git checkout -b <branch>                # Tạo + chuyển (shortcut)
git switch <branch>                      # Chuyển branch (git mới)
git switch -c <branch>                  # Tạo + chuyển (git mới)

# ═══════════════════════════════════════════════════════════
# GỘP BRANCH
# ═══════════════════════════════════════════════════════════

git merge <branch>                       # Gộp branch vào branch hiện tại

# ═══════════════════════════════════════════════════════════
# XÓA BRANCH
# ═══════════════════════════════════════════════════════════

git branch -d <branch>                   # Xóa branch đã merge
git branch -D <branch>                  # Xóa branch chưa merge (force)
```

### 📝 Ví dụ Feature Branch

```bash
# ═══════════════════════════════════════════════════════════
# WORKFLOW VỚI BRANCH
# ═══════════════════════════════════════════════════════════

# 1. Tạo branch mới cho feature
git checkout -b feature/login

# 2. Làm việc và commit
echo "login form" > login.html
git add .
git commit -m "Add login form"

# 3. Push branch lên remote
git push -u origin feature/login

# 4. Sau khi hoàn thành, chuyển về main
git checkout main

# 5. Gộp feature vào main
git merge feature/login

# 6. Xóa feature branch (local)
git branch -d feature/login
```

### 📊 Merge Conflicts

```
┌─────────────────────────────────────────────────────────────┐
│                   MERGE CONFLICT                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Khi nào xảy ra?                                        │
│   ├── Thay đổi cùng 1 dòng trên 2 branch              │
│   └── Xóa file trên 1 branch, sửa trên branch kia     │
│                                                             │
│   ════════════════════════════════════════════════════════   │
│                                                             │
│   <<<<<<< HEAD                                            │
│   Dòng code trên main                                  │
│   =======                                                 │
│   Dòng code trên feature branch                       │
│   >>>>>>> feature/login                                  │
│                                                             │
│   → Cần resolve conflict trước khi merge thành công  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Remote Repository

### 📝 Các lệnh Remote

```bash
# ═══════════════════════════════════════════════════════════
# KẾT NỐI REMOTE
# ═══════════════════════════════════════════════════════════

git remote -v                            # Xem remote đã thêm
git remote add <name> <url>             # Thêm remote mới
git remote remove <name>                # Xóa remote

# ═══════════════════════════════════════════════════════════
# PUSH VÀ PULL
# ═══════════════════════════════════════════════════════════

git push <remote> <branch>               # Đẩy lên remote
git push -u origin <branch>            # Push + set upstream
git push origin --delete <branch>       # Xóa branch trên remote

git pull <remote> <branch>              # Kéo về + merge
git fetch <remote>                      # Chỉ kéo metadata

# ═══════════════════════════════════════════════════════════
# CLONE VÀ FORK
# ═══════════════════════════════════════════════════════════

git clone <url>                          # Clone repo
git fork                                # Fork repo (trên GitHub)
```

### 📝 Ví dụ làm việc nhóm

```bash
# ═══════════════════════════════════════════════════════════
# WORKFLOW NHÓM
# ═══════════════════════════════════════════════════════════

# 1. Clone repo từ leader
git clone https://github.com/team/project.git
cd project

# 2. Tạo branch của mình
git checkout -b feature/my-task

# 3. Làm việc và commit
git add .
git commit -m "Complete my task"

# 4. Push lên remote
git push -u origin feature/my-task

# 5. Tạo Pull Request trên GitHub
# 6. Sau khi approved, merge vào main

# 7. Cập nhật main local
git checkout main
git pull origin main

# 8. Xóa branch đã merge
git branch -d feature/my-task
```

---

## Tóm tắt lệnh

```
┌─────────────────────────────────────────────────────────────┐
│                  GIT COMMANDS CHEAT SHEET                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   SETUP:                                                   │
│   git init                 Khởi tạo repo                   │
│   git clone <url>          Clone repo                       │
│                                                             │
│   BASICS:                                                 │
│   git status               Xem trạng thái                  │
│   git add <file>          Thêm vào staging                │
│   git commit -m "msg"      Commit                          │
│   git log --oneline        Xem lịch sử                     │
│                                                             │
│   BRANCH:                                                 │
│   git branch               Xem branch                      │
│   git checkout -b <name>   Tạo + chuyển branch            │
│   git merge <branch>      Gộp branch                      │
│                                                             │
│   REMOTE:                                                 │
│   git push origin <branch> Push lên remote                 │
│   git pull origin <branch> Pull từ remote                   │
│   git fetch                Fetch metadata                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

**📝 Ghi nhớ:**
1. **git add** → Staging, **git commit** → Kho local
2. **git push** → Remote, **git pull** → Kéo + merge
3. **Branch** là dòng phát triển riêng
4. **Merge conflict** xảy ra khi cùng sửa 1 dòng

---

*Cảm ơn bạn đã đọc! Chúc học tốt! 🎓*
