# CTI Dashboard - Complete System Requirements Matrix

## By Release Phase

### Phase 1: v0.1.0 - Foundation
**Essential Software:**
- Python 3.11+
- Docker Desktop (with WSL2)
- Docker Compose 2.0+
- Git 2.30+
- Visual Studio Code (recommended)

**Python Packages:**
- fastapi
- uvicorn
- pydantic
- redis

**System Resources:**
- RAM: 4GB minimum
- Storage: 10GB
- CPU: 2 cores minimum

---

### Phase 2: v0.2.0 - Data Storage
**Add to Phase 1:**
- PostgreSQL 16+ (via Docker)
- OpenSearch 2.11+ (via Docker)
- Neo4j 5.14+ (via Docker)

**Python Packages (Add):**
- psycopg2-binary
- sqlalchemy
- alembic
- opensearchpy
- neo4j

**System Resources:**
- RAM: 8GB minimum (recommended 16GB)
- Storage: 20GB
- CPU: 4 cores recommended

---

### Phase 3: v0.3.0 - STIX Normalization
**Add to Phase 2:**
- GeoIP2 database (optional, for enrichment)

**Python Packages (Add):**
- stix2
- pycti
- pymisp
- marshmallow
- jsonschema

**System Resources:**
- RAM: 8GB minimum
- Storage: 25GB
- CPU: 4 cores recommended

---

### Phase 4: v0.4.0 - Ingestion Framework
**Add to Phase 3:**
- APScheduler (already in requirements)

**Python Packages (Add):**
- celery
- APScheduler
- requests
- httpx
- aiohttp

**External APIs (Optional):**
- VirusTotal API key
- AlienVault OTX account
- MaxMind GeoIP2 license key

**System Resources:**
- RAM: 8GB minimum (16GB recommended)
- Storage: 30GB
- CPU: 4+ cores recommended

---

### Phase 5: v0.5.0 - IOC Lifecycle
**No New System Requirements**

**Python Packages:**
- All existing packages

**System Resources:**
- RAM: 12GB+ recommended
- Storage: 30GB
- CPU: 4+ cores recommended

---

### Phase 6: v0.6.0 - Correlation Engine
**Add to Phase 5:**
- Graph database tools (neo4j-admin)

**Python Packages:**
- All existing packages

**System Resources:**
- RAM: 16GB minimum recommended
- Storage: 40GB
- CPU: 4+ cores recommended

---

### Phase 7: v0.7.0 - Visualization
**Add to Phase 6:**
- OpenCTI UI (via Docker)
- Grafana (via Docker)

**Python Packages:**
- All existing packages

**System Resources:**
- RAM: 16GB+ recommended
- Storage: 50GB+
- CPU: 4+ cores

---

### Phase 8: v0.8.0 - Production Hardening
**Add to Phase 7:**
- Prometheus (via Docker, optional)
- ELK Stack components (optional)

**Python Packages (Add):**
- prometheus-client
- python-json-logger
- sentry-sdk

**System Resources:**
- RAM: 16GB+ recommended
- Storage: 50GB+
- CPU: 4+ cores

---

### Phase 9: v0.9.0 - Advanced Features
**Add to Phase 8:**
- Ollama (optional, for local LLM)
- Ansible (optional)

**Python Packages (Add):**
- nltk
- spacy
- scikit-learn
- statsmodels

**External Services:**
- LLM model files (if using Ollama)
- Threat report sources (optional)

**System Resources:**
- RAM: 16GB+ minimum (24GB+ recommended for ML)
- Storage: 60GB+
- CPU: 4+ cores (more for LLM)

---

### Phase 10: v1.0.0 - GA Release
**Final Requirements = All previous phases**

**Documentation:**
- Complete API documentation (OpenAPI)
- User guides
- Admin manual
- Operations runbook

**System Resources:**
- RAM: 16GB+ minimum (24GB+ recommended)
- Storage: 60GB+
- CPU: 4+ cores

---

### Phase 11: v1.1.0 - Enterprise Intelligence
**Add to Phase 10:**
- OpenSearch k-NN Plugin

**System Resources:**
- RAM: 32GB+ (Required for Vector Search)
- Storage: 250GB+ SSD
- CPU: 8+ Cores

---

### Phase 12: v1.2.0 - Big Data & Scale
**Add to Phase 11:**
- Redis Streams (Firehose)
- Bloom Filters (Redis Stack)

**System Resources:**
- RAM: 32GB+
- Storage: 500GB+ SSD
- CPU: 12+ Cores

---

## Complete Dependency Matrix

### Core Runtime Stack
```
Operating System:
  - Windows 10/11 (Build 19041+)
  - Architecture: x86-64

Container Runtime:
  - Docker Desktop 4.20+
  - WSL2 (Windows Subsystem for Linux 2)
  - Docker Compose 2.0+

Development Runtime:
  - Python 3.11+ (3.12 recommended)
  - Virtual Environment (venv)
  - pip 23.0+

Version Control:
  - Git 2.30+
  - GitHub/GitLab account
```

### Database Stack
```
Relational Database:
  - PostgreSQL 16-alpine (container)
  - Port: 5432
  - Size: 20GB+ for full production

Search Engine:
  - OpenSearch 2.11 (container)
  - Port: 9200, 9600
  - Size: 30GB+ for full production

Graph Database:
  - Neo4j 5.14 (container)
  - Port: 7474, 7687
  - Size: 20GB+ for full production

Caching & Queue:
  - Redis 7-alpine (container)
  - Port: 6379
  - Size: 2GB+ for full production
```

