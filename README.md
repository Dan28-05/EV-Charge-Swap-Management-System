# ⚡ EV Charge & Swap Management System (EVGo)

Nền tảng full-stack quản lý mạng lưới **trạm sạc ô tô điện** và **đổi pin xe máy điện**, hỗ trợ tìm trạm trên bản đồ theo GPS, đặt giữ chỗ 15 phút chống tranh chấp đồng thời, số hóa quy trình vận hành tại quầy, tính cước/thanh toán và quản trị tập trung toàn hệ thống.

![.NET 9](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet)
![Angular 21](https://img.shields.io/badge/Angular-21-DD0031?logo=angular)
![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![Redis 7](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)
![RabbitMQ 3](https://img.shields.io/badge/RabbitMQ-3-FF6600?logo=rabbitmq&logoColor=white)
![Elasticsearch 9](https://img.shields.io/badge/Elasticsearch-9-005571?logo=elasticsearch&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Grafana-E6522C?logo=prometheus&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

---

## 1. Tính năng chính theo vai trò

| Vai trò | Luồng nghiệp vụ đã triển khai |
| --- | --- |
| **Customer** (`/`, `/invoices`, `/notifications`, `/profile`) | Định vị GPS & tìm trạm trên bản đồ Leaflet/OpenStreetMap theo bán kính, lọc dịch vụ & tình trạng còn chỗ, tìm kiếm toàn mạng không dấu, đặt giữ chỗ 15 phút (có kiểm tra khoảng cách), theo dõi số trụ/pin còn trống thời gian thực, xem hóa đơn & thanh toán QR/tiền mặt. |
| **Operator** (`/operator/dashboard`) | Check-in mã giữ chỗ tại quầy; điều phối vòng đời phiên sạc (xác nhận xe vào bãi → nhập công tơ kWh đầu/cuối có cảnh báo bất thường → kết thúc → xác nhận xe rời bãi); xử lý đổi pin theo serial; báo hỏng & xử lý sự cố thiết bị; thiết lập giờ mở cửa, đơn giá và thu tiền mặt / cho trả sau 7 ngày. |
| **Admin** (`/admin`) | Dashboard báo cáo doanh thu, kWh, lượt đổi pin, tỷ lệ khai thác trụ và sự cố theo trạm/kỳ báo cáo; quy trình **Draft-First 4 bước** khởi tạo & Go-Live trạm mới (chọn tọa độ trên bản đồ → cấp lô trụ/pin → cài lịch & phân công nhân sự → kiểm tra điều kiện Go-Live); quản lý/điều chuyển Operator và tra cứu hóa đơn toàn mạng. |

---

## 2. Điểm nhấn kỹ thuật (Engineering Highlights)

- **Chống đặt trùng chỗ tuyệt đối ở tầng Database**: Sử dụng PostgreSQL transaction kết hợp khóa cấp dòng (`SELECT ... FOR UPDATE`), `pg_advisory_xact_lock` theo `Idempotency-Key` và 3 Partial Unique Index đảm bảo mỗi khách và mỗi trụ/pin chỉ có tối đa một lượt giữ hiệu lực ([ReservationService.cs](backend/EV%20Charge%20%26%20Swap%20Management%20System/Features/Reservations/Services/ReservationService.cs)).
- **Thanh toán & Webhook an toàn (Idempotent)**: Xác thực chữ ký `HMAC-SHA256` với `CryptographicOperations.FixedTimeEquals` (chống timing attack), khóa tuần tự theo sự kiện bằng `pg_advisory_xact_lock`, kiểm tra `PayloadHash` và chống xung đột giữa thu tiền mặt tại quầy với webhook QR ([PaymentsController.cs](backend/EV%20Charge%20%26%20Swap%20Management%20System/Features/Reservations/PaymentsController.cs)).
- **Transactional Outbox / Inbox Pattern + Realtime**: Mọi chuyển trạng thái và sự kiện thanh toán được ghi vào `outbox_messages` trong cùng transaction DB, đẩy bất đồng bộ bởi worker dùng `FOR UPDATE SKIP LOCKED` qua **RabbitMQ** tới các consumer (billing, thông báo, tìm kiếm, realtime) và đồng bộ xuống UI bằng **SignalR** ([OutboxPublisherHostedService.cs](backend/EV%20Charge%20%26%20Swap%20Management%20System/Common/Messaging/OutboxPublisherHostedService.cs)).
- **Redis Versioned Cache + Lua Script**: Cache metadata trạm bằng phiên bản hóa (`evcs:locations:version`) kết hợp Lua script kiểm tra version nguyên tử chống TOCTOU cache poisoning, luôn đọc tồn kho trụ/pin live từ PostgreSQL và tự fallback êm khi Redis gián đoạn ([RedisLocationCache.cs](backend/EV%20Charge%20%26%20Swap%20Management%20System/Features/Locations/Caching/RedisLocationCache.cs)).
- **Tìm kiếm Elasticsearch + Fallback PostgreSQL**: Hỗ trợ tìm tên/địa chỉ tiếng Việt không dấu & khớp tiền tố qua alias `charging-stations` đồng bộ qua RabbitMQ; tự động chuyển về PostgreSQL khi Elasticsearch không khả dụng ([LocationSearchService.cs](backend/EV%20Charge%20%26%20Swap%20Management%20System/Features/Locations/Search/LocationSearchService.cs)).
- **Observability & Bảo mật**: Structured logging bằng **Serilog** (kèm `TraceId`, ẩn thông tin nhạy cảm), xuất metrics/traces **OpenTelemetry** (ASP.NET Core, HttpClient, Npgsql, .NET Runtime, custom meters cho Redis/Search) sang **Prometheus + Grafana**, xác thực JWT kèm Refresh Token Rotation & Reuse Detection, Rate Limiting trên nhóm API nhạy cảm ([Program.cs](backend/EV%20Charge%20%26%20Swap%20Management%20System/Program.cs)).

---

## 3. Kiến trúc hệ thống

```mermaid
flowchart LR
  UI["Angular 21 SPA (Leaflet + SignalR)"] --> API["ASP.NET Core .NET 9 API (Modular Monolith)"]
  API --> PG[("PostgreSQL 17 (Source of Truth + Outbox)")]
  API --> RD[("Redis 7 (Cache + SignalR Backplane)")]
  API --> ES[("Elasticsearch 9 (Station Search)")]
  API --> MQ["RabbitMQ 3 (Domain Events)"]
  MQ --> API
  PR["Prometheus (Scrape /metrics)"] --> API
  GF["Grafana (Dashboards)"] --> PR
```

---

## 4. Cấu trúc dự án

```text
EV Charge & Swap Management System/
├── backend/
│   ├── EV Charge & Swap Management System/   # ASP.NET Core .NET 9 Web API
│   │   ├── Features/                         # Admin, Authentication, Authorization, Locations, Messaging, Reservations, Users
│   │   ├── Common/                           # Messaging (Outbox/Inbox/RabbitMQ), Errors, Pagination, Results
│   │   ├── Data/                             # AppDbContext, Migrations, Seed SQL
│   │   └── Health/ & Middleware/             # Liveness/Readiness probes, Request logging
│   └── tests/EVChargeSwap.Tests/             # xUnit Unit & Integration Tests
├── frontend/                                 # Angular 21 Standalone + Signals SPA
│   ├── src/app/features/                     # admin, auth, invoices, notifications, operator, reservations, station-finder
│   └── e2e/                                  # Playwright End-to-End Tests
├── monitoring/                               # Prometheus config & Grafana datasource provisioning
├── docs/                                     # Yêu cầu, lộ trình kiến trúc, ERD, hướng dẫn vận hành
├── .github/workflows/                        # GitHub Actions CI (chạy test backend với PostgreSQL thật)
└── compose.yaml                              # Docker Compose cho toàn bộ hệ thống
```

---

## 5. Khởi chạy nhanh bằng Docker (Quick Start)

### Yêu cầu
- Docker Desktop (đang chạy)

### 3 bước chạy local
```powershell
# 1. Tạo file biến môi trường từ mẫu (sửa POSTGRES_PASSWORD và JWT_SIGNING_KEY >= 32 ký tự)
if (-not (Test-Path .env)) { Copy-Item .env.example .env }

# 2. Build và khởi chạy toàn bộ stack (PostgreSQL, Migrate, Redis, RabbitMQ, Elasticsearch, API, Frontend, Prometheus, Grafana)
docker compose up -d --build

# 3. (Tùy chọn) Nạp 100 trạm mẫu trên toàn quốc để trải nghiệm bản đồ
Get-Content -Raw '.\backend\EV Charge & Swap Management System\Data\Seed\dev-national-charging-locations.sql' | docker exec -i ev-charge-swap-postgres-dev psql -v ON_ERROR_STOP=1 -U ev_user -d ev_charge_swap
```

### Đường dẫn dịch vụ local
| Dịch vụ | URL | Ghi chú |
| --- | --- | --- |
| **Web Application** | `http://localhost:4200` | Trang khách hàng `/`, Operator `/operator/dashboard`, Admin `/admin` |
| **Swagger UI** | `http://localhost:8080/swagger` | Tài liệu & gọi thử OpenAPI (chỉ bật trong `Development`) |
| **Health Checks** | `http://localhost:8080/health/ready` | Kèm liveness tại `/health/live` |
| **Prometheus** | `http://localhost:9090/targets` | Scrape `api:8080/metrics` mỗi 15 giây |
| **Grafana** | `http://localhost:3000` | Mặc định `admin` / `Admin@123456` (khuyến nghị import Dashboard ID `19924`) |
| **RabbitMQ UI** | `http://localhost:15672` | Mặc định `guest` / `guest` |

---

## 6. Kiểm thử tự động & CI

### Backend (xUnit — 105 test cases)
```powershell
dotnet test '.\backend\EV Charge & Swap Management System.sln' -m:1
```
- Mặc định chạy **98 unit & HTTP integration tests** (SQLite in-memory, không cần Docker).
- **7 integration tests chuyên sâu** (PostgreSQL concurrency/migration/webhook idempotency & Elasticsearch) tự động chạy khi cấp biến `EV_RESERVATIONS_TEST_DATABASE` / `EV_LOCATION_SEARCH_TEST_ENDPOINT` và được chạy tự động trên **GitHub Actions CI** ([.github/workflows/backend-tests.yml](.github/workflows/backend-tests.yml)).

### Frontend (Vitest — 58 unit tests & Playwright E2E)
```powershell
Set-Location frontend
npm run build
npm test -- --watch=false
npm run test:e2e
```

---

## 7. Tài liệu chi tiết

- [Hướng dẫn vận hành, cấu hình Host/Production & Tham chiếu API đầy đủ](docs/operations.md)
- [Đặc tả yêu cầu sản phẩm & quy tắc nghiệp vụ](docs/requirements.md)
- [Lộ trình kiến trúc & ranh giới hạ tầng](docs/architecture-roadmap.md)
- [ERD Đổi pin, Bảng giá & Thanh toán](docs/swap-billing-payment-erd.md)
- [ERD Báo cáo & Xử lý sự cố thiết bị](docs/incident-report-erd.md)
- [Báo cáo kiểm toán UI/UX Frontend](docs/UI_UX_AUDIT_REPORT.md)
