# Hệ Thống Thanh Tẩy 5.0

Giao diện web quản lý và tra cứu hồ sơ thực thể, được xây dựng bằng
HTML, CSS và JavaScript thuần.

## Triển khai lên GitHub Pages

1.  Đưa `index.html` vào thư mục gốc của repository.
2.  Đặt workflow tại `.github/workflows/deploy.yml`.
3.  Trong **Settings → Pages**, chọn **GitHub Actions** làm nguồn triển
    khai.
4.  Push commit lên nhánh `main` hoặc chạy workflow **Deploy to GitHub
    Pages** trong tab **Actions**.
5.  Khi workflow hoàn tất, mở URL GitHub Pages hiển thị trong kết quả
    triển khai.

## Cấu trúc repository

``` text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Lưu ý

-   Workflow triển khai website tĩnh từ thư mục gốc của repository.
-   Hồ sơ và mã PIN hiện được lưu trong `localStorage` của trình duyệt,
    không tự đồng bộ giữa các thiết bị.
-   PIN mặc định `6868` nằm trong JavaScript phía trình duyệt; đây chỉ
    là khóa giao diện, không phải cơ chế bảo mật cho dữ liệu nhạy cảm.
-   Nếu nhánh mặc định không phải `main`, hãy sửa tên nhánh trong
    workflow.
