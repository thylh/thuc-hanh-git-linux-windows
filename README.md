
# BÁO CÁO THỰC HÀNH GIT

## 1. Thông tin sinh viên
- Họ và tên: Nguyen Tien Thinh
- Email: thylhccvogue@gmail.com

## 2. Mục tiêu thực hành
- Cài đặt và kiểm tra Git trên Linux.
- Tìm hiểu quy trình cài đặt Git trên Windows.
- Cấu hình danh tính toàn cục bằng git config --global.
- Thiết lập các thông số môi trường Git.
- Kiểm tra và xác minh tệp cấu hình .gitconfig.

## 3. Môi trường thực hành
- Nền tảng: Killercoda
- Hệ điều hành: Ubuntu 24.04.5 LTS
- Phiên bản Git: 2.43.0
- Tài khoản: root
- Trình soạn thảo: Nano

## 4. Nội dung thực hành

### 4.1. Kiểm tra Git trên Linux

Sử dụng lệnh:

```bash
git --version
```

Kết quả: git version 2.43.0.

### 4.2. Cấu hình danh tính toàn cục

```bash
git config --global user.name "Nguyen Tien Thinh"
git config --global user.email "thylhccvogue@gmail.com"
```

### 4.3. Cấu hình môi trường Git

```bash
git config --global init.defaultBranch main
git config --global core.editor "nano"
git config --global core.autocrlf input
```

### 4.4. Kiểm tra cấu hình

```bash
git config --list
git config --list --show-origin
cat ~/.gitconfig
```

Kết quả: Các thông số cấu hình được lưu thành công trong tệp /root/.gitconfig.

### 4.5. Bài tập tự luyện

Thực hiện cập nhật tên người dùng bằng lệnh:

```bash
git config --global user.name "Nguyen Van B"
```

Sau đó kiểm tra:

```bash
git config user.name
```

Kết quả: Nguyen Van B.

Tiếp theo khôi phục tên người dùng ban đầu.

## 5. Cài đặt Git trên Windows

Tìm hiểu quy trình cài đặt Git for Windows thông qua trang chính thức:

https://git-scm.com/install/windows

Kiểm tra Git bằng lệnh:

```bash
git --version
```

## 6. Kết luận

Đã hoàn thành các nội dung cấu hình Git toàn cục trên môi trường Ubuntu thông qua Killercoda. Các thông tin danh tính, nhánh mặc định, trình soạn thảo và quy tắc xử lý xuống dòng đều được thiết lập và kiểm tra thành công.
