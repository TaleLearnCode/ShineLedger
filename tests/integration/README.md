# Integration Tests

This directory contains **integration tests** for ShineLedger services.

## Purpose

Integration tests validate service-to-service communication, API contracts, and end-to-end workflows.

## Running Integration Tests

Requires all services running via Aspire:

```bash
# Terminal 1: Start Aspire
cd src/hosting
dotnet run

# Terminal 2: Run tests
dotnet test tests/integration/ --configuration Debug
```

## Structure

Each service has a corresponding test project:
- `tests/integration/[ServiceName].Tests/`

## Guidelines

- **Test contracts:** Validate HTTP APIs, event publishing, data storage
- **Use real clients:** Call actual service endpoints (not mocked)
- **Setup/teardown:** Use test fixtures to initialize data; clean up after tests
- **Idempotent:** Tests should pass when run multiple times
- **Isolated:** Each test should be independent
- **Timeout:** Set reasonable timeouts (services may be slow in tests)

## Example

```csharp
[Fact]
public async Task CreateWorkflow_PublishesEvent()
{
    // Arrange
    var client = new HttpClient { BaseAddress = new Uri("http://localhost:5001") };
    var request = new { name = "Test Workflow" };

    // Act
    var response = await client.PostAsJsonAsync("/api/v1/workflows", request);

    // Assert
    response.StatusCode.Should().Be(HttpStatusCode.Created);
    // Verify event published via Event Grid subscriber
}
```

---

See [../unit/](../unit/) for unit tests.
