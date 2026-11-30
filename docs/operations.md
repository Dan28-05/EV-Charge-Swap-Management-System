# Hướng dẫn Vận hành, Cấu hình & Tham chiếu API

Tài liệu này lưu các hướng dẫn vận hành chi tiết (chạy không qua Docker, cấu hình Production, danh sách endpoint, seed dữ liệu và migration) được tách ra khỏi `README.md` để giữ trang chính gọn gàng.

---

## 1. Cấu hình biến môi trường (`.env` & `user-secrets`)

Sao chép `.env.example` sang `.env` (chỉ tạo khi chưa có để tránh ghi đè mật khẩu local):

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

**Lưu ý:** Docker Compose tự đọc `.env`; còn khi chạy trực tiếp bằng `dotnet run` trên máy host, ASP.NET Core đọc từ `user-secrets` hoặc biến môi trường.

Cấu hình `user-secrets` để chạy API trực tiếp trên máy host với PostgreSQL của Docker:

```powershell
$apiProject = '.\backend\EV Charge & Swap Management System\EV Charge & Swap Management System.csproj'
$passwordLine = Get-Content .env | Where-Object { $_ -match '^POSTGRES_PASSWORD=' } | Select-Object -First 1
if (-not $passwordLine) { throw 'Missing POSTGRES_PASSWORD in .env' }
$localPassword = ($passwordLine -split '=', 2)[1]

dotnet user-secrets set 'ConnectionStrings:Default' "Host=localhost;Port=5432;Database=ev_charge_swap;Username=ev_user;Password=$localPassword" --project $apiProject
$jwtSigningKey = [Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(48))
dotnet user-secrets set 'Jwt:SigningKey' $jwtSigningKey --project $apiProject
```

Tùy chọn bootstrap tài khoản Admin đầu tiên (chỉ cần cho lần khởi động đầu sau khi migrate):

```powershell
dotnet user-secrets set 'BootstrapAdmin:Email' 'admin@evcharge.vn' --project $apiProject
dotnet user-secrets set 'BootstrapAdmin:FullName' 'EVGo Administrator' --project $apiProject
dotnet user-secrets set 'BootstrapAdmin:Password' 'ChangeThisPassword123' --project $apiProject
```

---

## 2. Chạy trên máy host (không đóng gói Docker cho API/Frontend)

### Backend (.NET 9)
```powershell
$apiProject = '.\backend\EV Charge & Swap Management System\EV Charge & Swap Management System.csproj'
docker compose up -d postgres redis rabbitmq
dotnet restore '.\backend\EV Charge & Swap Management System.sln'
dotnet ef database update --project $apiProject --startup-project $apiProject
dotnet run --project $apiProject --launch-profile https
```

Nếu máy chưa cài EF Core CLI:
```powershell
dotnet tool install --global dotnet-ef --version 9.0.15
```

### Frontend (Angular 21)
```powershell
docker compose up -d --build elasticsearch api
Set-Location frontend
npm ci
npm start
```

- Khi chạy Angular dev server (`http://localhost:4200`), `frontend/proxy.conf.json` chuyển tiếp `/api/**` và `/hubs/**` sang `http://localhost:8080`.
- Nếu cổng 4200 đã bị container `frontend` chiếm, chạy `npm start -- --port 4300`.
- Cấu hình URL API, tile map và geocoding nằm tại `frontend/src/app/features/station-finder/station-finder.config.ts`.

---

## 3. Dữ liệu demo (Seed)

Nạp 10 trạm trọng điểm mẫu (TP.HCM, Hà Nội, Đà Nẵng, Quy Nhơn):
```powershell
Get-Content -Raw '.\backend\EV Charge & Swap Management System\Data\Seed\dev-locations.sql' | docker exec -i ev-charge-swap-postgres-dev psql -v ON_ERROR_STOP=1 -U ev_user -d ev_charge_swap
```

Nạp 100 địa điểm sạc & đổi pin trải rộng toàn quốc để kiểm thử bản đồ & tìm kiếm bán kính:
```powershell
Get-Content -Raw '.\backend\EV Charge & Swap Management System\Data\Seed\dev-national-charging-locations.sql' | docker exec -i ev-charge-swap-postgres-dev psql -v ON_ERROR_STOP=1 -U ev_user -d ev_charge_swap
```

---

## 4. Vận hành Elasticsearch, Redis & Observability

### Elasticsearch (Tìm kiếm trạm)
- Docker Compose chạy Elasticsearch 1 node trong mạng nội bộ (`LocationSearch__Endpoint=http://elasticsearch:9200`).
- API tự tạo alias `charging-stations`. Khi Admin tạo/sửa/ẩn/hiện trạm, sự kiện Outbox được gửi qua RabbitMQ (`ev.location-search.queue`) để đồng bộ chỉ mục.
- Sau khi nạp seed SQL trực tiếp, gọi `POST /api/locations/admin/search/rebuild` (quyền Admin) hoặc bấm **Đồng bộ chỉ mục tìm kiếm** trong `/admin` để dựng lại index và chuyển alias không gián đoạn.
- Nếu Elasticsearch không sẵn sàng, API tự fallback sang truy vấn PostgreSQL.
- Ngoài môi trường Development, bắt buộc dùng HTTPS và cung cấp `LocationSearch__ApiKey`.

