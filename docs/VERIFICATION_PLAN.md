# Production Verification Plan

## 1. Confidentiality (Security)

### 1.1 SSL/TLS & Ingress
- [ ] **Verify Nginx**: Ensure port 80 redirects to 443 (if configured) or traffic flows through Nginx.
    ```bash
    curl -I http://localhost
    ```
- [ ] **Verify API Isolation**: Ensure API port 8000 is **NOT** accessible from the host (if network policy allows testing).
    ```bash
    curl http://localhost:8000/health  # Should fail if port is not mapped
    ```

### 1.2 Authentication
- [ ] **Verify Redis Auth**: Ensure Redis rejects unauthenticated connections.
    ```bash
    docker-compose -f docker-compose.prod.yml exec redis redis-cli ping
    # Expected: (error) NOAUTH Authentication required.
    ```
- [ ] **Verify Redis Login**: Ensure Redis accepts valid password.
    ```bash
    docker-compose -f docker-compose.prod.yml exec redis redis-cli -a $REDIS_PASSWORD ping
    # Expected: PONG
    ```

## 2. Integrity (Data)

### 2.1 Backup Validation
- [ ] **Verify Backup Job**: Ensure the backup container is running and cron is active.
    ```bash
    docker logs cti-backups
    ```
- [ ] **Verify Backup File**: Check if a backup file has been created (can trigger manually for test).
    ```bash
    docker-compose -f docker-compose.prod.yml exec backups sh -c "ls -l /backups"
    # Should see cti_db_YYYYMMDD.sql.gz
    ```

### 2.2 Health Checks
- [ ] **Verify Service Health**: All services should report "healthy".
    ```bash
    docker-compose -f docker-compose.prod.yml ps
    ```

## 3. Stability (Reliability)

### 3.1 Process Management
- [ ] **Verify Gunicorn**: Check that Gunicorn is managing Uvicorn workers.
    ```bash
    docker-compose -f docker-compose.prod.yml logs api | grep "Gunicorn"
    ```

### 3.2 Recovery
- [ ] **Test API Restart**: Restart the API container and verify it reconnects.
    ```bash
    docker-compose -f docker-compose.prod.yml restart api
    curl http://localhost/health  # Should return 200 OK after startup
    ```
