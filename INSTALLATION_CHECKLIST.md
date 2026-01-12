# CTI Dashboard - Windows Installation Checklist

## Pre-Installation Checklist

### System Check
- [ ] Operating System: Windows 10 Build 19041+ or Windows 11
- [ ] Administrator rights available
- [ ] At least 60GB free disk space
- [ ] At least 16GB RAM available
- [ ] Stable internet connection (for downloading software and feeds)
- [ ] No conflicting software installed (check for conflicting Docker/virtualization)

### Network Check
- [ ] Ports available: 5432, 6379, 7474, 7687, 8000, 9200, 9600
- [ ] No corporate proxy blocking external connections
- [ ] API access to threat feeds not blocked

---

## Step-by-Step Installation

### Step 1: Enable WSL2 (Windows Subsystem for Linux)
**Time: ~10 minutes**

```powershell
# Open PowerShell as Administrator
# Run:
wsl --install

# Wait for installation to complete, then restart computer

# After restart, open PowerShell again and verify:
wsl --list --verbose

# Expected output shows Ubuntu with Version 2
```

**Troubleshooting:**
- [ ] If WSL doesn't install, run: `Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -NoRestart`
- [ ] Restart and try again
- [ ] Enable Hyper-V in Windows if needed

---

### Step 2: Install Git
**Time: ~5 minutes**

```powershell
# Option 1: Download from https://git-scm.com/download/win
# Option 2: Using winget (Windows Package Manager)
winget install Git.Git

# Verify installation
git --version
```

**Recommended Settings:**
- Use default installation path
- Choose "Use Git from Windows Command Prompt"
- Line ending: "Checkout as-is, commit as-is"

---

### Step 3: Install Python 3.11+
**Time: ~5 minutes**

```powershell
# Option 1: Download from https://www.python.org/downloads/
# IMPORTANT: Check "Add Python to PATH" during installation

# Option 2: Using winget
winget install Python.Python.3.11

# Verify installation - Close and reopen PowerShell
python --version      # Should show Python 3.11.x
pip --version         # Should show pip 23.x

# Upgrade pip
python -m pip install --upgrade pip
```

**Important:** Close and reopen PowerShell after installation for PATH to update.

---

### Step 4: Install Docker Desktop
**Time: ~15 minutes**

```powershell
# Download from https://www.docker.com/products/docker-desktop
# Run installer and follow setup wizard

# Key Steps:
# - Enable "WSL2 Engine"
# - Enable "Hyper-V"
# - Check "Use WSL2 instead of Hyper-V"
# - Restart computer when prompted

# After installation and restart, verify:
docker --version      # Should show Docker 24.x
docker run hello-world  # Should print hello-world message
```

**Configure Resources:**
- Open Docker Desktop → Settings (gear icon)
- Go to Resources → Advanced
  - Memory: 8GB or more
  - CPUs: 4 or more
  - Disk image size: 50GB or more
- Click "Apply & Restart"

---

### Step 5: Clone/Download Project
**Time: ~2 minutes**

```powershell
# Navigate to Desktop
cd $env:USERPROFILE\Desktop

# Clone the repository (if using Git)
git clone https://github.com/your-org/cti-dashboard.git
cd cti-dashboard

# OR download ZIP and extract
# Then navigate to folder
cd CTI
```

---

### Step 6: Create Python Virtual Environment
**Time: ~3 minutes**

```powershell
# Navigate to project directory
cd C:\Users\YourUsername\Desktop\CTI

# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\Activate.ps1

# If you get execution policy error:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Verify activation - prompt should show (venv) prefix
```

---

### Step 7: Install Python Dependencies
**Time: ~5 minutes**

```powershell
# Ensure virtual environment is active (venv)

# Upgrade pip
python -m pip install --upgrade pip

# Install core dependencies
pip install -r requirements.txt

# Verify installation
pip list  # Should show all installed packages
```

---

### Step 8: Start Database Services
**Time: ~5 minutes**

```powershell
# Still in project directory with venv active

# Start Docker containers
docker-compose -f docker-compose.dev.yml up -d

# Wait for services to start (30-60 seconds)
# Verify all containers are running
docker-compose -f docker-compose.dev.yml ps

# Expected output: All services showing "Up"
```

**Verify Connections:**
```powershell
# Test PostgreSQL
psql -h localhost -U cti_user -d cti_db -c "SELECT version();"

# Test Redis
redis-cli ping

# Test OpenSearch
curl http://localhost:9200

# Test Neo4j (via browser)
Start-Process "http://localhost:7474"
```

---

### Step 9: Create Environment Configuration
**Time: ~2 minutes**

```powershell
# Copy template to .env.local
Copy-Item .env.template .env.local

# Edit .env.local with your editor
code .env.local

# Key settings to verify:
# DATABASE_URL=postgresql://cti_user:cti_password_dev@localhost:5432/cti_db
# OPENSEARCH_URL=http://localhost:9200
# NEO4J_URL=bolt://localhost:7687
# REDIS_URL=redis://localhost:6379/0
# SECRET_KEY=change-this-to-secure-value
```

---

### Step 10: Start FastAPI Server
**Time: ~2 minutes**

```powershell
# Ensure virtual environment is active
.\venv\Scripts\Activate.ps1

# Start development server
uvicorn main:app --reload --host 0.0.0.0 --port 8000

# Wait for message: "Uvicorn running on http://0.0.0.0:8000"
# Access API documentation at http://localhost:8000/docs
```

---

### Step 11: Verify Installation
**Time: ~5 minutes**

