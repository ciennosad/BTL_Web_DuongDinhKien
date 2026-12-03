<p align="center"><strong>TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP – ĐẠI HỌC THÁI NGUYÊN</strong></p>

<p align="center"><strong>KHOA ĐIỆN TỬ – BỘ MÔN CÔNG NGHỆ THÔNG TIN</strong></p>

<br>

<h1 align="center">BÁO CÁO BÀI TẬP LỚN</h1>

<h2 align="center">HỌC PHẦN: PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB</h2>

<p align="center"><strong>XÂY DỰNG HẠ TẦNG MÁY CHỦ ĐA TÊN MIỀN VÀ TÍCH HỢP DỊCH VỤ API<br>BẰNG DOCKER, NGINX, NODE-RED, CLOUDFLARE TUNNEL</strong></p>

<br>

## THÔNG TIN SINH VIÊN THỰC HIỆN

| Hạng mục | Nội dung chi tiết |
|:--|:--|
| Họ và tên sinh viên | Dương Đình Kiền |
| Mã sinh viên | K235480106109 |
| Lớp | K59KTP.K01 |
| Tên học phần | Phát triển ứng dụng trên nền web |
| Tên thư mục gốc dự án | `BTL_Web_DuongDinhKien` |
| Kho lưu trữ GitHub (Public) | https://github.com/ciennosad/BTL_Web_DuongDinhKien |
| Tên miền Website 1 (Thực tế) | https://site1.web-tiet-kiem.id.vn/ |
| Tên miền Website 2 (Thực tế) | https://site2.web-tiet-kiem.id.vn/ |
| Endpoint RESTful API (Thực tế) | https://site1.web-tiet-kiem.id.vn/api/tacke |

<p align="center"><em>Thái Nguyên, tháng 12 năm 2026</em></p>

---

## MỤC LỤC BÁO CÁO

