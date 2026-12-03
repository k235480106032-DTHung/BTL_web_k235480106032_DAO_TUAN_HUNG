# BÀI TẬP LỚN: PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB

- **Họ và tên:** Đào Tuấn Hưng
- **Lớp:** K59KMT.K01
- **Mã số sinh viên:** K235480106032
- **Trường:** Đại học Kỹ thuật Công Nghiệp Thái Nguyên - TNUT 

---

## Cấu trúc bài tập

```text
BTL_web_k235480106032_DAO_TUAN_HUNG/
├── docker-compose.yml                         # Tệp điều phối 05 container dịch vụ
├── .gitignore                                 # Loại trừ dữ liệu nhị phân tạm của CSDL
├── README.md                                  # Báo cáo tóm tắt & hướng dẫn triển khai
├── BaoCao_BTL_K235480106032_DaoTuanHung.pdf   # Báo cáo toàn văn định dạng PDF
├── nginx/
│   └── conf.d/
│       └── default.conf                       # Cấu hình Virtual Host & Reverse Proxy /api/
├── nodered/
│   └── flows.json                             # Mã nguồn luồng RESTful API trên Node-RED
├── site1/
│   └── index.html                             # Giao diện Website 1 tích hợp Fetch API
├── site2/
│   └── index.html                             # Giao diện Website 2 (Virtual Host độc lập)
└── images/                                    # Thư mục lưu trữ toàn bộ ảnh chụp minh chứng

```

---

## Sơ đồ kiến trúc tổng thể hệ thống

<img width="765" height="662" alt="image" src="https://github.com/user-attachments/assets/96503c1d-2032-450d-b814-2a1a7ae2532f" />

---

## BÀI TẬP 1: HẠ TẦNG MÁY CHỦ VÀ MULTI-DOMAIN HOSTING

### 1.1. Khởi tạo môi trường Ubuntu Linux và cài đặt Docker

* Tạo máy ảo trên **Oracle VM VirtualBox** (RAM 4 GB, 2 CPU, ổ cứng 30 GB) và cài đặt hệ điều hành **Ubuntu 22.04.5 LTS Desktop**.
* Sau khi đăng nhập vào màn hình Desktop của Ubuntu 22.04.5, để cập nhật hệ điều hành và kiểm tra phiên bản Ubuntu ngay sau khi cài xong máy ảo, dùng hai lệnh này vào để vừa cập nhật hệ thống sạch sẽ

```
sudo apt update && sudo apt upgrade -y
lsb_release -a
```

<img width="1920" height="1080" alt="8  thông tin hệ điều hành" src="https://github.com/user-attachments/assets/6f8c6d20-3b7b-4e02-a019-51fd622e0c81" />

* Cài đặt **Docker Engine** cùng **Docker Compose Plugin** từ kho lưu trữ chính thức của Docker và phân quyền nhóm `docker` cho người dùng hiện tại.

<img width="1920" height="1080" alt="5  Bước 5 Kiểm tra phiên bản Docker và Docker Compose" src="https://github.com/user-attachments/assets/30b7ddfe-3078-470e-b5bf-6637bc76d724" />

### 1.2. Xây dựng giao diện 02 Website định danh sinh viên

* Thiết kế hai trang web độc lập `site1/index.html` và `site2/index.html`, hiển thị đầy đủ thông tin cá nhân sinh viên (**Đào Tuấn Hưng — MSV: K235480106032 — Lớp: K59KMT.K01**) và tên học phần.

Website 1 (site1/index.html):

<img width="1920" height="1080" alt="1  Tạo mã nguồn Website 1" src="https://github.com/user-attachments/assets/f8375037-7473-4cd8-adc2-05e3f9c67257" />

Website 2 (site2/index.html):

<img width="1920" height="1080" alt="1  Tạo mã nguồn Website 2" src="https://github.com/user-attachments/assets/7d95b5b9-2ad1-41fd-b6ae-26d0075fc1f8" />

### 1.3. Cấu hình Nginx Virtual Host và Cloudflare Tunnel

* Khai báo hai khối `server` riêng biệt trong `nginx/conf.d/default.conf` tương ứng với hai tên miền phụ `site1.hungtuan.id.vn` và `site2.hungtuan.id.vn`.
* Thiết lập đường hầm bảo mật trên **Cloudflare Zero Trust**, định tuyến lưu lượng từ hai tên miền phụ về dịch vụ `http://nginx:80`.

<img width="1920" height="1080" alt="4  routes đã được tạo" src="https://github.com/user-attachments/assets/d8142ec2-6c18-4662-a6c2-5ef82550afd4" />


### 1.4. Khởi chạy 05 dịch vụ với Docker Compose và kiểm thử thực tế

