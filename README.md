# MoviesWeb
MoviesWeb – Full-stack movie viewing and management system with Next.js &amp; Spring Boot &amp; PostgreSql.

**MoviesWeb** là ứng dụng web quản lý phim trực tuyến, bao gồm cả **Frontend** và **Backend**, hỗ trợ CRUD phim, thể loại, quốc gia, phiên bản, máy chủ, tìm kiếm nâng cao, phân trang, upload hàng loạt bằng CSV và xem phim dạng iframe nhúng streaming. Hệ thống phân quyền người dùng và admin, bảo mật bằng JWT, cache dữ liệu để tối ưu hiệu năng.

---

## Tham chiếu repo

- **Backend:** [movies-web_be](https://github.com/TranHuynhChuong/movies-web_be.git)
- **Frontend:** [movies-web_fe](https://github.com/TranHuynhChuong/movies-web_fe.git)

> Repo chính này chỉ là tổng quan và tham chiếu.
> Mọi hướng dẫn chi tiết cài đặt, chạy và cấu hình riêng từng phần có trong repo con.
> Bấm vào các link repo để xem chi tiết và clone về sử dụng.

---

## Tổng quan dự án

| Thành phần | Công nghệ chính | Mục đích |
|------------|----------------|----------|
| Frontend   | Next.js 15, NextAuth.js, TailwindCSS, Swiper, PapaParse, React Query, Express (mock server) | Giao diện người dùng & admin, tìm kiếm, hiển thị phim, quản lý dữ liệu, upload CSV |
| Backend    | Spring Boot 3.5.6, PostgreSQL, Spring Security + JWT, Spring Data JPA, OpenCSV, Spring Cache + Caffeine, Lombok, jnanoid | REST API, quản lý dữ liệu, phân quyền, import CSV, cache dữ liệu, bảo mật |

---

## Frontend
  - Người dùng: tìm kiếm phim theo thể loại, loại phim, quốc gia, tên phim; xem chi tiết phim và streaming iframe.
  - Admin: CRUD phim, thể loại, quốc gia, phiên bản, máy chủ; upload CSV; quản lý hình ảnh từ các nguồn được khai báo.

## Backend
  - CRUD phim, thể loại, quốc gia, phiên bản, máy chủ. 
  - Upload CSV dữ liệu phim hàng loạt.
  - Tìm kiếm phim nâng cao, kết quả phân trang.
  - Bảo mật JWT, phân quyền người dùng/admin.
  - Cache dữ liệu bằng Spring Cache + Caffeine.
  - Init dữ liệu mặc định khi lần đầu kết nối DB (có thể bật/tắt).
