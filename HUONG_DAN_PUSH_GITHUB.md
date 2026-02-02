# Hướng dẫn đẩy code lên GitHub

Repo Git đã được khởi tạo và có 1 commit chứa toàn bộ file dự án.

## Cách 1: Dùng GitHub CLI (nhanh)

1. Mở terminal trong thư mục `ATTT` và đăng nhập:
   ```
   gh auth login
   ```
   Làm theo hướng dẫn (chọn GitHub.com, HTTPS, đăng nhập bằng trình duyệt hoặc token).

2. Tạo repo trên GitHub và push:
   ```
   gh repo create ATTT-Luat-An-ninh-mang --public --source=. --remote=origin --push --description "Bao cao Bai tap lon ATTT: Luat An ninh mang Viet Nam va tac dong doi voi nguoi dung"
   ```

## Cách 2: Tạo repo thủ công trên GitHub

1. Vào https://github.com/new  
2. Đặt tên repo (ví dụ: `ATTT-Luat-An-ninh-mang`), chọn **Public**, **không** tích "Add a README" (vì đã có sẵn).  
3. Tạo repo (Create repository).  
4. Trong terminal, tại thư mục `ATTT` chạy (thay `USERNAME` bằng tên GitHub của bạn):
   ```
   git remote add origin https://github.com/USERNAME/ATTT-Luat-An-ninh-mang.git
   git branch -M main
   git push -u origin main
   ```
   Nếu repo đang dùng nhánh `master` thì dùng:
   ```
   git remote add origin https://github.com/USERNAME/ATTT-Luat-An-ninh-mang.git
   git push -u origin master
   ```

Sau khi push xong, code sẽ nằm tại: `https://github.com/USERNAME/ATTT-Luat-An-ninh-mang`
