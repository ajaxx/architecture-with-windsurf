# Data Query Sequence Diagram

## Overview
This sequence diagram shows how consumers query canonical data with lineage.

```mermaid
sequenceDiagram
    participant CONS as Consumer
    participant API as Access API
    participant AUTH as Authorization
    participant QE as Query Engine
    participant CR as Canonical Repository
    participant LR as Lineage Repository
    participant CACHE as Cache Layer
    
    Note over CONS,API: Phase 1: Request
    CONS->>API: Query Request (with filters)
    API->>AUTH: Validate Credentials
    AUTH->>AUTH: Check Permissions
    alt Unauthorized
        AUTH-->>API: Access Denied
        API-->>CONS: 403 Forbidden
    else Authorized
        AUTH-->>API: Access Granted
    end
    
    Note over API,CACHE: Phase 2: Cache Check
    API->>CACHE: Check Cache
    alt Cache Hit
        CACHE-->>API: Cached Result
        API-->>CONS: Query Result
    else Cache Miss
        CACHE-->>API: Not Found
    end
    
    Note over QE: Phase 3: Query Processing
    API->>QE: Parse & Optimize Query
    QE->>QE: Validate Query Syntax
    QE->>QE: Apply Security Filters
    QE->>QE: Optimize Query Plan
    
    Note over CR: Phase 4: Data Retrieval
    QE->>CR: Execute Query
    CR->>CR: Fetch Canonical Data
    CR-->>QE: Data Results
    
    Note over LR: Phase 5: Lineage Retrieval
    alt Include Lineage Requested
        QE->>LR: Fetch Lineage for Results
        LR->>LR: Retrieve Lineage Metadata
        LR->>LR: Retrieve Transformation History
        LR->>LR: Retrieve Source Provenance
        LR-->>QE: Lineage Data
        QE->>QE: Merge Data with Lineage
    end
    
    Note over QE,API: Phase 6: Response Assembly
    QE->>QE: Format Response
    QE->>QE: Apply Pagination
    QE->>QE: Calculate Metadata (count, etc.)
    QE-->>API: Query Result
    
    Note over CACHE: Phase 7: Cache Update
    API->>CACHE: Store Result
    CACHE-->>API: Cached
    
    Note over API,CONS: Phase 8: Response
    API->>API: Add Response Headers
    API-->>CONS: Query Result + Lineage
    
    CONS->>CONS: Process Results
```

## Query Types

### Simple Query
```json
{
  "entity": "customer",
  "filters": {
    "email": "john.doe@example.com"
  },
  "includeLineage": false
}
```

### Query with Lineage
```json
{
  "entity": "order",
  "filters": {
    "customerId": "12345",
    "orderDate": {
      "gte": "2025-01-01"
    }
  },
  "includeLineage": true,
  "lineageDepth": "full"
}
```

### Aggregation Query
```json
{
  "entity": "order",
  "aggregation": {
    "groupBy": ["status"],
    "metrics": [
      {"field": "totalAmount", "operation": "sum"},
      {"field": "id", "operation": "count"}
    ]
  },
  "includeLineage": false
}
```

## Response Format

### Data Only
```json
{
  "data": [
    {
      "customer": {
        "id": "12345",
        "email": "john.doe@example.com",
        "fullName": "John Doe"
      }
    }
  ],
  "metadata": {
    "count": 1,
    "page": 1,
    "pageSize": 10
  }
}
```

### Data with Lineage
```json
{
  "data": [
    {
      "customer": {
        "id": "12345",
        "email": "john.doe@example.com",
        "fullName": "John Doe"
      },
      "lineage": {
        "source": {
          "providerId": "crm-api",
          "sourceTimestamp": "2025-10-21T21:47:00Z"
        },
        "transformation": {
          "schemaMapping": "crm-to-canonical-v1",
          "transformations": [...]
        },
        "originalData": {...}
      }
    }
  ],
  "metadata": {
    "count": 1,
    "page": 1,
    "pageSize": 10
  }
}
```

## Performance Optimizations

1. **Caching**: Frequently accessed data cached at multiple levels
2. **Query Optimization**: Query plans optimized before execution
3. **Pagination**: Large result sets paginated
4. **Selective Lineage**: Lineage retrieved only when requested
5. **Indexing**: Canonical data indexed for fast retrieval
