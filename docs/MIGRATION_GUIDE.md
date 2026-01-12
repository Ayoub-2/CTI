# CTI Dashboard - Migration Guide: Dev → Production

## Overview

This guide helps you transition from development to production deployment using the optimized setup.

---

## Phase 1: Preparation (30 minutes)

### 1.1 Review Optimization Changes
```bash
# Read these files in order:
1. OPTIMIZATION_COMPLETE.md      # (5 min) Overview
2. OPTIMIZATION_REPORT.md        # (10 min) Details
3. PRODUCTION_DEPLOYMENT.md      # (15 min) Full guide
```

### 1.2 Verify Prerequisites
```bash
# Ensure you have:
- Docker 24.0+
- 16GB RAM available
- 60GB storage available
- Access to clone repository

# Verify
docker --version
docker ps
```

### 1.3 Backup Current Dev Environment
```bash
# If running development setup
docker-compose -f docker-compose.dev.yml down -v

# Archive development data if needed
# Your development databases are for testing only
```

---

## Phase 2: Environment Setup (15 minutes)

### 2.1 Get Production Files
```bash
# Ensure you have these new production files:
✅ docker-compose.prod.yml       # Production orchestration
✅ Dockerfile.prod               # Production build
✅ .env.prod.template            # Production secrets
✅ k8s-deployment.yaml           # Kubernetes (optional)
✅ PRODUCTION_DEPLOYMENT.md      # Full guide
✅ PRODUCTION_QUICKSTART.md      # Quick reference

# Check
ls -la docker-compose.prod.yml Dockerfile.prod .env.prod.template
```

### 2.2 Create Production Secrets
```bash
# Generate secure keys
EXPORT SECRET_KEY=$(openssl rand -hex 32)
EXPORT API_KEY=$(openssl rand -hex 32)

# Save temporarily (delete after next step)
echo $SECRET_KEY > temp_secret.txt
echo $API_KEY > temp_api.txt
```

### 2.3 Configure .env.prod
```bash
# Copy template
cp .env.prod.template .env.prod

# Generate strong passwords
EXPORT DB_PASS=$(openssl rand -hex 16)
EXPORT OS_PASS=$(openssl rand -hex 16)
EXPORT NEO4J_PASS=$(openssl rand -hex 16)

# Edit .env.prod with your favorite editor
# Update these values:
#   SECRET_KEY=<from temp_secret.txt>
#   API_KEY=<from temp_api.txt>
#   DB_PASSWORD=<from DB_PASS>
#   OPENSEARCH_PASSWORD=<from OS_PASS>
#   NEO4J_PASSWORD=<from NEO4J_PASS>
#   GRAFANA_PASSWORD=<strong-password>

# Verify .env.prod is NOT in git
echo ".env.prod" >> .gitignore
git add .gitignore

# Clean up temp files
rm temp_secret.txt temp_api.txt
```

### 2.4 Verify Environment File
```bash
# Check required variables are set
grep -E "^[A-Z_]+=" .env.prod | wc -l
# Should show at least 8 variables

# Never commit this file!
git status .env.prod
# Should show: not in git
```

---

## Phase 3: Build Production Images (10 minutes)

### 3.1 Build API Image
```bash
# Build optimized image
docker build -f Dockerfile.prod -t cti-api:1.0.0 .

# This uses multi-stage build:
# Stage 1: Builder (builds dependencies)
# Stage 2: Runtime (only runtime needed)

# Monitor build
# Final image should be ~280MB
```

### 3.2 Verify Image Size
```bash
# Check image sizes
docker images | grep cti

# Expected:
# cti-api    1.0.0    ...    280MB    (production)
```

### 3.3 Tag for Registry (Optional)
```bash
# If using Docker Registry/Hub
docker tag cti-api:1.0.0 your-registry.com/cti-api:1.0.0
docker push your-registry.com/cti-api:1.0.0

# Update docker-compose.prod.yml
# Change: image: cti-api:${VERSION:-1.0.0}
# To: image: your-registry.com/cti-api:${VERSION:-1.0.0}
```

---

## Phase 4: Staging Deployment (20 minutes)

### 4.1 Start Production Services
```bash
# Load environment variables
export $(cat .env.prod | xargs)

# Start all services
docker-compose -f docker-compose.prod.yml up -d

# Wait for services to initialize (30-60 seconds)
sleep 60
```

### 4.2 Verify All Services Running
```bash
# Check container status
docker-compose -f docker-compose.prod.yml ps

# Expected output:
# SERVICE           STATUS
# postgres          Up, healthy
# redis             Up, healthy
# opensearch        Up, healthy
# neo4j             Up, healthy
# api               Up, healthy
# celery-worker     Up
# prometheus        Up
# grafana           Up
```