* Điều phối đồng thời 05 container (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`) bằng lệnh:
```bash
docker compose up -d
docker compose ps

```

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/04bf8160-1f68-47df-aec7-ea918e8f25e9" />

* Kiểm thử truy cập thành công cả hai tên miền `site1.hungtuan.id.vn:8088` và `site2.hungtuan.id.vn:8088` trên trình duyệt.

Website 1:

<img width="1920" height="1080" alt="1  trang web 1" src="https://github.com/user-attachments/assets/5e1671e3-c0b4-430d-9a7d-dfce47f9dee7" />

Website 2:

<img width="1920" height="1080" alt="2  trang web 2" src="https://github.com/user-attachments/assets/3ca891e1-8f09-4a8a-8c50-ac527c8440fc" />


### 1.5. Tổng kết và bài học kinh nghiệm (Bài tập 1)

* **Sự cố & Khắc phục:** Xử lý thành công lỗi phân giải DNS nội bộ trên Ubuntu (`127.0.0.53`) bằng cách cấu hình DNS tĩnh (`8.8.8.8`, `1.1.1.1`); khắc phục ngắt kết nối TCP khi tải image dung lượng lớn bằng cách giới hạn `max-concurrent-downloads: 1` và hạ `mtu: 1400`; cấu hình Port Forwarding kết hợp ánh xạ tên miền nội bộ để kiểm thử thông suốt trên trình duyệt máy chủ Windows.
* **Bài học rút ra:** Nắm vững mô hình đóng gói Microservices với Docker Compose, cơ chế giao tiếp nội bộ qua Docker Network mà không cần mở cổng trực tiếp ra ngoài và nguyên lý định tuyến Virtual Host theo `server_name` của Nginx.

---

## BÀI TẬP 2: XÂY DỰNG VÀ TÍCH HỢP API

### 2.1. Xây dựng RESTful API trên Node-RED

* Thiết kế luồng xử lý gồm 03 node (`http in` -> `function` -> `http response`) tại endpoint `GET /api/sinhvien`.

<img width="1920" height="1080" alt="4  Thiết kế luồng xử lý (Flow) gồm 03 Node" src="https://github.com/user-attachments/assets/0e657b92-e640-4f1c-86b9-7e9fb2842413" />

* Viết mã JavaScript trong node `function` thực hiện tính điểm tổng kết, phân loại học lực và trả về bản tin JSON chuẩn UTF-8 (`ok`, `msg`, `hocPhan`, `thoiGian`, `tongSo`, `dssv`).

```
// Danh sách dữ liệu đầu vào mô phỏng kết quả học phần Lập trình Web
const rawData = [
    { msv: "K235480106032", name: "Đào Tuấn Hưng", lop: "K59KMT.01", diemQT: 9.0, diemThi: 8.5 },
    { msv: "K235480106015", name: "Nguyễn Văn An", lop: "K59KMT.01", diemQT: 8.0, diemThi: 7.5 },
    { msv: "K235480106048", name: "Trần Thị Bình", lop: "K59KMT.01", diemQT: 9.5, diemThi: 9.0 }
];

// Thuật toán tính điểm tổng kết (40% QT + 60% Thi) và xếp loại học lực
const dssv = rawData.map(sv => {
    const diemTK = Number((sv.diemQT * 0.4 + sv.diemThi * 0.6).toFixed(2));
    let xepLoai = "Trung bình";
    if (diemTK >= 8.5) xepLoai = "Giỏi";
    else if (diemTK >= 7.0) xepLoai = "Khá";

    return {
        msv: sv.msv,
        name: sv.name,
        lop: sv.lop,
        diemTK: diemTK,
        xepLoai: xepLoai
    };
});

// Đóng gói JSON phản hồi theo chuẩn RESTful API
msg.headers = {
    "Content-Type": "application/json; charset=utf-8"
};
msg.payload = {
    ok: 1,
    msg: "Truy vấn dữ liệu API thành công",
    hocPhan: "Lập trình Web - Bài tập lớn Chương 4",
    thoiGian: new Date().toLocaleString("vi-VN"),
    tongSo: dssv.length,
    dssv: dssv
};

return msg;
```

### 2.2. Cấu hình Nginx Reverse Proxy định tuyến `/api/`

* Bổ sung khối `location /api/` với chỉ thị `proxy_pass http://nodered:1880/api/;` vào tệp `nginx/conf.d/default.conf` để hợp nhất luồng giao tiếp Frontend và Backend về cùng một nguồn gốc tên miền, loại bỏ hoàn toàn lỗi bảo mật CORS.

### 2.3. Tích hợp Fetch API vào giao diện Frontend và kiểm thử

* Sử dụng hàm bất đồng bộ `fetch("/api/sinhvien")` kết hợp `async/await` trong `site1/index.html` để tự động truy vấn dữ liệu JSON từ Node-RED và kết xuất thành bảng danh sách sinh viên trực quan.

<img width="1920" height="1080" alt="2  Kết quả trả về mã HTTP 1 1 200 OK cùng chuỗi JSON từ Node-RED" src="https://github.com/user-attachments/assets/baf6ed09-ce3c-4ff7-9051-943bf5774fb2" />

* Kiểm thử trên trình duyệt xác nhận API trả về mã `HTTP/1.1 200 OK` và hiển thị dữ liệu chính xác trên giao diện `site1.hungtuan.id.vn:8088`.

<img width="1920" height="1080" alt="1  web 1" src="https://github.com/user-attachments/assets/9bbe7074-418b-4b44-97ca-a2150bf3770c" />


### 2.4. Tổng kết và bài học kinh nghiệm (Bài tập 2)

* **Sự cố & Khắc phục:** Xử lý xung đột trùng tên miền (`conflicting server name`) bằng cách gộp cấu hình vào tệp duy nhất `default.conf`; khắc phục lỗi `404 Not Found` bằng cách khởi tạo và đồng bộ riêng biệt hai thư mục `/usr/share/nginx/html/site1` và `/usr/share/nginx/html/site2` trong container Nginx.
* **Bài học rút ra:** Hiểu rõ vai trò của Nginx Reverse Proxy trong việc che giấu cổng dịch vụ Backend và giải quyết bài toán CORS ở tầng hạ tầng; thành thạo quy trình phát triển API hướng luồng trên Node-RED và lập trình giao diện bất đồng bộ với JavaScript `fetch()`.
