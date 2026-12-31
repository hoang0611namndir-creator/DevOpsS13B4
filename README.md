# Bài 4: Liên minh Docker Compose (Prometheus + App)

| File | Nội dung |
|---|---|
| [docker-compose.yml](docker-compose.yml) | 2 service: `ecommerce-api` và `prometheus` |
| [prometheus.yml](prometheus.yml) | Cào dữ liệu từ `ecommerce-api:8080` |
| [ecommerce-api/](ecommerce-api) | App Spring Boot đã bật Actuator ở Bài 2, kèm Dockerfile |

## 1. Hai service nói chuyện với nhau thế nào?

Compose tự tạo một mạng mặc định và đưa cả 2 service vào đó. Trong mạng này, tên service chính là tên miền, nên Prometheus gọi thẳng `ecommerce-api:8080`:

```yaml
scrape_configs:
  - job_name: 'ecommerce-api'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['ecommerce-api:8080']
```

Các cổng:

- **8080** (app): không có `ports`, nên không truy cập được từ bên ngoài.
- **9090** (Prometheus): mở tại `127.0.0.1` để Dev xem. Prometheus không có mật khẩu mặc định, và ở đây còn bật API reload, nên không mở ra Internet. Nếu chạy trên VPS, Dev xem qua SSH tunnel: `ssh -L 9090:localhost:9090 user@IP_VPS`.

## 2. Nạp `prometheus.yml` từ Host vào container

Trong Docker Compose (bind mount):

```yaml
volumes:
  - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
```

Lệnh tương đương nếu dùng `docker run`:

```bash
docker run -d -p 127.0.0.1:9090:9090 -v "$(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml:ro" prom/prometheus:v3.5.0
```

## 3. Bẫy: sửa file trên Host, Prometheus có tự nhận không?

**Không tự nhận, nhưng cũng không cần Restart.** Bind mount giúp container thấy nội dung mới, nhưng Prometheus đã đọc cấu hình vào bộ nhớ lúc khởi động và không theo dõi file. Cần gọi lệnh nạp lại:

```bash
curl -X POST http://localhost:9090/-/reload
```

(Trên Windows PowerShell, dùng `curl.exe` thay cho `curl`.)

Lưu ý:

- **Phải có cờ `--web.enable-lifecycle`**, nếu không API này bị từ chối.
- Phải dùng `POST`, không phải `GET`.
- Nếu file mới sai cú pháp, reload báo lỗi và Prometheus tiếp tục chạy với cấu hình cũ. Nên kiểm tra trước: `docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml`
- Cách khác không cần bật API: `docker compose kill -s SIGHUP prometheus`

**Reload xong mà vẫn là cấu hình cũ?** Trên Linux, một số trình soạn thảo (như `vim`) và `sed -i` lưu bằng cách tạo file mới thay thế file cũ. Bind mount một file đơn lẻ vẫn trỏ vào file cũ, nên container không thấy thay đổi. Khi đó tạo lại container: `docker compose up -d --force-recreate prometheus`

So với Restart, reload không làm gián đoạn việc thu thập dữ liệu.

## 4. Chạy và kiểm tra

```bash
docker compose up -d --build
docker compose ps
```

1. Mở http://localhost:9090/targets: job `ecommerce-api` phải có `State: UP`.
2. Gọi `curl http://localhost:8080/actuator/prometheus` từ Host: phải **không** kết nối được (nếu máy không có ứng dụng khác ở cổng 8080), vì cổng này không mở ra ngoài.
3. Sửa `scrape_interval` trong `prometheus.yml`, gọi `/-/reload`, rồi xem giá trị mới tại http://localhost:9090/config.
