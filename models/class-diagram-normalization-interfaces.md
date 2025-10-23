# Normalization Layer Class Diagram

## Overview
Core interfaces and classes for the Normalization Layer.

```mermaid
classDiagram
    class ISchemaMapper {
        <<interface>>
        +createMapping(providerSchema: ProviderSchema, canonicalSchema: CanonicalSchema) SchemaMapping
        +applyMapping(data: ParsedData, mapping: SchemaMapping) MappedData
        +validateMapping(mapping: SchemaMapping) ValidationResult
    }
    
    class IDataTransformer {
        <<interface>>
        +transform(mappedData: MappedData, rules: TransformationRule[]) TransformedData
        +applyRule(value: any, rule: TransformationRule) any
        +registerCustomTransform(name: string, transformer: CustomTransformer) void
    }
    
    class IEnrichmentEngine {
        <<interface>>
        +enrich(transformedData: TransformedData, context: EnrichmentContext) EnrichedData
        +addLineage(data: any, lineageInfo: LineageInfo) any
        +addAudit(data: any, auditInfo: AuditInfo) any
    }
    
    class IValidationEngine {
        <<interface>>
        +validate(enrichedData: EnrichedData, canonicalSchema: CanonicalSchema) ValidationResult
        +validateBusinessRules(data: any, rules: BusinessRule[]) RuleValidationResult[]
        +assessDataQuality(data: any) DataQualityMetrics
    }
    
    class SchemaMapper {
        -MappingRepository mappingRepo
        -MappingEngine engine
        +createMapping(providerSchema, canonicalSchema)
        +applyMapping(data, mapping)
    }
    
    class DataTransformer {
        -RuleEngine ruleEngine
        -Map~String,CustomTransformer~ customTransformers
        +transform(mappedData, rules)
        +applyRule(value, rule)
        +registerCustomTransform(name, transformer)
    }
    
    class EnrichmentEngine {
        -LineageBuilder lineageBuilder
        -AuditLogger auditLogger
        -MetadataGenerator metadataGen
        +enrich(transformedData, context)
        +addLineage(data, lineageInfo)
    }
    
    class ValidationEngine {
        -SchemaValidator schemaValidator
        -BusinessRuleValidator ruleValidator
        -QualityChecker qualityChecker
        +validate(enrichedData, canonicalSchema)
        +validateBusinessRules(data, rules)
    }
    
    class SchemaMapping {
        +String mappingId
        +String sourceProvider
        +String targetSchema
        +FieldMapping[] fieldMappings
        +String version
    }
    
    class FieldMapping {
        +String targetField
        +String[] sourceFields
        +String transform
        +Map~String,any~ transformParams
        +MappingType mappingType
    }
    
    class TransformationRule {
        +String ruleId
        +String field
        +TransformationType type
        +String operation
        +Map~String,any~ params
        +String[] dependencies
    }
    
    class LineageInfo {
        +String dataId
        +SourceInfo source
        +IngestionInfo ingestion
        +TransformationInfo transformation
        +QualityInfo quality
        +VersionInfo version
        +any originalData
    }
    
    class SourceInfo {
        +String providerId
        +String providerName
        +String sourceSystem
        +DateTime sourceTimestamp
    }
    
    class TransformationInfo {
        +String schemaMapping
        +String[] transformationRules
        +DateTime processingTimestamp
        +TransformationStep[] steps
    }
    
    class DataQualityMetrics {
        +String validationStatus
        +double completeness
        +double accuracy
        +double consistency
        +QualityIssue[] issues
    }
    
    class EnrichedData {
        +any data
        +LineageInfo lineage
        +Map~String,any~ metadata
    }
    
    class ValidationResult {
        +boolean isValid
        +ValidationError[] errors
        +ValidationWarning[] warnings
        +DataQualityMetrics quality
    }
    
    ISchemaMapper <|.. SchemaMapper : implements
    IDataTransformer <|.. DataTransformer : implements
    IEnrichmentEngine <|.. EnrichmentEngine : implements
    IValidationEngine <|.. ValidationEngine : implements
    
    SchemaMapper --> SchemaMapping : creates/uses
    SchemaMapping --> FieldMapping : contains
    
    DataTransformer --> TransformationRule : applies
    
    EnrichmentEngine --> LineageInfo : creates
    LineageInfo --> SourceInfo : contains
    LineageInfo --> TransformationInfo : contains
    
    EnrichmentEngine --> EnrichedData : produces
    
    ValidationEngine --> ValidationResult : produces
    ValidationResult --> DataQualityMetrics : contains
```

## Key Relationships

### Processing Pipeline
1. **SchemaMapper** maps provider data to canonical schema
2. **DataTransformer** applies transformation rules
3. **EnrichmentEngine** adds lineage and metadata
4. **ValidationEngine** validates final output

### Data Structures
- **SchemaMapping** defines field-level mappings
- **TransformationRule** defines data transformations
- **LineageInfo** tracks complete data history
- **EnrichedData** combines data with lineage

### Quality Assurance
- **ValidationEngine** ensures canonical compliance
- **DataQualityMetrics** quantifies data quality
- **ValidationResult** reports validation outcomes
