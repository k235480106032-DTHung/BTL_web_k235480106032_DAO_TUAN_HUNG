Dưới đây là nội dung tệp `README.md` chuẩn chỉnh, đầy đủ thông tin sinh viên, kiến trúc hệ thống, hướng dẫn cài đặt nhanh và danh sách các minh chứng để bạn sao chép trực tiếp vào tệp `README.md` trên GitHub (chỉ cần thay lại đường dẫn tên tệp ảnh thực tế của bạn vào các thẻ `![...](images/...)`):

```markdown
# BÀI TẬP LỚN: PHÁT TRIỂN ỨNG DỤNG TRÊN NỀN WEB

[![Ubuntu](https://img.shields.io/badge/OS-Ubuntu%2022.04.5%20LTS-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Docker](https://img.shields.io/badge/Container-Docker%20Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Nginx](https://img.shields.io/badge/Web%20Server-Nginx%20Reverse%20Proxy-009639?logo=nginx&logoColor=white)](https://nginx.org/)
[![Node-RED](https://img.shields.io/badge/API-Node--RED-8F0000?logo=nodered&logoColor=white)](https://nodered.org/)
[![Cloudflare](https://img.shields.io/badge/Tunnel-Cloudflare%20Zero%20Trust-F38020?logo=cloudflare&logoColor=white)](https://www.cloudflare.com/)

## 1. Thông tin sinh viên thực hiện

* **Họ và tên:** Đào Tuấn Hưng
* **Mã sinh viên:** K235480106032
* **Lớp:** K59KMT.K01
* **Khóa:** 2023 – 2028
* **Học phần:** Phát triển ứng dụng trên nền web
* **Giảng viên hướng dẫn:** ThS. Đỗ Duy Cốp
* **Đơn vị đào tạo:** Khoa Điện tử – Trường Đại học Kỹ thuật Công nghiệp (TNUT)

---

## 2. Tổng quan kiến trúc hệ thống

Hệ thống được triển khai trên máy ảo **Ubuntu 22.04.5 LTS** (Oracle VM VirtualBox) theo kiến trúc Microservices với **05 container** hoạt động đồng bộ thông qua mạng nội bộ Docker Compose:

1. **`hung_k235480106032_nginx` (Nginx):** Đóng vai trò Web Server (Virtual Host) phân luồng 02 website độc lập (`site1.hungtuan.id.vn` và `site2.hungtuan.id.vn`), đồng thời làm Reverse Proxy định tuyến lưu lượng `/api/` sang Node-RED để loại bỏ hoàn toàn lỗi bảo mật CORS và Mixed Content.
2. **`hung_k235480106032_nodered` (Node-RED):** Nền tảng lập trình dòng chảy xây dựng dịch vụ RESTful API (`GET /api/sinhvien`), xử lý thuật toán tính điểm, xếp loại học lực và trả về bản tin JSON chuẩn UTF-8.
3. **`hung_k235480106032_mariadb` (MariaDB):** Hệ quản trị cơ sở dữ liệu quan hệ lưu trữ dữ liệu hệ thống.
4. **`hung_k235480106032_phpmyadmin` (phpMyAdmin):** Giao diện quản trị cơ sở dữ liệu trực quan trên nền Web.
5. **`hung_k235480106032_cloudflared` (Cloudflare Tunnel):** Thiết lập đường hầm mã hóa kết nối trực tiếp hệ thống cục bộ ra Internet thông qua tên miền thật `*.hungtuan.id.vn`.

---

## 3. Cấu trúc thư mục kho lưu trữ

```text
BTL_web_k235480106032_DAO_TUAN_HUNG/
├── docker-compose.yml                         # Tệp điều phối 05 container dịch vụ
├── .gitignore                                 # Loại trừ dữ liệu nhị phân tạm của CSDL
├── README.md                                  # Tài liệu giới thiệu & hướng dẫn triển khai
├── BaoCao_BTL_K235480106032_DaoTuanHung.pdf   # Báo cáo toàn văn bài tập lớn (PDF)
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

## 4. Hướng dẫn cài đặt và khởi chạy nhanh

### Yêu cầu môi trường