### Prometheus & Grafana
- API xuất OpenTelemetry metrics (ASP.NET Core, HttpClient, Npgsql, .NET Runtime, `EVChargeSwap.LocationSearch`, `EVChargeSwap.RedisCache`) tại `GET /metrics`.
- Prometheus (`monitoring/prometheus.yml`) scrape `api:8080/metrics` mỗi `15s` và lưu dữ liệu 15 ngày.
- Grafana tự động nạp Data Source Prometheus từ `monitoring/grafana/provisioning/datasources/datasource.yml`.
- **Dashboard khuyến nghị**: Import ID `19924` (ASP.NET Core OpenTelemetry của Microsoft) trên Grafana.
- **Bảo mật Production**: không công khai `/metrics`, cổng `9090` (Prometheus) hoặc `15672` (RabbitMQ UI) ra Internet; chỉ cho phép truy cập nội bộ qua VPN/Reverse Proxy.

### Biến môi trường Production bổ sung
- `VerificationDelivery__ResendApiKey`, `VerificationDelivery__EmailFrom`, `VerificationDelivery__TwilioAccountSid`, `VerificationDelivery__TwilioAuthToken`, `VerificationDelivery__TwilioSenderId`: gửi mã xác thực Email/SMS thật.
- `ForwardedHeaders:KnownProxies` & `ForwardedHeaders:KnownNetworks`: danh sách proxy tin cậy cho `X-Forwarded-For` / `X-Forwarded-Proto`.
- `SignalR:UseRedisBackplane=true`: bật Redis backplane khi scale nhiều instance API.
- `OTEL_EXPORTER_OTLP_ENDPOINT`: bật xuất OpenTelemetry traces/metrics qua OTLP (ví dụ Jaeger / Tempo / Aspire Dashboard).
- `MOCK_PAYMENT_WEBHOOK_SECRET` (`>= 32` ký tự): chỉ hoạt động trong môi trường `Development` cho luồng thanh toán giả lập Mock VietQR.

---

## 5. Tham chiếu API chính

### Xác thực & Người dùng
| Endpoint | Quyền | Mô tả |
| --- | --- | --- |
| `POST /api/auth/register` | Public | Đăng ký tài khoản Customer (trả 202, yêu cầu xác minh OTP 6 số) |
| `POST /api/auth/verification/confirm` | Public | Xác minh email hoặc số điện thoại bằng mã 6 số |
| `POST /api/auth/login` | Public | Đăng nhập bằng email/SĐT đã xác minh (khóa 15p sau 5 lần sai) |
| `POST /api/auth/refresh` | Public | Xoay vòng refresh token (có phát hiện reuse token) |
| `POST /api/auth/logout` | Auth | Thu hồi refresh token |
| `POST /api/auth/password/forgot` / `reset` | Public | Quên và đặt lại mật khẩu bằng mã 6 số |
| `GET/PUT /api/users/me` | Auth | Xem / cập nhật hồ sơ cá nhân |
| `POST /api/users/me/change-password` | Auth | Đổi mật khẩu và vô hiệu hóa phiên cũ |
| `POST /api/users/operators` | Admin | Tạo tài khoản nhân viên Operator |

### Trạm sạc & Tìm kiếm
| Endpoint | Quyền | Mô tả |
| --- | --- | --- |
| `GET /api/locations?page=1&pageSize=20` | Public | Danh sách trạm đang hiển thị (Redis cache + tồn kho live) |
| `GET /api/locations/{id}` | Public | Chi tiết trạm |
| `GET /api/locations/nearby` | Public | Tìm trạm theo tọa độ, bán kính, loại dịch vụ và trạng thái còn chỗ |
| `GET /api/locations/search?query=...` | Public | Tìm toàn mạng không dấu/tiền tố (Elasticsearch + fallback Postgres) |
| `GET /api/locations/admin` | Admin | Danh sách toàn bộ trạm (gồm cả bản nháp/đang ẩn) |
| `POST / PUT /api/locations` | Admin | Tạo/cập nhật trạm (hỗ trợ tạo bản nháp `isActive: false`) |
| `PATCH /api/locations/{id}/visibility` | Admin | Ẩn hoặc công bố trạm lên bản đồ |
| `POST /api/locations/admin/search/rebuild` | Admin | Dựng lại chỉ mục Elasticsearch |

