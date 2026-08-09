# PinkPhone

PinkPhone is a full-stack phone retail platform consisting of a customer-facing storefront and an internal administration portal. It supports the complete retail lifecycle: catalog management, checkout, stock reservation, fulfillment, shipment tracking, purchasing, inventory operations, customer care, and role-based access control.

## Highlights

- Customer storefront with product browsing, brand filtering, variants, cart, vouchers, checkout, orders, wishlist, and account pages.
- Variant-aware catalog: colour, storage, prices, images, SKU, warranty duration, and availability.
- Inventory tracked per warehouse and per product variant, with on-hand, reserved, and available quantities.
- Order reservation flow to prevent overselling: checkout reserves stock; cancellation or payment failure releases it.
- Admin portal for products, variants, brands, categories, banners, vouchers, orders, payments, refunds, shipments, warehouses, purchase orders, suppliers, customer care, staff, roles, permissions, notifications, audit logs, settings, and support content.
- Shipment lifecycle synchronization with order status.
- MySQL schema versioning and seed data through Flyway migrations.
- JWT authentication and permission-based access control.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Ant Design, React Query |
| Backend | Java 21, Spring Boot 3, Spring Security, Spring Data JPA, Hibernate |
| Database | MySQL 8, Flyway |
| Supporting services | Redis, SMTP email, Cloudinary integration |
| API documentation | OpenAPI / Swagger UI |

## Repository Structure

```text
PHONE_STORE_APP/
├── frontend/                        # React + Vite application
├── backend/                         # Spring Boot REST API
│   └── src/main/resources/db/migration/  # Flyway migrations and seed data
├── docs/                            # Project documentation
└── README.md
```

## Prerequisites

- Node.js 20 or newer
- npm 10 or newer
- JDK 21
- MySQL 8
- Redis (required when Redis-backed features are enabled)
- Git

## Environment Configuration

Create `backend/.env` from [`backend/.env.example`](backend/.env.example) and supply local values.

```env
DB_URL=jdbc:mysql://localhost:3306/phone_store?useSSL=false&allowPublicKeyRetrieval=true&createDatabaseIfNotExist=true
DB_USERNAME=root
DB_PASSWORD=your_password

REDIS_HOST=localhost
REDIS_PORT=6379

JWT_SECRET=replace_with_a_long_random_secret_of_at_least_32_characters
JWT_EXPIRATION_MS=3600000
SPRING_PROFILES_ACTIVE=dev

MAIL_USERNAME=your_email@example.com
MAIL_PASSWORD=your_mail_app_password
```

Never commit real passwords, JWT secrets, or SMTP credentials. The tracked `.env.example` files should contain placeholders only.

## Run Locally

### 1. Start MySQL and Redis

Make sure the database server is running. The default connection creates the `phone_store` database when permitted by the MySQL account. Start Redis if it is part of your local configuration.

### 2. Start the backend

```bash
cd backend
./gradlew bootRun
```

On Windows PowerShell:

```powershell
cd backend
.\gradlew.bat bootRun
```

The API starts at `http://localhost:8080`. Flyway automatically applies pending migrations and seed data on startup.

### 3. Start the frontend

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

The storefront starts at `http://localhost:5173`. Vite proxies `/api` requests to `http://localhost:8080` in local development.

## Useful URLs

| Service | URL |
| --- | --- |
| Storefront / Admin portal | `http://localhost:5173` |
| REST API | `http://localhost:8080/api/v1` |
| Swagger UI | `http://localhost:8080/swagger-ui/index.html` |
| Health endpoint | `http://localhost:8080/actuator/health` |

## Core Business Flows

### Checkout and stock reservation

```text
Customer checkout
  → validate available stock
  → create order
  → reserve stock in a warehouse
  → payment / admin confirmation
  → fulfillment and shipment
```

Reservations are released when an order is cancelled, payment fails, or a reservation expires. This keeps `available = on hand - reserved` accurate and prevents overselling.

### Fulfillment and shipment

```text
Order processing → shipment created → packing → shipped / in transit → delivered
```

Order status is synchronized from shipment status. A delivered shipment completes the related order.

### Purchase order and inventory receipt

```text
Supplier + destination warehouse + variant quantities
  → purchase order
  → receive goods
  → increase warehouse on-hand stock
  → create stock-ledger records
```

### Warranty and after-sales

```text
Completed order → warranty certificate for each sold device/IMEI
  → customer claim → received → inspection → repair / waiting parts
  → completed, rejected, or cancelled
```

## Roles and Permissions

The backend enforces permissions; the frontend sidebar is also tailored to the current role. Typical roles include:

| Role | Primary responsibilities |
| --- | --- |
| Administrator | Full system access and configuration |
| Warehouse Manager | Warehouses, purchasing, stock, ledger, shipment fulfillment |
| Store Manager | Orders, customers, after-sales operations |
| Marketing | Catalog presentation, brands, banners, and promotions |

The permission catalogue is documented in [`docs/RBAC_PERMISSION_CATALOG.md`](docs/RBAC_PERMISSION_CATALOG.md).

## Database Migrations and Seed Data

- All schema changes and seed data live in `backend/src/main/resources/db/migration`.
- Use the Flyway naming convention: `V<number>__short_description.sql`.
- Do not rename or edit a migration that has already been applied to a shared database.
- Create a new migration for every schema correction or additional seed dataset.

## Test and Build

### Frontend

```bash
cd frontend
npm run build
npm run lint
```

### Backend

```bash
cd backend
./gradlew compileJava
./gradlew test
```

On Windows, replace `./gradlew` with `.\gradlew.bat`.

## Manual Verification Checklist

- Browse a product, switch its variant, and check stock by warehouse.
- Add a product to the cart and apply an active voucher.
- Create an order and confirm that stock becomes reserved.
- Create a shipment, move it through delivery, and confirm that the order becomes completed.
- Create and receive a purchase order, then verify the warehouse balance and stock ledger.
- Sign in with different roles and verify that API access and sidebar items match permissions.

## Contribution Guidelines

- Use descriptive branches such as `feature/inventory-ledger` or `fix/checkout-reservation`.
- Keep frontend and backend changes focused on one business concern per pull request.
- Do not commit `.env`, logs, `node_modules`, generated build output, or local test databases.
- Add or update Flyway migrations whenever persistent data structure or seed data changes.
- Run the relevant build and test commands before opening a pull request.

## Roadmap

- Production integrations for payment providers and shipping carriers.
- Automatic warranty certificate generation when an order is completed.
- Cloud-hosted product media and document uploads.
- Expanded operational dashboards and reporting.
- End-to-end and API integration test coverage.

