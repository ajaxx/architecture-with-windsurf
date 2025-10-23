# Canonical Model Class Diagram

## Overview
Core interfaces and classes for the Canonical Model Layer.

```mermaid
classDiagram
    class ICanonicalDataAccess {
        <<interface>>
        +query(query: Query) Promise~QueryResult~
        +queryWithLineage(query: Query) Promise~QueryResultWithLineage~
        +getById(id: string) Promise~CanonicalData~
        +getByIdWithLineage(id: string) Promise~CanonicalDataWithLineage~
        +getLineage(dataId: string) Promise~LineageInfo~
        +traceToSource(dataId: string) Promise~SourceTrace~
        +search(criteria: SearchCriteria) Promise~SearchResult~
    }
    
    class ICanonicalRepository {
        <<interface>>
        +save(data: CanonicalData) Promise~string~
        +update(id: string, data: CanonicalData) Promise~void~
        +delete(id: string) Promise~void~
        +findById(id: string) Promise~CanonicalData~
        +findByQuery(query: Query) Promise~CanonicalData[]~
    }
    
    class ILineageRepository {
        <<interface>>
        +saveLineage(dataId: string, lineage: LineageInfo) Promise~void~
        +getLineage(dataId: string) Promise~LineageInfo~
        +getLineageHistory(dataId: string) Promise~LineageInfo[]~
        +traceToSource(dataId: string) Promise~SourceTrace~
        +findByProvider(providerId: string) Promise~LineageInfo[]~
    }
    
    class CanonicalDataAccess {
        -ICanonicalRepository canonicalRepo
        -ILineageRepository lineageRepo
        -QueryEngine queryEngine
        -CacheManager cache
        +query(query)
        +queryWithLineage(query)
        +getById(id)
        +traceToSource(dataId)
    }
    
    class CanonicalSchema {
        +String schemaId
        +String version
        +Map~String,DomainSchema~ domains
        +DateTime createdAt
        +DateTime updatedAt
        +validateData(data: any) ValidationResult
        +getFieldSchema(path: string) FieldSchema
    }
    
    class DomainSchema {
        +String domainName
        +Map~String,FieldSchema~ fields
        +String[] requiredFields
        +Map~String,Relationship~ relationships
    }
    
    class FieldSchema {
        +String fieldName
        +DataType type
        +boolean required
        +String format
        +any defaultValue
        +Constraint[] constraints
        +String description
    }
    
    class Relationship {
        +String relationshipType
        +String targetDomain
        +String targetField
        +Cardinality cardinality
    }
    
    class CanonicalData {
        +String id
        +String schemaVersion
        +Map~String,DomainData~ domains
        +DateTime createdAt
        +DateTime updatedAt
    }
    
    class DomainData {
        +String domainName
        +Map~String,any~ fields
    }
    
    class CanonicalDataWithLineage {
        +CanonicalData data
        +LineageInfo lineage
    }
    
    class Query {
        +String entity
        +Map~String,any~ filters
        +String[] fields
        +SortConfig[] sort
        +PaginationConfig pagination
        +boolean includeLineage
    }
    
    class QueryResult {
        +CanonicalData[] data
        +ResultMetadata metadata
    }
    
    class QueryResultWithLineage {
        +CanonicalDataWithLineage[] data
        +ResultMetadata metadata
    }
    
    class ResultMetadata {
        +int totalCount
        +int page
        +int pageSize
        +boolean hasMore
        +DateTime queryTime
    }
    
    class SourceTrace {
        +String dataId
        +ProviderInfo provider
        +String sourceSystem
        +DateTime sourceTimestamp
        +TransformationChain transformations
        +any originalData
    }
    
    class TransformationChain {
        +TransformationStep[] steps
        +DateTime startTime
        +DateTime endTime
        +int totalSteps
    }
    
    class TransformationStep {
        +int stepNumber
        +String stepType
        +String operation
        +Map~String,any~ parameters
        +any inputData
        +any outputData
        +DateTime timestamp
    }
    
    ICanonicalDataAccess <|.. CanonicalDataAccess : implements
    
    CanonicalDataAccess --> ICanonicalRepository : uses
    CanonicalDataAccess --> ILineageRepository : uses
    
    CanonicalSchema --> DomainSchema : contains
    DomainSchema --> FieldSchema : contains
    DomainSchema --> Relationship : defines
    
    CanonicalData --> DomainData : contains
    
    CanonicalDataWithLineage --> CanonicalData : contains
    CanonicalDataWithLineage --> LineageInfo : contains
    
    Query --> QueryResult : produces
    Query --> QueryResultWithLineage : produces
    
    QueryResult --> CanonicalData : contains
    QueryResultWithLineage --> CanonicalDataWithLineage : contains
    
    SourceTrace --> TransformationChain : contains
    TransformationChain --> TransformationStep : contains
```

## Key Components

### Access Layer
- **ICanonicalDataAccess**: Primary interface for querying canonical data
- **CanonicalDataAccess**: Implementation with caching and optimization
- Supports queries with or without lineage information

### Schema Definition
- **CanonicalSchema**: Defines the unified data model
- **DomainSchema**: Domain-specific schema (customer, order, product, etc.)
- **FieldSchema**: Field-level schema with types and constraints
- **Relationship**: Cross-domain relationships

### Data Model
- **CanonicalData**: Normalized data in canonical format
- **DomainData**: Domain-specific data instances
- **CanonicalDataWithLineage**: Data combined with lineage metadata

### Query Model
- **Query**: Flexible query specification with filters, sorting, pagination
- **QueryResult**: Query results with metadata
- **QueryResultWithLineage**: Results including lineage information

### Lineage Tracking
- **SourceTrace**: Complete trace from canonical data to source
- **TransformationChain**: Ordered sequence of transformations
- **TransformationStep**: Individual transformation with input/output

## Usage Patterns

### Query Canonical Data
```typescript
const query = {
  entity: "customer",
  filters: { email: "john.doe@example.com" },
  includeLineage: false
};
const result = await dataAccess.query(query);
```

### Query with Lineage
```typescript
const query = {
  entity: "order",
  filters: { customerId: "12345" },
  includeLineage: true
};
const result = await dataAccess.queryWithLineage(query);
```

### Trace to Source
```typescript
const trace = await dataAccess.traceToSource("data-id-123");
// Returns complete transformation history and original source data
```
