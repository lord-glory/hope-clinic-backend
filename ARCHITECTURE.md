# Hope Clinic Backend - Architecture Documentation

## Overview

Hope Clinic Backend is built using the **Majestic Monolith** architecture pattern, which provides the flexibility to scale into microservices when needed.

## Architecture Principles

1. **Modularity**: Each feature is a self-contained module
2. **Scalability**: Can grow horizontally and vertically
3. **Maintainability**: Clear separation of concerns
4. **Testability**: Easy to test individual components
5. **Flexibility**: Can be split into microservices later

## Directory Structure

\`\`\`
src/
├── core/                          # Infrastructure layer
│   ├── logger/                   # Logging service
│   ├── storage/                  # File storage (MinIO)
│   ├── notifications/            # SMS, Email, Push
│   ├── file-generator/           # PDF generation
│   ├── qr-code/                  # QR code generation
│   └── core.module.ts
│
├── common/                        # Shared utilities
│   ├── decorators/               # @Public, @Roles, @AuthUser
│   ├── filters/                  # Exception filters
│   ├── interceptors/             # Request/response interceptors
│   ├── guards/                   # Auth, Roles, Owner guards
│   ├── pipes/                    # Validation pipes
│   ├── types/                    # TypeScript interfaces
│   ├── utils/                    # Helper functions
│   └── pagination/               # Pagination DTO
│
├── modules/                       # Feature modules
│   ├── auth/                     # Authentication
│   ├── user/                     # User management
│   ├── patient/                  # Patient management
│   ├── consultation/             # Appointments & consultations
│   ├── pharmacy/                 # Prescriptions & medicines
│   ├── laboratory/               # Lab tests (optional for MVP)
│   ├── billing/                  # Invoicing & payments
│   └── dashboard/                # Analytics & statistics
│
├── config/                        # Configuration
│   ├── database.config.ts
│   ├── redis.config.ts
│   └── jwt.config.ts
│
├── database/                      # Database management
│   ├── migrations/
│   ├── seeds/
│   └── scripts/
│
├── app.module.ts                 # Root module
└── main.ts                       # Application entry point
\`\`\`

## Module Architecture

Each feature module follows this pattern:

\`\`\`
module/
├── controllers/                  # HTTP request handlers
├── services/                     # Business logic
├── entities/                     # Database models
├── dto/                          # Data transfer objects
├── processors/                   # Queue processors (if needed)
├── guards/                       # Module-specific guards
├── module.ts                     # Module definition
└── [module].spec.ts             # Tests
\`\`\`

## Data Flow

\`\`\`
Request
  ↓
[Middleware] - CORS, Helmet
  ↓
[Guard] - JwtAuthGuard, RolesGuard
  ↓
[Controller] - Route handler
  ↓
[Pipe] - Validation
  ↓
[Service] - Business logic
  ↓
[Repository/Database] - Data access
  ↓
[Response] - Send to client
\`\`\`

## Database Schema

### Core Tables

- **users** - System users
- **patients** - Patient information
- **medical_records** - Consultation notes
- **vital_signs** - Patient vitals
- **allergies** - Patient allergies

### Clinical Tables

- **consultations** - Doctor-patient consultations
- **appointments** - Scheduled appointments
- **prescriptions** - Medicine prescriptions
- **medicines** - Medicine catalog
- **medicine_stock** - Inventory tracking

### Financial Tables

- **invoices** - Patient invoices
- **invoice_items** - Invoice line items
- **payments** - Payment records
- **insurance** - Insurance plans
- **tariff_items** - Service pricing

## Cache Strategy

### Redis Caching Layers

1. **Patient Data** (TTL: 1 hour)
   - Patient profile
   - Allergy information
   - Medical records

2. **Consultation Data** (TTL: 30 minutes)
   - Doctor schedule
   - Appointment availability

3. **Tariff & Pricing** (TTL: 24 hours)
   - Service prices
   - Medicine costs

4. **Session Data** (TTL: 7 days)
   - User sessions
   - Refresh tokens

## Queue Architecture

### Bull Queues

1. **consultation-queue**
   - Prescription notifications
   - Status change alerts

2. **pharmacy-queue**
   - PDF generation
   - Stock alerts

3. **billing-queue**
   - Invoice PDF generation
   - Payment reminders

## Security Layers

1. **Authentication** - JWT tokens with refresh mechanism
2. **Authorization** - Role-based access control
3. **Validation** - Request DTO validation
4. **Encryption** - Password hashing (bcrypt)
5. **Logging** - Audit trail for sensitive operations
6. **Rate Limiting** - (Optional) Prevent API abuse

## Scaling Path to Microservices

When the monolith needs to scale, these modules can become independent services:

\`\`\`
Monolith → Microservices

auth-service
patient-service
consultation-service
pharmacy-service
billing-service
notification-service
file-service
\`\`\`

### Migration Strategy

1. Extract service module
2. Create separate database
3. Add API gateway (Kong, Traefik)
4. Implement service discovery
5. Set up message broker (RabbitMQ, Kafka)
6. Deploy independently

## Deployment Architecture

\`\`\`
Client
  ↓
Load Balancer (Nginx/HAProxy)
  ↓
[API Server 1] [API Server 2] [API Server 3]
  ↓           ↓              ↓
Database Cluster (PostgreSQL)
  ↓
Cache Layer (Redis Cluster)
  ↓
File Storage (MinIO / S3)
\`\`\`

## Performance Optimization

1. **Database**
   - Connection pooling
   - Query optimization
   - Proper indexing

2. **Caching**
   - Redis for hot data
   - Cache warming strategies
   - Invalidation policies

3. **Async Operations**
   - Bull queues for long-running tasks
   - Background workers

4. **API**
   - Pagination for large datasets
   - Field filtering
   - Response compression

## Monitoring & Observability

- **Logging**: Structured logs to ELK or Datadog
- **Tracing**: Distributed tracing for debugging
- **Metrics**: Prometheus metrics collection
- **Alerting**: Alerts for critical failures

---

See README.md and DEPLOYMENT.md for more information.
