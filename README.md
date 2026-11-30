# 🍔 Food Delivery Platform
### A Scalable, Event-Driven Food Delivery Backend Built with NestJS Microservices

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-22.x-339933?logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/NestJS-10.x-E0234E?logo=nestjs&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Kafka-Event%20Streaming-231F20?logo=apachekafka&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" />
</p>

---

## 📖 Overview

**Food Delivery Platform** is a scalable, open-source food delivery backend designed around a distributed microservices architecture.

The system connects customers, restaurants, and delivery partners through a centralized API Gateway and independently deployable NestJS services.

It uses **Apache Kafka for asynchronous event processing**, PostgreSQL for persistent data, Redis for high-speed operations and real-time state, and S3-compatible storage for media files.

The platform is designed to handle the complete food ordering lifecycle — from restaurant discovery and cart management to checkout, order processing, driver assignment, delivery tracking, and notifications.

> **Project scope:** This repository contains the backend platform. Customer, driver, and restaurant frontend applications are maintained in separate companion repositories.

## ✨ Key Features

### 🔐 Authentication & Authorization
- JWT-based authentication.
- Access tokens and rotating refresh tokens.
- Role-based access control.
- Customer, restaurant owner, driver, and staff roles.
- Session management and account suspension.
- Email verification and account recovery workflows.
- Internal service-to-service authentication.

### 🍽️ Restaurant & Menu Management
- Restaurant registration and management.
- Menu categories and food items.
- Restaurant availability management.
- Food item availability and archiving.
- Image uploads using S3-compatible storage.

### 🛒 Shopping Cart & Ordering
- Redis-backed shopping cart.
- Atomic cart updates.
- Server-side delivery fee calculation.
- Order creation with idempotency protection.
- Order cancellation and refund rules.
- Restaurant order acceptance and rejection workflows.

### 💳 Payment Processing
- Payment lifecycle management.
- Payment status tracking.
- Refund workflow handling.
- Simulated payment provider for development and testing.

**Note:** Real payment gateway integration is not currently implemented. The payment provider is simulated and is not intended for production transactions.

### 🚴 Delivery Management
- Driver profiles and verification.
- Driver availability management.
- Automatic driver assignment.
- Delivery lifecycle tracking.
- Driver earnings ledger and wallet.
- Customer ratings for delivery partners.

### 📍 Real-Time Delivery Tracking
- Live driver location updates.
- Redis-backed location storage.
- Server-Sent Events (SSE).
- Polling fallback for tracking updates.
- Delivery status synchronization.

### 🔔 Notifications
- In-app order notifications.
- Event-driven notification processing.
- Arabic and English localization.
- Notifications for important order lifecycle events.

### ☁️ Media Management
- S3-compatible object storage.
- Presigned POST upload policies.
- Restaurant, menu, and user image management.

---

## 🏗️ System Architecture

The platform follows a microservices architecture in which each service owns a specific business domain.

Client applications communicate exclusively with the API Gateway. Services communicate through internal REST APIs and asynchronous Kafka events.

### Architecture Diagram

```mermaid
flowchart TB
    C[Customer Application]
    R[Restaurant Application]
    D[Driver Application]

    C --> GW
    R --> GW
    D --> GW

    GW[API Gateway]

    GW --> AUTH[Auth Service]
    GW --> USER[User Service]
    GW --> REST[Restaurant Service]
    GW --> MENU[Menu Service]
    GW --> CART[Cart Service]
    GW --> ORDER[Order Service]
    GW --> PAYMENT[Payment Service]
    GW --> DRIVER[Driver Service]
    GW --> DELIVERY[Delivery Service]
    GW --> TRACK[Tracking Service]
    GW --> NOTIFY[Notification Service]
    GW --> AUDIT[Audit Service]

    ORDER <--> KAFKA[(Apache Kafka)]
    PAYMENT --> KAFKA
    DELIVERY --> KAFKA

    CART --> REDIS[(Redis)]
    TRACK --> REDIS

    AUTH --> PG[(PostgreSQL)]
    USER --> PG
    REST --> PG
    MENU --> PG
    ORDER --> PG
    PAYMENT --> PG
    DRIVER --> PG
    DELIVERY --> PG
    NOTIFY --> PG
    AUDIT --> PG

    USER --> S3[(S3 Storage)]
    REST --> S3
    MENU --> S3
```

