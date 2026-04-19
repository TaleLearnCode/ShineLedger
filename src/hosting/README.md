# Hosting (Aspire)

This is the **Aspire 13.2 orchestration host** for ShineLedger. It coordinates all microservices, databases, and supporting infrastructure for local development.

## Purpose

- Orchestrate microservices with consistent configuration
- Provision local databases (Cosmos DB emulator, Redis, etc.)
- Provide dashboard for service health, logs, and metrics
- Simplify developer onboarding (single `dotnet run` command)

## How to Run

```bash
dotnet run
```

Access dashboard: `http://localhost:15000` (or URL printed to console)

## Configuration

Edit `Program.cs` to:
- Add/remove services
- Configure environment variables per service
- Adjust replica counts
- Add health checks
- Add resource constraints

## Services Registered

- WorkflowService
- InventoryService
- VisualAnalysisService
- AnalyticsService
- KnowledgeService
- IntegrationService

(Add more as services are developed)

## Troubleshooting

- Dashboard won't load: Check Docker daemon
- Service fails to start: Review logs in dashboard
- Port conflicts: Adjust port mappings in Program.cs

See [../../SETUP.md](../../SETUP.md) for detailed troubleshooting.
