# Provider Layer Class Diagram

## Overview
Core interfaces and classes for the Provider Layer.

```mermaid
classDiagram
    class IDataProvider {
        <<interface>>
        +String providerId
        +String providerName
        +ProviderType providerType
        +String version
        +initialize(config: ProviderConfig) Promise~void~
        +connect() Promise~ConnectionStatus~
        +disconnect() Promise~void~
        +healthCheck() Promise~HealthStatus~
        +fetchData(request: DataRequest) Promise~RawDataResponse~
        +streamData(request: DataRequest) AsyncIterator~RawDataChunk~
        +getProviderSchema() Promise~ProviderSchema~
        +validateData(data: any) ValidationResult
    }
    
    class ITransportHandler {
        <<interface>>
        +TransportType transportType
        +connect(endpoint: string, credentials: Credentials) Promise~Connection~
        +disconnect(connection: Connection) Promise~void~
        +send(connection: Connection, request: TransportRequest) Promise~TransportResponse~
        +receive(connection: Connection) Promise~TransportMessage~
        +subscribe(connection: Connection, topic: string) AsyncIterator~TransportMessage~
    }
    
    class IFormatParser {
        <<interface>>
        +FormatType formatType
        +parse(rawData: Buffer, schema: Schema) ParsedData
        +validate(parsedData: ParsedData, schema: Schema) ValidationResult
        +parseStream(dataStream: ReadableStream) AsyncIterator~ParsedDataChunk~
    }
    
    class ISchemaValidator {
        <<interface>>
        +validate(data: any, schema: ProviderSchema) ValidationResult
        +validateField(value: any, fieldSchema: FieldSchema) FieldValidationResult
        +inferSchema(data: Array) ProviderSchema
    }
    
    class RestApiProvider {
        -HttpTransportHandler transportHandler
        -JsonParser formatParser
        -SchemaValidator validator
        -ProviderConfig config
        +initialize(config: ProviderConfig)
        +connect()
        +fetchData(request: DataRequest)
    }
    
    class DatabaseProvider {
        -JdbcTransportHandler transportHandler
        -JsonParser formatParser
        -SchemaValidator validator
        -ConnectionPool connectionPool
        +initialize(config: ProviderConfig)
        +connect()
        +fetchData(request: DataRequest)
    }
    
    class FileProvider {
        -FileSystemHandler transportHandler
        -CsvParser csvParser
        -JsonParser jsonParser
        -SchemaValidator validator
        +initialize(config: ProviderConfig)
        +fetchData(request: DataRequest)
    }
    
    class HttpTransportHandler {
        -HttpClient client
        -RetryPolicy retryPolicy
        +connect(endpoint, credentials)
        +send(connection, request)
    }
    
    class JdbcTransportHandler {
        -ConnectionPool pool
        -QueryBuilder queryBuilder
        +connect(endpoint, credentials)
        +send(connection, request)
    }
    
    class JsonParser {
        +parse(rawData, schema)
        +validate(parsedData, schema)
    }
    
    class CsvParser {
        +parse(rawData, schema)
        +parseStream(dataStream)
    }
    
    class ProviderConfig {
        +String providerId
        +ConnectionConfig connection
        +AuthConfig authentication
        +RetryPolicy retryPolicy
        +String schemaMapping
        +String[] transformationRules
    }
    
    class DataRequest {
        +String requestId
        +Map~String,any~ filters
        +String[] fields
        +PaginationConfig pagination
    }
    
    class RawDataResponse {
        +String requestId
        +any data
        +Map~String,string~ metadata
        +DateTime timestamp
    }
    
    class ProviderSchema {
        +String schemaId
        +String version
        +Map~String,FieldSchema~ fields
        +String[] requiredFields
    }
    
    IDataProvider <|.. RestApiProvider : implements
    IDataProvider <|.. DatabaseProvider : implements
    IDataProvider <|.. FileProvider : implements
    
    ITransportHandler <|.. HttpTransportHandler : implements
    ITransportHandler <|.. JdbcTransportHandler : implements
    
    IFormatParser <|.. JsonParser : implements
    IFormatParser <|.. CsvParser : implements
    
    RestApiProvider --> HttpTransportHandler : uses
    RestApiProvider --> JsonParser : uses
    RestApiProvider --> ISchemaValidator : uses
    
    DatabaseProvider --> JdbcTransportHandler : uses
    DatabaseProvider --> JsonParser : uses
    
    FileProvider --> JsonParser : uses
    FileProvider --> CsvParser : uses
    
    RestApiProvider --> ProviderConfig : configured by
    RestApiProvider --> DataRequest : receives
    RestApiProvider --> RawDataResponse : returns
    RestApiProvider --> ProviderSchema : defines
```

## Key Relationships

### Interface Implementation
- **RestApiProvider**, **DatabaseProvider**, **FileProvider** implement **IDataProvider**
- Each provider uses specific transport handlers and format parsers
- All providers use schema validation

### Composition
- Providers compose transport handlers, format parsers, and validators
- Transport handlers manage connections and protocol-specific logic
- Format parsers handle data format conversion

### Data Flow
1. **DataRequest** → Provider
2. Provider → **TransportHandler** → Data Source
3. Raw Data → **FormatParser** → Structured Data
4. Structured Data → **SchemaValidator** → Validated Data
5. Validated Data → **RawDataResponse**
