# LinkFlow — Scalable URL Shortener & Analytics Platform

<p align="center">
  <strong>Turn long URLs into powerful, trackable short links.</strong>
  <br/>
  A scalable URL management platform built with performance, reliability, and observability in mind.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-In%20Development-orange" />
  <img src="https://img.shields.io/badge/Backend-Node.js-green" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-blue" />
  <img src="https://img.shields.io/badge/Cache-Redis-red" />
  <img src="https://img.shields.io/badge/License-MIT-purple" />
</p>

---

## Overview

LinkFlow is a URL shortening and link analytics platform designed to provide fast redirection, efficient link management, and real-time insights into link performance.

Users can convert lengthy URLs into compact, shareable links, monitor engagement, and manage their links through a centralized dashboard.

Unlike a basic URL shortener, LinkFlow focuses on backend engineering concepts such as caching, database optimization, asynchronous processing, rate limiting, and scalable architecture.

### Key Highlights

- **Fast Redirection:** Redis caching to minimize database reads.
- **Unique Short Links:** Collision-resistant short-code generation.
- **Analytics:** Track clicks and analyze link engagement.
- **Asynchronous Processing:** Process analytics events outside the critical redirect path.
- **Rate Limiting:** Protect APIs from excessive requests.
- **Secure Authentication:** JWT-based authentication and authorization.
- **Scalable Architecture:** Designed with independent application components.

---

## Architecture

```mermaid
flowchart TD
    A[Client / Browser] --> B[API Server]
    B --> C[Authentication]
    B --> D[URL Service]
    D --> E[Redis Cache]
    E -->|Cache Miss| F[PostgreSQL]
    F --> E
    E --> G[Redirect Service]
    G --> A
    G --> H[Analytics Event Queue]
    H --> I[Background Worker]
    I --> J[Analytics Database]
    J --> K[Dashboard]
```

### URL Redirection Flow

1. A user requests a short URL.
2. The server extracts the short code.
3. Redis is checked for an existing URL mapping.
4. If a cache hit occurs, the original URL is retrieved immediately.
5. If a cache miss occurs, PostgreSQL is queried.
6. The mapping is cached for subsequent requests.
7. The user is redirected to the original URL.
8. A click event is processed asynchronously for analytics.

This architecture keeps analytics processing separate from the latency-sensitive redirection flow.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React / Next.js |
| Backend | Node.js / Express |
| Language | TypeScript |
| Database | PostgreSQL |
| Caching | Redis |
| Authentication | JWT |
| Background Processing | Redis-based job queue |
| API Design | REST |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Testing | Jest / Supertest |
| Load Testing | k6 |
| Monitoring | Prometheus / Grafana |

---

## Features

### 1. URL Shortening
- Generate unique short codes.
- Support custom aliases.
- Validate submitted URLs.
- Prevent duplicate code conflicts.
- Support link expiration.

### 2. High-Performance Redirection
- Redis-based caching.
- Cache-aside strategy.
- Database indexing.
- Efficient lookup by short code.
- Cache expiration and invalidation.

### 3. Link Analytics
- Total click count.
- Click activity over time.
- Geographic insights where available.
- Referrer tracking.
- Device and browser statistics.
- Unique visitor estimates.

### 4. Authentication & Security
- JWT authentication.
- Password hashing.
- User-specific link management.
- Role-based access control.
- API rate limiting.
- Input validation.

### 5. Background Processing
- Asynchronous click-event processing.
- Retry handling for failed jobs.
- Separation of analytics from redirects.

---

## Database Design

### Users

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| email | VARCHAR | Unique email |
| password_hash | TEXT | Hashed password |
| created_at | TIMESTAMP | Account creation |

### URLs

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Owner reference |
| short_code | VARCHAR | Unique identifier |
| original_url | TEXT | Destination URL |
| clicks | BIGINT | Click count |
| expires_at | TIMESTAMP | Optional expiry |
| created_at | TIMESTAMP | Creation timestamp |

### Click Events

| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| url_id | UUID | URL reference |
| clicked_at | TIMESTAMP | Click timestamp |
| referrer | TEXT | Referring source |
| user_agent | TEXT | Browser information |

### Important Indexes

```sql
CREATE UNIQUE INDEX idx_urls_short_code
ON urls(short_code);

CREATE INDEX idx_urls_user_id
ON urls(user_id);

CREATE INDEX idx_click_events_url_time
ON click_events(url_id, clicked_at);
```

---

## API Documentation

Base URL:

```text
http://localhost:5000/api/v1
```

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate user |
| POST | `/urls` | Create short URL |
| GET | `/urls` | Get user's URLs |
| GET | `/urls/:id` | Get URL details |
| DELETE | `/urls/:id` | Delete a URL |
| GET | `/analytics/:id` | Get link analytics |
| GET | `/:shortCode` | Redirect to original URL |

