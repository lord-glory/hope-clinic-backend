# Hope Clinic - Backend API

Healthcare Management System Backend built with NestJS, TypeScript, PostgreSQL, MongoDB, Redis, and MinIO.

## Overview

Hope Clinic is a comprehensive healthcare management system designed for clinics in emerging markets (specifically Cameroon). It provides:

- **Patient Management**: Complete patient records, medical history, allergies tracking
- **Consultations**: Appointment scheduling, consultation management
- **Pharmacy**: Prescription management, medicine inventory, stock tracking
- **Laboratory**: Test requests and results management
- **Billing**: Invoice generation, payment tracking, insurance management
- **Dashboard**: Real-time statistics and analytics

## Architecture

The project follows **Majestic Monolith** architecture pattern, designed to scale into microservices.

### Project Structure

\`\`\`
src/
├── core/                    # Infrastructure modules (logger, storage, notifications)
├── common/                  # Shared utilities, decorators, pipes, filters
├── modules/                 # Feature modules
│   ├── auth/               # Authentication & Authorization
│   ├── user/               # User Management
│   ├── patient/            # Patient Management & Medical Records
│   ├── consultation/       # Appointments & Consultations
│   ├── pharmacy/           # Prescriptions & Medicines
│   ├── laboratory/         # Lab Tests (optional for MVP)
│   ├── billing/            # Invoices & Payments
│   └── dashboard/          # Statistics & Analytics
├── config/                 # Configuration files
├── database/               # Migrations and seeders
├── app.module.ts          # Main app module
└── main.ts                # Bootstrap

## Tech Stack

- **Framework**: NestJS 10 + TypeScript
- **Databases**:
  - PostgreSQL (relational data)
  - MongoDB (logs, archives)
  - Redis (caching, queues)
- **Storage**: MinIO (S3-compatible)
- **Message Queue**: Bull (Redis-based)
- **Authentication**: JWT with refresh tokens
- **Documentation**: Swagger/OpenAPI

## Getting Started

### Prerequisites

- Node.js 18+
- Docker & Docker Compose
- PostgreSQL 14+
- Redis 7+
- MinIO
- MongoDB

### Installation

1. Clone the repository:
   \`\`\`bash
   git clone https://github.com/hopeclinic/backend.git
   cd backend
   \`\`\`

2. Install dependencies:
   \`\`\`bash
   npm install
   \`\`\`

3. Start services with Docker Compose:
   \`\`\`bash
   docker-compose up -d
   \`\`\`

4. Copy environment file:
   \`\`\`bash
   cp .env.example .env
   \`\`\`

5. Run migrations:
   \`\`\`bash
   npm run migration:run
   \`\`\`

6. Start the application:
   \`\`\`bash
   npm run start:dev
   \`\`\`

7. Access API documentation:
   - Swagger: http://localhost:3000/api/docs
   - MinIO Admin: http://localhost:9001

### Environment Variables

See `.env.example` for all available configuration options.

## API Documentation

### Authentication

All endpoints except `/auth/*` and `/appointments` require JWT token in header:

\`\`\`
Authorization: Bearer <access-token>
\`\`\`

### Key Endpoints

#### Patients
- `POST /patients` - Register new patient
- `GET /patients` - List patients
- `GET /patients/:id` - Get patient details
- `GET /patients/phone/:phoneNumber` - Find by phone
- `GET /patients/number/:patientNumber` - Find by patient number

#### Consultations
- `POST /consultations` - Create consultation
- `GET /consultations` - List consultations
- `PATCH /consultations/:id/status` - Update status

#### Prescriptions
- `POST /prescriptions` - Create prescription
- `GET /prescriptions/patient/:patientId` - Get patient prescriptions
- `POST /prescriptions/:id/print` - Generate print-ready prescription

#### Invoices
- `POST /invoices` - Create invoice
- `GET /invoices` - List invoices
- `POST /payments` - Record payment

#### Dashboard
- `GET /dashboard/overview` - Get overview stats
- `GET /dashboard/revenue-stats` - Revenue trends
- `GET /dashboard/consultation-stats` - Consultation trends

## Security Features

- JWT authentication with refresh tokens
- Role-based access control (RBAC)
- Input validation & sanitization
- SQL injection prevention (TypeORM)
- CORS configuration
- Helmet security headers
- Row-level security ready

## Performance

- Redis caching for frequently accessed data
- Database query optimization
- Bull queues for async operations (SMS, email, PDF generation)
- Connection pooling
- Index optimization

## Deployment

### Docker

\`\`\`bash
# Build image
docker build -t hope-clinic-api:latest .

# Run container
docker run -p 3000:3000 --env-file .env hope-clinic-api:latest
\`\`\`

### Vercel / Cloud

\`\`\`bash
npm run build
npm run start:prod
\`\`\`

## Database Migrations

\`\`\`bash
# Generate migration
npm run migration:generate -- src/database/migrations/MigrationName

# Run migrations
npm run migration:run

# Revert migration
npm run migration:revert
\`\`\`

## Testing

\`\`\`bash
# Unit tests
npm run test

# Integration tests
npm run test:e2e

# Test coverage
npm run test:cov
\`\`\`

## Development

\`\`\`bash
# Start in watch mode
npm run start:dev

# Format code
npm run format

# Lint
npm run lint
\`\`\`

## Future Enhancements

- [ ] WebSocket for real-time notifications
- [ ] Laboratory module implementation
- [ ] Telemedicine integration
- [ ] AI-powered diagnostics
- [ ] Mobile app API expansion
- [ ] Multi-site management
- [ ] Advanced analytics & reporting
- [ ] Microservices migration path

## Contributing

1. Create a feature branch
2. Commit your changes
3. Push to the branch
4. Create a Pull Request

## License

MIT

## Support

For issues and support, please contact: support@hopeclinic.cm

---

**Hope Clinic** - Making healthcare accessible and efficient
