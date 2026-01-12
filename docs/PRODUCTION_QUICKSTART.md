# CTI Dashboard - Production Quick Start

## 5-Minute Deployment

### Prerequisites Check
```powershell
# On Windows
docker --version     # Should be 24.0+
docker ps           # Should not error

# On Linux/Mac
docker --version
docker ps
```

### Step 1: Setup (1 min)
```bash
# Clone repository
git clone https://github.com/your-org/cti-dashboard.git
cd cti-dashboard

# Copy environment template
cp .env.prod.template .env.prod

# Generate secure keys
EXPORT SECRET_KEY=$(openssl rand -hex 32)
EXPORT API_KEY=$(openssl rand -hex 32)

# Edit .env.prod and set strong passwords
# DB_PASSWORD: Generate with: openssl rand -hex 16
# OPENSEARCH_PASSWORD: Same
# NEO4J_PASSWORD: Same

# OR use script
./scripts/setup-secrets.sh  # Not yet created, can be added
```

### Step 2: Deploy (2 min)
```bash
# Start all services
docker-compose -f docker-compose.prod.yml up -d

# Wait for services to be healthy
docker-compose -f docker-compose.prod.yml ps

# Expected output: All services showing "Up" and healthy
```

### Step 3: Verify (2 min)
```bash
# Check API health
curl http://localhost:8000/health
# Expected: {"status":"healthy"}

# Check monitoring
docker-compose -f docker-compose.prod.yml ps
curl http://localhost:9090  # Prometheus

# View logs
docker-compose -f docker-compose.prod.yml logs api
```

---

## Deployment Checklist

### Pre-Deployment
- [ ] Docker installed and running
- [ ] 16GB RAM available
- [ ] 60GB storage available
- [ ] Ports 5432, 6379, 8000, 9090, 3000 available
- [ ] Clone/download project repository
- [ ] .env.prod created with strong passwords
- [ ] .env.prod NOT committed to git

### Deployment
- [ ] `docker-compose -f docker-compose.prod.yml up -d` executed
- [ ] All containers running: `docker ps`
- [ ] All containers healthy: `docker-compose -f docker-compose.prod.yml ps`
- [ ] API responding: `curl http://localhost:8000/health`

### Post-Deployment
- [ ] Databases initialized
- [ ] API accepting requests
- [ ] Monitoring accessible
- [ ] Logs being collected
- [ ] Backups scheduled

---

## File Structure

```
cti-dashboard/
├── docker-compose.prod.yml    # Production deployment
├── Dockerfile.prod            # Multi-stage build
├── .env.prod.template         # Environment variables
├── requirements.txt           # Python dependencies (30 packages)
├── main.py                    # FastAPI application
├── tasks.py                   # Celery tasks
├── k8s-deployment.yaml        # Kubernetes manifests
├── prometheus.yml             # Metrics config
├── PRODUCTION_DEPLOYMENT.md   # Full guide
└── OPTIMIZATION_REPORT.md     # Performance report
```

---

## Common Commands

### Deploy & Manage
```bash
# Start services
docker-compose -f docker-compose.prod.yml up -d

# Stop services
docker-compose -f docker-compose.prod.yml down

# View logs
docker-compose -f docker-compose.prod.yml logs -f

# Restart service
docker-compose -f docker-compose.prod.yml restart api

# Scale workers
docker-compose -f docker-compose.prod.yml up -d --scale celery-worker=5

# View resource usage
docker stats
```

### Database Access
```bash
# PostgreSQL
docker exec -it cti-postgres psql -U cti_user -d cti_db

# Redis
docker exec -it cti-redis redis-cli

# OpenSearch
curl -u admin:password https://localhost:9200 --insecure

# Neo4j Browser
# Access: http://localhost:7474
```

### Monitoring & Logs
```bash
# Prometheus (metrics)
curl http://localhost:9090/api/v1/targets

# Grafana (dashboards)
# Access: http://localhost:3000
# User: admin, Password: (from .env.prod)

# View API logs
docker-compose -f docker-compose.prod.yml logs api

# Real-time logs
docker-compose -f docker-compose.prod.yml logs -f api
```

---

## Troubleshooting

### Services Won't Start
```bash
# Check logs
docker-compose -f docker-compose.prod.yml logs

# Common issues:
# 1. Ports already in use
netstat -ano | findstr :8000

# 2. Insufficient memory
docker stats

# 3. Wrong credentials in .env.prod
docker-compose -f docker-compose.prod.yml down
# Fix .env.prod
docker-compose -f docker-compose.prod.yml up -d
```

### API Not Responding
```bash
# Check container
docker ps | grep cti-api

# Check logs
docker logs cti-api

# Check network
docker network inspect cti_cti-network

# Restart service
docker-compose -f docker-compose.prod.yml restart api
```

### Database Connection Error
```bash
# Check PostgreSQL health
docker-compose -f docker-compose.prod.yml logs postgres

# Test connection
docker exec cti-postgres psql -U cti_user -d cti_db -c "SELECT 1;"

# Check database exists
docker exec cti-postgres psql -U cti_user -l
```

### High Memory Usage
```bash
# Check which service is using memory
docker stats

# Increase container memory limit in docker-compose.prod.yml
resources:
  limits:
    memory: 2G

# Redeploy
docker-compose -f docker-compose.prod.yml down
docker-compose -f docker-compose.prod.yml up -d
```

---

## Health Checks

### All Services Running
```bash
docker-compose -f docker-compose.prod.yml ps

# Expected output:
# SERVICE              STATUS
# postgres             Up, healthy
# redis                Up, healthy
# opensearch           Up, healthy
# neo4j                Up, healthy
# api                  Up, healthy
# celery-worker        Up
# prometheus           Up
# grafana              Up
```