### 4.3 Run Health Checks
```bash
# API health
curl http://localhost:8000/health
# Expected: {"status":"healthy"}

# PostgreSQL
docker exec cti-postgres psql -U cti_user -d cti_db -c "SELECT 1;"
# Expected: output OK

# Redis
docker exec cti-redis redis-cli ping
# Expected: PONG

# OpenSearch
curl -u admin:${OPENSEARCH_PASSWORD} https://localhost:9200 --insecure | jq .
# Expected: JSON with version

# Neo4j
curl http://localhost:7474/ -I
# Expected: 200 OK
```

### 4.4 Verify API Functionality
```bash
# Test API endpoint
curl -X GET http://localhost:8000/health -H "Authorization: Bearer ${API_KEY}"

# Test database connection
curl -X POST http://localhost:8000/indicators \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${API_KEY}" \
  -d '{"type":"ip","value":"192.168.1.1","confidence":85}'
```

---

## Phase 5: Monitoring Setup (15 minutes)

### 5.1 Access Grafana
```bash
# Open Grafana
open http://localhost:3000
# Or: Start-Process "http://localhost:3000"

# Login
Username: admin
Password: (from .env.prod GRAFANA_PASSWORD)

# Change default password
Menu → Administration → Users → Select admin → Set password
```

### 5.2 Configure Prometheus Datasource
```bash
# In Grafana:
1. Configuration → Data Sources
2. Add Prometheus
3. URL: http://prometheus:9090
4. Click "Save & Test"

# Verify metrics available
Dashboard → Explore → Prometheus
Run query: up
```

### 5.3 Import Dashboards
```bash
# In Grafana:
1. Dashboard → Create → Import
2. Import ID: 1860 (Node Exporter)
3. Select Prometheus datasource
4. Click Import

# Create custom dashboards for CTI metrics:
- API request rate
- Response time
- Database connections
- Task queue depth
- Error rate
```

### 5.4 Create Alerts
```bash
# Example alerts to set up:
- High API error rate (>5%)
- High database connections (>180)
- High memory usage (>80%)
- High CPU usage (>70%)
- Task queue backlog (>1000)
- Disk space low (<10%)
```

---

## Phase 6: Backup Configuration (15 minutes)

### 6.1 Test PostgreSQL Backup
```bash
# Manual backup
docker exec cti-postgres pg_dump -U cti_user cti_db > backup_$(date +%Y%m%d_%H%M%S).sql

# Verify backup created
ls -lah backup_*.sql

# Test restore
docker exec -i cti-postgres psql -U cti_user cti_db < backup_20260112_100000.sql
```

### 6.2 Test Redis Backup
```bash
# Force Redis save
docker exec cti-redis redis-cli BGSAVE

# Verify AOF file exists (automatic persistence)
docker exec cti-redis redis-cli LASTSAVE

# Expected: Unix timestamp
```

### 6.3 Create Backup Script
```bash
# Create backup-prod.sh
#!/bin/bash
BACKUP_DIR="/backups"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

# PostgreSQL
docker exec cti-postgres pg_dump -U cti_user cti_db > $BACKUP_DIR/postgres_$TIMESTAMP.sql

# Redis (automatic via AOF)
# Just ensure /backups volume is mapped

# OpenSearch
# Snapshot created automatically

echo "Backup completed at $TIMESTAMP"

# Schedule with cron (daily at 2 AM)
# 0 2 * * * /path/to/backup-prod.sh
```

### 6.4 Test Recovery Procedure
```bash
# Simulate data loss and recovery
docker-compose -f docker-compose.prod.yml down

# Delete a volume (simulate disaster)
docker volume rm cti_postgres_data

# Restore
docker-compose -f docker-compose.prod.yml up -d postgres
docker exec -i cti-postgres psql -U cti_user cti_db < backup_20260112_100000.sql

# Verify recovery successful
curl http://localhost:8000/health
```

---

## Phase 7: Performance Baseline (10 minutes)

### 7.1 Document Baseline Metrics
```bash
# Record initial state
docker stats --no-stream

# Expected (per service):
# postgresql:    ~400-600MB, 5-10% CPU
# redis:         ~100-200MB, 2-5% CPU
# opensearch:    ~600-800MB, 10-15% CPU
# neo4j:         ~700-900MB, 5-10% CPU
# api:           ~200-300MB, 5-10% CPU

# Total: ~2.5-3GB, 30-50% CPU average
```

