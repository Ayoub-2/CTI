# CTI Dashboard - Windows Development Environment Setup Guide

## System Requirements

### Hardware Requirements
- **CPU:** Intel/AMD dual-core or better (4+ cores recommended)
- **RAM:** Minimum 8GB (16GB recommended for full stack)
- **Storage:** 50GB free space (SSD recommended)
- **Network:** Stable internet connection for downloading feeds

### Operating System
- **Windows:** Windows 10 or Windows 11 (Build 19041+)
- **Architecture:** x86-64 (64-bit)

---

## Prerequisites Installation

### 1. Windows Subsystem for Linux 2 (WSL2) - RECOMMENDED
WSL2 provides better Docker performance on Windows.

#### Enable WSL2:
```powershell
# Run as Administrator
wsl --install

# Install Ubuntu 22.04 LTS
wsl --install -d Ubuntu-22.04

# Set as default
wsl --set-default Ubuntu-22.04

# Set to WSL2
wsl --set-version Ubuntu-22.04 2
```

---

### 2. Docker Desktop
**Download:** https://www.docker.com/products/docker-desktop

#### Installation Steps:
1. Download Docker Desktop for Windows
2. Run installer and follow setup wizard
3. Ensure "WSL2 Engine" is selected during installation
4. Restart your computer
5. Verify installation:

```powershell
docker --version
docker run hello-world
```

#### Configure Docker Resources:
- Open Docker Desktop → Settings
- Resources → Memory: 8GB+
- Resources → CPU: 4+
- Resources → Disk: 50GB+

---

### 3. Python 3.11+
**Download:** https://www.python.org/downloads/

#### Installation Steps:
1. Download Python 3.11+ installer
2. **IMPORTANT:** Check "Add Python to PATH"
3. Choose "Install for all users"
4. Click "Install Now"
5. Verify installation:

```powershell
python --version
# Output: Python 3.11.x or higher

pip --version
# Output: pip 23.x or higher
```

#### Create Virtual Environment:
```powershell
# Navigate to project directory
cd C:\Users\YourUsername\Desktop\CTI

# Create virtual environment
python -m venv venv

# Activate virtual environment (Windows)
.\venv\Scripts\Activate.ps1

# If you get execution policy error, run this first:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Verify activation (should see (venv) prefix in terminal)
```

---

### 4. Git
**Download:** https://git-scm.com/download/win

#### Installation Steps:
1. Download Git for Windows
2. Use default installation settings
3. Verify installation:

```powershell
git --version
# Output: git version 2.x.x.windows.1
```

---

### 5. Visual Studio Code (Recommended)
**Download:** https://code.visualstudio.com/

#### Recommended Extensions:
- Python (Microsoft)
- Pylance
- Docker
- REST Client
- Thunder Client
- GitLens
- Markdown All in One
- Jupyter

---

## Python Dependencies Installation

### Install Core Dependencies:
```powershell
# Ensure virtual environment is activated
.\venv\Scripts\Activate.ps1

# Upgrade pip
python -m pip install --upgrade pip

# Install core dependencies
pip install -r requirements.txt

# Verify installation
pip list
```

### Install Development Dependencies:
```powershell
# Optional: Install development tools for testing/debugging
pip install -r dev-requirements.txt

# Verify installations
pytest --version
black --version
```

---

## Database & Services Setup

### Using Docker Compose (Recommended)

