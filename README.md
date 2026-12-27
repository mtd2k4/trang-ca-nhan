# Trang cá nhân & Ứng dụng Quản lý việc cần làm (`trang-ca-nhan`)

Dự án website cá nhân kết hợp ứng dụng danh sách việc cần làm (**To-Do List**) được xây dựng trong khuôn khổ **Bài thực hành số 4: Cài đặt và sử dụng phần mềm GitHub** (Học phần: *Ứng dụng mã nguồn mở* - Trường Đại học Công nghiệp Việt Trì).

## Thông tin sinh viên thực hiện

- **Họ và tên:** Mai Tiến Dũng
- **Mã số sinh viên:** `22A4802010009`
- **Lớp:** `UDMNM-CaiThien`
- **Trường:** Đại học Công nghiệp Việt Trì

## Liên kết trực tuyến (Live Demo)

- **Website xuất bản qua GitHub Pages:** [https://mtd2k4.github.io/trang-ca-nhan/](https://mtd2k4.github.io/trang-ca-nhan/)
- **Kho mã nguồn GitHub:** [https://github.com/mtd2k4/trang-ca-nhan](https://github.com/mtd2k4/trang-ca-nhan)
- **Bản phát hành đầu tiên (Release):** [v1.0.0](https://github.com/mtd2k4/trang-ca-nhan/releases/tag/v1.0.0)

## Tính năng chính

1. Hiển thị thông tin giới thiệu cá nhân sinh viên với giao diện hiện đại, hỗ trợ thiết bị di động (Responsive).
2. Thêm công việc mới cần thực hiện vào danh sách.
3. Đánh dấu hoàn thành hoặc bỏ hoàn thành công việc trực tiếp bằng thao tác nhấp chuột.
4. Xóa công việc khỏi danh sách và thống kê tự động tiến độ (`Hoàn thành X/Y việc`).
5. Lưu trữ bền vững dữ liệu công việc trên trình duyệt người dùng thông qua `localStorage`.

## Công nghệ sử dụng

- **Giao diện & Xử lý phía khách:** HTML5, CSS3 (sử dụng biến CSS `--mau-chinh`, Flexbox), JavaScript thuần (ES6+, DOM Events, Web Storage API).
- **Công cụ đóng gói (Build Tool):** Node.js và `esbuild` để gộp, nén (minify) mã nguồn CSS/JS sang thư mục `dist/`.
- **Tích hợp & Triển khai tự động (CI/CD):** GitHub Actions (`.github/workflows/pages.yml`) tự động kiểm tra cú pháp, chạy `npm ci`, `npm run build` và xuất bản lên **GitHub Pages** mỗi khi có commit mới trên nhánh `main`.

## Cấu trúc thư mục

```text
trang-ca-nhan/
├── .github/
│   └── workflows/
│       └── pages.yml       # Cấu hình CI/CD tự động build và deploy lên GitHub Pages
├── src/
│   ├── index.html          # Cấu trúc trang cá nhân và biểu mẫu công việc
│   ├── style.css           # Định dạng giao diện trang web
│   └── app.js              # Xử lý logic danh sách việc cần làm với localStorage
├── .gitignore              # Loại trừ node_modules/ và dist/ khỏi kho mã nguồn
├── build.mjs               # Kịch bản đóng gói và nén tài nguyên bằng esbuild
├── package.json            # Khai báo thông tin gói và script build
├── LICENSE                 # Giấy phép nguồn mở MIT
└── README.md               # Tài liệu giới thiệu và hướng dẫn sử dụng dự án
```

## Hướng dẫn cài đặt và chạy dự án trên máy cục bộ

Yêu cầu máy tính đã cài đặt **Git** và **Node.js** (phiên bản LTS từ 18 trở lên, khuyến nghị Node.js 20/22+).

1. Sao chép kho mã nguồn về máy:

```bash
git clone https://github.com/mtd2k4/trang-ca-nhan.git
cd trang-ca-nhan
```

2. Cài đặt các gói phụ thuộc (`esbuild`):

```bash
npm install
```

3. Đóng gói và nén mã nguồn ra thư mục `dist/`:

```bash
npm run build
```

4. Mở tệp `dist/index.html` (hoặc `src/index.html` khi phát triển) bằng trình duyệt web bất kỳ để trải nghiệm ứng dụng.

## Giấy phép

Dự án được phân phối theo giấy phép mã nguồn mở **MIT License** — xem chi tiết tại tệp [LICENSE](LICENSE).
