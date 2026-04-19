# ShineLedger

**Cloud-native, API-first Detailing Operations Platform** — Built with .NET 10, Aspire 13.2, and Azure.

ShineLedger enables individual users to manage vehicle detailing workflows, visual condition tracking, supply inventory, and gain AI-powered insights into cost, time, and product effectiveness.

## Features

- **Workflow Intelligence** — Adaptive plans, time estimates, next-best-action recommendations
- **Visual Analysis** — Defect detection, severity scoring, zone mapping, before/after comparison
- **Inventory Management** — Usage prediction, resupply lists, cost-per-use analysis, expiration alerts
- **Environmental Awareness** — Weather-aware scheduling, humidity/UV adjustments, pollen alerts
- **Knowledge & Instruction** — LLM-generated step-by-step instructions, voice logging, checklist generation
- **Analytics & Insights** — Cost/time dashboards, product effectiveness scoring, natural language summaries

## Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Runtime** | .NET | 10 |
| **Composition** | Aspire | 13.2 |
| **Cloud Platform** | Azure | Latest |
| **APIs** | Minimal APIs / ASP.NET Core | Latest |
| **Data** | Cosmos DB, Blob Storage | Latest |
| **Events** | Event Grid, Service Bus | Latest |
| **AI Services** | Azure OpenAI, Azure AI Vision | Latest |
| **Auth** | Azure AD B2C | Latest |
| **IaC** | Terraform | Latest |
| **CI/CD** | GitHub Actions | Latest |

## Quick Start

### Prerequisites

- .NET 10 SDK
- Docker Desktop
- Aspire 13.2 workload

### Installation

```bash
git clone https://github.com/TaleLearnCode/ShineLedger.git
cd ShineLedger
dotnet restore
dotnet build

# Start Aspire host (all services locally)
cd src/hosting
dotnet run
```

Dashboard available at `http://localhost:15000`

For detailed setup, see [SETUP.md](SETUP.md).

## Project Structure

```
ShineLedger/
├── src/
│   ├── hosting/              # Aspire orchestration host
│   ├── services/             # Microservices
│   │   ├── WorkflowService/  # Workflow planning & scheduling
│   │   ├── InventoryService/ # Inventory & supply management
│   │   ├── VisualAnalysisService/  # Image analysis & defect detection
│   │   ├── AnalyticsService/ # Cost/time insights
│   │   └── ...
│   └── shared/               # Shared libraries, models, utilities
├── tests/
│   ├── unit/                 # Unit tests (isolated logic)
│   └── integration/          # Integration tests (service boundaries)
├── infrastructure/
│   ├── terraform/            # Azure resource modules
│   └── scripts/              # Deployment & setup scripts
├── docs/
│   ├── api/                  # API specifications
│   └── architecture/         # System design, ADRs, diagrams
├── CONTRIBUTING.md           # Contribution guidelines
├── SETUP.md                  # Development environment setup
└── LICENSE                   # MIT License
```

## Architecture

ShineLedger follows a **service-oriented, event-driven architecture**:

- **Services** — Six independent microservices (Workflow, Inventory, Visual, Analytics, Knowledge, Integration)
- **Communication** — Async via Event Grid and Service Bus; sync via REST APIs
- **Data** — Each service owns its data (Cosmos DB collections); shared cache via Redis
- **Observability** — All services integrate with Application Insights for logs, metrics, traces
- **Scalability** — Stateless services on Container Apps; horizontal auto-scaling

For detailed architecture, see [docs/architecture/README.md](docs/architecture/README.md).

## Development

### Run Tests

```bash
# Unit tests
dotnet test tests/unit/ --configuration Debug

# Integration tests (requires running services)
dotnet test tests/integration/ --configuration Debug

# Coverage report (70% minimum)
dotnet test /p:CollectCoverage=true /p:CoverageFormat=cobertura
```

### Code Style

- Use C# async/await conventions
- Follow Microsoft naming guidelines
- Use nullable reference types (`#nullable enable`)
- Linting: `dotnet format --verify-no-changes`

### CI/CD

- **Build** runs on every pull request (TypeScript compilation, linting, tests, coverage check)
- **Deploy to staging** runs on merge to main
- **Deploy to production** is manual (via GitHub workflow or Azure portal)

See [.github/workflows/](\.github/workflows/) for pipeline definitions.

## Contributing

**We welcome contributions!** Please read [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Branching strategy
- PR requirements
- Code standards
- Testing guidelines
- Architecture decision process

## Configuration

All services use environment variables for configuration. Sensitive values (API keys, connection strings) are stored in **GitHub Secrets** and injected by GitHub Actions.

Local development uses `.env` files (see [SETUP.md](SETUP.md)).

## Team

ShineLedger is built by a dedicated squad:

- **Holden** — Lead / Solutions Architect
- **Naomi** — Backend Engineer
- **Bobbie** — DevOps / Infrastructure Engineer
- **Avasarala** — API Architect
- **Amos** — AI & Integration Engineer
- **Drummer** — Data Engineer
- **Murtry** — QA Engineer

See [.squad/team.md](../.squad/team.md) for full team info and contact details.

## License

MIT License — see [LICENSE](LICENSE) for details.

## Support

- **Issues:** Open a GitHub Issue for bugs or feature requests
- **Discussions:** Use GitHub Discussions for questions and ideas
- **Docs:** Check [docs/](docs/) for architecture, API specs, and guides

---

**Ready to get started?** Follow the [Quick Start](#quick-start) or [SETUP.md](SETUP.md) for a full walkthrough.