### API Responding
```bash
curl http://localhost:8000/health

# Expected: {"status":"healthy"}
```

### Database Accessible
```bash
# PostgreSQL
docker exec cti-postgres psql -U cti_user -d cti_db -c "SELECT version();"

# Redis
docker exec cti-redis redis-cli ping
# Expected: PONG

# OpenSearch
curl http://localhost:9200
# Expected: JSON response with version

# Neo4j
curl http://localhost:7474/browser/
# Expected: 200 OK
```

### Metrics Collecting
```bash
# Check Prometheus targets
curl http://localhost:9090/api/v1/targets | jq

# Check Grafana datasources
curl -u admin:password http://localhost:3000/api/datasources
```

---

## Performance Baseline

### Expected Performance (After Deployment)

| Metric | Value | Notes |
|--------|-------|-------|
| API Startup | 60-90s | Cold start |
| API Response | 50-100ms | Average latency |
| Database Query | 100-200ms | Simple queries |
| Graph Traversal | 400-800ms | 3-depth query |
| Throughput | 100+ req/s | Single API instance |
| Memory Usage | 6-9GB | All services combined |
| Disk Usage | 20-30GB | Initial state |

### Monitoring Dashboards

**Grafana** (http://localhost:3000)
- System Overview
- API Performance
- Database Health
- Task Queue Status
- Search Index Metrics

**Prometheus** (http://localhost:9090)
- HTTP request rates
- Response times
- Error rates
- Resource usage

---

## Update & Upgrade

### Update Docker Image
```bash
# Build new image
docker build -f Dockerfile.prod -t cti-api:1.1.0 .

# Stop old containers
docker-compose -f docker-compose.prod.yml down

# Update image in docker-compose.prod.yml
# VERSION=1.1.0

# Start new version
docker-compose -f docker-compose.prod.yml up -d
```

### Update Dependencies
```bash
# Modify requirements.txt
# Then rebuild
docker build -f Dockerfile.prod -t cti-api:1.1.0 . --no-cache

# Restart containers
docker-compose -f docker-compose.prod.yml restart
```

### Database Migration
```bash
# Backup first
docker exec cti-postgres pg_dump -U cti_user cti_db > backup.sql

# Run migration
docker exec cti-api alembic upgrade head

# Verify
docker-compose -f docker-compose.prod.yml logs api | grep migration
```

---

## Backup & Recovery

### Backup All Data
```bash
# PostgreSQL
docker exec cti-postgres pg_dump -U cti_user cti_db > postgres_$(date +%Y%m%d).sql

# Redis (automatic, check /data directory)
docker exec cti-redis redis-cli BGSAVE

# OpenSearch (create snapshot)
curl -X PUT "localhost:9200/_snapshot/backup?pretty"

# Combined backup script
./scripts/backup-all.sh
```

### Restore from Backup
```bash
# PostgreSQL
docker exec -i cti-postgres psql -U cti_user cti_db < postgres_20260112.sql

# Full recovery
docker-compose -f docker-compose.prod.yml down
# Restore volumes manually
docker-compose -f docker-compose.prod.yml up -d
```

---

## Security Hardening

### SSL/TLS Setup (Reverse Proxy)
```nginx
# Nginx reverse proxy configuration
server {
    listen 443 ssl;
    server_name cti.example.com;
    
    ssl_certificate /etc/ssl/cert.pem;
    ssl_certificate_key /etc/ssl/key.pem;
    
    location / {
        proxy_pass http://localhost:8000;
    }
}
```

### Firewall Rules
```bash
# Only allow necessary ports from trusted IPs
# 5432: PostgreSQL (internal only)
# 6379: Redis (internal only)
# 8000: API (public)
# 9090: Prometheus (internal only)
# 3000: Grafana (internal only)
```

### Secrets Management
```bash
# Use environment variables (current)
# Or upgrade to:
# - HashiCorp Vault
# - AWS Secrets Manager
# - Azure Key Vault
# - Kubernetes Secrets

# Example: AWS Secrets Manager
aws secretsmanager get-secret-value --secret-id cti-secrets
```

---

## Scaling Strategies

### Scale Up (Single Machine)
```bash
# Increase resource limits in docker-compose.prod.yml
# Increase host RAM to 32GB+
# Increase CPU to 16+ cores
```

### Scale Out (Multiple Machines)
```bash
# Use Docker Swarm
docker swarm init
docker stack deploy -c docker-compose.prod.yml cti

# Or use Kubernetes
kubectl apply -f k8s-deployment.yaml
```

### Scale Workers
```bash
# Increase Celery workers for task processing
docker-compose -f docker-compose.prod.yml up -d --scale celery-worker=10

# Monitor task queue
docker exec cti-redis redis-cli LLEN celery
```

---

## Next Steps

1. ✅ Review this Quick Start
2. ✅ Generate secure credentials
3. ✅ Deploy with docker-compose.prod.yml
4. ✅ Verify all services running
5. ✅ Access Grafana dashboards
6. ✅ Set up backup automation
7. ✅ Configure monitoring alerts
8. ✅ Document runbooks

---

## Support & Documentation

- **Full Guide:** [PRODUCTION_DEPLOYMENT.md](PRODUCTION_DEPLOYMENT.md)
- **Optimization:** [OPTIMIZATION_REPORT.md](OPTIMIZATION_REPORT.md)
- **System Requirements:** [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md)
- **Release Roadmap:** [ROADMAP.md](ROADMAP.md)

---

**Ready to Deploy!** 🚀

For detailed information, see [PRODUCTION_DEPLOYMENT.md](PRODUCTION_DEPLOYMENT.md)
