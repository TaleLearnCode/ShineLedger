# Architecture Overview

## System Design

ShineLedger is a **distributed, event-driven microservices architecture** designed for scalability, maintainability, and resilience in a cloud-native environment (Azure).

### Principles

1. **Service Ownership** — Each service owns its data and operations; no shared databases
2. **Event-Driven** — Asynchronous communication via Azure Event Grid and Service Bus
3. **Stateless** — Services scale horizontally; state lives in persistent stores (Cosmos DB, Blob)
4. **Observable** — All services emit logs, metrics, and traces to Application Insights
5. **Testable** — Services expose clear boundaries with integration test hooks
6. **Resilient** — Retry logic, circuit breakers, graceful degradation

### Service Topology

```
┌──────────────────────────────────────────────────────────────┐
│ API Gateway (Azure API Management)                           │
└──────────────────┬───────────────────────────────────────────┘
                   │
        ┌──────────┼──────────┬────────────┬──────────┐
        │          │          │            │          │
   ┌────▼─────┐ ┌─▼────────┐ ┌─▼──────┐ ┌─▼────┐ ┌──▼──┐
   │Workflow  │ │Inventory │ │Visual  │ │ Analytics  Knowledge
   │Service   │ │Service   │ │Service │ │Service    Service
   └────┬─────┘ └─┬────────┘ └─┬──────┘ └─┬────┘ └──┬──┘
        │         │            │         │       │
        └─────────┼────────────┼─────────┼───────┘
                  │            │         │
        ┌─────────▼────────────▼─────────▼────────┐
        │ Event Grid / Service Bus (Async Events) │
        └──────────────────────────────────────────┘
                  │
        ┌─────────▼──────────────┐
        │ Shared Data Stores:    │
        │ - Cosmos DB            │
        │ - Blob Storage         │
        │ - Redis Cache          │
        └────────────────────────┘
```

### Services

#### 1. Workflow Service
- **Role:** Manage detailing plans, schedules, and next-best actions
- **APIs:** Create/update/list workflows, estimate time, suggest next task
- **Events:** Publishes `WorkflowCreated`, `WorkflowCompleted`, `StepStarted`
- **Data:** Cosmos DB (plans, schedules, progress)

#### 2. Inventory Service
- **Role:** Track supplies, predict usage, manage resupply
- **APIs:** Add/remove/list items, check stock, generate resupply list
- **Events:** Publishes `InventoryLow`, `ExpirationWarning`, `ResupplyNeeded`
- **Data:** Cosmos DB (inventory, usage history)

#### 3. Visual Analysis Service
- **Role:** Analyze images, detect defects, map zones
- **APIs:** Upload image, analyze, get defect report
- **Events:** Publishes `DefectDetected`, `AnalysisComplete`
- **Data:** Blob Storage (images), Cosmos DB (analysis results, zone mappings)

#### 4. Analytics Service
- **Role:** Compute cost/time insights, effectiveness scoring
- **APIs:** Get cost dashboard, time trends, product performance
- **Events:** Subscribes to completion events; publishes `InsightGenerated`
- **Data:** Cosmos DB (aggregated metrics)

#### 5. Knowledge Service
- **Role:** Generate instructions, manage checklists, voice logging
- **APIs:** Get workflow steps, create checklist, submit voice log
- **Events:** Publishes `InstructionGenerated`, `VoiceLogCreated`
- **Data:** Cosmos DB (instructions, logs)

#### 6. Integration Service
- **Role:** Coordinate external APIs, AI calls, event orchestration
- **APIs:** Health check, webhook receiver
- **Events:** Routes events, triggers Azure Functions for AI/vision
- **Data:** None (stateless routing)

### Data Flow Example: Create Workflow

1. **User** calls `POST /workflows` on API Gateway
2. **Workflow Service** receives request, validates, stores in Cosmos DB
3. Publishes `WorkflowCreated` event to Event Grid
4. **Knowledge Service** subscribes, generates instructions, publishes `InstructionGenerated`
5. **Inventory Service** subscribes, queries expected supplies
6. **Analytics Service** subscribes, initializes cost/time tracking

### Communication Patterns

| Pattern | Technology | Use Case |
|---------|-----------|----------|
| **Sync** | REST API | User requests, system queries |
| **Async** | Event Grid | Workflow completion, inventory alerts |
| **Async** | Service Bus | Heavy workloads, dead-letter handling |
| **Cache** | Redis | Session state, lookup data |

### Deployment Architecture

```
┌─────────────────────────────────────────────┐
│ Azure Container Apps                        │
│ ┌───────────────┐ ┌───────────────┐        │
│ │ Service 1     │ │ Service 2     │  (auto-scaling)
│ │ Replicas: 2-5 │ │ Replicas: 2-5 │        │
│ └───────────────┘ └───────────────┘        │
└─────────────────────────────────────────────┘
         │                   │
    ┌────▼───────────────────▼──┐
    │ Event Grid / Service Bus   │ (managed routing)
    └────┬───────────────────┬───┘
         │                   │
    ┌────▼──┐         ┌──────▼────┐
    │Cosmos │         │ Blob Stor  │ (shared data layer)
    │  DB   │         │  + Redis   │
    └───────┘         └────────────┘
```

### Observability

All services emit to **Application Insights**:

- **Logs** — Structured logging (ILogger, Serilog)
- **Metrics** — Custom metrics (request latency, event processing time)
- **Traces** — Distributed tracing with correlation IDs
- **Dependencies** — Auto-tracked (Cosmos, Blob, Event Grid calls)

### Resilience Patterns

1. **Retries** — Exponential backoff for transient failures
2. **Circuit Breaker** — Fail-fast if downstream service is unhealthy
3. **Dead Letter Queues** — Poison messages moved to DLQ for manual review
4. **Health Checks** — Services expose `/health` endpoints; orchestrated by Container Apps
5. **Graceful Shutdown** — Services drain in-flight requests before termination

---

For service-specific implementation details, see individual service READMEs in `src/services/`.
