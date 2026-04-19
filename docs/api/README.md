# API Documentation

This directory contains specifications and documentation for ShineLedger APIs.

## API Conventions

### Base URL
```
https://api.shineledger.com/api/v1
```

Local development:
```
http://localhost:5000/api/v1
```

### Response Format

All responses follow this envelope:

```json
{
  "success": true,
  "data": { ... },
  "error": null,
  "timestamp": "2026-04-20T10:30:00Z"
}
```

**Error Response:**
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "The 'name' field is required",
    "details": []
  },
  "timestamp": "2026-04-20T10:30:00Z"
}
```

### Status Codes

| Code | Meaning |
|------|---------|
| **200** | OK — Request successful |
| **201** | Created — Resource created |
| **400** | Bad Request — Invalid input |
| **401** | Unauthorized — Auth token invalid/missing |
| **403** | Forbidden — User lacks permission |
| **404** | Not Found — Resource doesn't exist |
| **409** | Conflict — Resource already exists |
| **500** | Server Error — Internal error |

### Authentication

All endpoints (except public health checks) require a Bearer token:

```
Authorization: Bearer <JWT_TOKEN>
```

Obtain token from Auth Service (`POST /auth/login`).

### Pagination

List endpoints support pagination:

```
GET /api/v1/workflows?page=1&pageSize=10&sort=createdAt:desc
```

Response includes:
```json
{
  "success": true,
  "data": {
    "items": [...],
    "pageNumber": 1,
    "pageSize": 10,
    "totalCount": 50,
    "hasNextPage": true
  }
}
```

### Filtering

List endpoints support filtering via query parameters:

```
GET /api/v1/workflows?status=active&priority=high
```

Service-specific filters are documented in service READMEs.

### Sorting

```
GET /api/v1/workflows?sort=createdAt:desc,name:asc
```

## API Specifications

### Service APIs

- **Workflow Service** — `workflow-api.md`
- **Inventory Service** — `inventory-api.md`
- **Visual Analysis Service** — `visual-analysis-api.md`
- **Analytics Service** — `analytics-api.md`
- **Knowledge Service** — `knowledge-api.md`
- **Integration Service** — `integration-api.md`

### OpenAPI/Swagger

Each service exposes OpenAPI 3.0 specification:

```
GET http://localhost:5000/swagger/v1/swagger.json
GET http://localhost:5000/swagger  # UI
```

## Rate Limiting

- **Anonymous (no token):** 10 requests/minute
- **Authenticated:** 100 requests/minute
- **Premium:** 1000 requests/minute

Rate limit headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1671552000
```

## Error Codes

| Code | Description |
|------|-------------|
| `INVALID_REQUEST` | Request validation failed |
| `AUTHENTICATION_FAILED` | Auth token invalid/expired |
| `PERMISSION_DENIED` | User lacks permissions |
| `RESOURCE_NOT_FOUND` | Resource doesn't exist |
| `RESOURCE_CONFLICT` | Resource already exists |
| `INTERNAL_ERROR` | Unexpected server error |
| `SERVICE_UNAVAILABLE` | Service temporarily down |

## Webhooks

Services can publish webhooks for events. Subscribe in settings:

```json
{
  "url": "https://your-domain.com/webhooks/shineledger",
  "events": ["workflow.created", "inventory.low"],
  "secret": "whsec_..."
}
```

Webhook payload:

```json
{
  "id": "evt_123",
  "event": "workflow.created",
  "timestamp": "2026-04-20T10:30:00Z",
  "data": {
    "workflowId": "wf_123",
    "name": "Spring Detail"
  }
}
```

Verify signature in `X-ShineLedger-Signature` header.

---

For service-specific API details, see individual service documentation files.
