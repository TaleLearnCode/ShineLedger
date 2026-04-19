# Service Template

This is a template for a ShineLedger microservice. Copy this README to each service folder and customize.

---

# [Service Name] Service

**Purpose:** [Brief one-liner explaining this service's role in the system]

## API Overview

### Base URL

```
/api/v1/[service-name]
```

### Endpoints

#### Create [Resource]
```
POST /api/v1/[service-name]/[resources]

Request:
{
  "name": "string",
  "description": "string"
}

Response: 201 Created
{
  "id": "guid",
  "name": "string",
  "description": "string",
  "createdAt": "ISO8601"
}
```

#### Get [Resource]
```
GET /api/v1/[service-name]/[resources]/{id}

Response: 200 OK
{
  "id": "guid",
  "name": "string",
  "createdAt": "ISO8601"
}
```

#### List [Resources]
```
GET /api/v1/[service-name]/[resources]?page=1&pageSize=10

Response: 200 OK
{
  "items": [...],
  "pageNumber": 1,
  "pageSize": 10,
  "totalCount": 50
}
```

For full API specification, see [../../docs/api/](../../docs/api/).

## Events

### Published

- **[ResourceCreated]** — Fired when a resource is created
  ```json
  {
    "eventType": "[ResourceCreated]",
    "eventId": "guid",
    "timestamp": "ISO8601",
    "data": {
      "id": "guid",
      "name": "string"
    }
  }
  ```

- **[ResourceUpdated]** — Fired when a resource is updated

### Subscribed

- **[OtherServiceEvent]** — This service listens for events from other services and reacts

## Dependencies

- **Cosmos DB** — Stores [resource] data
- **[Other Service]** — Calls [Other Service] API for [reason]
- **Event Grid** — Publishes and subscribes to domain events
- **Redis** — Caches [frequently accessed data]

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SERVICE_NAME` | `[service-name]-svc` | Service name for health checks |
| `COSMOS_ENDPOINT` | — | Cosmos DB endpoint URL |
| `COSMOS_KEY` | — | Cosmos DB primary key |
| `EVENT_GRID_ENDPOINT` | — | Event Grid topic endpoint |
| `EVENT_GRID_KEY` | — | Event Grid access key |
| `LOG_LEVEL` | `Information` | Min log level (Trace, Debug, Info, Warning, Error) |

### Connection Strings

All sensitive values use **Azure Key Vault** in production and `.env` for local dev.

## Running Locally

### Via Aspire

```bash
cd src/hosting
dotnet run
```

Aspire orchestrates this service with all dependencies (databases, event grid emulator, etc.).

### Standalone

```bash
# Build
dotnet build src/services/[ServiceName]

# Run
dotnet run --project src/services/[ServiceName]
```

Service listens on `http://localhost:5000` (or configured port).

## Testing

### Unit Tests

```bash
dotnet test tests/unit/[ServiceName].Tests/ --configuration Debug
```

### Integration Tests

```bash
# Requires Aspire running
dotnet test tests/integration/[ServiceName].Tests/ --configuration Debug
```

### Manual Testing

```bash
# Create resource
curl -X POST http://localhost:5000/api/v1/[service-name]/[resources] \
  -H "Content-Type: application/json" \
  -d '{"name": "Test", "description": "Test resource"}'

# Get resource
curl http://localhost:5000/api/v1/[service-name]/[resources]/[id]

# List resources
curl http://localhost:5000/api/v1/[service-name]/[resources]?page=1&pageSize=10
```

## Troubleshooting

### Service won't start

- Check Cosmos DB connection: `dotnet user-secrets list`
- Verify Event Grid endpoint: `echo $EVENT_GRID_ENDPOINT`
- Check logs: `dotnet run | grep Error`

### Event not being received

- Verify subscription in Event Grid
- Check service logs for event processing errors
- Ensure Event Grid topic endpoint is correct

### Tests fail locally

- Run `dotnet restore` to update NuGet packages
- Clear cache: `dotnet nuget locals all --clear`
- Ensure Aspire is running (for integration tests)

## Architecture Decisions

See [../../.squad/decisions.md](../../.squad/decisions.md) for service-related ADRs.

---

**Questions?** Open a GitHub Issue or contact the team.
