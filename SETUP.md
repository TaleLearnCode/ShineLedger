# Setup Guide

## Prerequisites

- **.NET 10 SDK** — Download from [dot.net](https://dot.net)
- **Aspire 13.2** — Installed via `dotnet workload` (see below)
- **Docker Desktop** — For containerized services and local composition
- **Azure CLI** — For interacting with Azure services (optional for local dev)
- **Git** — Version control
- **Code editor** — Visual Studio 2025, VS Code, or JetBrains Rider

## Local Environment Setup

### 1. Install .NET 10 and Aspire

```bash
# Verify .NET 10 is installed
dotnet --version

# Install Aspire workload (enables local composition)
dotnet workload install aspire
```

### 2. Clone and Install Dependencies

```bash
git clone https://github.com/TaleLearnCode/ShineLedger.git
cd ShineLedger

# Restore all NuGet packages
dotnet restore
```

### 3. Configure Local Environment

Create a `.env` file in the project root with local overrides:

```ini
# Azure Configuration (for testing against real services)
AZURE_SUBSCRIPTION_ID=your-subscription-id
AZURE_TENANT_ID=your-tenant-id
AZURE_CLIENT_ID=your-client-id
AZURE_CLIENT_SECRET=your-client-secret

# Cosmos DB
COSMOS_ENDPOINT=https://your-account.documents.azure.com:443/
COSMOS_KEY=your-cosmos-key

# Event Grid
EVENT_GRID_ENDPOINT=https://your-topic.eventgrid.azure.net/api/events
EVENT_GRID_KEY=your-event-grid-key

# OpenAI / Azure OpenAI
OPENAI_ENDPOINT=https://your-resource.openai.azure.com/
OPENAI_API_KEY=your-api-key
```

**Note:** `.env` is in `.gitignore`; never commit secrets.

### 4. Build and Verify

```bash
# Build all projects
dotnet build --configuration Debug

# Run unit tests
dotnet test --configuration Debug

# Run linter (if configured)
dotnet format --verify-no-changes
```

## Local Composition with Aspire

ShineLedger uses **Aspire 13.2** to orchestrate all services locally. This replaces manual `docker-compose` setup.

### Start the Aspire Host

```bash
cd src/hosting
dotnet run
```

This starts:
- All microservices
- SQL Server (or local Cosmos emulator)
- RabbitMQ / Service Bus emulator
- Redis cache
- Application Insights (local)

Access the dashboard at `http://localhost:15000` (or the URL printed to the console).

### Scale Individual Services

Edit `src/hosting/Program.cs` to adjust replica counts, environment variables, or add new services.

## Running Tests

### Unit Tests

```bash
dotnet test tests/unit/ --configuration Debug
```

### Integration Tests

```bash
# Requires running services (via Aspire)
dotnet test tests/integration/ --configuration Debug
```

### Coverage Report

```bash
dotnet test --configuration Debug /p:CollectCoverage=true /p:CoverageFormat=cobertura
# Report: coverage.cobertura.xml
```

## Project Structure

```
ShineLedger/
├── src/
│   ├── hosting/              # Aspire host for local composition
│   ├── services/             # Individual microservices
│   │   ├── WorkflowService/
│   │   ├── InventoryService/
│   │   ├── VisualAnalysisService/
│   │   └── ... more services
│   └── shared/               # Shared libraries (models, utilities)
├── tests/
│   ├── unit/                 # Unit tests
│   └── integration/          # Integration tests
├── infrastructure/
│   ├── terraform/            # IaC modules
│   └── scripts/              # Deployment scripts
├── docs/
│   ├── api/                  # API documentation
│   └── architecture/         # Architecture decisions and diagrams
├── CONTRIBUTING.md
├── SETUP.md
└── LICENSE
```

## Development Workflow

1. **Create a feature branch** from `main`: `git checkout -b feature/my-feature`
2. **Make changes** in `src/services/` or `src/shared/` as needed
3. **Add tests** for new logic in `tests/unit/` or `tests/integration/`
4. **Run tests locally** to verify everything works
5. **Create a PR** when ready for review
6. **Push to staging** once PR is merged (GitHub Actions handles deployment)

## Troubleshooting

### "dotnet workload install aspire" fails

- Ensure you're on .NET 10: `dotnet --version`
- Manually install Aspire via: `dotnet package add Microsoft.Aspire.AppHost`

### Services won't start in Aspire

- Check Docker daemon is running: `docker ps`
- Review logs in the Aspire dashboard
- Verify environment variables in `.env`

### Tests fail locally but pass in CI

- Ensure you're running against the same service versions
- Clear NuGet cache: `dotnet nuget locals all --clear`
- Rebuild: `dotnet clean && dotnet build`

## CI/CD Integration

GitHub Actions automatically:
- **Builds** on every PR (pull_request event)
- **Runs tests** and reports coverage
- **Deploys to staging** on main branch merge

For manual deployment to production, use Azure CLI or the portal.

## Next Steps

- Read [docs/architecture/README.md](docs/architecture/README.md) for system design
- Explore [src/services/](src/services/) for service-specific setup
- Review [.squad/decisions.md](../.squad/decisions.md) for team architectural decisions

---

**Questions?** Open a GitHub Issue or reach out to the team.