**API Health Check:**
```powershell
# In a new PowerShell window
curl http://localhost:8000/health

# Expected response: {"status":"healthy"}
```

**Database Connectivity:**
```powershell
# Test PostgreSQL connection
psql -h localhost -U cti_user -d cti_db -c "SELECT 1;"

# Test Redis connection
redis-cli ping

# Test OpenSearch
curl http://localhost:9200
```

**Docker Status:**
```powershell
# List running containers
docker ps

# Expected: 4 containers (postgres, redis, opensearch, neo4j)
```

**Access Points:**
- [ ] API Docs: http://localhost:8000/docs
- [ ] API Health: http://localhost:8000/health
- [ ] Neo4j Browser: http://localhost:7474
- [ ] OpenSearch: http://localhost:9200

---

## Development Environment Setup (Optional)

### Install Development Tools
```powershell
# Ensure virtual environment is active
.\venv\Scripts\Activate.ps1

# Install development dependencies
pip install -r dev-requirements.txt

# Install pre-commit hooks (optional)
pre-commit install
```

### Install VS Code Extensions
1. Python (Microsoft)
2. Pylance
3. Docker (Microsoft)
4. REST Client
5. GitLens
6. Jupyter
7. Thunder Client

---

## Daily Startup Procedure

```powershell
# 1. Open PowerShell and navigate to project
cd C:\Users\YourUsername\Desktop\CTI

# 2. Activate virtual environment
.\venv\Scripts\Activate.ps1

# 3. Start database services
docker-compose -f docker-compose.dev.yml up -d

# 4. Start FastAPI server (in terminal or background)
uvicorn main:app --reload

# 5. In VS Code, open project
code .

# 6. Start developing!
```

---

## Troubleshooting Installation

### Issue: "Docker daemon is not running"
```powershell
# Solution 1: Start Docker Desktop from Start Menu
# Solution 2: Run as service
net start docker
```

### Issue: "Cannot activate venv - ExecutionPolicy error"
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
# Then run: .\venv\Scripts\Activate.ps1
```

### Issue: "Port already in use"
```powershell
# Find process using port (example for 8000)
netstat -ano | findstr :8000

# Kill process (replace PID)
taskkill /PID <PID> /F

# Or use a different port
uvicorn main:app --port 8001
```

### Issue: "ModuleNotFoundError: No module named 'fastapi'"
```powershell
# Solution: Ensure virtual environment is activated
# Should see (venv) in prompt
.\venv\Scripts\Activate.ps1

# Reinstall dependencies
pip install -r requirements.txt
```

### Issue: "Cannot connect to PostgreSQL"
```powershell
# Check if container is running
docker ps | grep postgres

# Check logs
docker logs cti-postgres

# Try restarting
docker-compose -f docker-compose.dev.yml restart postgres

# Test connection
psql -h localhost -U cti_user -d cti_db -c "SELECT 1;"
```

### Issue: "Out of memory or disk space"
```powershell
# Check disk space
Get-Volume

# Check Docker disk usage
docker system df

# Clean up unused Docker resources
docker system prune -a --volumes
```

### Issue: "WSL2 not available"
```powershell
# Enable required Windows features
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux

# Restart computer
Restart-Computer

# Set WSL2 as default
wsl --set-default-version 2
```

---

## Verification Checklist

### ✅ All Prerequisites Installed
- [ ] Python 3.11+ installed and in PATH
- [ ] Docker Desktop installed and running
- [ ] Git installed
- [ ] WSL2 enabled
- [ ] Adequate storage and RAM

### ✅ Project Setup Complete
- [ ] Project downloaded/cloned
- [ ] Virtual environment created
- [ ] Dependencies installed (requirements.txt)
- [ ] .env.local created and configured

### ✅ Services Running
- [ ] PostgreSQL container running
- [ ] Redis container running
- [ ] OpenSearch container running
- [ ] Neo4j container running
- [ ] FastAPI server running

### ✅ Connectivity Verified
- [ ] API accessible at http://localhost:8000
- [ ] API docs accessible at http://localhost:8000/docs
- [ ] Database connections working
- [ ] Docker containers healthy

### ✅ Ready for Development
- [ ] VS Code open with project
- [ ] Virtual environment active in terminal
- [ ] No error messages in logs
- [ ] Can access all services

---

## Next Steps

1. ✅ Complete installation checklist above
2. ✅ Review [WINDOWS_DEV_SETUP.md](WINDOWS_DEV_SETUP.md) for detailed guidance
3. ✅ Start with [RELEASE_v0.1.0_Foundation.md](RELEASE_v0.1.0_Foundation.md)
4. ✅ Create first API endpoints
5. ✅ Write unit tests
6. ✅ Follow release roadmap

---

## Support Resources

- **Installation Issues:** Check Troubleshooting section above
- **Documentation:** See WINDOWS_DEV_SETUP.md
- **Releases:** See RELEASE_vX.X.X_*.md files
- **General Questions:** See ROADMAP.md

---

## Time Estimate

**Total Installation Time: ~60-90 minutes**
- WSL2 & Windows Setup: ~15 min
- Software Installation: ~25 min
- Project Setup: ~15 min
- Service Verification: ~10 min
- Troubleshooting (if needed): ~20 min

---

## Final Verification Command

```powershell
# Run this to verify everything is working

# 1. Check Python
python --version

# 2. Check Docker
docker ps

# 3. Check services running
docker-compose -f docker-compose.dev.yml ps

# 4. Check Python packages
pip list | findstr fastapi

# 5. Test API
curl http://localhost:8000/health

# 6. All green? You're ready to develop!
```

If all commands execute without errors, you're ready to start developing! 🚀
