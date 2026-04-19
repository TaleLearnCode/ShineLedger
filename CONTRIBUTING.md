# Contributing to ShineLedger

Thank you for your interest in contributing to ShineLedger, a cloud-native Detailing Operations Platform for vehicle maintenance workflows and AI-enabled analytics.

## Code of Conduct

All contributors must adhere to respectful, professional conduct. Discrimination, harassment, and disrespect will not be tolerated.

## Getting Started

1. **Fork and branch:** Create a feature branch from `main` following the pattern `feature/brief-description` or `fix/brief-description`.
2. **Clone and set up:** Follow [SETUP.md](SETUP.md) to configure your local environment with .NET 10, Aspire 13.2, and the required tooling.
3. **Make changes:** Implement your work on your feature branch.
4. **Test locally:** Run all unit and integration tests before pushing.
5. **Create a PR:** Open a pull request to `main` with a clear description of changes.

## Branch Strategy

- **`main`** — Production-ready code. All changes flow through PRs with at least one approval.
- **Feature branches** — Create from `main` with descriptive names (e.g., `feature/workflow-scheduler`, `fix/api-auth-bug`).
- **Squash commits:** PRs are squash-merged to keep history clean.

## PR Requirements

- **One approval minimum** from a team member with write access.
- **All CI checks pass:** Build must compile, tests must pass (70%+ coverage), linting must pass.
- **Description required:** Explain the change, rationale, and any breaking changes.

## Code Standards

- **Language:** All services and shared libraries use .NET 10 (C#).
- **API Style:** Minimal APIs in ASP.NET Core; async/await throughout.
- **Testing:** Unit tests cover business logic; integration tests cover service boundaries.
- **Linting:** Follow `LanguageExt` and null-safety conventions; no warnings.
- **Configuration:** Use `IConfiguration` and environment variables; secrets via GitHub Secrets or Azure Key Vault.

## Architecture

ShineLedger uses **Aspire 13.2** for local composition. Key concepts:

- **Service-oriented:** Each capability (workflow, inventory, visual analysis) is a separate service.
- **Event-driven:** Services communicate via Azure Event Grid and Service Bus.
- **Stateless:** Services scale horizontally; state lives in Cosmos DB or Blob Storage.
- **Observable:** All services integrate with Application Insights and distributed tracing.

See [docs/architecture](docs/architecture/) for detailed service boundaries and patterns.

## Testing

- **Unit tests** live in `tests/unit/` and test individual functions/classes.
- **Integration tests** live in `tests/integration/` and test service-to-service flows.
- **Coverage requirement:** Minimum 70% code coverage (measured by `dotnet test` with Coverlet).

Run tests locally:

```bash
dotnet test --configuration Release /p:CollectCoverage=true /p:CoverageFormat=cobertura
```

## Commits

- Use clear, imperative commit messages (e.g., "Add workflow scheduler service" not "added stuff").
- Reference issues where applicable (e.g., "Fixes #42").
- One logical change per commit; avoid mixing unrelated work.

## Documentation

- **Service READMEs:** Each service in `src/services/` has a README.md explaining its role, API endpoints, and dependencies.
- **Architecture decisions:** Major decisions are documented in `.squad/decisions.md` as Architecture Decision Records (ADRs).
- **Setup guide:** See [SETUP.md](SETUP.md) for dev environment configuration.

## Reporting Issues

Use GitHub Issues to report bugs, suggest features, or discuss design. Include:

- Clear, reproducible steps
- Expected vs. actual behavior
- Environment (OS, .NET version, Azure service versions)
- Relevant logs or error messages

## Questions?

Reach out to the team via GitHub Discussions or Slack. We're here to help.

---

**Thank you for contributing to ShineLedger!**