### Event-Driven Communication

Apache Kafka handles asynchronous communication between services.

For example, when a restaurant marks an order as ready:

1. The Order/Delivery workflow publishes an event.
2. Kafka distributes the event to subscribed consumers.
3. The delivery service processes driver assignment.
4. The driver receives the assigned delivery.
5. The tracking service manages location updates.
6. The customer receives updated delivery information.

The platform also uses a transactional outbox pattern for order and delivery events, helping ensure that database state changes and event publication remain consistent.

Kafka consumers support event deduplication, retries, and dead-letter queues.

---

## 🧩 Microservices

The backend is organized into independently deployable services.

| Service | Responsibility |
|---|---|
| API Gateway | Central API entry point and request routing |
| Auth Service | Authentication, JWT, sessions and permissions |
| User Service | Customer and user profile management |
| Restaurant Service | Restaurant records and availability |
| Menu Service | Food categories, items and menus |
| Cart Service | Shopping cart management using Redis |
| Order Service | Order lifecycle and business rules |
| Payment Service | Payment and refund simulation |
| Driver Service | Driver profiles and availability |
| Delivery Service | Driver assignment and delivery lifecycle |
| Tracking Service | Live delivery location tracking |
| Notification Service | In-app notifications |
| Audit Service | Append-only staff activity records |

Each service follows a modular structure, generally separating controllers, business services, and data access logic.

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Runtime | Node.js 22 LTS |
| Language | TypeScript 5 |
| Backend Framework | NestJS 10 |
| API Architecture | REST API |
| Database | PostgreSQL 16 |
| Caching | Redis 7 |
| Message Broker | Apache Kafka |
| Object Storage | S3-compatible storage |
| Local Object Storage | SeaweedFS |
| Containerization | Docker |
| Orchestration | Docker Compose |
| Testing | Jest |
| API Documentation | Swagger / OpenAPI |
| Authentication | JWT |
| Real-Time Tracking | Server-Sent Events |

---

## 📂 Project Structure

```text
food-delivery/
│
├── .github/
│   └── workflows/
│
├── .project-context/
│   └── Project knowledge base
│
├── assets/
│
├── clients/
│   └── Shared client configuration
│
├── docker/
│   └── postgres/
│
├── docs/
│   ├── architecture.md
│   ├── deployment.md
│   ├── services.md
│   ├── e2e.md
│   ├── roadmap/
│   ├── runbooks/
│   └── openapi/
│
├── scripts/
│
├── services/
│   ├── api-gateway/
│   ├── auth-service/
│   ├── user-service/
│   ├── restaurant-service/
│   ├── menu-service/
│   ├── cart-service/
│   ├── order-service/
│   ├── payment-service/
│   ├── driver-service/
│   ├── delivery-service/
│   ├── tracking-service/
│   ├── notification-service/
│   └── audit-service/
│
├── shared/
│
├── .env.example
├── docker-compose.yml
├── docker-compose.base.yml
├── docker-compose.dev.yml
├── docker-compose.test.yml
├── docker-compose.e2e.yml
├── docker-compose.prod.yml
├── Dockerfile
├── package.json
├── package-lock.json
└── README.md
```

---

## 🚀 Getting Started

Follow these instructions to run the backend locally.

### Prerequisites

Make sure you have the following installed:

- Node.js 22.15 or newer
- npm
- Docker Desktop
- Docker Compose v2
- Git

**Recommended:** Allocate at least 8 GB of memory to Docker because the development environment runs multiple microservices and infrastructure containers.

### 1. Clone the Repository

```bash
git clone https://github.com/Delivery-Plus0/delivery-plus.git

cd delivery-plus
```

If you're working from your own copy, replace the repository URL with your GitHub repository URL.

### 2. Install Dependencies

```bash
npm ci
```

### 3. Start the Development Environment

```bash
docker compose -f docker-compose.base.yml -f docker-compose.dev.yml up -d --build --wait --wait-timeout 300
```

This starts the backend services and supporting infrastructure.

### 4. Verify the API Gateway

```bash
curl http://localhost:3000/health
```

### 5. Seed Sample Data

```bash
npm run seed
```

### 6. Run End-to-End Tests

```bash
npm run e2e
```

---

## 🌐 Local Development URLs

