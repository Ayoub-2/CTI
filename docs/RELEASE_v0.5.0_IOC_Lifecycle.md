# CTI Dashboard - Release v0.5.0: IOC Lifecycle Management
**Status:** Phase 5 - Intelligence Intelligence  
**Target Date:** Week 9-10  
**Priority:** HIGH

## Overview
Implement IOC scoring, confidence decay, and lifecycle management system.

---

## Tasks

### 1. Confidence Scoring System
- [ ] Implement 40% source reliability component
- [ ] Implement 30% multi-source correlation component
- [ ] Implement 30% recency component
- [ ] Create confidence score calculation engine
- [ ] Add score normalization (0-100 scale)
- [ ] Create scoring audit trail
- [ ] Implement confidence thresholds for filtering

### 2. Decay Algorithm
- [ ] Design decay formula based on indicator type
- [ ] Implement daily decay calculation
- [ ] Create decay threshold configuration per type
- [ ] Implement decay pause on re-sighting
- [ ] Create reactivation logic for expired IOCs
- [ ] Add historical decay tracking

### 3. IOC Lifecycle States
- [ ] Implement NEW state (freshly ingested)
- [ ] Implement ACTIVE state (valid and actionable)
- [ ] Implement DECAYING state (losing confidence)
- [ ] Implement EXPIRED state (confidence below threshold)
- [ ] Implement ARCHIVED state (deleted from active feeds)
- [ ] Create state transition rules

### 4. Re-sighting & Updates
- [ ] Implement IOC re-sighting detection
- [ ] Add confidence boost on re-sighting
- [ ] Implement multi-source correlation
- [ ] Track first seen / last seen timestamps
- [ ] Create sighting count tracking
- [ ] Implement temporal analysis (sighting patterns)

### 5. TTL (Time-To-Live) Management
- [ ] Configure TTL by indicator type (IP, domain, hash, etc.)
- [ ] Implement automatic TTL expiration
- [ ] Add TTL extension on re-sighting
- [ ] Create TTL warning system
- [ ] Implement batch TTL processing

### 6. Data API Extensions
- [ ] Create /indicators endpoint with filtering
- [ ] Add confidence filtering parameters
- [ ] Add state filtering (active, expired, decaying)
- [ ] Implement indicators expiring soon endpoint
- [ ] Add bulk re-sighting update endpoint
- [ ] Create IOC lifecycle history endpoint

### 7. Monitoring & Analytics
- [ ] Create confidence distribution dashboard
- [ ] Implement decay rate tracking
- [ ] Add re-sighting frequency analytics
- [ ] Create TTL expiration alerts
- [ ] Implement confidence trend analysis
- [ ] Add source reliability metrics

### 8. Testing & Optimization
- [ ] Unit test confidence scoring
- [ ] Unit test decay algorithm
- [ ] Performance test decay processing (1M+ IOCs)
- [ ] Create synthetic test data with known decay patterns
- [ ] Validate state transitions
- [ ] Load test concurrent updates

### 9. Documentation
- [ ] Document confidence scoring algorithm
- [ ] Write decay configuration guide
- [ ] Create IOC lifecycle documentation
- [ ] Write troubleshooting guide for score anomalies

---

## Deliverables
- ✅ Confidence scoring system fully operational
- ✅ Decay algorithm with configurable thresholds
- ✅ IOC lifecycle state machine implemented
- ✅ Re-sighting correlation system
- ✅ TTL management operational
- ✅ Advanced filtering APIs
- ✅ Analytics and monitoring dashboards

---

## Dependencies
- Release v0.1.0 (Foundation)
- Release v0.2.0 (Data Storage)
- Release v0.3.0 (STIX Normalization)
- Release v0.4.0 (Ingestion Framework)

## Notes
- All scores must be reproducible and auditable
- Decay must not delete IOCs, only reduce visibility
- State transitions must be logged
- Re-sighting detection must be accurate across sources