### Đặt chỗ, Vận hành & Thanh toán
| Endpoint | Quyền | Mô tả |
| --- | --- | --- |
| `POST /api/reservations` | Customer | Đặt giữ chỗ 15 phút (hỗ trợ header `Idempotency-Key`) |
| `GET /api/reservations/active` | Customer | Xem lượt giữ chỗ đang hiệu lực |
| `POST /api/reservations/{id}/cancel` | Customer | Hủy lượt giữ chỗ còn hạn |
| `POST /api/reservations/check-in` | Operator | Check-in khách tại quầy bằng mã xác thực |
| `GET /api/operator/me/station` | Operator | Tải trạng thái trụ, pin, lịch mở cửa và lượt đặt tại trạm được gán |
| `POST /api/operator/me/charging-reservations/{id}/vehicle-arrived` | Operator | Xác nhận xe vào bãi |
| `POST /api/operator/me/charging-reservations/{id}/start` / `complete` | Operator | Bắt đầu / kết thúc phiên sạc kèm chỉ số công tơ kWh |
| `POST /api/operator/me/charging-reservations/{id}/vehicle-departed` | Operator | Xác nhận xe rời bãi, giải phóng trụ |
| `POST /api/operator/me/battery-swaps/{reservationId}/complete` | Operator | Hoàn tất đổi pin (nhận pin cũ, giao pin mới, chốt hóa đơn) |
| `PATCH /api/operator/me/charging-bays/{id}/equipment-state` | Operator | Cập nhật trạng thái trụ / báo hỏng (tự động xử lý ảnh hưởng lượt đặt) |
| `PATCH /api/operator/me/batteries/{id}/state` | Operator | Cập nhật vòng đời pin (`Ready`/`Charging`/`Inspection`/`Faulted`) |
| `GET / POST /api/operator/me/incidents` | Operator | Tra cứu phương án và xử lý sự cố thiết bị |
| `GET / POST /api/operator/me/tariffs` | Operator | Xem và cấu hình đơn giá dịch vụ có hiệu lực |
| `GET /api/invoices` | Auth | Lịch sử hóa đơn (theo phạm vi Customer / Operator / Admin) |
| `POST /api/operator/me/invoices/{id}/cash` / `defer` | Operator | Thu tiền mặt tại quầy hoặc gia hạn trả sau 7 ngày |
| `POST /api/invoices/{id}/pay` | Auth | Tạo phiên thanh toán QR (Mock VietQR trong Development) |
| `POST /api/payments/mock/webhook` | Signed | Webhook thanh toán ký `X-EVGo-Signature` (HMAC-SHA256) |

### Quản trị Admin (`/api/admin`)
| Endpoint | Quyền | Mô tả |
| --- | --- | --- |
| `GET /api/admin/locations/{id}/resources` | Admin | Chi tiết hạ tầng trụ/pin/lịch/nhân sự & Go-Live Readiness Checklist |
| `POST /api/admin/locations/{id}/charging-bays/batch` | Admin | Cấp phát hàng loạt trụ sạc theo tiền tố & dải số |
| `POST /api/admin/locations/{id}/batteries/batch` | Admin | Nhập kho hàng loạt pin xe máy theo serial |
| `PUT /api/admin/locations/{id}/service-hours/preset` | Admin | Áp nhanh mẫu giờ hoạt động 7 ngày (24/7, mở rộng, tiêu chuẩn) |
| `GET /api/admin/operators` | Admin | Danh sách nhân viên Operator kèm trạng thái phân công hiện tại |
| `GET /api/admin/reports/summary` | Admin | Báo cáo doanh thu, kWh, đổi pin, tỷ lệ khai thác trụ và sự cố toàn mạng |

### Health & Monitoring
| Endpoint | Mô tả |
| --- | --- |
| `GET /health/live` | Liveness probe của process API |
| `GET /health/ready` | Readiness probe (kiểm tra kết nối PostgreSQL) |
| `GET /metrics` | Prometheus metrics endpoint |
| `GET /swagger` | Swagger UI (chỉ bật trong `Development`) |

---

## 6. Kiểm thử & Migration

### Tạo và kiểm tra EF Core Migration
```powershell
$apiProject = '.\backend\EV Charge & Swap Management System\EV Charge & Swap Management System.csproj'
dotnet ef migrations add TenMigration --project $apiProject --startup-project $apiProject --output-dir Data/Migrations
dotnet ef migrations script --idempotent --project $apiProject --startup-project $apiProject
```

### Kiểm thử nâng cao (PostgreSQL, Elasticsearch & Playwright E2E)
- **PostgreSQL Integration Tests**: đặt biến môi trường `EV_RESERVATIONS_TEST_DATABASE` trỏ tới database PostgreSQL riêng cho test, sau đó chạy `dotnet test`.
- **Elasticsearch Integration Tests**: đặt `EV_LOCATION_SEARCH_TEST_ENDPOINT` trỏ tới instance test.
- **Playwright E2E (`frontend/`)**:
  ```powershell
  npm run test:e2e
  # Kèm kiểm thử với API thật đang chạy ở cổng 8080:
  $env:LIVE_API = '1'; npm run test:e2e; Remove-Item Env:LIVE_API
  ```
