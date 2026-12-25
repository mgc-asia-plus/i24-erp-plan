# i24-data-platform

> **อ่าน [`docs/README.md`](docs/README.md) ก่อน** (สารบัญเอกสารแบ่งตาม phase)

NetSuite integration ของ MGC:

```text
S3 raw/ → AWS Glue → PostgreSQL raw.* + raw.load_batch
→ Go Preview (UI) / Go transform.Apply (River worker) → staging.*
→ Go worker (River) → NetSuite RESTlet (GET → POST / PUT) → integration.* + mst.ns_xref
Go server (HTMX): Transform / Integration menus · preview · ยืนยันส่ง
```

- สถาปัตยกรรม: [`docs/architecture/overview.md`](docs/architecture/overview.md) · Go: [`docs/architecture/go-worker.md`](docs/architecture/go-worker.md)
- Transform logic: [`internal/transform/`](internal/transform/) (Preview + Apply ชุดเดียวกัน) · ไม่ใช้ Python / ไม่ใช้ SP เป็นแหล่งความจริง
- SQL DDL: [`sql/erp/`](sql/erp/) · SP เดิมอยู่ `sql/erp/deprecated/`
- ของเลิกใช้: scaffold Asynq ([`archive/_go-asynq-scaffold/`](archive/_go-asynq-scaffold/))

## โครงโค้ด

| Path | หน้าที่ |
|------|--------|
| `cmd/server` | Go + HTMX: dashboard, Transform/Integration menus, preview, run |
| `cmd/worker` | River worker: heartbeat, batch.scan, transform.run, api.send |
| `cmd/erpctl` | migrate / seed / counts (แทนสคริปต์ Python เดิม) |
| `internal/transform` | Phase 1 map raw→staging (item, customer) + customerkey / itemreq |
| `internal/integration` | Phase 2 send item/customer ไป NetSuite |
| `internal/jobs` | River workers + entity registry |
| `internal/netsuite` | mock clients (live ยังไม่ทำ) |
| `internal/httpserver` | chi + templates + Basic Auth |
| `sql/erp/` | DDL 10–19, 21 · seed SQL |
| `docker-compose.yml` / `Dockerfile` | server + worker + nginx (Postgres ภายนอก · ดู `.env`) |
| `deploy/nginx/` | nginx config เท่านั้น (แยกจาก compose ที่ root) |

## Prerequisites

- Go 1.27.4
- PostgreSQL ในเครื่อง (`.env` ชี้ localhost) **หรือ** Docker Compose
- Node.js 20+ เฉพาะตอน build Tailwind (Compose build ให้เอง)

## รันบนเครื่อง

```powershell
Copy-Item .env.example .env
go run ./cmd/erpctl migrate --env .env --db i24_erp_test
go run ./cmd/worker -migrate
go run ./cmd/worker
go run ./cmd/server
```

## รันด้วย Docker Compose

พอร์ตจาก `.env` ที่ root: `HTTP_PORT` (browser → nginx), `APP_PORT` (Go ในเครือข่าย compose)  
Postgres ใช้ตัวที่มีบนเครื่องแล้ว (compose ไม่สร้าง DB) — คอนเทนเนอร์ต่อผ่าน `host.docker.internal`

```powershell
# จาก root ของ repo · คัดลอก .env.example เป็น .env ถ้ายังไม่มี
docker compose up --build -d
# UI: http://localhost:$HTTP_PORT  (default 8181) · basic auth fallback dev/dev ถ้ายังไม่ตั้ง
```

migrate / River รันบนเครื่องตามเดิม (`erpctl` / `go run ./cmd/worker -migrate`) — Compose ไม่ auto-apply DDL

## ตรวจโค้ด

```powershell
gofmt -l cmd internal web
go vet ./...
go test ./...
go build ./...
```

## Secrets

ห้าม commit credential จริง · `.env` ถูก gitignore · ดู [`.kiro/steering/aws.md`](.kiro/steering/aws.md)