### Example: Create Short URL

Request:

```http
POST /api/v1/urls
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json
```

```json
{
  "originalUrl": "https://example.com/very/long/url",
  "customAlias": "my-link"
}
```

Example response:

```json
{
  "success": true,
  "data": {
    "shortCode": "my-link",
    "shortUrl": "http://localhost:5000/my-link",
    "originalUrl": "https://example.com/very/long/url"
  }
}
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- PostgreSQL
- Redis
- Docker (optional)

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/linkflow.git

cd linkflow
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file:

```env
PORT=5000
NODE_ENV=development

DATABASE_URL=postgresql://postgres:password@localhost:5432/linkflow

REDIS_URL=redis://localhost:6379

JWT_SECRET=replace_with_a_secure_secret

BASE_URL=http://localhost:5000
```

Never commit your real secrets or production credentials.

### 4. Start the database and Redis

```bash
docker compose up -d postgres redis
```

### 5. Run database migrations

```bash
npm run migrate
```

### 6. Start the application

```bash
npm run dev
```

The API will be available at:

```text
http://localhost:5000
```

---

## Performance & Scalability

Performance is a core design consideration.

The project aims to optimize:

- Redirect latency through Redis caching.
- Database lookup performance through indexing.
- API throughput through efficient request handling.
- Analytics processing through background workers.
- System reliability through retries and error handling.

### Benchmarking

Use k6 to simulate concurrent users and measure:

- Requests per second.
- Average response latency.
- p95 and p99 latency.
- Error rate.
- Cache hit ratio.

Example:

```bash
k6 run tests/load/redirect.js
```

**Benchmark results:** To be populated after actual load testing.

| Metric | Result |
|---|---|
| Requests per second | TBD |
| Average latency | TBD |
| p95 latency | TBD |
| p99 latency | TBD |
| Cache hit ratio | TBD |
| Error rate | TBD |

No benchmark numbers are claimed until measured under documented test conditions.

---

## Testing

The project includes testing at multiple levels:

- Unit tests for business logic.
- Integration tests for APIs and database operations.
- Authentication and authorization tests.
- Cache hit/miss tests.
- URL uniqueness and collision tests.
- Load tests for redirection performance.

Run tests:

```bash
npm test
```

---

## Project Structure

```text
linkflow/
│
├── src/
│   ├── config/
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── middleware/
│   ├── routes/
│   ├── workers/
│   ├── queues/
│   ├── utils/
│   └── app.ts
│
├── database/
│   ├── migrations/
│   └── schema.sql
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── load/
│
├── docker/
├── docs/
│   └── architecture.md
│
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── package.json
└── README.md
```

---

## Engineering Challenges & Design Decisions

Some of the interesting engineering problems addressed by LinkFlow include:

**1. Short-code collisions**

How can the system guarantee uniqueness when multiple users create links simultaneously?

Solution: Enforce a unique database constraint and implement collision handling with retries.

**2. Cache consistency**

What happens when a URL is deleted or updated while its mapping remains in Redis?

Solution: Implement cache invalidation on updates and deletions, along with TTL-based expiration.

**3. Analytics without slowing down redirects**

How can clicks be tracked without increasing redirect latency?

Solution: Publish click events to a background processing queue rather than performing analytics writes synchronously.

**4. Traffic spikes**

How can the system handle a sudden increase in traffic for a popular short URL?

Solution: Cache frequently accessed mappings and monitor cache performance and database load.

**5. Abuse prevention**

How can malicious users exploit URL shortening?

Solution: Validate destination URLs, apply rate limits, restrict dangerous schemes, and introduce abuse detection.

---

## Roadmap

- [x] Initial project architecture
- [ ] User authentication
- [ ] URL shortening and redirection
- [ ] Redis caching
- [ ] PostgreSQL optimization
- [ ] Background analytics processing
- [ ] Rate limiting
- [ ] Link expiration
- [ ] Dashboard and analytics
- [ ] Docker deployment
- [ ] CI/CD pipeline
- [ ] Automated testing
- [ ] Load testing and benchmarks
- [ ] Cloud deployment

---

## Future Improvements

- Custom domains.
- QR code generation.
- Bulk URL creation.
- Advanced analytics.
- Geo-distributed caching.
- Abuse detection.
- Multi-region deployment.
- Distributed rate limiting.

---

## Contributing

Contributions, bug reports, and feature suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request.

---

## License

This project is licensed under the MIT License.

---

<p align="center">
  <strong>LinkFlow — Simple links. Powerful infrastructure.</strong>
  <br/>
  Built to explore real-world backend engineering and scalable system design.
</p>
