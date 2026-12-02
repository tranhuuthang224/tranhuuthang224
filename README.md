## Featured Projects

### 🛒 FreshLoop — Real-Time Predictive Inventory Grocery Platform
> **Role:** Data & Database Engineer (Team of 4) · **Stack:** `PostgreSQL 16` `SQLAlchemy 2.0` `Alembic` `Python` `Pandas` `Docker`

A headless grocery e-commerce platform combining transactional inventory safety (`SELECT ... FOR UPDATE`), real-time SSE stock updates, and Quick Reorder recommendations.

**Key Contributions:**
- **3NF Schema & Data Integrity:** Designed the PostgreSQL 16 schema with Alembic migrations and engine-level `CHECK`/`UNIQUE`/`FK` invariants (`0 <= reserved <= quantity`) to prevent overselling.
- **Concurrency & Performance:** Built a 17-test direct-DB integrity & concurrency suite verifying pessimistic row locking against lost-update race conditions; tuned 4 B-Tree indexes (`0.03–0.10 ms` SQL execution via `EXPLAIN ANALYZE`).
- **Reproducible Seeding & ETL:** Authored a deterministic UUIDv5 seeder (50 users, 200 SKUs, 3 warehouses) and a Pandas ETL pipeline with chronological per-user train/test splitting and zero-leakage assertions.

> *Note: Team repository is kept private due to classroom demo assets. Architecture diagrams, schema specs, and walkthrough available upon request.*
