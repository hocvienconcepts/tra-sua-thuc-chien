# VCS WAO Trà Sữa Thực Chiến — Landing Page

Landing page tương tác cho khóa **Trà Sữa Thực Chiến** do WAO Barista × Học viện Concepts tổ chức.

## Cấu trúc repo

```
/
├── index.html      ← Trang chủ (Cloudflare Pages tự nhận làm root)
├── README.md
└── .gitignore
```

## Deploy lên Cloudflare Pages qua GitHub

1. **Tạo repo mới** trên GitHub (ví dụ: `vcs-wao-tra-sua-thuc-chien`)
2. Upload 3 file này lên repo (kéo thả trực tiếp hoặc dùng GitHub web editor)
3. Vào [Cloudflare Dashboard](https://dash.cloudflare.com) → **Pages** → **Create a project**
4. Chọn **Connect to Git** → chọn repo vừa tạo
5. Build settings:
   - **Framework preset**: None
   - **Build command**: *(để trống)*
   - **Build output directory**: `/` hoặc để trống
6. Nhấn **Save and Deploy**

Cloudflare sẽ tự phát hiện `index.html` làm trang gốc (`/`).

## Cập nhật nội dung

Sửa `index.html` → commit → Cloudflare tự build lại (thường dưới 1 phút).

## Liên hệ

- WAO Barista: [waobarista.com](https://www.waobarista.com) · Hotline: 1800 64 64 17
- Học viện Concepts (VCS): [vcs.edu.vn](https://vcs.edu.vn) · info@vcs.edu.vn
