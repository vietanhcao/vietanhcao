# Hi, I'm Cao Viet Anh 👋

**Senior Backend Engineer** · Hanoi, Vietnam · [vietanhcao1994@gmail.com](mailto:vietanhcao1994@gmail.com)

I lead a backend team at **New Gen**, where I focus on payment reliability, PostgreSQL performance, and application security.

I've spent 7 years in software engineering, including 5 in backend development. I've contributed to **30 production NestJS services** across lending, payments, and commodity trading.

## Selected work

- **FinBee · Peer-to-peer lending** — I led a team of three in building the backend from scratch. I designed a PostgreSQL transactional outbox that stores payment updates and events in one transaction. Idempotency checks prevent retries from processing the same payment twice.
- **Payment Hub · Bill payments and top-ups** — I designed an Oracle-to-PostgreSQL migration covering 38 tables across 8 services. I also removed N+1 queries from top-up history. In a benchmark with duplicate records, p95 SQL execution time fell **52%**, from 8.93 ms to 4.26 ms.
- **Vicomm · Commodity trading** — I defined NATS message contracts so services could fetch trading and commission data on demand. I also expanded Excel reporting from 2 to 7 report types and added PDF exports.

## Tools I use

| Area | Technologies |
| --- | --- |
| Backend & APIs | TypeScript, Node.js, NestJS, Express, REST, gRPC, WebSockets |
| Data | PostgreSQL, Oracle, MongoDB, Redis, Prisma, TypeORM |
| Messaging & queues | Kafka, RabbitMQ, NATS, BullMQ |
| Security & delivery | HashiCorp Vault, Docker, GitLab CI/CD |
| Testing | Jest, k6 |

Outside of work, I enjoy swimming and gaming.
