# Demo minh họa tuân thủ Luật An ninh mạng Việt Nam

Demo này là phần minh họa cho **Báo cáo Bài tập lớn môn ATTT** – Đề tài: *Tìm hiểu về Luật An ninh mạng Việt Nam và tác động đối với người dùng*.

## Nội dung demo

1. **Trang chủ (`index.html`)**  
   Liên kết đến Chính sách bảo mật, form Đăng ký và trang Quản trị minh họa.

2. **Chính sách bảo mật & Thu thập dữ liệu (`privacy.html`)**  
   Thông báo thu thập, xử lý dữ liệu có đề cập Luật An ninh mạng 2018, Nghị định 53/2022; mục đích thu thập, loại dữ liệu, lưu trữ tại Việt Nam, quyền của người dùng.

3. **Đăng ký tài khoản (`register.html`)**  
   Form đăng ký có **checkbox bắt buộc**: *"Tôi đã đọc và đồng ý với Chính sách bảo mật và việc thu thập, xử lý dữ liệu theo quy định của Luật An ninh mạng (24/2018/QH14), Nghị định 53/2022/NĐ-CP và pháp luật Việt Nam có liên quan."*  
   Demo không gửi hoặc lưu dữ liệu thật.

4. **Trang quản trị (`admin.html`)**  
   Giả lập:
   - **Nhật ký truy cập hệ thống** (minh họa nghĩa vụ lưu nhật ký, thời hạn tối thiểu 12 tháng theo Nghị định 53).
   - **Dữ liệu lưu trữ tại Việt Nam** (minh họa ba nhóm dữ liệu: cá nhân, do người dùng tạo ra, mối quan hệ – lưu trữ tối thiểu 24 tháng).

## Cách chạy

- **Cách 1:** Mở trực tiếp file `index.html` bằng trình duyệt (double-click hoặc kéo thả vào cửa sổ trình duyệt).
- **Cách 2:** Trong thư mục `demo/`, chạy một máy chủ HTTP đơn giản, ví dụ:
  - Python 3: `python -m http.server 8080` rồi truy cập `http://localhost:8080`
  - Node.js (npx): `npx serve .` hoặc `npx http-server`
  - Sau đó mở `http://localhost:8080` (hoặc cổng mà công cụ báo).

**Lưu ý:** Demo chỉ dùng HTML/CSS/JavaScript tĩnh, không có backend. Dữ liệu nhập vào form đăng ký không được gửi đi hay lưu trữ.

## Cấu trúc thư mục

```
demo/
├── index.html      # Trang chủ
├── privacy.html    # Chính sách bảo mật & Thu thập dữ liệu
├── register.html  # Form đăng ký (có checkbox đồng ý)
├── admin.html     # Trang quản trị (nhật ký + dữ liệu lưu trữ VN)
├── styles.css     # CSS chung
└── README.md      # File này
```

## Tài liệu tham khảo

- Luật An ninh mạng số 24/2018/QH14 (hiệu lực 01/01/2019).
- Nghị định số 53/2022/NĐ-CP quy định chi tiết một số điều của Luật An ninh mạng (hiệu lực 01/10/2022).
