# Shared Libraries

This directory contains shared, cross-service libraries used by multiple microservices.

## Contents

- **Models** — Shared data models, DTOs, request/response envelopes
- **Utilities** — Common utilities (string helpers, date utilities, retry logic)
- **Events** — Event contracts and publishing abstractions
- **Exceptions** — Custom exception types
- **Middleware** — Common middleware (auth, logging, error handling)

## Guidelines

- Shared libraries should be stable and minimal
- Changes require consensus from teams using the library
- Versioning: Use semantic versioning; breaking changes increment major version
- No service-specific logic; keep it generic

See `src/services/` for service-specific implementations.