- [Tổng quan kiến trúc hệ thống Microservices](#tong-quan)
- [Bài tập 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-Domain Hosting)](#bai-tap-1)
  - [1. Thiết lập môi trường hệ điều hành Linux OS](#b1-1)
  - [2. Cài đặt công cụ điều phối container (Docker & Docker Compose)](#b1-2)
  - [3. Triển khai hệ thống dịch vụ Microservices và Cloudflare Tunnel](#b1-3)
  - [4. Cấu hình Web Server (Virtual Host) và Tên miền thực tế](#b1-4)
  - [5. Tổng kết và bài học kinh nghiệm (Bài tập 1)](#b1-5)
- [Bài tập 2: Xây dựng và tích hợp dịch vụ API](#bai-tap-2)
  - [1. Phát triển Backend RESTful API bằng Node-RED](#b2-1)
  - [2. Cấu hình Nginx định tuyến API (Reverse Proxy)](#b2-2)
  - [3. Tích hợp Frontend gọi API bằng JavaScript (fetch API)](#b2-3)
  - [4. Kịch bản và kết quả kiểm thử vận hành thực tế](#b2-4)
  - [5. Tổng kết và bài học kinh nghiệm (Bài tập 2)](#b2-5)
- [Kết luận chung và hướng phát triển](#ket-luan)

---

<a id="tong-quan"></a>

# TỔNG QUAN KIẾN TRÚC HỆ THỐNG MICROSERVICES

Hệ thống được thiết kế theo mô hình Microservices đóng gói trên nền tảng Docker, vận hành đồng thời **05 container độc lập** trong cùng mạng nội bộ do Docker Compose tạo ra và xuất bản ra Internet an toàn thông qua **Cloudflare Tunnel** với chứng chỉ bảo mật SSL/TLS (HTTPS).

## Bảng đặc tả kỹ thuật 05 dịch vụ trong hệ thống

| Tên dịch vụ | Tên Container | Image sử dụng | Cổng nội bộ | Cổng ánh xạ Host | Chức năng chính |
|:--|:--|:--|:--:|:--:|:--|
| `nginx` | `nginx` | `nginx:latest` | 80 | 80, 443 | Web Server phục vụ 2 website tĩnh HTML (Virtual Host) và Reverse Proxy cho API |
| `nodered` | `nodered` | `nodered/node-red:latest` | 1880 | 1880:1880 | Nền tảng lập trình luồng (flow-based), dựng RESTful API |
| `mariadb` | `mariadb` | `mariadb:latest` | 3306 | 3306:3306 | Hệ quản trị cơ sở dữ liệu, lưu trữ bền vững qua Docker Volume `mariadb_data` |
| `phpmyadmin` | `phpmyadmin` | `phpmyadmin/phpmyadmin:latest` | 80 | 8080:80 | Giao diện web quản trị cơ sở dữ liệu MariaDB |
| `cloudflared` | `cloudflared` | `cloudflare/cloudflared:latest` | N/A | Không mở cổng | Thiết lập đường hầm mã hóa chiều đi ra (Outbound) tới Cloudflare, công khai dịch vụ nội bộ mà không cần mở cổng router |

## Sơ đồ kiến trúc

```text
[ Người dùng / Trình duyệt ]
        │  HTTPS
        ├──► https://site1.web-tiet-kiem.id.vn ──┐
        └──► https://site2.web-tiet-kiem.id.vn ──┼──► [ Cloudflare Edge ]
                                                 │          │
                                                 │   (Encrypted Outbound Tunnel)
                                                 │          ▼
                                                 └──► [ Container: cloudflared ]
                                                            │
                                                            ▼  (http://nginx:80)
                                                   [ Container: nginx ]
                                                    ├── Server Name: site1
                                                    │     ├── location /     ──► html/site1
                                                    │     └── location /api/ ──► [ Container: nodered:1880 ]
                                                    └── Server Name: site2 ──► html/site2

   [ Container: phpmyadmin:8080 ] ───► [ Container: mariadb:3306 ]
```

---

<a id="bai-tap-1"></a>

# BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)

<a id="b1-1"></a>

## 1. Thiết lập môi trường hệ điều hành Linux OS

### 1.1. Thông số nền tảng ảo hóa và hệ điều hành

- **Công nghệ ảo hóa sử dụng:** Windows Subsystem for Linux 2 (WSL2), tích hợp nhân Linux đầy đủ, tương thích trực tiếp với Docker Engine.
- **Bản phân phối Linux (Guest OS):** Ubuntu 26.04.1 LTS.
- **Nhân Linux:** `6.18.33.2-microsoft-standard-WSL2`.

### 1.2. Các bước khởi tạo và kiểm tra môi trường

Kiểm tra các bản phân phối đã cài trên WSL, sau đó vào Ubuntu và kiểm tra phiên bản hệ điều hành, nhân Linux:

```powershell
wsl -l -v
```

```bash
wsl -d Ubuntu
cat /etc/os-release
uname -r
```

Kết quả cho thấy bản phân phối **Ubuntu** chạy trên **WSL phiên bản 2**.

```html
<p align="center">
  <img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/1_ubuntu_wsl.jpg" alt="Hình 1" width="92%">
  <br>
  <em>Hình 1. Danh sách bản phân phối WSL (Ubuntu, VERSION 2)</em>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-02-ubuntu-os-release.jpg" alt="Hình 2" width="92%">
  <br>
  <em>Hình 2. Thông tin Ubuntu 26.04.1 LTS và nhân WSL2</em>
</p>
```

---

<a id="b1-2"></a>

## 2. Cài đặt công cụ điều phối container (Docker & Docker Compose)

### 2.1. Quy trình cài đặt và kiểm tra

Cài đặt Docker Engine trên Ubuntu, sau đó kiểm tra thông tin hệ thống, phiên bản công cụ và trạng thái các container:

```bash
docker info
docker --version
docker compose version
docker ps
docker compose ls
```

### 2.2. Kết quả kiểm tra phiên bản công cụ

- **Docker Engine:** Docker version 29.8.1
- **Docker Compose:** Docker Compose v5.5.1 (tích hợp dạng plugin, kèm Buildx)

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-03-docker-info.jpg" alt="Hình 3" width="92%"><br><em>Hình 3. Kết quả lệnh docker info</em></p>

---

<a id="b1-3"></a>

## 3. Triển khai hệ thống dịch vụ Microservices và Cloudflare Tunnel

### 3.1. Cấu trúc cây thư mục dự án

Toàn bộ mã nguồn, tệp cấu hình dịch vụ, biến môi trường và tư liệu minh chứng được tổ chức trong thư mục gốc `BTL_Web_DuongDinhKien`:

```text
BTL_Web_DuongDinhKien/
├── .env                       # Biến môi trường bảo mật (TUNNEL_TOKEN), không đưa lên GitHub
├── .env.example               # Mẫu biến môi trường
├── .gitignore                 # Loại trừ tệp nhạy cảm (.env) khi đẩy lên GitHub
├── docker-compose.yml         # Điều phối 05 dịch vụ Microservices và Volume
├── README.md                  # Tài liệu báo cáo tổng hợp Bài tập 1 và Bài tập 2
├── images/                    # Ảnh chụp màn hình minh chứng (b1-xx: Bài 1, b2-xx: Bài 2)
├── nginx/
│   └── conf.d/
│       ├── site1.conf         # Virtual Host Site 1 + Reverse Proxy /api/
│       └── site2.conf         # Virtual Host Site 2
├── nodered/
│   └── flows.json             # Flow API /api/tacke
└── web/
    ├── site1/index.html       # Website 1 (gọi API bằng fetch)
    └── site2/index.html       # Website 2
```

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-05-cau-truc-thu-muc.jpg" alt="Hình 4" width="92%"><br><em>Hình 4. Cấu trúc dự án: thư mục nginx/conf.d và web/site1, web/site2</em></p>

### 3.2. Cấu hình Cloudflare Tunnel và định tuyến tên miền phụ

- Sử dụng tên miền thật **`web-tiet-kiem.id.vn`** (đăng ký tại Mắt Bão, quản lý DNS trên Cloudflare).
- Khởi tạo Tunnel tên **`bai-tap-kien`** trên bảng điều khiển **Cloudflare Zero Trust**, lấy token cấp cho dịch vụ `cloudflared`.
- Cấu hình 02 đường dẫn ứng dụng công khai (**Published Application Routes**) cùng trỏ về dịch vụ nội bộ `http://nginx:80`:
  - i. Subdomain `site1` + Domain `web-tiet-kiem.id.vn` → Service: `http://nginx:80`
  - ii. Subdomain `site2` + Domain `web-tiet-kiem.id.vn` → Service: `http://nginx:80`
- Chứng chỉ SSL/TLS (HTTPS) được Cloudflare kích hoạt cho cả hai tên miền phụ.

**a) Cấu hình định tuyến tên miền phụ thứ nhất (`site1.web-tiet-kiem.id.vn` → `http://nginx:80`)**

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-10-cloudflare-route-site1.jpg" alt="Hình 5" width="92%"><br><em>Hình 5. Cấu hình hostname site1.web-tiet-kiem.id.vn → http://nginx:80</em></p>

**b) Cấu hình định tuyến tên miền phụ thứ hai (`site2.web-tiet-kiem.id.vn` → `http://nginx:80`)**

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-11-cloudflare-route-site2.jpg" alt="Hình 6" width="92%"><br><em>Hình 6. Cấu hình hostname site2.web-tiet-kiem.id.vn → http://nginx:80</em></p>

**c) Danh sách tổng hợp Routes đã kích hoạt trên Cloudflare Tunnel**

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-12-cloudflare-danh-sach-route.jpg" alt="Hình 7" width="92%"><br><em>Hình 7. Tunnel bai-tap-kien có 2 Published application</em></p>

> Vì cả hai tên miền cùng trỏ về một cổng `nginx:80`, việc phân biệt website nào do **Nginx** đảm nhiệm dựa vào tên miền (Host header) của yêu cầu, xem mục 4.

### 3.3. Mã nguồn tệp cấu hình `docker-compose.yml`

Tệp `docker-compose.yml` định nghĩa đầy đủ 05 dịch vụ, cơ chế tự khởi động lại (`restart: unless-stopped`), lưu trữ bền vững bằng volume và đọc token Cloudflare từ biến môi trường:

```yaml
services:
  mariadb:
    image: mariadb:latest
    container_name: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: testdb
    ports:
      - "3306:3306"
    volumes:
      - mariadb_data:/var/lib/mysql
    restart: unless-stopped

  phpmyadmin:
    image: phpmyadmin/phpmyadmin:latest
    container_name: phpmyadmin
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    ports:
      - "8080:80"
    depends_on:
      - mariadb
    restart: unless-stopped

  nodered:
    image: nodered/node-red:latest
    container_name: nodered
    ports:
      - "1880:1880"
    volumes:
      - ./nodered:/data
    restart: unless-stopped

  nginx:
    image: nginx:latest
    container_name: nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./web/site1:/usr/share/nginx/html/site1
      - ./web/site2:/usr/share/nginx/html/site2
    depends_on:
      - nodered
    restart: unless-stopped

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    restart: unless-stopped
    command: tunnel run
    environment:
      - TUNNEL_TOKEN=${TUNNEL_TOKEN}
    depends_on:
      - nginx

volumes:
  mariadb_data:
```

> **Bảo mật:** Token của Cloudflare Tunnel **không ghi trực tiếp** vào `docker-compose.yml` mà được đọc từ tệp `.env` (đã khai báo trong `.gitignore`), tránh lộ token khi đưa mã nguồn công khai lên GitHub.

### 3.4. Khởi chạy đồng bộ và kiểm tra trạng thái 05 container

```bash
# Khởi tạo và chạy ngầm toàn bộ 05 dịch vụ
docker compose up -d

# Liệt kê các dịch vụ đã khai báo
docker compose config --services

# Kiểm tra trạng thái hoạt động của các container
docker ps
docker compose ls
```

Cả 5 dịch vụ `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared` đều ở trạng thái **Up**.

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-04-docker-compose-ps.jpg" alt="Hình 8" width="92%"><br><em>Hình 8. Phiên bản Docker, Compose và 5 container đang chạy</em></p>

---

<a id="b1-4"></a>

## 4. Cấu hình Web Server (Virtual Host) và Tên miền thực tế

Sử dụng chỉ thị `server_name` trên Nginx để nhận diện tiêu đề Host trong từng gói tin HTTP gửi tới từ Cloudflare Tunnel, từ đó phân tách độc lập lưu lượng của 02 tên miền phụ về 02 thư mục mã nguồn riêng biệt.

### 4.1. Cấu hình phân luồng Virtual Host trong `nginx/conf.d/`

**Giai đoạn thử nghiệm ban đầu:** cấu hình dùng tên giả lập `site1.local`, `site2.local`.

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-06-nginx-conf-ban-dau.jpg" alt="Hình 9" width="92%"><br><em>Hình 9. Cấu hình Nginx ban đầu với server_name site1.local và site2.local</em></p>

**Giai đoạn đưa lên tên miền thật:** đổi `server_name` sang tên miền thật, kiểm tra cú pháp và nạp lại cấu hình không cần khởi động lại container:

```bash
grep -nE 'server_name|root|proxy_pass' nginx/conf.d/site1.conf nginx/conf.d/site2.conf
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
curl -sS -H "Host: site2.web-tiet-kiem.id.vn" http://127.0.0.1/ | head -n 15
```

Kết quả: `syntax is ok`, `test is successful`, tiến trình reload chạy thành công và yêu cầu có Host `site2.web-tiet-kiem.id.vn` trả về đúng trang của Site 2.

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-09-nginx-doi-server-name-reload.jpg" alt="Hình 10" width="92%"><br><em>Hình 10. Đổi server_name sang tên miền thật, nginx -t, reload và kiểm tra bằng curl</em></p>

**`nginx/conf.d/site1.conf`** (Site 1, có Reverse Proxy cho API, dùng ở Bài tập 2):

```nginx
server {
    listen 80;
    server_name site1.web-tiet-kiem.id.vn;

    root /usr/share/nginx/html/site1;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Reverse proxy cho Node-RED API
    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**`nginx/conf.d/site2.conf`** (Site 2, website tĩnh):

```nginx
server {
    listen 80;
    server_name site2.web-tiet-kiem.id.vn;

    root /usr/share/nginx/html/site2;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### 4.2. Bổ sung thông tin sinh viên lên 2 website

Trước khi bổ sung, hai website đã chạy được qua tên miền thật nhưng **chưa hiển thị thông tin cá nhân** theo quy định của bài tập lớn.

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-07-site1-truoc-khi-them-thong-tin.jpg" alt="Hình 11" width="92%"><br><em>Hình 11. Site 1 trước khi bổ sung thông tin sinh viên (site1.web-tiet-kiem.id.vn)</em></p>

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-08-site2-truoc-khi-them-thong-tin.jpg" alt="Hình 12" width="92%"><br><em>Hình 12. Site 2 trước khi bổ sung thông tin sinh viên (còn hiển thị Domain: site2.local)</em></p>

Kiểm tra bằng dòng lệnh để xác nhận hai trang chưa có Họ tên, Mã sinh viên, Lớp, Học phần:

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-14-kiem-tra-site2-thieu-thong-tin.jpg" alt="Hình 13" width="92%"><br><em>Hình 13. Dùng grep/cat kiểm tra nội dung Site 2 (chưa có thông tin sinh viên)</em></p>

Trước khi sửa, sao lưu 2 tệp `index.html` thành `index.html.bak`:

```bash
cd ~/Mon_Lap_Trinh_Web
cp web/site1/index.html web/site1/index.html.bak
cp web/site2/index.html web/site2/index.html.bak
```

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-15-kiem-tra-site1-va-sao-luu.jpg" alt="Hình 14" width="92%"><br><em>Hình 14. Kiểm tra nội dung Site 1 và sao lưu index.html trước khi chỉnh sửa</em></p>

Mở `web/site1/index.html` bằng `nano` và chèn khối thông tin sinh viên vào đầu thẻ `<body>`:

```html
<div class="student-info">
    <h3>THÔNG TIN SINH VIÊN</h3>
    <p>Họ và tên: Dương Đình Kiền</p>
    <p>Mã sinh viên: K235480106109</p>
    <p>Lớp: K59KTP.K01</p>
    <p>Học phần: Phát triển ứng dụng trên nền web</p>
</div>
```

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-16-them-thong-tin-site1.jpg" alt="Hình 15" width="92%"><br><em>Hình 15. Chỉnh sửa web/site1/index.html: thêm khối THÔNG TIN SINH VIÊN</em></p>

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-17-kiem-tra-lai-site1.jpg" alt="Hình 16" width="92%"><br><em>Hình 16. Kiểm tra lại nội dung Site 1 sau khi chỉnh sửa</em></p>

Thực hiện tương tự với Site 2, đồng thời sửa dòng `Domain: site2.local` thành tên miền thật `site2.web-tiet-kiem.id.vn`:

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-18-them-thong-tin-site2.jpg" alt="Hình 17" width="92%"><br><em>Hình 17. Chỉnh sửa web/site2/index.html: thêm thông tin sinh viên</em></p>

Mã nguồn đầy đủ của Site 2 (`web/site2/index.html`):

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Site 2 - Website đơn giản</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 40px; background: #fff3e0; }
        h1 { color: #e65100; }
    </style>
</head>
<body>
    <div class="container">
        <div class="student-info">
            <h3>THÔNG TIN SINH VIÊN</h3>
            <p>Họ và tên: Dương Đình Kiền</p>
            <p>Mã sinh viên: K235480106109</p>
            <p>Lớp: K59KTP.K01</p>
            <p>Học phần: Phát triển ứng dụng trên nền web</p>
        </div>

        <h1>Chào mừng đến Site 2</h1>
        <p>Đây là website thứ 2 chạy trên Nginx.</p>
        <p>Domain: site2.web-tiet-kiem.id.vn</p>
    </div>
</body>
</html>
```

Dùng `curl` kiểm tra cả hai website qua **tên miền thật** đều đã chứa đủ thông tin:

```bash
for url in https://site1.web-tiet-kiem.id.vn/ https://site2.web-tiet-kiem.id.vn/; do
  echo "===== $url ====="
  curl -sS "$url" | grep -E "Dương Đình Kiền|K235480106109|K59KTP.K01|Phát triển ứng dụng trên nền web"
done
```

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-19-curl-kiem-tra-ca-hai-site.jpg" alt="Hình 18" width="92%"><br><em>Hình 18. curl kiểm tra thông tin sinh viên trên cả 2 website qua tên miền thật</em></p>

### 4.3. Kiểm thử truy cập thực tế qua 02 tên miền công khai

Kiểm tra phản hồi HTTP của hai website qua Internet:

```bash
curl -sS -L -o /tmp/site1.html -w "Site 1: HTTP %{http_code}\n" https://site1.web-tiet-kiem.id.vn/
curl -sS -L -o /tmp/site2.html -w "Site 2: HTTP %{http_code}\n" https://site2.web-tiet-kiem.id.vn/
```

Cả hai trả về **HTTP 200**.

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-13-curl-http200-hai-site.jpg" alt="Hình 19" width="92%"><br><em>Hình 19. Hai website phản hồi HTTP 200 qua tên miền thật (kèm kiểm tra API và mã fetch)</em></p>

**a) Truy cập Website 1 (`https://site1.web-tiet-kiem.id.vn`)**

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-20-ket-qua-site1.jpg" alt="Hình 20" width="92%"><br><em>Hình 20. Website 1 hoàn chỉnh: có thông tin sinh viên và danh sách tải từ API</em></p>

**b) Truy cập Website 2 (`https://site2.web-tiet-kiem.id.vn`)**

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-21-ket-qua-site2.jpg" alt="Hình 21" width="92%"><br><em>Hình 21. Website 2 hoàn chỉnh: có thông tin sinh viên, hiển thị tên miền thật</em></p>

---

<a id="b1-5"></a>

## 5. Tổng kết và bài học kinh nghiệm (Bài tập 1)

### 5.1. Phân tích các sự cố kỹ thuật đã gặp và giải pháp khắc phục

| STT | Hiện tượng / Sự cố gặp phải | Nguyên nhân kỹ thuật | Phương pháp khắc phục đã thực hiện |
|:--:|:--|:--|:--|
| 1 | Truy cập qua tên miền thật nhưng Nginx không chọn đúng khối `server` | Cấu hình ban đầu dùng `server_name site1.local`, `site2.local`; yêu cầu đến từ Cloudflare mang Host là tên miền thật nên không khớp | Đổi `server_name` sang `site1.web-tiet-kiem.id.vn`, `site2.web-tiet-kiem.id.vn`; chạy `nginx -t` rồi `nginx -s reload`; kiểm tra bằng `curl -H "Host: ..."` |
| 2 | Site 2 vẫn hiển thị dòng `Domain: site2.local` | Quên cập nhật nội dung HTML sau khi đổi tên miền | Sửa thành `site2.web-tiet-kiem.id.vn` trong `web/site2/index.html` |
| 3 | Hai website chưa có Họ tên, MSV, Lớp, Học phần | Bản đầu chưa đáp ứng yêu cầu định danh sản phẩm | Sao lưu `.bak`, thêm khối `THÔNG TIN SINH VIÊN`, kiểm tra lại bằng `curl` + `grep` |
| 4 | Docker cảnh báo `the attribute 'version' is obsolete` | Compose phiên bản mới không còn dùng khóa `version` | Xóa dòng `version` khỏi `docker-compose.yml` |
| 5 | Nguy cơ lộ token Cloudflare Tunnel khi đưa mã nguồn công khai lên GitHub | Token ghi thẳng trong `docker-compose.yml` | Chuyển sang biến môi trường `${TUNNEL_TOKEN}` đọc từ `.env`, thêm `.env` vào `.gitignore` |

### 5.2. Kiến thức chuyên môn rút ra

- **Quản trị hạ tầng Linux & Container hóa:** Dựng thành công môi trường Ubuntu 26.04 trên WSL2, cài đặt Docker và Docker Compose, triển khai đồng thời 5 dịch vụ bằng một tệp `docker-compose.yml`.
- **Cơ chế mạng nội bộ Docker:** `cloudflared` gọi Nginx bằng tên dịch vụ `nginx` nhờ mạng nội bộ của Docker Compose, không cần phơi bày toàn bộ cổng dịch vụ ra bên ngoài.
- **Kỹ thuật Virtual Host và xuất bản dịch vụ an toàn:** Một cổng 80 phục vụ nhiều website nhờ `server_name` so khớp với Host header; kết hợp Cloudflare Tunnel (kết nối chủ động từ máy chủ ra Cloudflare) để công khai ứng dụng qua HTTPS mà không cần mở cổng hay có IP tĩnh.
- **Thói quen làm việc an toàn:** Dùng `nginx -t` trước khi `reload`; kiểm tra Virtual Host bằng `curl -H "Host: ..."`; luôn sao lưu tệp trước khi chỉnh sửa và không đưa bí mật (token, mật khẩu) lên kho mã nguồn công khai.

---

<a id="bai-tap-2"></a>

# BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

<a id="b2-1"></a>

## 1. Phát triển Backend RESTful API bằng Node-RED

### 1.1. Đặc tả kỹ thuật Endpoint API

- **Giao thức và phương thức:** HTTP `GET`.
- **Đường dẫn nội bộ (Node-RED):** `http://nodered:1880/api/tacke`
- **Đường dẫn công khai (qua Nginx Reverse Proxy):** `https://site1.web-tiet-kiem.id.vn/api/tacke`
- **Định dạng dữ liệu phản hồi:** `application/json` với cấu trúc gồm các trường `ok` (mã trạng thái), `msg` (thông báo) và mảng đối tượng `dssv` (danh sách sinh viên gồm `name` và `money`).

### 1.2. Thiết kế luồng xử lý (Flow)

Truy cập giao diện Node-RED tại `http://localhost:1880`, tạo flow gồm **03 node** nối tuần tự:

1. `http in`: Method `GET`, URL `/api/tacke`, lắng nghe yêu cầu từ client.
2. `function` (tên **Tao JSON**): Tạo đối tượng JSON phản hồi.
3. `http response`: Trả kết quả về cho client.

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b2-01-flow-node-red.jpg" alt="Hình 22" width="92%"><br><em>Hình 22. Sơ đồ flow Node-RED: [get] /api/tacke → Tao JSON → http response</em></p>

### 1.3. Chi tiết cấu hình từng Node

**a) Mã nguồn trong node `function` (tab *On Message*)**

```javascript
// Tạo đối tượng JSON theo yêu cầu bài tập
msg.payload = {
    "ok": 1,
    "msg": "thành công",
    "dssv": [
        {"name": "Cốp", "money": 123},
        {"name": "David", "money": 456},
        {"name": "kienday", "money": 999},
        {"name": "Lan", "money": 750},
        {"name": "Dương Đình Kiền", "money": 673},
        {"name": "Kiền Nè", "money": 990}
    ]
};

return msg;
```

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b2-02-function-node.jpg" alt="Hình 23" width="92%"><br><em>Hình 23. Cấu hình node function Tao JSON</em></p>

Node-RED tự đặt `Content-Type: application/json` khi `msg.payload` là một đối tượng.

---

<a id="b2-2"></a>

## 2. Cấu hình Nginx định tuyến API (Reverse Proxy)

### 2.1. Giải quyết bài toán CORS và Mixed Content

Khi giao diện được phục vụ qua HTTPS (`https://site1.web-tiet-kiem.id.vn`), nếu JavaScript gọi trực tiếp tới cổng nội bộ `http://localhost:1880` sẽ phát sinh các vấn đề sau:

- **Mixed Content:** Trình duyệt chặn trang HTTPS tải tài nguyên không mã hóa từ địa chỉ HTTP.
- **CORS (Cross-Origin Resource Sharing):** Khác giao thức và cổng dịch vụ khiến trình duyệt từ chối chia sẻ tài nguyên chéo nguồn.
- **Bảo mật cổng:** Trình duyệt không nên phải biết cổng 1880 của Node-RED.

Để khắc phục, Nginx được cấu hình làm **Reverse Proxy** trung gian thông qua khối `location /api/`, tiếp nhận mọi yêu cầu có tiền tố `/api/` trên chính tên miền HTTPS và chuyển tiếp nội bộ qua mạng Docker tới `http://nodered:1880/api/`, đảm bảo tính đồng nhất nguồn gốc (**Same-Origin**). JavaScript chỉ cần gọi đường dẫn tương đối `/api/tacke`.

### 2.2. Mã cấu hình tệp `nginx/conf.d/site1.conf`

```nginx
server {
    listen 80;
    server_name site1.web-tiet-kiem.id.vn;

    root /usr/share/nginx/html/site1;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Định tuyến Reverse Proxy tới Backend Node-RED API
    location /api/ {
        proxy_pass http://nodered:1880/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Sau khi cấu hình, kiểm tra cú pháp và nạp lại Nginx (xem Hình 10).

### 2.3. Kiểm thử phản hồi JSON trực tiếp từ Endpoint API công khai

Truy cập trực tiếp địa chỉ `https://site1.web-tiet-kiem.id.vn/api/tacke` trên trình duyệt để xác nhận luồng định tuyến hoạt động chính xác:

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b2-03-api-tren-trinh-duyet.jpg" alt="Hình 24" width="92%"><br><em>Hình 24. Gọi API qua trình duyệt: https://site1.web-tiet-kiem.id.vn/api/tacke</em></p>

Hoặc kiểm tra nhanh bằng `curl`:

```bash
curl -sS https://site1.web-tiet-kiem.id.vn/api/tacke
```

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b2-04-api-ket-qua-json.jpg" alt="Hình 25" width="92%"><br><em>Hình 25. Kết quả JSON của API (thấy rõ URL và giờ hệ thống)</em></p>

Nội dung JSON trả về:

```json
{
  "ok": 1,
  "msg": "thành công",
  "dssv": [
    {"name": "Cốp", "money": 123},
    {"name": "David", "money": 456},
    {"name": "kienday", "money": 999},
    {"name": "Lan", "money": 750},
    {"name": "Dương Đình Kiền", "money": 673},
    {"name": "Kiền Nè", "money": 990}
  ]
}
```

---

<a id="b2-3"></a>

## 3. Tích hợp Frontend gọi API bằng JavaScript (fetch API)

### 3.1. Cơ chế giao tiếp bất đồng bộ Client – Server

Trong `web/site1/index.html`, hàm `loadStudents()` được gắn vào nút **“Tải danh sách sinh viên”** và hoạt động theo luồng sau:

1. **Khởi tạo yêu cầu:** Hiển thị trạng thái *“Đang tải dữ liệu...”*, sau đó gọi `fetch('/api/tacke')` (đường dẫn tương đối) để gửi yêu cầu GET qua Nginx tới Node-RED.
2. **Xử lý luồng phản hồi:** Kiểm tra mã trạng thái HTTP (`response.ok`); nếu hợp lệ thì đọc JSON bằng `response.json()`.
3. **Dựng giao diện:** Nếu `data.ok === 1`, duyệt mảng `dssv` bằng `forEach`, tạo mỗi sinh viên một thẻ, định dạng tiền bằng `toLocaleString()` và hiển thị tổng số sinh viên.
4. **Xử lý ngoại lệ:** Nếu `ok` khác 1 hoặc xảy ra lỗi mạng, hiển thị thông báo lỗi bằng khối `.error` (qua `.catch()`) thay vì để trang trắng.

### 3.2. Mã nguồn hàm `loadStudents()` trong `web/site1/index.html`

```html
<script>
    function loadStudents() {
        const resultDiv = document.getElementById('result');
        resultDiv.innerHTML = '<div class="loading">Đang tải dữ liệu...</div>';

        // Gọi API qua Nginx reverse proxy
        fetch('/api/tacke')
            .then(response => {
                if (!response.ok) {
                    throw new Error('HTTP error! status: ' + response.status);
                }
                return response.json();
            })
            .then(data => {
                if (data.ok === 1) {
                    // Hiển thị thông báo thành công
                    let html = `<h3 style="color: #28a745; text-align: center;">✅ ${data.msg}</h3>`;
                    html += '<div style="margin-top: 20px;">';

                    // Duyệt qua danh sách sinh viên
                    data.dssv.forEach((sv, index) => {
                        html += `
                            <div class="student-card">
                                <span class="student-name">👤 ${index + 1}. ${sv.name}</span>
                                <span class="student-money">${sv.money.toLocaleString()} VND</span>
                            </div>
                        `;
                    });

                    html += '</div>';
                    html += `<p style="text-align: center; margin-top: 20px; color: #666;">
                                Tổng: ${data.dssv.length} sinh viên
                             </p>`;

                    resultDiv.innerHTML = html;
                } else {
                    resultDiv.innerHTML = `<div class="error">❌ Lỗi: ${data.msg}</div>`;
                }
            })
            .catch(error => {
                console.error('Error:', error);
                resultDiv.innerHTML = `
                    <div class="error">
                        ❌ Lỗi kết nối API: ${error.message}<br>
                        <small>Kiểm tra xem Docker containers có đang chạy không</small>
                    </div>
                `;
            });
    }
</script>
```

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b2-05-code-fetch-js.jpg" alt="Hình 26" width="92%"><br><em>Hình 26. Mã JavaScript fetch('/api/tacke') trong web/site1/index.html (VS Code)</em></p>

---

<a id="b2-4"></a>

## 4. Kịch bản và kết quả kiểm thử vận hành thực tế

### 4.1. Bảng tổng hợp các trường hợp kiểm thử (Test Cases)

| Mã TC | Kịch bản kiểm thử | Đầu vào / Thao tác thực hiện | Kết quả kỳ vọng | Trạng thái |
|:--:|:--|:--|:--|:--:|
| TC01 | Gọi trực tiếp Endpoint API | Truy cập `https://site1.web-tiet-kiem.id.vn/api/tacke` | Trả về JSON `ok: 1`, `msg: "thành công"`, đủ 6 sinh viên trong mảng `dssv` | Đạt (Pass) |
| TC02 | Giao diện Website 1 tải danh sách từ API | Mở `https://site1.web-tiet-kiem.id.vn`, nhấn nút **Tải danh sách sinh viên** | Hiển thị thông báo “thành công”, đủ 6 thẻ sinh viên (tên, số tiền VND) và dòng tổng số sinh viên | Đạt (Pass) |
| TC03 | Phản hồi HTTP của 2 website | Dùng `curl` kiểm tra mã phản hồi của Website 1 và Website 2 | Cả hai trả về HTTP 200 | Đạt (Pass) |
| TC04 | Kiểm tra Virtual Host theo tên miền | Truy cập lần lượt `site1.…` và `site2.…` | Mỗi tên miền hiển thị đúng website của mình, đều có thông tin sinh viên | Đạt (Pass) |
| TC05 | Kiểm tra bảo mật giao thức & Same-Origin | Quan sát biểu tượng khóa HTTPS và Console trình duyệt (F12) | Không phát sinh cảnh báo CORS hay Mixed Content, toàn bộ luồng truyền tải được mã hóa TLS | Đạt (Pass) |

### 4.2. Ảnh chụp minh chứng kết quả vận hành trên trình duyệt

**Trạng thái sau khi nhấn nút “Tải danh sách sinh viên” (`https://site1.web-tiet-kiem.id.vn`)**

<p align="center"><img src="https://raw.githubusercontent.com/ciennosad/BTL_Web_DuongDinhKien/main/images/b1-20-ket-qua-site1.jpg" alt="Hình 27" width="92%"><br><em>Hình 27. Giao diện Website 1 sau khi gọi API thành công: 6 sinh viên, thông báo “thành công”</em></p>

Kiểm tra mã nguồn gọi API và phản hồi API trên dòng lệnh (xem lại Hình 19): `grep` xác nhận các dòng `fetch('/api/tacke')` và `data.dssv`, `curl` trả về đúng JSON.

---

<a id="b2-5"></a>

## 5. Tổng kết và bài học kinh nghiệm (Bài tập 2)

### 5.1. Phân tích các sự cố kỹ thuật đã gặp và giải pháp khắc phục

| STT | Hiện tượng / Lỗi gặp phải | Nguyên nhân kỹ thuật | Phương pháp khắc phục đã thực hiện |
|:--:|:--|:--|:--|
| 1 | Đường dẫn API không khớp giữa các lớp | Đường dẫn phải khớp ở cả 3 lớp: URL của node `http in` (`/api/tacke`), `location /api/` cùng `proxy_pass` của Nginx, và đường dẫn trong `fetch` | Thống nhất tiền tố `/api/`; đặt `proxy_pass http://nodered:1880/api/;` và kiểm tra bằng `curl` trước khi viết giao diện |
| 2 | Trang HTTPS gọi API HTTP bị chặn (Mixed Content) hoặc lỗi CORS | Trình duyệt chặn khi gọi sang cổng 1880 khác nguồn gốc và khác mức bảo mật giao thức | Dùng đường dẫn tương đối `/api/tacke` để mọi yêu cầu đi qua cùng tên miền HTTPS, Nginx chuyển tiếp nội bộ (Same-Origin) |
| 3 | Nginx truy cập Node-RED không được khi dùng `localhost` | Trong Docker, mỗi container có mạng riêng nên `localhost` chỉ trỏ về chính container Nginx | Dùng **tên dịch vụ** `nodered` thay cho `localhost` trong `proxy_pass` |
| 4 | Trang bị trắng khi API lỗi hoặc container chưa chạy | Mã JavaScript chưa xử lý trường hợp lỗi | Bổ sung kiểm tra `response.ok`, khối `.catch()` và thông báo lỗi trên giao diện |

### 5.2. Kiến thức chuyên môn rút ra

- **Kiến trúc Reverse Proxy (Nginx):** Hiểu cơ chế kết hợp `location` và `proxy_pass` để hợp nhất frontend tĩnh và backend API về chung một tên miền, giải quyết bài toán CORS và Mixed Content.
- **Phát triển RESTful API hướng luồng (Node-RED):** Nắm quy trình xây dựng API không cần lập trình backend truyền thống bằng chuỗi `http in` → `function` → `http response`, đóng gói phản hồi chuẩn JSON.
- **Lập trình giao diện động bất đồng bộ (JavaScript Fetch API):** Biết dùng `fetch()` với `then/catch`, xử lý trạng thái đang tải, thành công và lỗi, cập nhật dữ liệu lên DOM mà không cần tải lại trang.
- **Kiểm thử từng lớp:** Kiểm tra API bằng `curl`, Nginx bằng `nginx -t`, giao diện bằng trình duyệt để khoanh vùng lỗi nhanh.

---

<a id="ket-luan"></a>

# KẾT LUẬN CHUNG VÀ HƯỚNG PHÁT TRIỂN

## 1. Kết luận chung

Qua quá trình thực hiện Bài tập lớn học phần Phát triển ứng dụng trên nền web, toàn bộ hệ thống gồm 02 Website độc lập (`https://site1.web-tiet-kiem.id.vn` và `https://site2.web-tiet-kiem.id.vn`) tích hợp dịch vụ RESTful API (`/api/tacke`) trên nền tảng hạ tầng Ubuntu WSL2 – Docker Compose – Nginx – Node-RED – MariaDB – phpMyAdmin – Cloudflare Tunnel đã được xây dựng hoàn chỉnh, vận hành ổn định qua giao thức bảo mật HTTPS và đáp ứng các yêu cầu của đề bài.

## 2. Hướng phát triển mở rộng

- **Kết nối trực tiếp cơ sở dữ liệu MariaDB:** Bổ sung gói `node-red-node-mysql` vào container `nodered` để chuyển dữ liệu sinh viên từ mảng tĩnh sang lưu trữ bền vững trong cơ sở dữ liệu `mariadb` đã triển khai sẵn, hỗ trợ các thao tác CRUD.
- **Tăng cường bảo mật API:** Bổ sung cơ chế xác thực bằng JWT (JSON Web Token) hoặc API Key trong header yêu cầu để kiểm soát quyền truy cập vào các Endpoint chỉnh sửa dữ liệu.
- **Tham số hóa API:** Bổ sung tham số truy vấn (ví dụ lọc theo `money`) để giao diện lọc và tìm kiếm dữ liệu động.

<br>

<p align="center"><em>— Hết —</em></p>