### 7.2 Baseline API Performance
```bash
# API response time (100 requests)
for i in {1..100}; do 
  curl -s -o /dev/null -w "%{time_total}\n" http://localhost:8000/health
done | awk '{sum+=$1; sumsq+=$1*$1} END {print "avg:", sum/NR, "stddev:", sqrt(sumsq/NR-(sum/NR)^2)}'

# Expected: avg ~0.05-0.10 seconds
```

### 7.3 Database Query Performance
```bash
# Query timing
docker exec cti-postgres psql -U cti_user -d cti_db -c "EXPLAIN ANALYZE SELECT * FROM indicators LIMIT 10;"

# Expected: <100ms for simple queries
```

### 7.4 Graph Query Performance
```bash
# Neo4j query
docker exec -e NEO4J_AUTH=none cti-neo4j cypher-shell "MATCH (n) RETURN count(n);"

# Expected: <500ms
```

### 7.5 Save Baseline
```bash
# Create baseline.txt with:
Date: 2026-01-12
API Response: 75ms avg
DB Query: 50ms
Graph Query: 300ms
Memory: 2.5GB
CPU: 35%
Disk: 20GB used

# Use for future comparison
```

---

## Phase 8: Production Hardening (20 minutes)

### 8.1 Disable Debug Mode
```bash
# In .env.prod, ensure:
DEBUG=false
ENVIRONMENT=production
LOG_LEVEL=info
```

### 8.2 Setup Reverse Proxy (Nginx)
```nginx
# Create nginx.conf
upstream cti_api {
    server api:8000;
}

server {
    listen 443 ssl http2;
    server_name cti.example.com;
    
    ssl_certificate /etc/ssl/cert.pem;
    ssl_certificate_key /etc/ssl/key.pem;
    
    # SSL configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    # Security headers
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
    
    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=100r/m;
    limit_req zone=api_limit burst=20 nodelay;
    
    location / {
        proxy_pass http://cti_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 8.3 Firewall Rules
```bash
# Allow only necessary ports
# 443 (HTTPS) - From anywhere
# 22 (SSH) - From admin IPs only
# Block all others

# Example for ufw:
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp from 10.0.0.0/8
ufw allow 443/tcp
ufw enable
```

### 8.4 Disable Unnecessary Services
```bash
# In docker-compose.prod.yml
# Comment out if not needed:
# - Neo4j Browser (if internal only): remove port 7474
# - Prometheus (if not using): comment out service
# - Grafana (if using external): comment out service

# Only expose API port 8000 publicly
```

### 8.5 Set Resource Quotas
```bash
# Ensure all containers have limits
# Already configured in docker-compose.prod.yml

# Verify:
docker-compose -f docker-compose.prod.yml config | grep -A 3 "resources:"
```

---

## Phase 9: Documentation (10 minutes)

### 9.1 Create Deployment Runbook
```markdown
# Production Deployment Runbook

## Quick Start
1. Edit .env.prod with credentials
2. docker-compose -f docker-compose.prod.yml up -d
3. Verify all services healthy
4. Access Grafana at https://cti.example.com:3000

## Services
- API: https://cti.example.com
- Grafana: https://cti.example.com:3000
- Neo4j: Internal only

## Emergency Procedures
- Service down: docker-compose restart [service]
- Database issue: See backup/recovery procedures
- High memory: Scale up or check logs

## Contact
DevOps: devops@example.com
```

### 9.2 Document Access Procedures
```markdown
# Access Control

## API Users
- API Key: Store in password manager
- Rate Limit: 100 req/min per IP

## Monitoring (Grafana)
- URL: https://cti.example.com:3000
- User: admin
- Password: (stored securely)

## Database Access (DBA only)
- PostgreSQL: localhost:5432 (SSH tunnel)
- Command: psql -h localhost -U cti_user -d cti_db

## SSH Access
- Hostname: cti-prod.example.com
- User: cti-admin
- Key: (stored securely)
```

### 9.3 Document Incident Response
```markdown
# Incident Response Procedures

## API not responding
1. Check container status: docker ps
2. View logs: docker logs cti-api
3. Restart if needed: docker restart cti-api

## Database down
1. Check PostgreSQL: docker logs cti-postgres
2. Restart: docker restart cti-postgres
3. If still failing, restore from backup

## Out of disk space
1. Check: df -h
2. Clean old backups: rm /backups/old*.sql
3. Clean Docker: docker system prune -a

