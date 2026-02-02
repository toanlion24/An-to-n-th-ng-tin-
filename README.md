# Bài tập lớn môn ATTT – Luật An ninh mạng Việt Nam và tác động đối với người dùng

Đề tài: **Tìm hiểu về Luật An ninh mạng Việt Nam và tác động đối với người dùng.**

## Nội dung dự án

| Thành phần | Mô tả |
|------------|--------|
| **Báo cáo** | File `Bao_cao_Luat_An_ninh_mang.md` – Báo cáo đầy đủ (tổng quan luật, nội dung chính, tác động doanh nghiệp/người dùng, tình hình áp dụng, phân tích Zalo, demo, kết luận, tài liệu tham khảo). |
| **Demo** | Thư mục `demo/` – Ứng dụng web tĩnh minh họa tuân thủ Luật An ninh mạng (chính sách bảo mật, form đăng ký có đồng ý thu thập dữ liệu, trang quản trị giả lập nhật ký và lưu trữ dữ liệu tại VN). |

## Cấu trúc thư mục

```
ATTT/
├── Bao_cao_Luat_An_ninh_mang.md   # Báo cáo (Markdown)
├── README.md                       # File này – hướng dẫn dự án
└── demo/                           # Demo minh họa
    ├── index.html                  # Trang chủ
    ├── privacy.html                # Chính sách bảo mật & Thu thập dữ liệu
    ├── register.html               # Form đăng ký (checkbox đồng ý)
    ├── admin.html                  # Trang quản trị (nhật ký + dữ liệu lưu trữ VN)
    ├── styles.css                  # CSS chung
    └── README.md                   # Hướng dẫn chạy demo
```

## Cách chạy demo

1. Vào thư mục **`demo/`**.
2. Mở file **`index.html`** bằng trình duyệt (double-click hoặc kéo thả vào trình duyệt).
3. Hoặc chạy máy chủ HTTP trong `demo/`:  
   - Python 3: `python -m http.server 8080` → mở `http://localhost:8080`  
   - Node: `npx serve .` hoặc `npx http-server` → mở địa chỉ hiển thị.

Chi tiết xem **`demo/README.md`**.

## Đóng gói và nộp bài

1. **Báo cáo:** Chuyển `Bao_cao_Luat_An_ninh_mang.md` sang PDF (Word, VS Code + extension export, hoặc Pandoc: `pandoc Bao_cao_Luat_An_ninh_mang.md -o Bao_cao_Luat_An_ninh_mang.pdf`).
2. **Demo:** Nộp nguyên thư mục `demo/` (có thể nén thành `demo.zip`).
3. Nộp: **Báo cáo (PDF)** + **thư mục demo** (hoặc file nén) theo yêu cầu của giảng viên.
