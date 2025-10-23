# Data Ingestion Sequence Diagram

## Overview
This sequence diagram shows the complete flow of data from source to canonical storage.

```mermaid
sequenceDiagram
    participant SRC as Data Source
    participant PA as Provider Adapter
    participant TH as Transport Handler
    participant FP as Format Parser
    participant SV as Schema Validator
    participant SM as Schema Mapper
    participant DT as Data Transformer
    participant EE as Enrichment Engine
    participant VE as Validation Engine
    participant CR as Canonical Repository
    participant LR as Lineage Repository
    
    Note over PA: Phase 1: Acquisition
    PA->>SRC: Connect & Authenticate
    SRC-->>PA: Connection Established
    PA->>SRC: Request Data
    SRC-->>PA: Raw Data Response
    
    Note over TH: Phase 2: Transport
    PA->>TH: Process Raw Data
    TH->>TH: Handle Protocol
    TH-->>PA: Structured Response
    
    Note over FP: Phase 3: Parsing
    PA->>FP: Parse Data
    FP->>FP: Convert Format to Objects
    FP-->>PA: Parsed Data
    
    Note over SV: Phase 4: Validation
    PA->>SV: Validate Against Provider Schema
    SV->>SV: Check Structure & Types
    alt Validation Failed
        SV-->>PA: Validation Errors
        PA->>PA: Log Error & Retry/Skip
    else Validation Passed
        SV-->>PA: Validated Data
    end
    
    Note over SM: Phase 5: Schema Mapping
    PA->>SM: Map to Canonical Schema
    SM->>SM: Load Mapping Definition
    SM->>SM: Apply Field Mappings
    SM-->>DT: Mapped Data
    
    Note over DT: Phase 6: Transformation
    DT->>DT: Load Transformation Rules
    DT->>DT: Apply Type Conversions
    DT->>DT: Execute Business Logic
    DT->>DT: Calculate Derived Fields
    DT-->>EE: Transformed Data
    
    Note over EE: Phase 7: Enrichment
    EE->>EE: Build Lineage Metadata
    EE->>EE: Add Source Provenance
    EE->>EE: Add Timestamps
    EE->>EE: Preserve Original Data
    EE->>EE: Generate Quality Metrics
    EE-->>VE: Enriched Data
    
    Note over VE: Phase 8: Final Validation
    VE->>VE: Validate Canonical Schema
    VE->>VE: Check Business Rules
    VE->>VE: Assess Data Quality
    alt Validation Failed
        VE-->>PA: Validation Errors
        PA->>PA: Log & Handle Error
    else Validation Passed
        VE-->>CR: Canonical Data
        VE-->>LR: Lineage Metadata
    end
    
    Note over CR,LR: Phase 9: Storage
    CR->>CR: Store Canonical Data
    LR->>LR: Store Lineage Info
    CR-->>PA: Success
    LR-->>PA: Success
    
    PA->>PA: Emit Success Event
```

## Flow Description

### Phase 1: Acquisition
Provider adapter connects to data source and retrieves raw data using appropriate authentication.

### Phase 2: Transport
Transport handler manages protocol-specific communication (HTTP, gRPC, JDBC, etc.).

### Phase 3: Parsing
Format parser converts raw data (JSON, XML, CSV, etc.) into structured objects.

### Phase 4: Validation
Schema validator ensures data conforms to provider's expected schema.

### Phase 5: Schema Mapping
Schema mapper transforms provider schema to canonical schema using mapping definitions.

### Phase 6: Transformation
Data transformer applies business rules, type conversions, and calculations.

### Phase 7: Enrichment
Enrichment engine adds lineage metadata, audit information, and preserves original data.

### Phase 8: Final Validation
Validation engine ensures data meets canonical schema and business rules.

### Phase 9: Storage
Canonical data and lineage metadata are persisted to respective repositories.

## Error Handling

At each phase, errors are:
1. Logged with full context
2. Classified (transient vs permanent)
3. Handled appropriately (retry, skip, alert)
4. Tracked in metrics