#### Create `docker-compose.dev.yml`:
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: cti_db
      POSTGRES_USER: cti_user
      POSTGRES_PASSWORD: cti_password_dev
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U cti_user"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  opensearch:
    image: opensearchproject/opensearch:2.11.0
    environment:
      OPENSEARCH_JAVA_OPTS: "-Xms512m -Xmx512m"
      DISABLE_SECURITY_PLUGIN: "true"
    ports:
      - "9200:9200"
      - "9600:9600"
    volumes:
      - opensearch_data:/usr/share/opensearch/data
    healthcheck:
      test: ["CMD-SHELL", "curl -s http://localhost:9200 | grep -q 'tagline'"]
      interval: 10s
      timeout: 5s
      retries: 5

  neo4j:
    image: neo4j:5.14-enterprise
    environment:
      NEO4J_AUTH: none
      NEO4JLABS_PLUGINS: '["apoc"]'
    ports:
      - "7474:7474"
      - "7687:7687"
    volumes:
      - neo4j_data:/data
    healthcheck:
      test: ["CMD-SHELL", "wget --quiet --tries=1 --spider http://localhost:7474 || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
  redis_data:
  opensearch_data:
  neo4j_data:
```

#### Start Services:
```powershell
# Navigate to project directory
cd C:\Users\YourUsername\Desktop\CTI

# Start all services
docker-compose -f docker-compose.dev.yml up -d

# View logs
docker-compose -f docker-compose.dev.yml logs -f

# Verify services are running
docker-compose -f docker-compose.dev.yml ps

# Stop services
docker-compose -f docker-compose.dev.yml down
```

#### Verify Database Connections:
```powershell
# PostgreSQL
psql -h localhost -U cti_user -d cti_db

# Redis
redis-cli -h localhost

# OpenSearch
curl http://localhost:9200

# Neo4j (Browser)
Start-Process "http://localhost:7474"
```

---

## Environment Configuration

### Create `.env.local` file:
```env
# API Configuration
API_HOST=0.0.0.0
API_PORT=8000
API_WORKERS=4

# Database Configuration
DATABASE_URL=postgresql://cti_user:cti_password_dev@localhost:5432/cti_db
OPENSEARCH_URL=http://localhost:9200
NEO4J_URL=bolt://localhost:7687
REDIS_URL=redis://localhost:6379/0

# Security
SECRET_KEY=your-secret-key-change-in-production
API_KEY_LENGTH=32

# Logging
LOG_LEVEL=DEBUG
LOG_FORMAT=json

# Development
DEBUG=True
TESTING=False

# OSINT Feed Configuration (Add API keys if available)
VIRUSTOTAL_API_KEY=your_key_here
MAXMIND_LICENSE_KEY=your_key_here
```

---

## FastAPI Application Setup

### Create `main.py`:
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
import logging

app = FastAPI(
    title="CTI Dashboard API",
    description="Open-Source Cyber Threat Intelligence Dashboard",
    version="0.1.0"
)

# CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Health check
@app.get("/health")
async def health_check():
    return {"status": "healthy"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### Run FastAPI Server:
```powershell
# Activate virtual environment
.\venv\Scripts\Activate.ps1

# Run development server
python main.py

# Or use uvicorn directly
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Access API
Start-Process "http://localhost:8000/docs"
```

---

## Common Commands Reference

### Virtual Environment:
```powershell
# Activate
.\venv\Scripts\Activate.ps1

# Deactivate
deactivate

# Install package
pip install package-name

# Export dependencies
pip freeze > requirements.txt

# Upgrade package
pip install --upgrade package-name
```

### Docker Commands:
```powershell
# List running containers
docker ps

# View container logs
docker logs <container-id>

# Execute command in container
docker exec -it <container-id> bash

# Build image
docker build -t cti-api:0.1.0 .

# Run container
docker run -p 8000:8000 cti-api:0.1.0
```

### Git Commands:
```powershell
# Clone repository
git clone https://github.com/your-org/cti-dashboard.git

# Create branch
git checkout -b feature/new-agent

# Commit changes
git add .
git commit -m "Add new feature"

# Push changes
git push origin feature/new-agent
```

### Database Commands:
```powershell
# PostgreSQL
psql -h localhost -U cti_user -d cti_db
\dt  # List tables
\q   # Quit

# Redis
redis-cli
PING  # Test connection
FLUSHDB  # Clear database
```

---

## Testing

### Run Tests:
```powershell
# Activate virtual environment
.\venv\Scripts\Activate.ps1

# Run all tests
pytest

# Run specific test file
pytest tests/test_api.py

# Run with coverage
pytest --cov=cti tests/

# Run with verbose output
pytest -v

# Run with markers
pytest -m "unit"
```

### Generate Coverage Report:
```powershell
pytest --cov=cti --cov-report=html
Start-Process "htmlcov/index.html"
```

---

## Code Quality Tools

### Format Code:
```powershell
# Format with Black
black .

# Sort imports
isort .

# Check style
flake8 .
```

### Type Checking:
```powershell
# Run mypy
mypy cti/

# Strict mode
mypy --strict cti/
```

### Security Scanning:
```powershell
# Bandit for security issues
bandit -r cti/

# Check dependencies for vulnerabilities
safety check
```

---

## Troubleshooting

### Issue: "Docker daemon is not running"
```powershell
# Start Docker Desktop
# Or restart the Docker service
net start docker
```

### Issue: "Port already in use"
```powershell
# Find process using port
netstat -ano | findstr :8000

# Kill process (replace PID)
taskkill /PID <PID> /F
```

### Issue: "Permission denied" for venv activation
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Issue: "ModuleNotFoundError"
```powershell
# Ensure virtual environment is activated
.\venv\Scripts\Activate.ps1

# Reinstall dependencies
pip install -r requirements.txt
```

### Issue: Database connection refused
```powershell
# Check if containers are running
docker-compose -f docker-compose.dev.yml ps

# Check container logs
docker-compose -f docker-compose.dev.yml logs postgres

# Restart services
docker-compose -f docker-compose.dev.yml restart
```

### Issue: Out of Memory
```powershell
# Increase Docker resources in Docker Desktop Settings
# Or reduce resource limits in docker-compose.dev.yml
# Example: Change memory to "512m" for services
```

---

## Development Workflow

### 1. Setup (One-time):
```powershell
# Clone or download repository
cd C:\Users\YourUsername\Desktop\CTI

# Create and activate virtual environment
python -m venv venv
.\venv\Scripts\Activate.ps1

# Install dependencies
pip install -r requirements.txt
pip install -r dev-requirements.txt

# Start databases
docker-compose -f docker-compose.dev.yml up -d

# Create .env.local with configuration
# (Copy from template above)
```

### 2. Daily Development:
```powershell
# Activate virtual environment
.\venv\Scripts\Activate.ps1

# Start services (if not already running)
docker-compose -f docker-compose.dev.yml up -d

# Run FastAPI server
uvicorn main:app --reload

# In another terminal, run tests
pytest --watch

# Code in VS Code
code .
```

### 3. Cleanup:
```powershell
# Stop services
docker-compose -f docker-compose.dev.yml down

# Deactivate virtual environment
deactivate
```

---

## Next Steps

1. ✅ Install prerequisites (Python, Docker, Git)
2. ✅ Set up Python virtual environment
3. ✅ Install dependencies
4. ✅ Start database services
5. ✅ Create .env.local configuration
6. ✅ Start FastAPI development server
7. ✅ Begin development on v0.1.0 (Foundation)

---

## Resources

- Python Documentation: https://docs.python.org/3.11/
- FastAPI Documentation: https://fastapi.tiangolo.com/
- Docker Documentation: https://docs.docker.com/
- PostgreSQL Documentation: https://www.postgresql.org/docs/
- Neo4j Documentation: https://neo4j.com/docs/
- OpenSearch Documentation: https://opensearch.org/docs/

---

## Support

For issues or questions:
1. Check the Troubleshooting section above
2. Review individual release documentation
3. Check service logs: `docker-compose logs -f [service-name]`
4. Review FastAPI logs in terminal output
