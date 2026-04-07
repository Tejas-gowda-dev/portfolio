# Quick-Commerce E-Commerce Platform: Full-Stack Architecture Blueprint

## 1) Technology Stack

### Frontend (Customer App)
- **Framework:** Next.js (React + TypeScript)
- **Styling/UI:** Tailwind CSS + shadcn/ui (or Material UI)
- **State Management:** Redux Toolkit (cart/session) + React Query/TanStack Query (server state)
- **Routing/SEO:** Next.js App Router
- **Maps & Delivery ETA:** Google Maps API / Mapbox (optional)
- **Auth Handling:** JWT with HTTP-only cookies (via backend)
- **PWA Support:** next-pwa for installable app-like UX
- **Observability:** Sentry (frontend errors), PostHog/GA4 analytics

### Backend (API + Business Logic)
- **Framework:** NestJS (Node.js + TypeScript) or Express + TypeScript
- **API Style:** REST for core commerce APIs; WebSocket for real-time order status updates
- **Auth:** JWT (access + refresh), RBAC for customer/admin/ops roles
- **Payments:** Stripe or Razorpay SDK + webhook-based confirmation
- **Caching/Queue:** Redis (cache/session/rate limiting) + BullMQ/RabbitMQ for async jobs
- **Search:** PostgreSQL full-text initially; optional Elastic/OpenSearch later
- **Observability:** OpenTelemetry + Prometheus/Grafana + centralized logs (ELK/CloudWatch)

### Database & Storage
- **Primary DB:** PostgreSQL (ACID transactions for orders/payments)
- **Cache:** Redis
- **Blob Storage:** AWS S3 (product images, invoices)
- **Analytics Store (optional):** BigQuery/Redshift for BI dashboards

### Admin Dashboard
- **Framework:** Next.js (separate app) with role-based access
- **Data Access:** Admin APIs + WebSocket stream for live order board
- **Charts/KPIs:** Recharts/Chart.js + server-side pre-aggregated metrics

### DevOps & Infra
- **Containerization:** Docker + Docker Compose (local)
- **Orchestration:** ECS Fargate / EKS / Kubernetes (prod)
- **CI/CD:** GitHub Actions
- **CDN/WAF:** CloudFront + AWS WAF
- **Secrets:** AWS Secrets Manager / SSM Parameter Store

---

## 2) Core Service Boundaries (Modular Monolith -> Microservices Path)

Start with a **modular monolith** in one backend repo with clean domain modules, then split high-traffic modules into services.

### Recommended modules
1. **Identity Service**: signup/login, refresh token, profile, RBAC
2. **Catalog Service**: categories, products, pricing, promotions
3. **Inventory Service**: stock by dark-store/warehouse, reservations, replenishment
4. **Cart Service**: user carts, promo application, tax/shipping estimate
5. **Order Service**: checkout, order state machine, line-item snapshots
6. **Payment Service**: payment intents/orders, webhook verification, refunds
7. **Delivery/Logistics Service**: rider assignment, ETA events (future phase)
8. **Notification Service**: SMS/email/push for order events
9. **Analytics Service**: aggregation jobs for admin KPIs

---

## 3) High-Level Architecture Diagram (Textual)

```text
[Customer Web/Mobile App]
        |
        v
 [API Gateway / BFF]
        |
        +-----------------------------+
        |                             |
        v                             v
 [Auth Service]                 [Catalog Service]---->[PostgreSQL]
        |                             |
        |                             v
        |                         [Redis Cache]
        |
        +--> [Cart Service] ----------> [Redis]
        |
        +--> [Order Service] <--------> [Inventory Service]
                  |                          |
                  v                          v
            [Payment Service]           [PostgreSQL]
                  |
                  +--> [Stripe/Razorpay]
                  |
                  +--> [Webhook Handler] ---> [Order Service]

[Admin Dashboard] <----WebSocket/API---- [Admin API + Analytics Jobs]
```

---

## 4) Order Flow Architecture (End-to-End)

### A. Browse & Cart
1. User opens app, location/pincode selected.
2. Catalog API returns categories/products filtered by serviceable area and inventory.
3. Product cards include availability badge and dynamic ETA.
4. User adds item to cart; cart stored in Redis + persisted snapshot in DB.

### B. Checkout
1. User confirms address + slot + payment method.
2. Backend validates:
   - product still active
   - latest price/promotions
   - inventory availability
3. **Inventory reservation** created with TTL (e.g., 10 minutes) to avoid oversell.
4. Order created in `PENDING_PAYMENT` with immutable item snapshots.

### C. Payment
1. Payment service creates payment intent/order (Stripe PaymentIntent or Razorpay Order).
2. Frontend collects payment and confirms.
3. Payment gateway emits webhook (`payment_succeeded`/`payment_failed`).
4. Backend verifies webhook signature and updates payment + order atomically.

### D. Fulfillment Lifecycle
Order state machine:
- `PENDING_PAYMENT`
- `CONFIRMED`
- `PREPARING`
- `OUT_FOR_DELIVERY`
- `DELIVERED`
- `CANCELLED` / `REFUNDED`

