<style>
body { font-family: "Segoe UI", "Times New Roman", serif; font-size: 12pt; line-height: 1.6; color: #1f2933; }
h1 { color: #1a365d; text-align: center; border-bottom: 3px solid #2b6cb0; padding-bottom: 8px; }
h2 { color: #1a365d; border-bottom: 2px solid #bee3f8; padding-bottom: 4px; margin-top: 28px; }
h3 { color: #2b6cb0; margin-top: 22px; }
h2, h3 { page-break-after: avoid; }
table { border-collapse: collapse; width: 100%; margin: 12px 0; }
th { background: #2b6cb0; color: #fff; padding: 8px 10px; text-align: left; }
td { border: 1px solid #cbd5e0; padding: 7px 10px; }
tr:nth-child(even) td { background: #f7fafc; }
pre { background: #f6f8fa; border: 1px solid #d0d7de; border-left: 4px solid #2b6cb0; border-radius: 4px; padding: 10px 12px; font-size: 9.5pt; line-height: 1.4; white-space: pre-wrap; word-wrap: break-word; }
code { font-family: Consolas, "DejaVu Sans Mono", monospace; }
img { max-width: 100%; border: 1px solid #cbd5e0; border-radius: 4px; page-break-inside: avoid; }
p[align="center"] { page-break-inside: avoid; }
em { color: #4a5568; }
blockquote { border-left: 4px solid #ed8936; background: #fffaf0; margin: 12px 0; padding: 6px 14px; }
</style>

<br><br>

<p align="center"><strong>TRƯỜNG ĐẠI HỌC KỸ THUẬT CÔNG NGHIỆP – ĐẠI HỌC THÁI NGUYÊN</strong></p>

<br><br>

<h1 style="font-size: 34pt; border: none; letter-spacing: 3px;">BÀI TẬP LỚN</h1>

<h2 style="text-align:center; border: none; font-size: 18pt;">Học phần: Phát triển ứng dụng trên nền web</h2>

<p align="center"><strong style="font-size: 15pt;">XÂY DỰNG HẠ TẦNG MÁY CHỦ ĐA TÊN MIỀN<br>VÀ TÍCH HỢP DỊCH VỤ API BẰNG DOCKER, NGINX, NODE-RED, CLOUDFLARE TUNNEL</strong></p>

<br><br>

<p align="left" style="font-size: 13pt; line-height: 2;">
<strong>Sinh viên thực hiện:</strong> Dương Đình Kiền<br>
<strong>Mã sinh viên:</strong> K235480106109<br>
<strong>Lớp:</strong> K59KTP.K01<br>
<strong>Học phần:</strong> Phát triển ứng dụng trên nền web<br>
<strong>Tên dự án:</strong> BTL_Web_DuongDinhKien<br>
<strong>Website 1 (có gọi API):</strong> https://site1.web-tiet-kiem.id.vn/<br>
<strong>Website 2:</strong> https://site2.web-tiet-kiem.id.vn/<br>
<strong>API Endpoint:</strong> https://site1.web-tiet-kiem.id.vn/api/tacke<br>
<strong>Mã nguồn GitHub:</strong> https://github.com/TEN-TAI-KHOAN/BTL_Web_DuongDinhKien
</p>

<br>

<p align="center"><em>Thái Nguyên, tháng 12 năm 2026</em></p>

<div style="page-break-after: always;"></div>

## MỤC LỤC

- [Phần 0. Tổng quan dự án](#tong-quan)
- [Chương I. Mục 1. Xây dựng hạ tầng máy chủ và triển khai đa tên miền](#bai-tap-1)
  - [Bước 1. Thiết lập môi trường Linux bằng WSL2](#b1-buoc-1)
  - [Bước 2. Cài đặt Docker và Docker Compose](#b1-buoc-2)
  - [Bước 3. Viết docker-compose.yml triển khai 5 dịch vụ](#b1-buoc-3)
  - [Bước 4. Cấu hình Cloudflare Tunnel với tên miền thật](#b1-buoc-4)
  - [Bước 5. Cấu hình Nginx chạy 2 website](#b1-buoc-5)
  - [Bước 6. Bổ sung thông tin sinh viên lên 2 website](#b1-buoc-6)
  - [Bước 7. Kết quả vận hành trên tên miền thật](#b1-buoc-7)
  - [Tổng kết và bài học kinh nghiệm (Chương I, Mục 1)](#tong-ket-1)
- [Bài tập 2. Xây dựng và tích hợp dịch vụ API](#bai-tap-2)
  - [Bước 1. Xây dựng API bằng Node-RED](#b2-buoc-1)
  - [Bước 2. Định tuyến API qua Nginx Reverse Proxy](#b2-buoc-2)
  - [Bước 3. Tích hợp Frontend bằng Fetch API](#b2-buoc-3)
  - [Bước 4. Kết quả vận hành](#b2-buoc-4)
  - [Tổng kết và bài học kinh nghiệm (Bài 2)](#tong-ket-2)
- [Phụ lục. Cấu trúc thư mục và hướng dẫn chạy lại](#phu-luc)

<div style="page-break-after: always;"></div>

<a id="tong-quan"></a>

## PHẦN 0. TỔNG QUAN DỰ ÁN

### 0.1. Mục tiêu

Dự án xây dựng một hệ thống web hoàn chỉnh chạy trên môi trường Linux ảo hóa (WSL2), toàn bộ dịch vụ được đóng gói bằng Docker Compose và được công khai ra Internet qua **Cloudflare Tunnel** với tên miền thật `web-tiet-kiem.id.vn`.

### 0.2. Công nghệ sử dụng

Hệ thống sử dụng các công nghệ sau. Về hệ điều hành, dự án chạy trên Ubuntu 26.04 LTS trong WSL2, đóng vai trò môi trường Linux ảo hóa. Về container, Docker 29.8.1 cùng Docker Compose v5.5.1 được dùng để đóng gói và điều phối các dịch vụ. Nginx đảm nhiệm vai trò web server, cấu hình Virtual Host cho 2 website và làm Reverse Proxy cho API. Phần backend API được xây dựng bằng Node-RED với các node `http in`, `function` và `http response` để tạo RESTful API. Về cơ sở dữ liệu, dự án dùng MariaDB làm dịch vụ CSDL và phpMyAdmin làm công cụ quản trị. Để đưa dịch vụ ra Internet mà không cần mở cổng trên router, dự án sử dụng Cloudflare Tunnel (cloudflared). Cuối cùng, phần frontend được viết bằng HTML, CSS và JavaScript, trong đó JavaScript dùng Fetch API để gọi API.

### 0.3. Sơ đồ kiến trúc

```text
 Người dùng (Internet)
        | HTTPS
        v
 Cloudflare: site1.web-tiet-kiem.id.vn
             site2.web-tiet-kiem.id.vn
        | Cloudflare Tunnel
        v
 [cloudflared] --> http://nginx:80
                     |
                     |-- Host site1.. --> html/site1
                     |     '-- /api/* --> nodered:1880/api/
                     '-- Host site2.. --> html/site2

 Mạng Docker: nginx, nodered, mariadb, phpmyadmin, cloudflared
```

### 0.4. Thông tin định danh

Sinh viên thực hiện dự án là Dương Đình Kiền, mã sinh viên K235480106109, lớp K59KTP.K01, học phần Phát triển ứng dụng trên nền web. Tên dự án, đồng thời là tên thư mục gốc, là `BTL_Web_DuongDinhKien`. Tên miền sử dụng là `web-tiet-kiem.id.vn`, được đăng ký tại Mắt Bão và quản lý DNS trên Cloudflare.

> **Ghi chú:** Tất cả ảnh minh chứng được chụp toàn màn hình, thể hiện rõ thanh địa chỉ, thanh tác vụ và ngày giờ hệ thống (03/12/2026), không chỉnh sửa hay cắt ghép.

<div style="page-break-after: always;"></div>

<a id="bai-tap-1"></a>

# CHƯƠNG I

## MỤC 1. XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)

<a id="b1-buoc-1"></a>

### Bước 1. Thiết lập môi trường Linux bằng WSL2

Sử dụng **WSL2** làm nền tảng ảo hóa Linux. Kiểm tra các bản phân phối đã cài bằng lệnh:

```powershell
wsl -l -v
```

Kết quả cho thấy hệ thống có bản phân phối **Ubuntu** chạy trên **WSL phiên bản 2**.

<p align="center"><img src="images/b1-01-wsl-danh-sach.jpg" alt="Hình 1" width="92%"><br><em>Hình 1. Danh sách bản phân phối WSL (Ubuntu, VERSION 2)</em></p>

Vào Ubuntu và kiểm tra phiên bản hệ điều hành, nhân Linux:

```bash
wsl -d Ubuntu
cat /etc/os-release
uname -r
```

Hệ điều hành là **Ubuntu 26.04.1 LTS**, nhân `6.18.33.2-microsoft-standard-WSL2`.

<p align="center"><img src="images/b1-02-ubuntu-os-release.jpg" alt="Hình 2" width="92%"><br><em>Hình 2. Thông tin Ubuntu 26.04.1 LTS và nhân WSL2</em></p>

<div style="page-break-after: always;"></div>

<a id="b1-buoc-2"></a>

### Bước 2. Cài đặt Docker và Docker Compose

Cài đặt Docker Engine trên Ubuntu và kiểm tra thông tin hệ thống:

```bash
docker info
```

Kết quả: Docker Engine **29.8.1**, đã tích hợp plugin **Docker Compose v5.5.1** và Buildx, hệ thống đang chạy 5 container.

<p align="center"><img src="images/b1-03-docker-info.jpg" alt="Hình 3" width="92%"><br><em>Hình 3. Kết quả lệnh docker info</em></p>

Kiểm tra phiên bản và trạng thái các container:

```bash
docker --version
docker compose version
docker ps
docker compose ls
```

Cả 5 dịch vụ `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared` đều ở trạng thái **Up**.

<p align="center"><img src="images/b1-04-docker-compose-ps.jpg" alt="Hình 4" width="92%"><br><em>Hình 4. Phiên bản Docker, Compose và 5 container đang chạy</em></p>

<div style="page-break-after: always;"></div>

<a id="b1-buoc-3"></a>

### Bước 3. Viết `docker-compose.yml` triển khai 5 dịch vụ

Tạo thư mục dự án và tệp `docker-compose.yml` khai báo đồng thời 5 dịch vụ. Chạy toàn bộ hệ thống bằng:

```bash
docker compose up -d
docker compose config --services
```

Nội dung tệp `docker-compose.yml`:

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

**Giải thích các thành phần chính:**

Dịch vụ `nginx` lắng nghe trên các cổng 80 và 443, đồng thời gắn thư mục `nginx/conf.d` (chứa cấu hình) cùng `web/site1` và `web/site2` (mã nguồn của 2 website). Dịch vụ `nodered` dùng cổng 1880 và gắn `./nodered:/data` để lưu flow API, nhờ đó không mất dữ liệu khi khởi động lại. Dịch vụ `mariadb` dùng cổng 3306 và volume `mariadb_data` để lưu dữ liệu bền vững. Dịch vụ `phpmyadmin` dùng cổng 8080 và kết nối tới `mariadb` thông qua biến `PMA_HOST`. Dịch vụ `cloudflared` không mở cổng nào, chỉ chạy lệnh `tunnel run` với token lấy từ biến môi trường `TUNNEL_TOKEN`.

> **Bảo mật:** Token của Cloudflare Tunnel **không ghi trực tiếp** vào `docker-compose.yml` mà được đọc từ tệp `.env` (đã khai báo trong `.gitignore`), tránh lộ token khi đưa mã nguồn công khai lên GitHub.

<p align="center"><img src="images/b1-05-cau-truc-thu-muc.jpg" alt="Hình 5" width="92%"><br><em>Hình 5. Cấu trúc dự án: thư mục nginx/conf.d và web/site1, web/site2 (5 dịch vụ trong Compose)</em></p>

<div style="page-break-after: always;"></div>

<a id="b1-buoc-4"></a>

### Bước 4. Cấu hình Cloudflare Tunnel với tên miền thật

Sử dụng tên miền thật **`web-tiet-kiem.id.vn`** (đăng ký tại Mắt Bão, trỏ DNS về Cloudflare). Trên Cloudflare Zero Trust, tạo Tunnel tên **`bai-tap-kien`**, lấy token cấp cho dịch vụ `cloudflared`, sau đó tạo 2 *Published application (Public Hostname)*, cùng trỏ về dịch vụ Nginx trong mạng Docker (`http://nginx:80`):

Route thứ nhất gán tên miền phụ `site1.web-tiet-kiem.id.vn` tới Service URL `http://nginx:80`. Route thứ hai gán tên miền phụ `site2.web-tiet-kiem.id.vn` cũng tới Service URL `http://nginx:80`.

<p align="center"><img src="images/b1-10-cloudflare-route-site1.jpg" alt="Hình 6" width="92%"><br><em>Hình 6. Cấu hình hostname site1.web-tiet-kiem.id.vn → http://nginx:80</em></p>

<p align="center"><img src="images/b1-11-cloudflare-route-site2.jpg" alt="Hình 7" width="92%"><br><em>Hình 7. Cấu hình hostname site2.web-tiet-kiem.id.vn → http://nginx:80</em></p>

Danh sách route của Tunnel sau khi cấu hình xong:

<p align="center"><img src="images/b1-12-cloudflare-danh-sach-route.jpg" alt="Hình 8" width="92%"><br><em>Hình 8. Tunnel bai-tap-kien có 2 Published application</em></p>

> Vì cả hai tên miền cùng trỏ về một cổng `nginx:80`, việc phân biệt website nào do **Nginx** đảm nhiệm dựa vào tên miền (Host header) của yêu cầu, xem Bước 5.

<div style="page-break-after: always;"></div>

<a id="b1-buoc-5"></a>

### Bước 5. Cấu hình Nginx chạy 2 website (Virtual Host)

Mỗi website có một tệp cấu hình riêng trong `nginx/conf.d/`. Nginx chọn khối `server` phù hợp dựa trên `server_name`.

**Giai đoạn thử nghiệm ban đầu:** cấu hình dùng tên giả lập `site1.local`, `site2.local`.

<p align="center"><img src="images/b1-06-nginx-conf-ban-dau.jpg" alt="Hình 9" width="92%"><br><em>Hình 9. Cấu hình Nginx ban đầu với server_name site1.local và site2.local</em></p>

**Giai đoạn đưa lên tên miền thật:** đổi `server_name` sang tên miền thật, kiểm tra cú pháp và nạp lại cấu hình không cần khởi động lại container:

```bash
grep -nE 'server_name|root|proxy_pass' nginx/conf.d/site1.conf nginx/conf.d/site2.conf
docker compose exec nginx nginx -t
docker compose exec nginx nginx -s reload
curl -sS -H "Host: site2.web-tiet-kiem.id.vn" http://127.0.0.1/ | head -n 15
```

Kết quả: `syntax is ok`, `test is successful`, tiến trình reload chạy thành công và yêu cầu có Host `site2.web-tiet-kiem.id.vn` trả về đúng trang của Site 2.

<p align="center"><img src="images/b1-09-nginx-doi-server-name-reload.jpg" alt="Hình 10" width="92%"><br><em>Hình 10. Đổi server_name sang tên miền thật, nginx -t, reload và kiểm tra bằng curl</em></p>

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

<div style="page-break-after: always;"></div>

<a id="b1-buoc-6"></a>

### Bước 6. Bổ sung thông tin sinh viên lên 2 website

Trước khi bổ sung, hai website đã chạy được qua tên miền thật nhưng **chưa hiển thị thông tin cá nhân** theo quy định của bài tập lớn.

<p align="center"><img src="images/b1-07-site1-truoc-khi-them-thong-tin.jpg" alt="Hình 11" width="92%"><br><em>Hình 11. Site 1 trước khi bổ sung thông tin sinh viên (site1.web-tiet-kiem.id.vn)</em></p>

<p align="center"><img src="images/b1-08-site2-truoc-khi-them-thong-tin.jpg" alt="Hình 12" width="92%"><br><em>Hình 12. Site 2 trước khi bổ sung thông tin sinh viên (còn hiển thị Domain: site2.local)</em></p>

Kiểm tra bằng dòng lệnh để xác nhận hai trang chưa có Họ tên, Mã sinh viên, Lớp, Học phần:

<p align="center"><img src="images/b1-14-kiem-tra-site2-thieu-thong-tin.jpg" alt="Hình 13" width="92%"><br><em>Hình 13. Dùng grep/cat kiểm tra nội dung Site 2 (chưa có thông tin sinh viên)</em></p>

Trước khi sửa, sao lưu 2 tệp `index.html` thành `index.html.bak`:

```bash
cd ~/Mon_Lap_Trinh_Web
cp web/site1/index.html web/site1/index.html.bak
cp web/site2/index.html web/site2/index.html.bak
```

<p align="center"><img src="images/b1-15-kiem-tra-site1-va-sao-luu.jpg" alt="Hình 14" width="92%"><br><em>Hình 14. Kiểm tra nội dung Site 1 và sao lưu index.html trước khi chỉnh sửa</em></p>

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

<p align="center"><img src="images/b1-16-them-thong-tin-site1.jpg" alt="Hình 15" width="92%"><br><em>Hình 15. Chỉnh sửa web/site1/index.html: thêm khối THÔNG TIN SINH VIÊN</em></p>

<p align="center"><img src="images/b1-17-kiem-tra-lai-site1.jpg" alt="Hình 16" width="92%"><br><em>Hình 16. Kiểm tra lại nội dung Site 1 sau khi chỉnh sửa</em></p>

Thực hiện tương tự với Site 2, đồng thời sửa dòng `Domain: site2.local` thành tên miền thật `site2.web-tiet-kiem.id.vn`:

<p align="center"><img src="images/b1-18-them-thong-tin-site2.jpg" alt="Hình 17" width="92%"><br><em>Hình 17. Chỉnh sửa web/site2/index.html: thêm thông tin sinh viên</em></p>

Dùng `curl` kiểm tra cả hai website qua **tên miền thật** đều đã chứa đủ thông tin:

```bash
for url in https://site1.web-tiet-kiem.id.vn/ https://site2.web-tiet-kiem.id.vn/; do
  echo "===== $url ====="
  curl -sS "$url" | grep -E "Dương Đình Kiền|K235480106109|K59KTP.K01|Phát triển ứng dụng trên nền web"
done
```

<p align="center"><img src="images/b1-19-curl-kiem-tra-ca-hai-site.jpg" alt="Hình 18" width="92%"><br><em>Hình 18. curl kiểm tra thông tin sinh viên trên cả 2 website qua tên miền thật</em></p>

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

<div style="page-break-after: always;"></div>

<a id="b1-buoc-7"></a>

### Bước 7. Kết quả vận hành trên tên miền thật

Kiểm tra phản hồi HTTP của hai website qua Internet:

```bash
curl -sS -L -o /tmp/site1.html -w "Site 1: HTTP %{http_code}\n" https://site1.web-tiet-kiem.id.vn/
curl -sS -L -o /tmp/site2.html -w "Site 2: HTTP %{http_code}\n" https://site2.web-tiet-kiem.id.vn/
```

Cả hai trả về **HTTP 200**.

<p align="center"><img src="images/b1-13-curl-http200-hai-site.jpg" alt="Hình 19" width="92%"><br><em>Hình 19. Hai website phản hồi HTTP 200 qua tên miền thật (kèm kiểm tra API và mã fetch)</em></p>

Kết quả hiển thị trên trình duyệt (chụp toàn màn hình, thấy rõ URL, thanh tác vụ và ngày giờ):

**Website 1 – `https://site1.web-tiet-kiem.id.vn/`**

<p align="center"><img src="images/b1-20-ket-qua-site1.jpg" alt="Hình 20" width="92%"><br><em>Hình 20. Website 1 hoàn chỉnh: có thông tin sinh viên và danh sách tải từ API</em></p>

**Website 2 – `https://site2.web-tiet-kiem.id.vn/`**

<p align="center"><img src="images/b1-21-ket-qua-site2.jpg" alt="Hình 21" width="92%"><br><em>Hình 21. Website 2 hoàn chỉnh: có thông tin sinh viên, hiển thị tên miền thật</em></p>

<div style="page-break-after: always;"></div>

<a id="tong-ket-1"></a>

### Tổng kết và bài học kinh nghiệm (Chương I, Mục 1)

**1. Kết quả đạt được**

- Dựng thành công môi trường Linux (Ubuntu 26.04 trên WSL2), cài đặt Docker và Docker Compose.
- Triển khai đồng thời 5 dịch vụ `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared` bằng một tệp `docker-compose.yml`.
- Vận hành độc lập 2 website trên 2 tên miền phụ thật (`site1.…`, `site2.…`) và công khai ra Internet qua Cloudflare Tunnel, có chứng chỉ HTTPS.

**2. Các lỗi kỹ thuật gặp phải và cách khắc phục**

Trong quá trình thực hiện Chương I, Mục 1, em gặp và xử lý 5 vấn đề kỹ thuật như sau.

Vấn đề thứ nhất: khi truy cập qua tên miền thật, Nginx không chọn đúng khối `server`. Nguyên nhân là cấu hình ban đầu dùng `server_name site1.local` và `site2.local`, trong khi yêu cầu đến từ Cloudflare mang Host là tên miền thật nên không khớp. Em khắc phục bằng cách đổi `server_name` sang `site1.web-tiet-kiem.id.vn` và `site2.web-tiet-kiem.id.vn`, chạy `nginx -t` rồi `nginx -s reload`, sau đó kiểm tra bằng `curl -H "Host: ..."`.

Vấn đề thứ hai: Site 2 vẫn hiển thị dòng `Domain: site2.local`. Nguyên nhân là em quên cập nhật nội dung HTML sau khi đổi tên miền. Em đã sửa thành `site2.web-tiet-kiem.id.vn` trong tệp `web/site2/index.html`.

Vấn đề thứ ba: hai website chưa có Họ tên, Mã sinh viên, Lớp và Học phần, do bản đầu chưa đáp ứng yêu cầu định danh sản phẩm. Em đã sao lưu tệp thành `.bak`, thêm khối `THÔNG TIN SINH VIÊN` rồi kiểm tra lại bằng `curl` kết hợp `grep`.

Vấn đề thứ tư: Docker cảnh báo `the attribute 'version' is obsolete`, vì Compose phiên bản mới không còn dùng khóa `version`. Em xóa dòng `version` khỏi `docker-compose.yml`.

Vấn đề thứ năm: có nguy cơ lộ token Cloudflare Tunnel khi đưa mã nguồn công khai lên GitHub, do token được ghi thẳng trong `docker-compose.yml`. Em chuyển sang dùng biến môi trường `${TUNNEL_TOKEN}` đọc từ tệp `.env` và thêm `.env` vào `.gitignore`.

**3. Kiến thức rút ra**

- Hiểu cơ chế **Virtual Host** của Nginx: một cổng 80 phục vụ nhiều website nhờ `server_name` so khớp với Host header.
- Hiểu vai trò của **Cloudflare Tunnel**: kết nối chủ động từ máy chủ ra Cloudflare nên không cần mở cổng hay có IP tĩnh; `cloudflared` gọi Nginx bằng tên dịch vụ `nginx` nhờ mạng nội bộ của Docker Compose.
- Biết dùng `nginx -t` trước khi `reload` để tránh làm sập dịch vụ do sai cú pháp, và `curl -H "Host: ..."` để kiểm tra Virtual Host ngay trong máy.
- Luôn **sao lưu** tệp trước khi chỉnh sửa và **không đưa bí mật** (token, mật khẩu) lên kho mã nguồn công khai.

<div style="page-break-after: always;"></div>

<a id="bai-tap-2"></a>

# BÀI TẬP 2

## XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API (KẾ THỪA HẠ TẦNG CHƯƠNG I, MỤC 1)

<a id="b2-buoc-1"></a>

### Bước 1. Xây dựng API bằng Node-RED

Truy cập giao diện Node-RED tại `http://localhost:1880`, tạo flow gồm **3 node** nối tiếp nhau:

Node đầu tiên là `http in`, cấu hình Method `GET` và URL `/api/tacke`. Node thứ hai là `function` (đặt tên **Tao JSON**), có nhiệm vụ tạo đối tượng JSON phản hồi. Node thứ ba là `http response`, có nhiệm vụ trả kết quả về cho client.

<p align="center"><img src="images/b2-01-flow-node-red.jpg" alt="Hình 22" width="92%"><br><em>Hình 22. Sơ đồ flow Node-RED: [get] /api/tacke → Tao JSON → http response</em></p>

Mã trong node **Tao JSON** (tab *On Message*):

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

<p align="center"><img src="images/b2-02-function-node.jpg" alt="Hình 23" width="92%"><br><em>Hình 23. Cấu hình node function Tao JSON</em></p>

Dữ liệu phản hồi có định dạng đúng theo yêu cầu đề bài: `ok` (mã trạng thái), `msg` (thông báo), `dssv` (danh sách sinh viên gồm `name` và `money`). Node-RED tự đặt `Content-Type: application/json` khi `msg.payload` là một đối tượng.

<div style="page-break-after: always;"></div>

<a id="b2-buoc-2"></a>

### Bước 2. Định tuyến API qua Nginx Reverse Proxy

Trong `nginx/conf.d/site1.conf`, thêm khối `location /api/` chuyển tiếp yêu cầu tới dịch vụ Node-RED trong mạng Docker:

```nginx
location /api/ {
    proxy_pass http://nodered:1880/api/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

**Vì sao cấu hình này tránh được lỗi CORS và Mixed Content?**

Thứ nhất, về **CORS**: trang web và API cùng một nguồn gốc là `https://site1.web-tiet-kiem.id.vn`. JavaScript gọi đường dẫn tương đối `/api/tacke` nên trình duyệt không coi đây là yêu cầu khác nguồn.

Thứ hai, về **Mixed Content**: trang không gọi thẳng `http://localhost:1880` từ môi trường HTTPS. Mọi yêu cầu đều đi qua HTTPS của Cloudflare, sau đó Nginx chuyển nội bộ tới Node-RED bằng HTTP trong mạng Docker.

Thứ ba, về **bảo mật cổng**: trình duyệt chỉ cần biết tên miền, không cần biết cổng 1880 của Node-RED.

Sau khi cấu hình, kiểm tra cú pháp và nạp lại Nginx (xem Hình 10). Gọi trực tiếp API qua tên miền thật bằng trình duyệt:

<p align="center"><img src="images/b2-03-api-tren-trinh-duyet.jpg" alt="Hình 24" width="92%"><br><em>Hình 24. Gọi API qua trình duyệt: https://site1.web-tiet-kiem.id.vn/api/tacke</em></p>

Hoặc kiểm tra nhanh bằng `curl`:

```bash
curl -sS https://site1.web-tiet-kiem.id.vn/api/tacke
```

<p align="center"><img src="images/b2-04-api-ket-qua-json.jpg" alt="Hình 25" width="92%"><br><em>Hình 25. Kết quả JSON của API (chụp lại từ tab trình duyệt, thấy rõ URL và giờ hệ thống)</em></p>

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

<div style="page-break-after: always;"></div>

<a id="b2-buoc-3"></a>

### Bước 3. Tích hợp Frontend bằng Fetch API

Trong `web/site1/index.html`, viết hàm `loadStudents()` gắn vào nút **“Tải danh sách sinh viên”**. Hàm gọi API bằng `fetch`, kiểm tra mã phản hồi, đọc JSON và dựng giao diện:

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

**Luồng xử lý của hàm `loadStudents()`:**

1. Hiển thị trạng thái *“Đang tải dữ liệu...”*.
2. `fetch('/api/tacke')` gửi yêu cầu GET qua Nginx tới Node-RED.
3. Nếu mã HTTP không hợp lệ thì ném lỗi; ngược lại đọc JSON bằng `response.json()`.
4. Nếu `data.ok === 1`: duyệt mảng `dssv` bằng `forEach`, tạo mỗi sinh viên một thẻ, định dạng tiền bằng `toLocaleString()`, hiển thị tổng số sinh viên.
5. Nếu `ok` khác 1 hoặc xảy ra lỗi mạng: hiển thị thông báo lỗi bằng khối `.error` thay vì để trang trắng.

<p align="center"><img src="images/b2-05-code-fetch-js.jpg" alt="Hình 26" width="92%"><br><em>Hình 26. Mã JavaScript fetch('/api/tacke') trong web/site1/index.html (VS Code)</em></p>

<div style="page-break-after: always;"></div>

<a id="b2-buoc-4"></a>

### Bước 4. Kết quả vận hành

Mở `https://site1.web-tiet-kiem.id.vn/`, nhấn nút **“Tải danh sách sinh viên”**. Dữ liệu JSON từ Node-RED được hiển thị trực quan dạng danh sách thẻ, gồm tên, số tiền (VND) và tổng số sinh viên.

<p align="center"><img src="images/b1-20-ket-qua-site1.jpg" alt="Hình 27" width="92%"><br><em>Hình 27. Giao diện Website 1 sau khi gọi API thành công: 6 sinh viên, thông báo “thành công”</em></p>

Kiểm tra mã nguồn gọi API và phản hồi API trên dòng lệnh (xem lại Hình 19): `grep` xác nhận các dòng `fetch('/api/tacke')` và `data.dssv`, `curl` trả về đúng JSON.

<div style="page-break-after: always;"></div>

<a id="tong-ket-2"></a>

### Tổng kết và bài học kinh nghiệm (Bài tập 2)

**1. Kết quả đạt được**

- Xây dựng thành công RESTful API `GET /api/tacke` bằng Node-RED với 3 node `http in`, `function`, `http response`, trả về JSON đúng định dạng yêu cầu.
- Cấu hình Nginx Reverse Proxy (`location` + `proxy_pass`) để Website 1 gọi API cùng nguồn gốc qua HTTPS.
- Viết mã JavaScript (Fetch API) nhúng trong HTML, nhận JSON và hiển thị trực quan lên giao diện.

**2. Các vấn đề kỹ thuật cần xử lý và cách khắc phục**

Trong quá trình thực hiện Bài tập 2, em gặp và xử lý 4 vấn đề kỹ thuật như sau.

Vấn đề thứ nhất: đường dẫn API phải khớp ở cả 3 lớp, gồm URL của node `http in` (`/api/tacke`), `location /api/` cùng `proxy_pass` của Nginx, và đường dẫn trong `fetch`. Em thống nhất tiền tố `/api/`, đặt `proxy_pass http://nodered:1880/api/;` và kiểm tra bằng `curl` trước khi viết giao diện.

Vấn đề thứ hai: trang HTTPS gọi API HTTP sẽ bị trình duyệt chặn (Mixed Content), hoặc gặp lỗi CORS nếu gọi sang cổng 1880. Em dùng đường dẫn tương đối `/api/tacke` để mọi yêu cầu đi qua cùng tên miền, và Nginx chuyển tiếp nội bộ.

Vấn đề thứ ba: Nginx không truy cập được Node-RED nếu dùng `localhost`, vì trong Docker mỗi container có mạng riêng. Em dùng **tên dịch vụ** `nodered` thay cho `localhost`.

Vấn đề thứ tư: trang bị trắng khi API lỗi hoặc container chưa chạy. Em bổ sung kiểm tra `response.ok`, khối `.catch()` và thông báo lỗi trên giao diện.

**3. Kiến thức rút ra**

- Nắm được quy trình xây dựng API không cần lập trình backend truyền thống bằng Node-RED (`http in` → `function` → `http response`).
- Hiểu vai trò của **Reverse Proxy** trong việc gom frontend và backend về cùng một tên miền, giải quyết CORS và Mixed Content.
- Biết dùng Fetch API với `then/catch`, xử lý trạng thái đang tải, thành công và lỗi.
- Có thói quen kiểm thử từng lớp (API bằng `curl`, Nginx bằng `nginx -t`, giao diện bằng trình duyệt) để khoanh vùng lỗi nhanh.

<div style="page-break-after: always;"></div>

<a id="phu-luc"></a>

## PHỤ LỤC. CẤU TRÚC THƯ MỤC VÀ HƯỚNG DẪN CHẠY LẠI

### Cấu trúc thư mục dự án

```text
BTL_Web_DuongDinhKien/
├── README.md                  # Báo cáo (tệp này)
├── docker-compose.yml         # Khai báo 5 dịch vụ
├── .env.example               # Mẫu biến môi trường (TUNNEL_TOKEN)
├── .gitignore
├── nginx/
│   └── conf.d/
│       ├── site1.conf         # Virtual Host Site 1 + Reverse Proxy /api/
│       └── site2.conf         # Virtual Host Site 2
├── nodered/
│   └── flows.json             # Flow API /api/tacke
├── web/
│   ├── site1/index.html       # Website 1 (gọi API bằng fetch)
│   └── site2/index.html       # Website 2
└── images/                    # Ảnh minh chứng (b1-xx: Chương I, Mục 1, b2-xx: Bài 2)
```

### Hướng dẫn chạy lại

```bash
git clone https://github.com/TEN-TAI-KHOAN/BTL_Web_DuongDinhKien.git
cd BTL_Web_DuongDinhKien
cp .env.example .env        # rồi dán token Cloudflare Tunnel vào .env
docker compose up -d
docker compose ps
```

Sau khi chạy, các dịch vụ có thể truy cập như sau: Website 1 tại https://site1.web-tiet-kiem.id.vn/, Website 2 tại https://site2.web-tiet-kiem.id.vn/, API tại https://site1.web-tiet-kiem.id.vn/api/tacke, giao diện Node-RED (nội bộ) tại http://localhost:1880 và phpMyAdmin (nội bộ) tại http://localhost:8080.

<br>

<p align="center"><em>— Hết —</em></p>
