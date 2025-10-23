# Architecture Models

This directory contains visual models of the Common Data Integration Layer architecture using Mermaid diagrams.

## Model Index

### System-Level Models

#### [System Context Diagram](system-context.md)
Shows the integration layer in context with external systems and consumers.
- **Purpose**: High-level view of system boundaries
- **Audience**: Executives, stakeholders, architects
- **Key Elements**: Data sources, integration layer, consumers

#### [Container Diagram](container-diagram.md)
Shows major containers (applications/services) within the integration layer.
- **Purpose**: Logical architecture and major components
- **Audience**: Architects, technical leads
- **Key Elements**: Provider layer, normalization layer, canonical layer, extensibility layer

### Component Models

#### [Provider Layer Components](component-provider-layer.md)
Detailed view of provider layer components and interactions.
- **Purpose**: Provider integration architecture
- **Key Components**: Provider adapters, transport handlers, format parsers, schema validators
- **Use Case**: Understanding data acquisition and parsing

#### [Normalization Layer Components](component-normalization-layer.md)
Detailed view of normalization layer components.
- **Purpose**: Data transformation architecture
- **Key Components**: Schema mapper, data transformer, enrichment engine, validation engine
- **Use Case**: Understanding data normalization and lineage tracking

### Sequence Diagrams

#### [Data Ingestion Flow](sequence-ingestion-flow.md)
Complete flow from data source to canonical storage.
- **Purpose**: End-to-end data ingestion process
- **Phases**: Acquisition, parsing, mapping, transformation, enrichment, validation, storage
- **Use Case**: Understanding data flow and processing steps

#### [Query Flow](sequence-query-flow.md)
How consumers query canonical data with lineage.
- **Purpose**: Data retrieval and lineage access
- **Phases**: Request, authorization, cache check, query execution, lineage retrieval, response
- **Use Case**: Understanding data access patterns

### Class Diagrams

#### [Provider Layer Interfaces](class-diagram-provider-interfaces.md)
Core interfaces and classes for provider integration.
- **Key Interfaces**: IDataProvider, ITransportHandler, IFormatParser, ISchemaValidator
- **Key Classes**: RestApiProvider, DatabaseProvider, FileProvider
- **Use Case**: Implementing new data providers

#### [Normalization Layer Interfaces](class-diagram-normalization-interfaces.md)
Core interfaces and classes for data normalization.
- **Key Interfaces**: ISchemaMapper, IDataTransformer, IEnrichmentEngine, IValidationEngine
- **Key Classes**: SchemaMapping, TransformationRule, LineageInfo
- **Use Case**: Implementing transformation logic

#### [Canonical Model](class-diagram-canonical-model.md)
Core interfaces and classes for canonical data access.
- **Key Interfaces**: ICanonicalDataAccess, ICanonicalRepository, ILineageRepository
- **Key Classes**: CanonicalSchema, CanonicalData, SourceTrace
- **Use Case**: Querying canonical data and lineage

### Deployment Models

#### [Deployment Architecture](deployment-architecture.md)
Various deployment patterns and infrastructure.
- **Patterns**: Microservices, event-driven, batch processing, serverless, hybrid
- **Infrastructure**: Observability, security, data management
- **Use Case**: Selecting deployment strategy

## How to Use These Models

### For Architects
1. Start with **System Context** for overall understanding
2. Review **Container Diagram** for logical architecture
3. Study **Component Diagrams** for detailed design
4. Review **Deployment Architecture** for implementation options

### For Developers
1. Review **Sequence Diagrams** to understand data flows
2. Study **Class Diagrams** for interface contracts
3. Reference **Component Diagrams** for implementation guidance
4. Use models as reference during development

### For Stakeholders
1. Start with **System Context** for business value
2. Review **Deployment Architecture** for infrastructure needs
3. Use **Sequence Diagrams** to understand capabilities

## Viewing the Diagrams

These diagrams use **Mermaid** syntax and can be viewed in:
- **GitHub**: Renders automatically in markdown
- **VS Code**: Install Mermaid extension
- **Markdown Preview Enhanced**: VS Code extension
- **Online**: [Mermaid Live Editor](https://mermaid.live)
- **Documentation Sites**: GitBook, Docusaurus, MkDocs

## Model Conventions

### Color Coding
- **Red/Orange**: Provider layer components
- **Purple**: Normalization layer components
- **Blue**: Canonical layer components
- **Yellow/Orange**: Extensibility and support components
- **Green**: Consumer applications
- **Gray**: Infrastructure and cross-cutting concerns

### Diagram Types
- **Graph TB/LR**: Component and deployment diagrams
- **SequenceDiagram**: Process flows
- **ClassDiagram**: Interface and class structures

## Updating Models

When updating the architecture:
1. Update relevant diagrams to reflect changes
2. Maintain consistency across related diagrams
3. Update this README if adding new diagrams
4. Ensure diagrams render correctly in target viewers

## Related Documentation

- [Architecture Overview](../docs/architecture-overview.md)
- [Component Design](../docs/component-design.md)
- [Data Flow](../docs/data-flow.md)
- [Integration Guide](../docs/integration-guide.md)
