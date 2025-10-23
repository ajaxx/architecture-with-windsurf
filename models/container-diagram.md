# Container Diagram

## Overview
This diagram shows the major containers (applications/services) within the data integration layer.

```mermaid
graph TB
    subgraph Data Sources
        SRC1[REST API Provider]
        SRC2[Database Provider]
        SRC3[File Provider]
        SRC4[Message Queue Provider]
    end
    
    subgraph Data Integration Layer
        subgraph Provider Layer
            PA[Provider Adapters]
            TH[Transport Handlers]
            FP[Format Parsers]
        end
        
        subgraph Normalization Layer
            SM[Schema Mapper]
            DT[Data Transformer]
            EE[Enrichment Engine]
        end
        
        subgraph Canonical Layer
            CS[Canonical Schema]
            LM[Lineage Metadata Store]
            API[Access API]
        end
        
        subgraph Extensibility Layer
            PR[Provider Registry]
            CM[Config Manager]
            HM[Health Monitor]
        end
    end
    
    subgraph Data Consumers
        CONS1[Analytics]
        CONS2[Reporting]
        CONS3[Applications]
    end
    
    SRC1 --> PA
    SRC2 --> PA
    SRC3 --> PA
    SRC4 --> PA
    
    PA --> TH
    TH --> FP
    FP --> SM
    SM --> DT
    DT --> EE
    EE --> CS
    EE --> LM
    
    CS --> API
    LM --> API
    
    API --> CONS1
    API --> CONS2
    API --> CONS3
    
    PR -.manages.-> PA
    CM -.configures.-> PA
    HM -.monitors.-> PA
    
    style PA fill:#e74c3c,stroke:#c0392b,color:#fff
    style TH fill:#e74c3c,stroke:#c0392b,color:#fff
    style FP fill:#e74c3c,stroke:#c0392b,color:#fff
    style SM fill:#9b59b6,stroke:#7d3c98,color:#fff
    style DT fill:#9b59b6,stroke:#7d3c98,color:#fff
    style EE fill:#9b59b6,stroke:#7d3c98,color:#fff
    style CS fill:#3498db,stroke:#2874a6,color:#fff
    style LM fill:#3498db,stroke:#2874a6,color:#fff
    style API fill:#3498db,stroke:#2874a6,color:#fff
    style PR fill:#f39c12,stroke:#d68910,color:#fff
    style CM fill:#f39c12,stroke:#d68910,color:#fff
    style HM fill:#f39c12,stroke:#d68910,color:#fff
```

## Container Descriptions

### Provider Layer (Red)
- **Provider Adapters**: Source-specific integration implementations
- **Transport Handlers**: Protocol abstraction (HTTP, gRPC, JDBC, etc.)
- **Format Parsers**: Data format conversion (JSON, XML, CSV, etc.)

### Normalization Layer (Purple)
- **Schema Mapper**: Maps provider schemas to canonical schema
- **Data Transformer**: Applies transformation and business rules
- **Enrichment Engine**: Adds lineage metadata and audit information

### Canonical Layer (Blue)
- **Canonical Schema**: Unified data model definition
- **Lineage Metadata Store**: Tracks data provenance and transformations
- **Access API**: Query interface for consumers

### Extensibility Layer (Orange)
- **Provider Registry**: Dynamic provider registration/discovery
- **Config Manager**: Provider configuration management
- **Health Monitor**: Provider health and performance tracking
