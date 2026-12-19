# BÀI LÀM – HACKATHON 02

- **Mã đề:** 01
- **Họ tên:**Nguyễn Tiến Duy
- **Lớp:** CNTT1
- **Link repository:**https://github.com/ngtienduy272008vn-gif/CNTT1_Nhap-mon-CNTT_hackthon2
- **Hệ điều hành (Windows/macOS):** mac Os

## 4.2. Thao tác máy tính cơ bản bằng CLI

### Các lệnh đã chạy

```shell
# Ghi lần lượt các lệnh đã chạy, mỗi lệnh một dòng
pwd
ls -la
mv ghi_chu_ban_giao.txt docs/
mkdir backup
cp data/ban_ve_thang_1.xlsx backup/
rm temp_101.tmp
cd logs
ls -la
ls -laR
```

### Kết quả liệt kê toàn bộ dự án (Windows: Get-ChildItem -Recurse -Force; macOS: ls -aR)

```text
drwxr-xr-x   3 macbook  staff   96 Dec 19 09:12 .
drwxr-xr-x@ 11 macbook  staff  352 Dec 19 09:17 ..
-rw-r--r--   1 macbook  staff  972 Nov  3 07:06 visit.log
macbook@MacBook-Pro-cua-Macbook-2 logs % ls -laR
total 8
drwxr-xr-x   3 macbook  staff   96 Dec 19 09:12 .
drwxr-xr-x@ 11 macbook  staff  352 Dec 19 09:17 ..
-rw-r--r--   1 macbook  staff  972 Nov  3 07:06 visit.log

```

## 4.3. Lọc log truy cập website

### a) Lệnh lọc các dòng status=500

```shell
grep "status=500" logs/visit.log >logs/loi_500.txt
head -n 2 logs/loi_500.txt

```

### 2 dòng đầu tiên trong logs/loi_500.txt

```text
2026-01-28 08:24:34 POST /api/thanh-toan status=500
2026-01-28 08:28:45 POST /api/thanh-toan status=500
```

### b) Lệnh đếm số dòng status=404 và kết quả

```shell
cat logs/visit.log | grep "status=404" | wc -l

```

```text
 4

```

## 4.4. Chạy script tong_hop (.ps1 hoặc .sh)

### Lệnh chạy (Windows: nếu dùng Phụ lục 2 thì ghi cả 2 lệnh)

```shell
 bash tong_hop.txt
cat tong_hop.txt


```

### Nội dung file logs/tong_hop.txt

```text
# Script: tong_hop.ps1
# Tac gia: Nguyen Tien Duy
# Ngay tao: 19/12/2026
echo "Dang tao bao cao..."
echo "=== BAO CAO SU CO WEBSITE ===" > logs/tong_hop.txt
cat logs/access.log | grep "status=404" >> logs/tong_hop.txt
cat logs/access.log | grep "status=500" | wc -l >> logs/tong_hop.txt
echo "Hoan thanh!"%     %                                

```

## 4.5. README.md và bảo vệ thông tin bí mật

> README.md, .gitignore và .env.example được chấm trực tiếp trên file ở gốc dự án. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [ ] README.md: Heading 1, mô tả có **in đậm** và *in nghiêng*, bảng, code block, task list, blockquote
- [ ] .gitignore có dòng `.env` (tên file đúng, không có đuôi .txt)
- [ ] .env.example có đủ tên biến, giá trị để trống (tên file đúng, không có đuôi .txt)

## 4.6. Kiểm tra trang web bằng DevTools (F12) và báo cáo lỗi

### Bảng lỗi

| STT | Tab DevTools phát hiện lỗi | Tên file hoặc thông báo lỗi | Cách khắc phục |
| --- | --- | --- | --- |
| 1 |  |  |  |
| 2 |  |  |  |

> Ảnh chụp màn hình lưu trong thư mục `evidence/` (network.png, console.png).

### Báo cáo lỗi gửi trưởng nhóm

- **Context:** 
- **Expected:** 
- **Actual:** 
- **Log:** 

### Câu tìm kiếm Google

```text
(Ghi câu tìm kiếm vào đây – xoá dòng này)

```

## 4.7. Excel

> Phần Excel được chấm trực tiếp trên file `data/ban_ve_thang_1.xlsx`, không cần ghi vào đây.
