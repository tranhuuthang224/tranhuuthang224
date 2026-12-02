## Featured Projects

### 🛒 FreshLoop — Real-Time Predictive Inventory Grocery Platform
> **Role:** Data & Database Engineer (Team of 4) · **Stack:** `PostgreSQL 16` `SQLAlchemy 2.0` `Alembic` `Python` `Pandas` `Docker`

A headless grocery e-commerce platform combining transactional inventory safety (`SELECT ... FOR UPDATE`), real-time SSE stock updates, and Quick Reorder recommendations.

**Key Contributions:**
- **3NF Schema & Data Integrity:** Designed the PostgreSQL 16 schema with Alembic migrations and engine-level `CHECK`/`UNIQUE`/`FK` invariants (`0 <= reserved <= quantity`) to prevent overselling.
- **Concurrency & Performance:** Built a 17-test direct-DB integrity & concurrency suite verifying pessimistic row locking against lost-update race conditions; tuned 4 B-Tree indexes (`0.03–0.10 ms` SQL execution via `EXPLAIN ANALYZE`).
- **Reproducible Seeding & ETL:** Authored a deterministic UUIDv5 seeder (50 users, 200 SKUs, 3 warehouses) and a Pandas ETL pipeline with chronological per-user train/test splitting and zero-leakage assertions.

> *Note: Team repository is kept private due to classroom demo assets. Architecture diagrams, schema specs, and walkthrough available upon request.*
### ⚙️ GearHub — Tech Accessories & Gaming Gear E-Commerce Platform

> **Role:** Team Lead & Full-Stack / Frontend Architect (Team of 2) · **Stack:** `PHP 8.3` `Laravel 13` `MySQL 8` `Tailwind CSS` `Alpine.js` `Socialite OAuth` `Railway`

A production-deployed tech accessories e-commerce platform combining a 4-product side-by-side hardware comparison matrix, rule-based gear recommendation wizard, shoppable desk-setup community showcase, and concurrency-safe VietQR checkout (`107` authored commits).

**Key Contributions:**

- **Storefront Architecture & Interactive UX:** Built the complete Figma-aligned customer journey (`#E5252A` / `#18181B` design tokens) using Blade components and Alpine.js, including faceted catalog filtering, a responsive 4-column `Specs Matrix` comparison view, category-scoped `GearMatch` quiz recommendations, and an interactive `Community Showcase` with shoppable gear tagging.
- **Checkout Idempotency & Payment Integration:** Hardened transactional checkout with UUID `checkout_token` idempotency guards, route session double-submit locks (`block`), unique order-code collision retries, automatic cancellation of expired bank-transfer orders, and dynamic `VietQR` payment generation synchronized with shop shipping rules.
- **Auth, Performance & Cloud Production:** Integrated Google OAuth 2.0 SSO via `laravel/socialite`, eliminated N+1 lazy-loading bottlenecks on product reviews and catalog queries, implemented E2E customer journey tests (within a `287`-test PHPUnit suite), and deployed to Railway Cloud (`nixpacks.toml`, `TrustProxies` HTTPS, CSP headers) at `https://www.gearhub.io.vn`.

> *Live Demo: [https://www.gearhub.io.vn](https://www.gearhub.io.vn) · Repository: [tranhuuthang224/GearHub](https://github.com/tranhuuthang224/GearHub)*
