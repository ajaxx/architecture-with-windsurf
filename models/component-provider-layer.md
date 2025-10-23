# Provider Layer Component Diagram

## Overview
Detailed view of the Provider Layer components and their interactions.

```mermaid
graph TB
    subgraph Data Sources
        API[External API]
        DB[(Database)]
        FILE[File System]
    end
    
    subgraph Provider Adapters
        REST_ADAPTER[REST API Adapter]
        DB_ADAPTER[Database Adapter]
        FILE_ADAPTER[File Adapter]
    end
    
    subgraph Transport Handlers
        HTTP[HTTP Handler]
        JDBC[JDBC Handler]
        FS[File System Handler]
    end
    
    subgraph Format Parsers
        JSON[JSON Parser]
        XML[XML Parser]
        CSV[CSV Parser]
        AVRO[Avro Parser]
    end
    
    subgraph Schema Validation
        VALIDATOR[Schema Validator]
        SCHEMA_STORE[(Provider Schemas)]
    end
    
    subgraph Support Services
        AUTH[Authentication Manager]
        RETRY[Retry Handler]
        CACHE[Response Cache]
    end
    
    API --> REST_ADAPTER
    DB --> DB_ADAPTER
    FILE --> FILE_ADAPTER
    
    REST_ADAPTER --> HTTP
    DB_ADAPTER --> JDBC
    FILE_ADAPTER --> FS
    
    HTTP --> JSON
    HTTP --> XML
    JDBC --> JSON
    FS --> CSV
    FS --> JSON
    FS --> AVRO
    
    JSON --> VALIDATOR
    XML --> VALIDATOR
    CSV --> VALIDATOR
    AVRO --> VALIDATOR
    
    VALIDATOR --> SCHEMA_STORE
    
    AUTH -.authenticates.-> REST_ADAPTER
    AUTH -.authenticates.-> DB_ADAPTER
    RETRY -.wraps.-> HTTP
    RETRY -.wraps.-> JDBC
    CACHE -.caches.-> HTTP
    
    VALIDATOR -->|Validated Data| OUT[To Normalization Layer]
    
    style REST_ADAPTER fill:#e74c3c,stroke:#c0392b,color:#fff
    style DB_ADAPTER fill:#e74c3c,stroke:#c0392b,color:#fff
    style FILE_ADAPTER fill:#e74c3c,stroke:#c0392b,color:#fff
    style HTTP fill:#e67e22,stroke:#ca6f1e,color:#fff
    style JDBC fill:#e67e22,stroke:#ca6f1e,color:#fff
    style FS fill:#e67e22,stroke:#ca6f1e,color:#fff
    style JSON fill:#f39c12,stroke:#d68910,color:#fff
    style XML fill:#f39c12,stroke:#d68910,color:#fff
    style CSV fill:#f39c12,stroke:#d68910,color:#fff
    style AVRO fill:#f39c12,stroke:#d68910,color:#fff
    style VALIDATOR fill:#16a085,stroke:#138d75,color:#fff
```

## Component Responsibilities

### Provider Adapters
- **REST API Adapter**: Integrates with RESTful web services
- **Database Adapter**: Connects to SQL/NoSQL databases
- **File Adapter**: Reads from local or cloud file systems

Each adapter:
- Implements `IDataProvider` interface
- Manages connection lifecycle
- Handles provider-specific authentication
- Emits standardized data events

### Transport Handlers
- **HTTP Handler**: Manages HTTP/HTTPS connections, handles REST/GraphQL
- **JDBC Handler**: Database connection pooling, query execution
- **File System Handler**: Local and cloud storage access (S3, Azure Blob, GCS)

Responsibilities:
- Protocol-specific communication
- Connection management and pooling
- Error handling and retries
- Request/response serialization

### Format Parsers
- **JSON Parser**: Parse JSON documents
- **XML Parser**: Parse XML with DOM/SAX
- **CSV Parser**: Parse delimited text files
- **Avro Parser**: Parse binary Avro format

Responsibilities:
- Convert raw bytes/strings to structured data
- Handle format-specific quirks
- Support streaming for large datasets
- Validate format syntax

### Schema Validation
- **Schema Validator**: Validates data against provider schema
- **Provider Schemas**: Repository of provider-specific schemas

Responsibilities:
- Validate data structure and types
- Infer schema for schemaless sources
- Report validation errors with context
- Support schema versioning

### Support Services
- **Authentication Manager**: Centralized credential management
- **Retry Handler**: Exponential backoff, circuit breaker
- **Response Cache**: Cache frequently accessed data