* Hệ điều hành Linux (Ubuntu 22.04 LTS trở lên).
* Đã cài đặt **Docker Engine** và **Docker Compose Plugin**.

### Các bước triển khai

1. **Sao chép kho lưu trữ về máy chủ:**
```bash
git clone [https://github.com/k235480106032-DTHung/BTL_web_k235480106032_DAO_TUAN_HUNG.git](https://github.com/k235480106032-DTHung/BTL_web_k235480106032_DAO_TUAN_HUNG.git)
cd BTL_web_k235480106032_DAO_TUAN_HUNG

```


2. **Khởi chạy đồng thời 05 container dịch vụ:**
```bash
docker compose up -d

```


3. **Kiểm tra trạng thái hoạt động của các container:**
```bash
docker compose ps

```


4. **Khởi tạo thư mục giao diện và nạp cấu hình Nginx:**
```bash
docker exec hung_k235480106032_nginx mkdir -p /usr/share/nginx/html/site1 /usr/share/nginx/html/site2
docker cp ./site1/index.html hung_k235480106032_nginx:/usr/share/nginx/html/site1/index.html
docker cp ./site2/index.html hung_k235480106032_nginx:/usr/share/nginx/html/site2/index.html
docker exec hung_k235480106032_nginx nginx -s reload

```


5. **Nạp luồng xử lý API vào Node-RED:**
* Mở trình duyệt truy cập giao diện quản trị Node-RED (`http://<IP-May-Chu>:1880`), chọn **Menu ($\equiv$) $\rightarrow$ Import**, chọn tệp `nodered/flows.json` và nhấn **Deploy**.



---

## 5. Danh sách địa chỉ kiểm thử dịch vụ

| Thành phần dịch vụ | Địa chỉ truy cập / Endpoint | Mô tả chức năng |
| --- | --- | --- |
| **Website 1 (Frontend + API)** | `http://site1.hungtuan.id.vn:8088` | Giao diện chính hiển thị thông tin sinh viên và bảng dữ liệu gọi tự động từ Node-RED API |
| **Website 2 (Virtual Host 2)** | `http://site2.hungtuan.id.vn:8088` | Cổng thông tin dịch vụ thứ hai vận hành độc lập trên cùng một thực thể Nginx |
| **RESTful API Endpoint** | `http://site1.hungtuan.id.vn:8088/api/sinhvien` | API phương thức `GET` định tuyến qua Nginx Reverse Proxy trả về dữ liệu JSON danh sách sinh viên |
| **Quản trị CSDL phpMyAdmin** | `http://<IP-May-Chu>:8080` | Giao diện quản lý cơ sở dữ liệu MariaDB (`web_db`) |

---

## 6. Hình ảnh minh chứng triển khai thực tế

### 6.1. Hạ tầng Docker Compose & Cloudflare Tunnel (Bài tập 1)

### 6.2. Luồng xử lý RESTful API trên Node-RED & Giao diện tích hợp (Bài tập 2)

---

## 7. Tài liệu báo cáo đính kèm

* Toàn văn báo cáo chi tiết quá trình thiết kế, cấu hình, xử lý sự cố và bài học kinh nghiệm được lưu trữ tại tệp: **[BaoCao_BTL_K235480106032_DaoTuanHung.pdf](https://www.google.com/search?q=./BaoCao_BTL_K235480106032_DaoTuanHung.pdf)**.

```

---

### Cách đưa nhanh lên GitHub từ máy Windows của bạn:
1. Mở thư mục `E:\personal git\BTL_web_k235480106032_DAO_TUAN_HUNG`, tạo tệp `README.md`, dán toàn bộ nội dung trên vào và sửa lại đúng tên các file ảnh trong thư mục `images/` ở Mục 6.
2. Đặt tệp báo cáo PDF `BaoCao_BTL_K235480106032_DaoTuanHung.pdf` cùng thư mục `images/` vào chung thư mục dự án này.
3. Chạy 3 lệnh cập nhật cuối cùng trong cửa sổ Command Prompt tại thư mục đó:
   ```cmd
   git add .
   git commit -m "Hoan thien README.md, bo sung thu muc images va bao cao PDF"
   git push origin main

```