| Component | URL |
|---|---|
| API Gateway | http://localhost:3000 |
| Swagger API Documentation | http://localhost:3000/docs |
| S3-compatible Storage | http://localhost:9000 |
| Kafka | localhost:9092 |
| Kafka UI | http://localhost:8085 |

The API Gateway is the only public entry point for client applications in the local development stack. Internal services, PostgreSQL, and Redis are not directly exposed to the host.

---

## 🧪 Testing

The project uses Jest for unit testing and end-to-end testing.

### Run Unit Tests

```bash
npm run test --workspace=services/order-service
```

### Run Repository Verification

```bash
npm run verify
```

### Run End-to-End Tests

```bash
npm run seed
npm run e2e
```

The repository also includes automated CI checks for linting, builds, tests, migrations, Docker builds, and security scanning.

---

## 📊 Implementation Status

The platform is actively developed. The following distinction is important when evaluating its current capabilities.

| Feature | Status |
|---|---|
| Authentication and sessions | Implemented |
| Restaurant and menu management | Implemented |
| Shopping cart | Implemented |
| Order lifecycle | Implemented |
| Kafka event processing | Implemented |
| Transactional outbox for order and delivery events | Implemented |
| Simulated payments and refunds | Implemented |
| Driver assignment and delivery workflow | Implemented |
| Live location tracking | Implemented |
| In-app notifications | Implemented |
| S3-compatible media uploads | Implemented |
| Real payment gateway | Planned |
| Settlements and payouts | Planned |
| Push notifications | Planned |
| Production SMS integration | Planned |
| ETA estimation | Planned |
| Complete admin console | Planned |

See the project context and production roadmap for the latest implementation details.

---

## 🔗 Related Applications

The backend is designed to work with separate client applications:

| Application | Description |
|---|---|
| Customer App | Restaurant discovery, cart, checkout and order tracking |
| Driver App | Delivery assignment, pickup, drop-off and earnings |
| Restaurant App | Incoming orders, kitchen workflow and menu management |

Original companion repositories:

- [Customer Application](https://github.com/Delivery-Plus0/delivery-plus-customer-app)
- [Driver Application](https://github.com/Delivery-Plus0/delivery-plus-driver-app)
- [Restaurant Application](https://github.com/Delivery-Plus0/delivery-plus-restaurant-app)

---

## 📚 Documentation

Explore the documentation included in the repository:

- `docs/architecture.md` — Architecture and service communication.
- `docs/deployment.md` — Deployment and environment configuration.
- `docs/services.md` — Service-level API documentation.
- `docs/e2e.md` — End-to-end testing environment.
- `docs/roadmap/production.md` — Production development roadmap.
- `.project-context/` — Project knowledge base and implementation status.

The Swagger documentation is available locally at:

```text
http://localhost:3000/docs
```

---

## 🔒 Security Considerations

- JWT-based authentication and role-based authorization.
- Internal service authentication.
- Refresh-token rotation.
- Rate limiting.
- Event deduplication.
- Idempotent order creation.
- Environment-based configuration.
- S3 presigned uploads.

**Never commit real credentials, API keys, database passwords, JWT secrets, or production environment files.**

For security issues, follow the process described in `SECURITY.md`.

---

## 🤝 Contributing

Contributions, improvements, bug reports, and suggestions are welcome.

Before contributing:

1. Review the existing architecture and documentation.
2. Check the project's contribution guidelines.
3. Create a separate branch for your changes.
4. Add appropriate tests.
5. Update relevant documentation.
6. Submit a pull request.

---

## 📄 License & Original Project Attribution

This repository is based on **Delivery Plus**, an open-source project originally developed by [Delivery-Plus0](https://github.com/Delivery-Plus0/delivery-plus).

- Original repository: https://github.com/Delivery-Plus0/delivery-plus
- Original license: MIT License
- Original source code and license notices should be preserved.

This repository is a downloaded copy of the original project. Any modifications, extensions, or additional contributions should be documented separately.

See the included `LICENSE` file for complete licensing terms.

---

<p align="center">
  <b>Built around scalable architecture, asynchronous communication, and reliable delivery workflows.</b>
  <br/>
  <sub>Food Delivery Platform · NestJS · Microservices · Kafka · PostgreSQL · Redis</sub>
</p>