### Development Tools
```
IDE/Editor:
  - Visual Studio Code (recommended)
  - PyCharm Professional (optional)
  - Vim/Neovim (optional)

Testing:
  - pytest 7.4+
  - pytest-asyncio
  - pytest-cov
  - locust (load testing)

Linting & Formatting:
  - black
  - flake8
  - isort
  - mypy
  - pylint

Debugging:
  - debugpy
  - ipython
  - jupyter

Code Quality:
  - pre-commit hooks
  - bandit (security)
  - safety (dependency check)
```

### UI/Visualization
```
OpenCTI UI:
  - Container: opencti/opencti-docker
  - Port: 80, 443
  - Requirements: PostgreSQL, Redis

Grafana:
  - Container: grafana/grafana
  - Port: 3000
  - Datasources: Prometheus

Prometheus (Optional):
  - Container: prom/prometheus
  - Port: 9090
  - Data retention: 15 days default
```

### External Services (Optional)
```
Threat Feeds:
  - Spamhaus (public, no key)
  - URLhaus (public, no key)
  - OpenPhish (public, no key)
  - PhishTank (registration required)
  - NVD (public, rate-limited)
  - CISA KEV (public)
  - ThreatFox (public)
  - MalwareBazaar (public)

Enrichment Services:
  - VirusTotal (API key required)
  - MaxMind GeoIP2 (license key required)
  - RIPE WHOIS (public, rate-limited)
  - ASN lookup (public)

Optional LLM:
  - Ollama (local, requires ~5-10GB disk)
  - Model: llama2, mistral, etc.
```

---

## Network Requirements

### Ports (Local Development)
```
Port 5432:   PostgreSQL
Port 6379:   Redis
Port 7474:   Neo4j Browser
Port 7687:   Neo4j Bolt
Port 8000:   FastAPI Server
Port 9200:   OpenSearch
Port 9600:   OpenSearch Nodeport
Port 3000:   Grafana
Port 9090:   Prometheus
Port 80/443: OpenCTI UI
```

### Bandwidth Requirements
```
Initial Setup:
  - Python packages: ~500MB
  - Docker images: ~3GB
  - Initial databases: ~2GB
  - Total: ~5.5GB

Daily Operation:
  - Feed ingestion: ~100MB-500MB/day
  - Database growth: ~100MB-1GB/day
  - Varies by feed count and data volume
```

---

## Storage Breakdown

### Development Environment
```
Windows System:          ~50GB
Python & venv:          ~5GB
Docker Images:          ~3GB
Docker Volumes:         ~20GB (starting)
Project Source Code:    ~500MB
Total Minimum:          ~80GB free space
Recommended:            ~100GB+ free space
```

### Production Environment (Estimate)
```
Operating System:       ~50GB
Database (1M records):  ~20GB (PostgreSQL)
Search Index:           ~30GB (OpenSearch)
Graph Database:         ~15GB (Neo4j)
Application Stack:      ~10GB
Backups (3x):           ~150GB
Logs & Monitoring:      ~20GB
Total Estimated:        ~300GB minimum
```

---

## Checklist for Windows Development Setup

### ✅ System Prerequisites
- [ ] Windows 10 Build 19041+ or Windows 11
- [ ] Administrator access for software installation
- [ ] 60GB+ free disk space
- [ ] 16GB+ RAM available

### ✅ Software Installation
- [ ] Git 2.30+
- [ ] Python 3.11+
- [ ] Docker Desktop 4.20+ with WSL2
- [ ] Visual Studio Code (optional)

### ✅ Python Environment
- [ ] Virtual environment created
- [ ] requirements.txt installed
- [ ] dev-requirements.txt installed (optional)

### ✅ Docker Setup
- [ ] Docker Desktop running
- [ ] docker-compose.dev.yml created
- [ ] All containers running (postgres, redis, opensearch, neo4j)

### ✅ Configuration
- [ ] .env.local file created with secrets
- [ ] Database connection verified
- [ ] FastAPI server starts successfully

### ✅ Verification
- [ ] `docker ps` shows all containers
- [ ] `python main.py` starts server without errors
- [ ] `http://localhost:8000/docs` accessible
- [ ] `pytest` runs successfully

---

## Quick Reference Commands

```powershell
# Setup (one-time)
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install -r dev-requirements.txt
docker-compose -f docker-compose.dev.yml up -d

# Daily Start
.\venv\Scripts\Activate.ps1
docker-compose -f docker-compose.dev.yml up -d
uvicorn main:app --reload

# Testing
pytest --cov=cti
black .
mypy cti/

# Cleanup
docker-compose -f docker-compose.dev.yml down
deactivate
```

---

## Performance Targets

### Minimum (Development)
- API latency: <500ms
- Database queries: <1s
- Graph traversal (2-depth): <2s
- Dashboard load: <3s

### Target (Production)
- API latency: <100ms
- Database queries: <200ms
- Graph traversal (2-depth): <500ms
- Dashboard load: <1s

---

## Support & Resources

**Documentation:**
- WINDOWS_DEV_SETUP.md - This detailed setup guide
- ROADMAP.md - Project release roadmap
- Each RELEASE_vX.X.X_*.md - Phase-specific requirements

**Official Documentation:**
- Python: https://docs.python.org/3.11/
- FastAPI: https://fastapi.tiangolo.com/
- Docker: https://docs.docker.com/
- PostgreSQL: https://www.postgresql.org/docs/
- Neo4j: https://neo4j.com/docs/

**Community Support:**
- Stack Overflow
- GitHub Issues
- FastAPI Discord
- PostgreSQL Mailing Lists
