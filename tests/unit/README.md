# Unit Tests

This directory contains **unit tests** for ShineLedger services and libraries.

## Structure

Each service has a corresponding test project:
- `tests/unit/[ServiceName].Tests/`

## Guidelines

- **Test one thing:** Each test validates a single behavior
- **Use arrange-act-assert:** Clearly separate setup, action, and verification
- **Mock externals:** Don't call real databases, APIs, or Event Grid
- **Descriptive names:** Test name should describe what is being tested
- **Fast:** Unit tests should complete in milliseconds

## Running Tests

```bash
dotnet test tests/unit/ --configuration Debug
```

## Coverage

Generate coverage report:

```bash
dotnet test tests/unit/ /p:CollectCoverage=true /p:CoverageFormat=cobertura
```

Minimum coverage: **70%**

## Test Frameworks

- **Testing:** xUnit
- **Assertions:** FluentAssertions
- **Mocking:** Moq or NSubstitute

---

See [../integration/](../integration/) for integration tests.
