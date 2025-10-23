# Integration Guide

## Adding a New Data Provider

This guide walks through the process of integrating a new data provider into the system.

## Step 1: Define Provider Requirements

Document the following:
- **Data Source**: Type, location, access method
- **Transport**: HTTP, gRPC, database, file, message queue
- **Format**: JSON, XML, CSV, binary
- **Authentication**: API key, OAuth, credentials
- **Schema**: Structure of source data
- **Update Frequency**: Real-time, batch, scheduled

## Step 2: Implement Provider Adapter

Create a class implementing `IDataProvider`:

```typescript
class MyCustomProvider implements IDataProvider {
  providerId = 'my-custom-provider';
  providerName = 'My Custom Provider';
  providerType = ProviderType.RestAPI;
  version = '1.0.0';
  
  async initialize(config: ProviderConfig): Promise<void> {
    // Initialize connection, load config
  }
  
  async connect(): Promise<ConnectionStatus> {
    // Establish connection to data source
  }
  
  async disconnect(): Promise<void> {
    // Clean up resources
  }
  
  async healthCheck(): Promise<HealthStatus> {
    // Verify provider is healthy
  }
  
  async fetchData(request: DataRequest): Promise<RawDataResponse> {
    // Retrieve data from source
  }
  
  async *streamData(request: DataRequest): AsyncIterator<RawDataChunk> {
    // Stream data for large datasets
  }
  
  async getProviderSchema(): Promise<ProviderSchema> {
    // Return schema definition
  }
  
  validateData(data: any): ValidationResult {
    // Validate data structure
  }
}
```

## Step 3: Define Schema Mapping

Create a mapping configuration:

```json
{
  "mappingId": "my-provider-to-canonical-v1",
  "sourceProvider": "my-custom-provider",
  "targetSchema": "canonical-v1",
  "fieldMappings": [
    {
      "targetField": "customer.id",
      "sourceField": "customer_id"
    },
    {
      "targetField": "customer.email",
      "sourceField": "email_address",
      "transform": "lowercase"
    },
    {
      "targetField": "customer.fullName",
      "sourceFields": ["first_name", "last_name"],
      "transform": "concat",
      "transformParams": { "separator": " " }
    }
  ]
}
```

## Step 4: Configure Transformation Rules

Define transformation rules:

```json
{
  "providerId": "my-custom-provider",
  "rules": [
    {
      "field": "customer.email",
      "type": "normalize",
      "operation": "lowercase"
    },
    {
      "field": "customer.phone",
      "type": "normalize",
      "operation": "formatPhone",
      "params": { "format": "E.164" }
    },
    {
      "field": "order.orderDate",
      "type": "convert",
      "operation": "parseDate",
      "params": { "format": "YYYY-MM-DD HH:mm:ss" }
    }
  ]
}
```

## Step 5: Create Provider Configuration

```json
{
  "providerId": "my-custom-provider",
  "providerType": "rest-api",
  "enabled": true,
  "connection": {
    "endpoint": "https://api.example.com/v1",
    "authentication": {
      "type": "api-key",
      "credentials": {
        "apiKey": "${API_KEY}"
      }
    },
    "timeout": 30000,
    "retryPolicy": {
      "maxRetries": 3,
      "backoffMultiplier": 2,
      "retryableErrors": ["TIMEOUT", "CONNECTION_ERROR"]
    }
  },
  "dataFormat": "json",
  "schemaMapping": "my-provider-to-canonical-v1",
  "transformationRules": "my-provider-transforms",
  "schedule": {
    "type": "cron",
    "expression": "0 */6 * * *",
    "timezone": "UTC"
  },
  "monitoring": {
    "healthCheckInterval": 60000,
    "metricsEnabled": true,
    "alertThresholds": {
      "errorRate": 0.05,
      "responseTime": 5000
    }
  }
}
```

## Step 6: Register Provider

```typescript
// Register the provider
const registry = new ProviderRegistry();
const provider = new MyCustomProvider();

await registry.register(provider);
```

## Step 7: Test Integration

### Unit Tests
```typescript
describe('MyCustomProvider', () => {
  it('should connect successfully', async () => {
    const provider = new MyCustomProvider();
    const status = await provider.connect();
    expect(status.connected).toBe(true);
  });
  
  it('should fetch data', async () => {
    const provider = new MyCustomProvider();
    const response = await provider.fetchData({});
    expect(response.data).toBeDefined();
  });
});
```

### Integration Tests
```typescript
describe('End-to-End Integration', () => {
  it('should ingest and normalize data', async () => {
    // Fetch from provider
    const rawData = await provider.fetchData({});
    
    // Parse
    const parsed = parser.parse(rawData);
    
    // Map
    const mapped = mapper.applyMapping(parsed, mapping);
    
    // Transform
    const transformed = transformer.transform(mapped, rules);
    
    // Enrich
    const enriched = enricher.enrich(transformed, context);
    
    // Validate
    const valid = validator.validate(enriched, canonicalSchema);
    expect(valid.isValid).toBe(true);
  });
});
```

## Step 8: Deploy

1. Deploy provider implementation
2. Upload configuration files
3. Enable provider in registry
4. Monitor initial data ingestion
5. Validate canonical data quality

## Best Practices

### Error Handling
- Implement comprehensive error handling
- Use retry logic for transient failures
- Log errors with context
- Implement circuit breakers

### Performance
- Use connection pooling
- Implement caching where appropriate
- Stream large datasets
- Batch operations when possible

### Security
- Never hardcode credentials
- Use secure credential storage
- Encrypt sensitive data
- Implement access controls

### Monitoring
- Emit metrics for all operations
- Implement health checks
- Set up alerting
- Track data quality metrics

### Documentation
- Document provider-specific quirks
- Provide example data
- Document schema mappings
- Include troubleshooting guide

## Example Providers

See the `examples/` directory for reference implementations:
- **REST API Provider**: Standard REST API integration
- **Database Provider**: SQL database connector
- **File Provider**: CSV/JSON file processor
- **Message Queue Provider**: Kafka consumer

## Troubleshooting

### Connection Failures
- Verify endpoint URL
- Check authentication credentials
- Validate network connectivity
- Review firewall rules

### Data Quality Issues
- Validate schema mappings
- Check transformation rules
- Review source data samples
- Verify data types

### Performance Problems
- Enable connection pooling
- Implement caching
- Use streaming for large datasets
- Optimize queries

### Schema Evolution
- Version schema mappings
- Test with new data samples
- Implement backward compatibility
- Document breaking changes
