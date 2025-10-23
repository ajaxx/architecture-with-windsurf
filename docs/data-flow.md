# Data Flow Documentation

## Overview

This document describes how data flows through the integration layer from source systems to canonical storage.

## Ingestion Flow

### Phase 1: Data Acquisition

```
┌─────────────┐
│ Data Source │
└──────┬──────┘
       │
       │ 1. Connect
       ▼
┌─────────────────┐
│ Provider Adapter│
└──────┬──────────┘
       │
       │ 2. Fetch/Stream
       ▼
┌─────────────────┐
│ Transport       │
│ Handler         │
└──────┬──────────┘
       │
       │ 3. Raw Data
       ▼
```

**Steps**:
1. Provider adapter connects to data source
2. Retrieves data using appropriate transport
3. Returns raw data with metadata

### Phase 2: Parsing and Validation

```
┌─────────────────┐
│ Raw Data        │
└──────┬──────────┘
       │
       │ 4. Parse
       ▼
┌─────────────────┐
│ Format Parser   │
└──────┬──────────┘
       │
       │ 5. Structured Data
       ▼
┌─────────────────┐
│ Schema Validator│
└──────┬──────────┘
       │
       │ 6. Validated Data
       ▼
```

**Steps**:
4. Parse raw data into structured format
5. Validate against provider schema
6. Emit validated structured data

### Phase 3: Normalization

```
┌─────────────────┐
│ Validated Data  │
└──────┬──────────┘
       │
       │ 7. Map Schema
       ▼
┌─────────────────┐
│ Schema Mapper   │
└──────┬──────────┘
       │
       │ 8. Mapped Data
       ▼
┌─────────────────┐
│ Data Transformer│
└──────┬──────────┘
       │
       │ 9. Transformed Data
       ▼
```

**Steps**:
7. Map provider schema to canonical schema
8. Apply transformation rules
9. Emit transformed data

### Phase 4: Enrichment and Storage

```
┌─────────────────┐
│ Transformed Data│
└──────┬──────────┘
       │
       │ 10. Add Lineage
       ▼
┌─────────────────┐
│ Enrichment      │
│ Engine          │
└──────┬──────────┘
       │
       │ 11. Enriched Data
       ▼
┌─────────────────┐
│ Validation      │
│ Engine          │
└──────┬──────────┘
       │
       │ 12. Canonical Data
       ▼
┌─────────────────┐
│ Canonical       │
│ Repository      │
└─────────────────┘
```

**Steps**:
10. Add lineage metadata and audit info
11. Validate canonical model compliance
12. Store in canonical repository

## Query Flow

### Canonical Data Retrieval

```
┌─────────────┐
│  Consumer   │
└──────┬──────┘
       │
       │ 1. Query
       ▼
┌─────────────────┐
│ Access Interface│
└──────┬──────────┘
       │
       │ 2. Retrieve
       ▼
┌─────────────────┐
│ Canonical       │
│ Repository      │
└──────┬──────────┘
       │
       │ 3. Data + Lineage
       ▼
┌─────────────┐
│  Consumer   │
└─────────────┘
```

## Processing Modes

### Batch Processing
- Scheduled data pulls
- Bulk transformations
- Periodic updates

### Stream Processing
- Real-time data ingestion
- Continuous transformations
- Live updates

### Event-Driven
- Message queue integration
- Event-triggered processing
- Asynchronous workflows

## Error Handling Flow

```
Error Detected
     │
     ├─ Transient? ──Yes─→ Retry with backoff
     │                           │
     │                           ├─ Success → Continue
     │                           └─ Fail → Circuit breaker
     │
     └─ Permanent? ──Yes─→ Dead letter queue
                                 │
                                 └─ Alert + Log
```

## Data Lineage Example

**Source Data**:
```json
{
  "cust_id": "12345",
  "first_name": "John",
  "last_name": "Doe",
  "email": "JOHN.DOE@EXAMPLE.COM"
}
```

**Canonical Data with Lineage**:
```json
{
  "data": {
    "customer": {
      "id": "12345",
      "fullName": "John Doe",
      "email": "john.doe@example.com"
    }
  },
  "lineage": {
    "source": {
      "providerId": "crm-api",
      "sourceTimestamp": "2025-10-21T21:47:00Z"
    },
    "transformation": {
      "schemaMapping": "crm-to-canonical-v1",
      "transformations": [
        {
          "field": "fullName",
          "operation": "concat",
          "inputs": ["first_name", "last_name"]
        },
        {
          "field": "email",
          "operation": "lowercase",
          "input": "email"
        }
      ]
    },
    "originalData": {
      "cust_id": "12345",
      "first_name": "John",
      "last_name": "Doe",
      "email": "JOHN.DOE@EXAMPLE.COM"
    }
  }
}
```