## Performance degradation
1. Check metrics: Grafana dashboard
2. Check slow queries: postgresql logs
3. Consider scaling up or optimization
```

---

## Phase 10: Go-Live (30 minutes)

### 10.1 Final Health Check
```bash
# Run complete health check
./scripts/health-check.sh

# Or manually:
docker-compose -f docker-compose.prod.yml ps
curl http://localhost:8000/health
psql -h localhost -U cti_user -d cti_db -c "SELECT version();"
redis-cli ping
curl http://localhost:9090/-/healthy
```

### 10.2 Announce Production Ready
```bash
# Team notification
Subject: CTI Dashboard v1.0.0 Live
To: team@example.com

Message:
The CTI Dashboard is now in production.

API: https://cti.example.com
Monitoring: https://cti.example.com:3000
Status: All services healthy

Documentation: [link]
Support: [contact]
```

### 10.3 Begin Monitoring
```bash
# Daily checks
1. Review Grafana alerts
2. Check error rate
3. Monitor disk space
4. Verify backups completed

# Weekly
1. Review performance trends
2. Update capacity planning
3. Check security logs

# Monthly
1. Review cost optimization
2. Plan upgrades
3. Update documentation
```

### 10.4 Schedule Regular Tasks
```bash
# Cron jobs to set up:

# Daily backup (2 AM)
0 2 * * * /home/cti-admin/scripts/backup-prod.sh

# Weekly cleanup (Sunday 3 AM)
0 3 * * 0 /home/cti-admin/scripts/cleanup-prod.sh

# Monthly security scan (1st of month, 1 AM)
0 1 1 * * /home/cti-admin/scripts/security-scan.sh

# Database maintenance (Wednesday 4 AM)
0 4 * * 3 /home/cti-admin/scripts/db-maintenance.sh
```

---

## Rollback Procedure (If Needed)

### 10.5 Emergency Rollback
```bash
# If production has critical issue:

# 1. Assess situation
docker-compose -f docker-compose.prod.yml ps
docker logs cti-api | tail -50

# 2. Immediate mitigation
# Option A: Restart service
docker-compose -f docker-compose.prod.yml restart api

# Option B: Rollback image
docker-compose -f docker-compose.prod.yml down
# Edit docker-compose.prod.yml: change cti-api:1.0.1 to cti-api:1.0.0
docker-compose -f docker-compose.prod.yml up -d

# 3. Restore database if needed
docker-compose -f docker-compose.prod.yml down
docker volume rm cti_postgres_data
docker-compose -f docker-compose.prod.yml up -d postgres
docker exec -i cti-postgres psql -U cti_user cti_db < backup_20260112_100000.sql

# 4. Verify recovery
curl http://localhost:8000/health
```

---

## Migration Checklist

### Preparation ✅
- [ ] Read all documentation
- [ ] Backup development environment
- [ ] Verify prerequisites (Docker, RAM, storage)

### Setup ✅
- [ ] Copy production files
- [ ] Generate secure credentials
- [ ] Configure .env.prod

### Build & Deploy ✅
- [ ] Build Docker image
- [ ] Start production services
- [ ] Verify all services healthy

### Testing ✅
- [ ] Run health checks
- [ ] Test API endpoints
- [ ] Verify database connectivity
- [ ] Test data ingestion

### Monitoring ✅
- [ ] Access Grafana
- [ ] Configure alerts
- [ ] Verify metrics collection

### Hardening ✅
- [ ] Set up reverse proxy
- [ ] Configure firewall
- [ ] Disable debug mode
- [ ] Enable SSL/TLS

### Documentation ✅
- [ ] Create runbooks
- [ ] Document procedures
- [ ] Set up incident response

### Go-Live ✅
- [ ] Final health check
- [ ] Announce production ready
- [ ] Begin regular monitoring
- [ ] Schedule maintenance tasks

---

## Support

### Issues During Migration

**Question:** How do I handle existing data?
**Answer:** Development data is for testing. Start fresh in production.

**Question:** Can I use development docker-compose with .env.prod?
**Answer:** No. Use docker-compose.prod.yml for production.

**Question:** How do I scale horizontally?
**Answer:** Use docker-compose with scale, or deploy to Kubernetes.

**Question:** How do I upgrade?
**Answer:** Build new image, update docker-compose.prod.yml, restart services.

### Contact
- Documentation: See PRODUCTION_DEPLOYMENT.md
- Issues: Check docker logs
- Support: Contact DevOps team

---

**Congratulations!** Your CTI Dashboard is now production-ready! 🚀

---

**Last Updated:** January 12, 2026  
**Version:** 1.0.0
