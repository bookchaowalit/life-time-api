# 06 — C4 Container

life-time-api เป็นบริการเดี่ยวหนึ่งเรื่อง (Time tracking) มีฐานข้อมูลของตัวเอง โค้ดร่วมมาจาก `platform-cellkit` 2.0.2 ที่ล็อกรุ่นไว้ repo นี้ไม่มีโค้ด API กลางของตัวเอง ถือ `cell.yaml`, migrations, ไฟล์สำหรับปล่อยงาน ขั้นตอนธุรกิจอยู่ใน [01](01-business-process.md)

อ่านจาก commit `f2e11c4d6a` เมื่อ 2026-12-31

```mermaid
flowchart TB
  CALLER["ผู้เรียก: เว็บ, MCP, งานอัตโนมัติ (ถือ token ของตัวเอง)"]
  subgraph RW["Railway project life-time-api (Docker image เดียว)"]
    API["time-api: FastAPI, healthcheck /health, หลับเมื่อไม่มีคนใช้"]
    PUB["time-publisher: time-publish, cron 10 * * * * UTC, จบแล้วปิด"]
  end
  subgraph LOCAL["เครื่องของเจ้าของ"]
    MCP["time-mcp: stdio"]
    DBT["time-db: migrate, provision"]
  end
  DB[("Neon Postgres: 2 ตารางข้อมูล, outbox, RLS ต่อ workspace")]
  EP["empire-platform: สิทธิ์ การบันทึกการทำงาน audit"]
  CALLER -->|HTTPS, Bearer JWT| API
  MCP -->|HTTPS, token ของผู้เรียก| API
  API -->|role time_api| DB
  API -->|decide ก่อนอ่าน, execution รอบการเขียน| EP
  DBT -->|role time_migrator| DB
  API -->|graph events ทันทีหลังเขียน เมื่อมี publisher token| EP
  PUB -->|role time_publisher| DB
  PUB -->|graph events ที่ค้าง| EP
```

## ส่วนประกอบ

| ส่วน | รันที่ไหน | ทำอะไร |
|---|---|---|
| `time-api` | Railway | API ของทุกทรัพยากรด้านล่าง ตรวจ JWT เอง แล้วถามสิทธิ์ที่ empire-platform |
| `time-publisher` | Railway cron `10 * * * *` UTC | ส่ง event ใน outbox ที่ยังไม่ถึงปลายทาง เฉพาะ workspace ของ publisher token |
| `time-mcp` | เครื่องที่เปิด MCP | เครื่องมือ `time.<resource>.*` เรียก API ด้วย token ของผู้เรียก |
| `time-db` | เครื่องของเจ้าของ | สร้างฐานข้อมูลและรัน migration ไม่ได้รันเองตอนปล่อย |

## ข้อมูล

| ทรัพยากร | เส้นทาง | ตาราง | ส่ง event |
|---|---|---|---|
| time-entry | `/v1/time-entries` | `time_entries` | ไม่ |
| time-log | `/v1/time-logs` | `time_logs` | ใช่ เฉพาะ id ไม่มีเนื้อหา |

ช่องที่เก็บ id ไว้เฉย ๆ ไม่มีใครตรวจว่ามีจริง: `time-entry.task_id`

## เมื่อบางส่วนล่ม

| ล่ม | ผล |
|---|---|
| empire-platform | อ่านและเขียนไม่ได้ (503) ตั้งใจให้เป็นแบบนี้ เพราะไม่รู้สิทธิ์ก็ไม่ให้ผ่าน `/health` ยังตอบปกติ |
| ฐานข้อมูล Neon | อ่านและเขียนไม่ได้ `/health` ยังตอบปกติ เพราะบอกแค่ว่าโปรแกรมเปิดอยู่ `platform-cellkit` 2.0.2 ยังไม่มี `/readyz` ที่ตรวจฐานข้อมูล |
| เฉพาะส่วนรับ event ของ empire-platform | การเขียนสำเร็จตามปกติ event ค้างใน outbox แล้วส่งใหม่ในรอบถัดไป เฉพาะ workspace ของ publisher token |

## ปล่อยและย้อนกลับ

รวมเข้า `main` แล้ว Railway ปล่อยเองหลัง CI ผ่าน ทุกบริการอยู่ Singapore ใกล้ฐานข้อมูล ย้อนกลับด้วยการ redeploy รุ่นก่อนใน Railway ส่วน migration เพิ่มไฟล์ใหม่ต่อท้ายเท่านั้น จึงไม่ย้อนตามโค้ด

Sources: `cell.yaml`, `pyproject.toml`, `.railway/railway.ts`, `Dockerfile`, `db/roles.sql`, `migrations/`; `platform-cellkit` 2.0.2: `app.py`, `platform.py`, `db.py`, `publisher.py`
