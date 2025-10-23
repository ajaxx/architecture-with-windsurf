# System Context Diagram

## Overview
This diagram shows the data integration layer in the context of external systems and users.

```mermaid
graph TB
    subgraph External Systems
        REST[REST APIs]
        DB[(Databases)]
        FILES[File Systems]
        MQ[Message Queues]
        GRPC[gRPC Services]
    end
    
    subgraph Data Integration Layer
        DIL[Common Data Integration Layer]
    end
    
    subgraph Consumers
        ANALYTICS[Analytics Platform]
        REPORTING[Reporting System]
        ML[ML Pipelines]
        APPS[Business Applications]
    end
    
    REST -->|Raw Data| DIL
    DB -->|Raw Data| DIL
    FILES -->|Raw Data| DIL
    MQ -->|Raw Data| DIL
    GRPC -->|Raw Data| DIL
    
    DIL -->|Canonical Data + Lineage| ANALYTICS
    DIL -->|Canonical Data + Lineage| REPORTING
    DIL -->|Canonical Data + Lineage| ML
    DIL -->|Canonical Data + Lineage| APPS
    
    style DIL fill:#4a90e2,stroke:#2e5c8a,stroke-width:3px,color:#fff
    style REST fill:#f39c12,stroke:#d68910,color:#fff
    style DB fill:#f39c12,stroke:#d68910,color:#fff
    style FILES fill:#f39c12,stroke:#d68910,color:#fff
    style MQ fill:#f39c12,stroke:#d68910,color:#fff
    style GRPC fill:#f39c12,stroke:#d68910,color:#fff
    style ANALYTICS fill:#27ae60,stroke:#1e8449,color:#fff
    style REPORTING fill:#27ae60,stroke:#1e8449,color:#fff
    style ML fill:#27ae60,stroke:#1e8449,color:#fff
    style APPS fill:#27ae60,stroke:#1e8449,color:#fff
```

## Description

**External Systems (Data Sources)**:
- REST APIs, Databases, File Systems, Message Queues, gRPC Services
- Provide raw data in various formats and schemas
- Each has unique transport, authentication, and data structure

**Data Integration Layer**:
- Central system that ingests, normalizes, and enriches data
- Provides unified canonical model with lineage tracking
- Abstracts complexity of heterogeneous sources

**Consumers**:
- Analytics platforms, reporting systems, ML pipelines, business applications
- Consume normalized data through standard interface
- Access lineage information for traceability and compliance
