# Banking System API

A RESTful **Banking System API** built with **Java**, **Spring Boot**, **MySQL**, and **JWT**, designed around transactional integrity, concurrency control, idempotent money transfers, and auditable account activity.

---

## Features

* **Authentication & Authorization**
  * User registration and login with **BCrypt** password hashing
  * Stateless **JWT** authentication and role-based access control (`USER`, `ADMIN`)
  * Refresh token rotation / revocation support
* **Account Lifecycle Management**
  * Create savings and checking accounts with unique account numbers
  * Enforce account states (`ACTIVE`, `FROZEN`, `CLOSED`)
  * Fetch account balances, details, and paginated statements
* **Safe Money Movement**
  * Atomic fund transfers wrapped in `@Transactional` database transactions
  * Deposit and withdrawal endpoints with validation and balance checks
  * **Idempotency-Key** header support to prevent duplicate debits/credits on client retries
  * Concurrency control (pessimistic locking `@Lock(LockModeType.PESSIMISTIC_WRITE)` or optimistic locking `@Version`) to prevent race conditions and overdrafts
* **Auditable Transaction History**
  * Append-only ledger/transaction records with timestamps, reference IDs, statuses (`PENDING`, `COMPLETED`, `FAILED`), and balance snapshots
  * Filterable and paginated statement queries (`Pageable`)
* **Developer Experience & Reliability**
  * DTO validation via `jakarta.validation`
  * Centralized error handling with `@ControllerAdvice`
  * Interactive API documentation (Swagger / OpenAPI)

---

## Tech Stack

* **Language & Framework:** Java 17+, Spring Boot, Spring Web, Spring Data JPA, Spring Security
* **Database:** MySQL 8+
* **Security:** JWT (`jjwt` / Spring Security OAuth2 Resource Server), BCrypt
* **Testing & Tooling:** JUnit 5, Mockito, Testcontainers / Test DB, Docker & Docker Compose, Maven / Gradle

---

## High-Level Architecture

```text
Client (Web / Mobile / Postman)
        │
        ▼
┌───────────────────────────────┐
│  Spring Security (JWT Filter) │
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│     REST Controllers (DTOs)   │
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│ Service Layer (@Transactional)│
│ • Idempotency check           │
│ • Locking & balance checks    │
│ • Ledger recording            │
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│   Spring Data JPA / MySQL     │
└───────────────────────────────┘
```

---

## Core Database Schema (Overview)

* `users`: user credentials, roles, and account metadata
* `accounts`: account number, owner reference, account type, currency, balance, status, and lock/version fields
* `transactions` (`ledger_entries`): immutable records of deposits, withdrawals, and transfers (`debit_account_id`, `credit_account_id`, amount, status, reference ID, timestamp)
* `idempotency_keys`: stored request keys, payload/endpoint hash, response status/body, and expiration timestamps

---

## API Endpoints (Planned / Implemented)

### Auth
* `POST /api/v1/auth/register` — Register a new user
* `POST /api/v1/auth/login` — Authenticate and receive JWT token(s)

### Accounts
* `POST /api/v1/accounts` — Create a new bank account
* `GET /api/v1/accounts` — List accounts for the authenticated user
* `GET /api/v1/accounts/{accountNumber}` — Get account details and current balance
* `PATCH /api/v1/accounts/{accountNumber}/status` — Update account status (e.g., `FROZEN`, `CLOSED`)

### Transactions
* `POST /api/v1/transactions/deposits` — Deposit funds into an account
* `POST /api/v1/transactions/withdrawals` — Withdraw funds from an account
* `POST /api/v1/transactions/transfers` — Transfer funds between accounts (supports `Idempotency-Key` header)
* `GET /api/v1/accounts/{accountNumber}/transactions` — Get paginated and filtered transaction history

---

## Getting Started

### Prerequisites

* **Java 17+**
* **Maven 3.8+** or **Gradle**
* **MySQL 8+** (or **Docker** / **Docker Compose**)

### 1. Clone the Repository

```bash
git clone [https://github.com/](https://github.com/)<your-username>/banking-system-api.git
cd banking-system-api
```

### 2. Configure Environment Variables

Set your database and JWT properties (via environment variables or `src/main/resources/application-local.yml`):

```bash
export DB_URL=jdbc:mysql://localhost:3306/banking_db
export DB_USERNAME=root
export DB_PASSWORD=your_mysql_password
export JWT_SECRET=replace_with_a_strong_base64_secret_key
export JWT_EXPIRATION_MS=86400000
```

### 3. Run with Docker Compose (Optional)

```bash
docker compose up --build
```

### 4. Run the Application Locally

```bash
./mvnw spring-boot:run
```

The API will be available at `http://localhost:8080` (and Swagger UI at `http://localhost:8080/swagger-ui.html` if enabled).

---

## Running Tests

```bash
./mvnw test
```

---

## Project Structure

```text
src/
├── main/
│   ├── java/com/example/banking/
│   │   ├── config/          # Security, JWT, OpenAPI configuration
│   │   ├── controller/      # REST controllers
│   │   ├── dto/             # Request and response DTOs
│   │   ├── entity/          # JPA entities
│   │   ├── exception/       # Custom exceptions & @ControllerAdvice
│   │   ├── repository/      # Spring Data JPA repositories
│   │   ├── security/        # JWT filter, token provider, UserDetailsService
│   │   └── service/         # Business logic, locking, idempotency, transactions
│   └── resources/
│       └── application.yml
└── test/
    └── java/com/example/banking/
```

---

## Future Improvements

* Double-entry accounting journal entries for every financial movement
* Outbox pattern or event publishing for notifications/audit logs
* Rate limiting and observability metrics (Spring Actuator + Prometheus)
