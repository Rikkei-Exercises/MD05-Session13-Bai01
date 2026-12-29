# Giải thích lỗi Prometheus: `State: DOWN` / `Error: connection refused`

## 1. Mô tả sự cố
- Ứng dụng **E-commerce Backend** (Spring Boot) chạy trực tiếp trên máy chủ thật (**Host**) tại cổng `8080`.
- **Prometheus** chạy trong **Docker Container** và mở giao diện tại `localhost:9090/targets`.
- Trong mục **Targets**, job `backend` báo trạng thái:
  - `State: DOWN`
  - `Error: connection refused`

Cấu hình cũ (`prometheus.yml`):
```yaml
scrape_configs:
  - job_name: 'backend'
    static_configs:
      - targets: ['localhost:8080']
```

---

## 2. Nguyên nhân gốc rễ: `localhost` trong Docker trỏ đi đâu?

Mỗi Docker container có một **network namespace riêng biệt** (một giao diện mạng loopback `lo` độc lập). Do đó:
- Trên máy Host: `localhost:8080` (`127.0.0.1:8080`) trỏ đến ứng dụng Backend.
- Bên trong container Prometheus: `localhost:8080` (`127.0.0.1:8080`) trỏ vào **chính bên trong container Prometheus**, hoàn toàn **không** trỏ ra máy Host.

Vì container Prometheus không có tiến trình nào lắng nghe ở cổng `8080`, kernel trả về lỗi `connection refused`.

```mermaid
flowchart LR
  subgraph Host["Máy chủ thật (Host)"]
    BE["E-commerce Backend<br/>localhost:8080<br/>(/actuator/prometheus)"]
    subgraph Container["Docker Container (Prometheus)"]
      P["Prometheus<br/>:9090"]
      LO["localhost:8080 bên trong container<br/>(Không có service nào!)"]
    end
  end

  P -- "Cấu hình cũ: localhost:8080 (Lỗi connection refused)" --> LO
  P -- "Cấu hình đúng: host.docker.internal:8080/actuator/prometheus" --> BE
```

---

## 3. Bẫy thứ hai: `metrics_path` mặc định vs Spring Boot

Sau khi sửa địa chỉ mạng để Prometheus kết nối được tới máy Host, vẫn có một bẫy phổ biến:
- **Mặc định**, Prometheus luôn gửi request scrape tới đường dẫn `/metrics`.
- Với **Spring Boot** (dùng **Spring Boot Actuator** + **Micrometer Registry Prometheus**), đường dẫn xuất metrics lại là **`/actuator/prometheus`**.
- **Hệ quả nếu quên `metrics_path`:** Prometheus sẽ gọi `http://host.docker.internal:8080/metrics` và nhận lỗi `404 Not Found` (Target vẫn `DOWN`).
- **Cách xử lý:** Bắt buộc thêm chỉ thị `metrics_path: '/actuator/prometheus'` vào job `backend`.

---

## 4. So sánh cấu hình trước và sau

| Hạng mục | Cấu hình cũ (Lỗi) | Cấu hình đã sửa ([prometheus.yml](./prometheus.yml)) |
|---|---|---|
| `targets` | `['localhost:8080']` | `['host.docker.internal:8080']` |
| `metrics_path` | Không khai báo (mặc định `/metrics`) | `'/actuator/prometheus'` |
| `scrape_interval` | Mặc định (`1m`) | `15s` (cập nhật nhanh hơn trong môi trường dev/monitoring) |

Nội dung cấu hình chuẩn:
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'backend'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']
```

---

## 5. Các phương án địa chỉ thay thế & lưu ý theo hệ điều hành

### Docker Desktop (Windows / macOS)
- `host.docker.internal` hoạt động sẵn, không cần cấu hình thêm.

### Docker trên Linux / VPS
- `host.docker.internal` có thể chưa được phân giải mặc định. Có 2 cách xử lý:
  1. Thêm host-gateway khi chạy container:
     - Với `docker run`:
       ```bash
       docker run -d --name prometheus -p 9090:9090 \
         --add-host=host.docker.internal:host-gateway \
         -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
         prom/prometheus
       ```
     - Với `docker-compose.yml`:
       ```yaml
       extra_hosts:
         - "host.docker.internal:host-gateway"
       ```
  2. Hoặc thay trực tiếp `targets` bằng:
     - IP Docker bridge gateway mặc định trên Linux (thường là `172.17.0.1:8080`).
     - IP nội bộ / IP thật của VPS (ví dụ `192.168.1.10:8080`).

### Lưu ý phía Firewall & Spring Boot
- **Firewall:** Đảm bảo tường lửa trên máy Host/VPS cho phép kết nối từ mạng Docker đến cổng `8080`.
- **Spring Boot:** Backend cần có đủ 2 dependency:
  - `spring-boot-starter-actuator`
  - `micrometer-registry-prometheus`
  Và mở endpoint trong `application.properties` (hoặc `application.yml`):
  ```properties
  management.endpoints.web.exposure.include=health,info,prometheus
  ```

---

## 6. Cách kiểm tra nhanh sau khi sửa
1. Kiểm tra Backend có trả metrics không trên máy Host:
   `http://localhost:8080/actuator/prometheus` (phải trả về dữ liệu text dạng Prometheus metrics).
2. Restart hoặc reload Prometheus sau khi cập nhật `prometheus.yml`.
3. Mở lại `http://localhost:9090/targets`: job `backend` chuyển sang **`State: UP`** và Endpoint hiển thị `http://host.docker.internal:8080/actuator/prometheus`.
