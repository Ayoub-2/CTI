# CTI Dashboard - Release v0.2.0: Data Storage Layer
**Status:** Phase 2 - Persistent Storage  
**Target Date:** Week 3-4  
**Priority:** CRITICAL

## Overview
Deploy and configure the complete storage layer (PostgreSQL, OpenSearch, Neo4j) with data models and APIs.

---

## Tasks

### 1. PostgreSQL Data Model
- [ ] Design and implement threat actor table
- [ ] Design and implement campaign table
- [ ] Design and implement malware metadata table
- [ ] Design and implement CVE table
- [ ] Design and implement source metadata table
- [ ] Create confidence score and decay tables
- [ ] Implement table indexes for performance
- [ ] Create database views for common queries
- [ ] Set up automated backups (daily)

### 2. OpenSearch Deployment & Configuration
- [ ] Deploy OpenSearch container
- [ ] Create index mapping for IOCs (IPs, domains, URLs, hashes)
- [ ] Configure refresh intervals and shards for performance
- [ ] Implement full-text search indexing
- [ ] Set up index lifecycle management (ILM) for data retention
- [ ] Create monitoring and alerting for OpenSearch health

### 3. Neo4j Graph Database
- [ ] Deploy Neo4j container
- [ ] Define relationship schema (actor→malware, malware→infrastructure, etc.)
- [ ] Create node types (Threat Actor, Malware, Campaign, Target, CVE, Infrastructure)
- [ ] Implement graph indexing for query performance
- [ ] Set up Neo4j browser for visualization
- [ ] Create query library for common relationship patterns

### 4. Storage API Extensions
- [ ] Implement PostgreSQL CRUD endpoints
- [ ] Implement OpenSearch IOC search endpoints
- [ ] Implement Neo4j graph query endpoints
- [ ] Add batch insert capabilities for bulk operations
- [ ] Implement transaction support for consistency
- [ ] Add query optimization and caching layer

### 5. Data Validation & Integrity
- [ ] Create data validation schemas (Pydantic models)
- [ ] Implement referential integrity checks
- [ ] Add duplicate detection for IOCs
- [ ] Create data reconciliation scripts
- [ ] Add audit logging for all data modifications

### 6. Testing & Optimization
- [ ] Write unit tests for all CRUD operations
- [ ] Write integration tests for multi-store queries
- [ ] Performance test with sample data (10K+ records)
- [ ] Optimize slow queries
- [ ] Load test database under concurrent access

---

## Deliverables
- ✅ PostgreSQL fully configured with normalized schema
- ✅ OpenSearch ready for IOC ingestion
- ✅ Neo4j graph database with relationship support
- ✅ Storage APIs with full CRUD operations
- ✅ Data integrity and validation layer
- ✅ Comprehensive test suite

---

## Dependencies
- Release v0.1.0 (Foundation)

## Notes
- All databases must support Docker volumes for data persistence
- Implement proper backup retention policies
- All queries must be logged for audit and optimization
