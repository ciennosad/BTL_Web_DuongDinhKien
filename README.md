# Bài Tập Về Nhà - Môn Lập Trình Web

## Thông tin sinh viên

- **Họ tên:** Dương Đình Kiền
- **MSSV:** K235480106109
- **Email:** kienduon757@gmail.com

## Môn học

- Docker Compose
- Nginx
- Node-RED
- API

---

## Bài tập 1

### 1. Yêu cầu bài tập

1. Giả lập Linux OS: Hyper-V, VirtualBox, VMware, WSL.
2. Cài đặt Docker Compose trên hệ điều hành đó.
3. Triển khai các dịch vụ bằng Docker Compose:
   - Nginx
   - Node-RED
   - MariaDB
   - phpMyAdmin
   - Cloudflared (yêu cầu domain thật).
4. Cấu hình Nginx để chạy 2 website với 2 domain khác nhau.

### 2. Nội dung đã thực hiện

- Giả lập Linux OS bằng WSL2 (Ubuntu).
- Cài đặt Docker và triển khai 5 dịch vụ: `nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`.
- **Domain:** Sử dụng domain thật `web-tiet-kiem.id.vn` (đăng ký tại Mắt Bão).
- **Cloudflare Tunnel:** Đã tạo Tunnel bằng Token và cấu hình Public Hostname trỏ về dịch vụ trong Docker.
- **Cấu hình Nginx:** Chạy 2 website:
  - **Site 1:** https://site1.web-tiet-kiem.id.vn/ (có tích hợp gọi API).
  - **Site 2:** https://site2.web-tiet-kiem.id.vn/ (website đơn giản).

---

## Bài tập 2

### 1. Yêu cầu bài tập

1. Sử dụng Node-RED: dùng node `HTTP In` và `HTTP Response` để tạo API đơn giản.
2. Cấu hình Nginx để website sử dụng JavaScript gọi được API trên Node-RED, tự xây dựng thuật toán xử lý API.
3. Viết mã JavaScript vào trang HTML để gọi API và hiển thị dữ liệu.

### 2. Nội dung đã thực hiện

- Tạo API đơn giản trên Node-RED trả về JSON danh sách sinh viên với đường dẫn `/api/tacke`.
- Cấu hình Nginx Reverse Proxy để website có thể gọi API từ Node-RED.
- Viết mã JavaScript (Fetch API) trong file HTML để gọi và hiển thị dữ liệu.

### 3. Ví dụ dữ liệu API trả về

```json
{
  "ok": 1,
  "msg": "thành công",
  "dssv": [
    {
      "name": "Cốp",
      "money": 123
    },
    {
      "name": "David",
      "money": 456
    }
  ]
}
```

### 4. Kết quả API thực tế

```json
{
  "ok": 1,
  "msg": "thành công",
  "dssv": [
    {
      "name": "Cốp",
      "money": 123
    },
    {
      "name": "David",
      "money": 456
    },
    {
      "name": "kienday",
      "money": 999
    },
    {
      "name": "Lan",
      "money": 750
    },
    {
      "name": "Dương Đình Kiền",
      "money": 673
    },
    {
      "name": "Kiền Nè",
      "money": 990
    }
  ]
}
```

### Link demo thực tế

- **Website Site 1:** https://site1.web-tiet-kiem.id.vn/
- **Website Site 2:** https://site2.web-tiet-kiem.id.vn/

### Mở Ubuntu chạy lệnh

```bash
cd ~/BTL_Web_DuongDinhKien
sudo docker compose ps
```

### Kiểm tra API trực tiếp

http://localhost:1880/api/tacke

### Kết quả API thực tế

```json
{
  "ok": 1,
  "msg": "thành công",
  "dssv": [
    {
      "name": "Cốp",
      "money": 123
    },
    {
      "name": "David",
      "money": 456
    },
    {
      "name": "kienday",
      "money": 999
    },
    {
      "name": "Lan",
      "money": 750
    },
    {
      "name": "Dương Đình Kiền",
      "money": 673
    },
    {
      "name": "Kiền Nè",
      "money": 990
    }
  ]
}
```

## CẤU TRÚC THƯ MỤC

```text
BTL_Web_DuongDinhKien/
├── docker-compose.yml – File cấu hình Docker.
├── nginx/
│   └── conf.d/
│       ├── site1.conf – Cấu hình Nginx cho Site 1.
│       └── site2.conf – Cấu hình Nginx cho Site 2.
├── nodered/ – Thư mục lưu dữ liệu và cấu hình Node-RED.
├── web/
│   ├── site1/
│   │   └── index.html – Website gọi API.
│   └── site2/
│       └── index.html – Website đơn giản.
└── images/ – Thư mục chứa ảnh minh chứng.
    ├── nodered_flow.png – Ảnh Flow Node-RED.
    ├── api_test.png – Ảnh kiểm tra API trực tiếp.
    └── web_call_api.png – Ảnh website gọi API thành công.
```

## Tổng kết và bài học kinh nghiệm

Qua bài tập, em đã thực hành giả lập Linux OS bằng **WSL2 (Ubuntu)**, cài đặt **Docker** và triển khai các dịch vụ bằng **Docker Compose**.

Em đã biết cách cấu hình **Nginx** để chạy hai website với hai domain khác nhau, sử dụng **Cloudflare Tunnel** để đưa website ra Internet.

Bên cạnh đó, em đã xây dựng API bằng **Node-RED**, kết hợp các node **HTTP In**, **Function** và **HTTP Response** để trả về dữ liệu **JSON**. Em cũng đã sử dụng **Nginx Reverse Proxy** và **JavaScript Fetch API** để kết nối website với API và hiển thị dữ liệu.

Qua quá trình thực hiện, em rút ra kinh nghiệm về cấu hình Docker, quản lý container, cấu hình domain và xử lý lỗi kết nối API.

**Deadline:** 9h00 ngày 4/12/2026 nộp quyển tại phòng 410TN.
