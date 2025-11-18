# Hope Clinic Backend - Deployment Guide

## Quick Start with Docker

### Using Docker Compose (Recommended for Development)

\`\`\`bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f app

# Stop services
docker-compose down
\`\`\`

All services are automatically healthy-checked and will restart if they fail.

## Production Deployment

### Option 1: Vercel (Recommended)

1. Connect your GitHub repository to Vercel
2. Set environment variables in Vercel dashboard
3. Deploy:
   \`\`\`bash
   vercel deploy --prod
   \`\`\`

### Option 2: Docker on VPS

1. Build image:
   \`\`\`bash
   docker build -t hope-clinic-api:v1.0.0 .
   \`\`\`

2. Push to registry:
   \`\`\`bash
   docker tag hope-clinic-api:v1.0.0 myregistry/hope-clinic-api:v1.0.0
   docker push myregistry/hope-clinic-api:v1.0.0
   \`\`\`

3. Deploy with docker-compose in production:
   \`\`\`yaml
   version: '3.8'
   services:
     app:
       image: myregistry/hope-clinic-api:v1.0.0
       ports:
         - "3000:3000"
       environment:
         NODE_ENV: production
         DATABASE_HOST: postgres-prod
       depends_on:
         - postgres-prod
       restart: always
     
     postgres-prod:
       image: postgres:16
       environment:
         POSTGRES_PASSWORD: \${DB_PASSWORD}
       volumes:
         - postgres_data:/var/lib/postgresql/data
       restart: always
   \`\`\`

### Environment Variables (Production)

\`\`\`
NODE_ENV=production
PORT=3000
DATABASE_HOST=<production-db-host>
DATABASE_PORT=5432
DATABASE_USER=postgres
DATABASE_PASSWORD=<strong-password>
DATABASE_NAME=hope_clinic
MONGO_URI=<mongodb-production-uri>
REDIS_HOST=<redis-host>
REDIS_PORT=6379
REDIS_PASSWORD=<redis-password>
JWT_SECRET=<strong-random-secret>
JWT_REFRESH_SECRET=<another-strong-secret>
CORS_ORIGIN=https://yourdomain.com
\`\`\`

## Database Backups

### PostgreSQL Backup

\`\`\`bash
# Backup
pg_dump -h localhost -U postgres -d hope_clinic > backup.sql

# Restore
psql -h localhost -U postgres -d hope_clinic < backup.sql
\`\`\`

### MongoDB Backup

\`\`\`bash
mongodump --uri=mongodb://localhost:27017/hope-clinic
\`\`\`

## Monitoring & Logs

\`\`\`bash
# View application logs
docker-compose logs -f app

# View database logs
docker-compose logs -f postgres

# Performance monitoring
docker stats

# Health check
curl http://localhost:3000/health
\`\`\`

## Troubleshooting

### Database Connection Issues
- Check DATABASE_HOST is correct
- Verify PostgreSQL is running
- Check credentials in .env

### Redis Connection Issues
- Verify Redis is running on correct port
- Check REDIS_HOST and REDIS_PORT

### MinIO Connection Issues
- Verify MinIO service is running
- Check MINIO_ENDPOINT is accessible
- Ensure bucket permissions are correct

## Scale to Production

1. Use managed database services (AWS RDS, Google Cloud SQL)
2. Use managed Redis (AWS ElastiCache, Redis Cloud)
3. Use managed file storage (AWS S3, Google Cloud Storage)
4. Set up load balancer (Nginx, HAProxy)
5. Enable SSL/TLS certificates
6. Configure monitoring (Datadog, New Relic, Sentry)
7. Set up automated backups
8. Configure CDN for static assets

---

See README.md for more information.
