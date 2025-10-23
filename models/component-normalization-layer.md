# Normalization Layer Component Diagram

## Overview
Detailed view of the Normalization Layer components.

```mermaid
graph TB
    IN[Validated Provider Data] --> SM
    
    subgraph Schema Mapping
        SM[Schema Mapper]
        MAPPING_STORE[(Mapping Definitions)]
        MAPPING_ENGINE[Mapping Engine]
    end
    
    subgraph Data Transformation
        DT[Data Transformer]
        RULE_ENGINE[Rule Engine]
        RULE_STORE[(Transformation Rules)]
        CUSTOM_TRANSFORMS[Custom Transformers]
    end
    
    subgraph Enrichment
        EE[Enrichment Engine]
        LINEAGE_BUILDER[Lineage Builder]
        AUDIT_LOGGER[Audit Logger]
        METADATA_GEN[Metadata Generator]
    end
    
    subgraph Validation
        VE[Validation Engine]
        CANONICAL_SCHEMA[(Canonical Schema)]
        BUSINESS_RULES[(Business Rules)]
        QUALITY_CHECKER[Quality Checker]
    end
    
    SM --> MAPPING_STORE
    SM --> MAPPING_ENGINE
    MAPPING_ENGINE -->|Mapped Data| DT
    
    DT --> RULE_ENGINE
    DT --> CUSTOM_TRANSFORMS
    RULE_ENGINE --> RULE_STORE
    DT -->|Transformed Data| EE
    
    EE --> LINEAGE_BUILDER
    EE --> AUDIT_LOGGER
    EE --> METADATA_GEN
    EE -->|Enriched Data| VE
    
    VE --> CANONICAL_SCHEMA
    VE --> BUSINESS_RULES
    VE --> QUALITY_CHECKER
    VE -->|Canonical Data| OUT[To Canonical Layer]
    
    style SM fill:#9b59b6,stroke:#7d3c98,color:#fff
    style DT fill:#9b59b6,stroke:#7d3c98,color:#fff
    style EE fill:#9b59b6,stroke:#7d3c98,color:#fff
    style VE fill:#9b59b6,stroke:#7d3c98,color:#fff
    style MAPPING_ENGINE fill:#8e44ad,stroke:#6c3483,color:#fff
    style RULE_ENGINE fill:#8e44ad,stroke:#6c3483,color:#fff
    style LINEAGE_BUILDER fill:#8e44ad,stroke:#6c3483,color:#fff
    style QUALITY_CHECKER fill:#8e44ad,stroke:#6c3483,color:#fff
```

## Component Responsibilities

### Schema Mapping
- **Schema Mapper**: Orchestrates schema mapping process
- **Mapping Definitions**: Declarative field mappings (provider → canonical)
- **Mapping Engine**: Executes mapping logic

Capabilities:
- Direct field mapping (1:1)
- Computed fields (multiple inputs)
- Conditional mapping (rule-based)
- Nested structure flattening/nesting
- Type conversion

### Data Transformation
- **Data Transformer**: Orchestrates transformation pipeline
- **Rule Engine**: Executes transformation rules
- **Transformation Rules**: Declarative transformation definitions
- **Custom Transformers**: Pluggable transformation functions

Transformation Types:
- Type conversion (string → number, date parsing)
- Value mapping (lookup tables, enumerations)
- Calculation (derived values, aggregations)
- Normalization (format standardization)
- Filtering (conditional inclusion)

### Enrichment
- **Enrichment Engine**: Adds metadata to transformed data
- **Lineage Builder**: Constructs lineage metadata
- **Audit Logger**: Records transformation events
- **Metadata Generator**: Generates quality and version metadata

Enrichment Data:
- Source provenance (provider, system, timestamp)
- Transformation history (mappings, rules applied)
- Data quality metrics (completeness, accuracy)
- Version information (schema, data versions)
- Original data preservation

### Validation
- **Validation Engine**: Ensures canonical model compliance
- **Canonical Schema**: Target schema definition
- **Business Rules**: Domain-specific validation rules
- **Quality Checker**: Assesses data quality

Validation Checks:
- Schema compliance (structure, types, required fields)
- Business rule validation (domain constraints)
- Data quality assessment (completeness, accuracy, consistency)
- Referential integrity (cross-entity relationships)