State transitions produce domain events:
- update admin board in real time
- trigger notifications
- write analytics facts

### E. Idempotency & Reliability
- Checkout API requires idempotency key.
- Webhook handler is idempotent (store gateway event IDs).
- Outbox pattern for guaranteed event publishing.
- Retry queue for transient failures.

---

## 5) Admin Tracking System Architecture

### Admin Features
1. **Live Orders Board**
   - Columns by status: Pending, Preparing, Out for Delivery, Completed
   - Real-time updates over WebSocket/SSE
   - Filters: dark store, city, payment status, SLA breach

2. **Order Detail Panel**
   - line items, substitutions, customer notes
   - payment state and webhook audit trail
   - timeline of status transitions

3. **Ops Actions**
   - mark as preparing/dispatched/delivered
   - cancel/refund with reason codes
   - assign to rider (if internal logistics)

4. **Analytics & KPIs**
   - Revenue (daily/weekly/monthly)
   - AOV, conversion rate, repeat customer rate
   - Top-selling products/category velocity
   - Inventory turnover and stockout rate
   - On-time delivery % and prep-time percentile

### Data Pipeline for Metrics
- OLTP tables feed scheduled ETL jobs.
- Hourly aggregates materialized into reporting tables.
- Dashboard APIs query aggregates (not raw order tables) for speed.

---

## 6) Core Database Design (High-Level)

### Key tables
- `users`, `roles`, `addresses`
- `categories`, `products`, `product_images`
- `inventory_locations`, `inventory_stock`, `inventory_reservations`
- `carts`, `cart_items`
- `orders`, `order_items`, `order_status_history`
- `payments`, `refunds`, `payment_webhook_events`
- `coupons`, `promotions`
- `events_outbox` (for reliable event dispatch)

### Important constraints
- Unique SKU per product variant
- Check constraints on order/payment statuses
- FK + transactional updates for consistency
- Partial indexes on active orders and stock lookups

---

## 7) Security, Compliance, and Performance

### Security
- JWT rotation + refresh token revocation list
- Password hashing with Argon2/Bcrypt
- Rate limiting + bot detection on auth/checkout
- Signed webhook verification (mandatory)
- RBAC + audit logs for admin actions

### Compliance
- PCI scope minimization: do not store raw card data
- PII encryption at rest and in transit
- GDPR-style data retention/deletion workflows

### Performance/SRE
- Redis caching for catalog and frequently used queries
- CDN for images/static assets
- Read replicas for analytics-heavy reads
- SLOs: checkout success rate, p95 API latency, webhook lag

---

## 8) Deployment Strategy (Cloud-Ready)

## Option A: AWS + Vercel (Recommended)
- **Customer Frontend:** Vercel (Next.js)
- **Admin Frontend:** Vercel (separate project)
- **Backend APIs:** AWS ECS Fargate (Dockerized)
- **PostgreSQL:** AWS RDS
- **Redis:** AWS ElastiCache
- **Object Storage:** S3
- **DNS/TLS:** Route53 + ACM
- **Monitoring:** CloudWatch + Grafana + Sentry

### Deployment steps
1. **Provision Infrastructure (Terraform/CDK)**
   - VPC, subnets, SGs
   - RDS PostgreSQL
   - ElastiCache Redis
   - ECS cluster + ALB
   - S3 buckets + IAM roles
2. **Set secrets/config**
   - DB URL, Redis URL, JWT secrets
   - Stripe/Razorpay keys + webhook secret
3. **CI/CD pipelines**
   - On PR: lint, test, build docker images
   - On merge: deploy backend to ECS, frontend/admin to Vercel
4. **Run migrations and seed data**
5. **Configure webhook endpoints**
6. **Smoke tests + canary release**

## Option B: All-in-one on Render/Railway (Faster MVP)
- Deploy backend, Postgres, Redis, and both frontends quickly
- Lower ops overhead for early-stage teams

---

## 9) Suggested Development Roadmap

### Phase 1 (MVP, 4–6 weeks)
- Auth, catalog, cart, checkout, payment, basic admin board
- Core statuses: Pending -> Preparing -> Delivered
- Basic daily sales dashboard

### Phase 2 (Scale, 6–10 weeks)
- Real-time updates, advanced analytics, coupon engine
- Inventory reservations + stock prediction alerts
- Retry queues, outbox, distributed tracing

### Phase 3 (Optimization)
- Multi-city/multi-warehouse routing
- Personalized recommendations
- A/B experiments and pricing optimization

---

## 10) Implementation Checklist

- [ ] Define domain modules and API contracts (OpenAPI)
- [ ] Create DB schema and migrations
- [ ] Implement auth + RBAC + audit logs
- [ ] Build catalog, cart, inventory, order modules
- [ ] Integrate Stripe/Razorpay with webhook verification
- [ ] Build customer app screens + admin dashboard screens
- [ ] Implement WebSocket live status updates
- [ ] Add analytics aggregation jobs + KPI endpoints
- [ ] Add monitoring, alerts, backups, runbooks
- [ ] Deploy via CI/CD and run load tests

This architecture delivers a production-grade quick-commerce foundation while remaining practical for iterative development.
