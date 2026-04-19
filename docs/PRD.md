# ShineLedger Product Requirements Document

## Table of Contents

1. Program Statement
2. Vision
3. Goals and Non‑Goals
4. Target Users and Personas
5. Core Features and User Stories
6. System Architecture Overview
7. AI Capabilities (Detailed)
8. Data Model and API Resource Models
9. Event Families and JSON Schema References
10. Service Boundaries and Responsibilities
11. Infrastructure and Provisioning (Terraform)
12. Security, Privacy, and Compliance
13. Observability, SLOs, and Operational Plan
14. Acceptance Criteria and KPIs
15. Roadmap and Milestones
16. Appendix: Developer Notes, Local Dev, and Scripts

## 1 Program Statement

**ShineLedger** is a cloud‑native, API‑first **Detailing Operations Platform** for individual users to manage vehicle detailing schedules, logs, visual condition, and supply inventory. It provides AI‑driven recommendations, visual defect analysis, predictive inventory management, and contextual scheduling. Built with **Aspire 13.2**, **.NET 10**, and **Azure**, ShineLedger uses an event‑driven architecture and Terraform for infrastructure provisioning. Each user account is private and isolated; v1 is single‑user scoped.

## 2 Vision

**Make professional‑grade detailing intelligence accessible to every enthusiast.**   ShineLedger combines structured workflows, visual analysis, predictive inventory, and environmental awareness into a single platform that learns from each user’s habits and vehicle history to recommend the right action at the right time.

## 3 Goals and Non‑Goals

**Goals**

- Deliver an **API‑first** platform with OpenAPI contracts and .NET 10 services.
- Implement **six AI pillars**: Workflow Intelligence, Visual Analysis, Inventory Intelligence, Environmental Awareness, Knowledge & Instruction, Analytics & Insights.
- Use **event‑driven architecture** (Event Grid + Service Bus) and serverless + container compute (Azure Functions + Container Apps).
- Provision infrastructure with **Terraform** for reproducible, auditable deployments.
- Provide a robust local developer experience via **Aspire 13.2**.
- Ship an MVP with vehicle management, scheduling, logging, photo upload + analysis, inventory CRUD, and basic AI recommendations.

**Non‑Goals (v1)**

- No vendor checkout/marketplace.
- No heavy custom ML training (use Azure OpenAI and Azure AI Vision for inference; Azure ML optional later).
- Not a substitute for professional paint correction shops; recommendations are advisory.

## 4 Target Users and Personas

**Primary Persona: Enthusiast Owner (Chad)**

- Single user who owns multiple vehicles.
- Wants structured workflows, visual proof, and supply management.
- Values automation, predictability, and data‑driven recommendations.

**Secondary Persona: Hobbyist Technician**

- Uses ShineLedger to track time, costs, and product effectiveness.
- Appreciates before/after visual evidence and AI guidance for corrective actions.

## 5 Core Features and User Stories

### Core Functional Areas

- **Vehicle Management**: Add vehicles, baseline condition, VIN, photos.
- **Scheduling**: Create and manage detailing schedules; AI‑recommended dates.
- **Detailing Logs**: Log sessions with tasks, time, products, photos.
- **Work Instructions**: Checklists and dynamic instructions.
- **Inventory Tracking**: Track supplies, units, expiration, usage.
- **Photo Pipeline**: Upload photos, asynchronous AI analysis, before/after comparisons.
- **AI Recommendations**: Next best actions, product suggestions, resupply lists.
- **Analytics**: Cost/time dashboards, product effectiveness.
- **Auth**: Azure AD B2C for user authentication.

### Representative User Stories

- **Vehicle CRUD**: As a user I can add/edit/delete vehicles with metadata and baseline condition.
- **Schedule Creation**: As a user I can schedule a detail and receive AI‑recommended dates.
- **Log Entry**: As a user I can log a detailing session with products and photos.
- **Photo Analysis**: As a user I can upload photos and receive defect detection and mapping.
- **Inventory Management**: As a user I can add inventory items and log usage transactions.
- **Resupply Generation**: As a user I can generate a resupply list based on upcoming schedules and predicted usage.
- **Voice Logging**: As a user I can log a session via voice and have it parsed into a structured log.

### Initial User Stories

#### Core User Stories

1. **Vehicle Management**
   - As a user I can add multiple vehicles with make, model, year, VIN, and baseline condition so I can track each car independently.
2. **Scheduling**
   - As a user I can schedule detailing sessions and receive AI‑recommended dates based on weather and vehicle history.
3. **Detailing Logs**
   - As a user I can log a detailing session with tasks completed, time spent, products used, and photos.
4. **Work Instructions**
   - As a user I can create and run checklists for common tasks and have the system adapt instructions based on inventory and weather.
5. **Inventory Tracking**
   - As a user I can track supplies with on‑hand quantities, units, purchase dates, and expiration dates.
6. **Resupply Lists**
   - As a user I can generate resupply lists based on upcoming scheduled work and predicted usage.
7. **Photo Upload and Analysis**
   - As a user I can upload before/after photos and receive defect detection and a mapped defect overlay.
8. **Recommendations**
   - As a user I receive “next best action” recommendations for each vehicle (e.g., wash, interior refresh, ceramic booster).
9. **Analytics**
   - As a user I can view cost and time analytics per vehicle and per product category.
10. **Voice Logging**
    - As a user I can log a session via voice and have the system parse and store the log.

#### AI‑Specific User Stories

1. **Adaptive Plans**
   - As a user I want AI to generate a tailored detailing plan given time constraints and inventory.
2. **Defect Severity Guidance**
   - As a user I want AI to recommend pad/compound combinations based on detected defect severity.
3. **Usage Prediction**
   - As a user I want the system to predict when I will run out of a product.
4. **Weather‑Aware Scheduling**
   - As a user I want the system to avoid scheduling washes before rain or during high pollen.

## 6 System Architecture Overview

### Architectural Principles

- **API‑first**: OpenAPI 3.0 contracts for all public endpoints.
- **Event‑driven**: Event Grid for broadcast events; Service Bus for ordered/durable workflows.
- **Hybrid compute**: Container Apps for services; Azure Functions for event handlers and scheduled jobs.
- **Stateless services**: Persist state in Cosmos DB and Blob Storage.
- **Infrastructure as Code**: Terraform for Azure provisioning.
- **Local dev**: Aspire 13.2 for composing local services and emulators.

### High‑Level Components

- **API Gateway**: Azure API Management (front door for public APIs).
- **Auth**: Azure AD B2C (OIDC/OAuth2).
- **Public API Service**: .NET 10 minimal API (Container App).
- **Event Backbone**: Event Grid (topics) + Service Bus (queues/subscriptions).
- **Workers**: Azure Functions for event processing and AI orchestration.
- **Visual Analysis**: Container App or Function orchestrating Azure AI Vision.
- **AI Orchestration**: Service calling Azure OpenAI for LLM tasks.
- **Data Stores**: Cosmos DB (domain data), Blob Storage (photos).
- **DevOps**: GitHub Actions + Terraform.

### Typical Flow (Photo Analysis)

1. Client uploads photo → API stores in Blob Storage → publishes `photo.uploaded` event to Event Grid.
2. Visual Analysis Function subscribes → downloads photo → runs Azure AI Vision → writes analysis to Cosmos DB → publishes `photo.analyzed`.
3. Workflow Engine consumes `photo.analyzed` → updates vehicle condition → triggers `ai.recommendation.generated` if needed.

## 7 AI Capabilities (Detailed)

### 1. Workflow Intelligence

- **Capabilities**: Adaptive plans, time estimates, next best action, dynamic checklists.
- **Inputs**: Vehicle history, user preferences, inventory, weather.
- **Outputs**: Plan objects, checklist templates, scheduling suggestions.
- **Implementation**: Azure OpenAI for plan generation; personalization layer in .NET.

### 2. Visual Analysis

- **Capabilities**: Defect detection (swirls, scratches), severity scoring, zone mapping, before/after comparison.
- **Inputs**: Photos, vehicle metadata, historical photos.
- **Outputs**: Defect list with coordinates, severity, recommended corrective actions.
- **Implementation**: Azure AI Vision for detection; optional Azure ML for custom models.

### 3. Inventory Intelligence

- **Capabilities**: Usage prediction, resupply lists, cost per use, expiration alerts.
- **Inputs**: Inventory transactions, scheduled tasks, historical usage.
- **Outputs**: Reorder suggestions, predicted depletion dates, optimized shopping lists.
- **Implementation**: Heuristics for MVP; Azure ML for time series forecasting later.

### 4. Environmental Awareness

- **Capabilities**: Weather‑aware scheduling, humidity/UV adjustments, pollen alerts.
- **Inputs**: Weather API, optional garage sensors.
- **Outputs**: Scheduling constraints, instruction adjustments.
- **Implementation**: Weather polling Function + inference rules.

### 5. Knowledge & Instruction

- **Capabilities**: LLM‑generated step instructions, voice parsing, checklist generation.
- **Inputs**: Task intent, inventory, vehicle condition.
- **Outputs**: Human‑readable instructions, checklist items, voice‑to‑log entries.
- **Implementation**: Azure OpenAI with prompt templates and retrieval augmentation.

### 6. Analytics & Insights

- **Capabilities**: Cost/time dashboards, product effectiveness scoring, seasonal trends, natural language summaries.
- **Inputs**: Event‑sourced logs, inventory transactions.
- **Outputs**: Dashboards, periodic insight summaries, push notifications.
- **Implementation**: Aggregation workers + OpenAI summarization for natural language insights.

## 8 Data Model and API Resource Models

> **Design note:** Use JSON objects for resources. All timestamps are ISO 8601 UTC. IDs are UUID v4 strings. All APIs are versioned under `/v1/`.

### Core Resource Models

#### **User**

json

```
{
  "userId": "string (uuid)",
  "email": "string",
  "displayName": "string",
  "createdAt": "string (timestamp)",
  "preferences": { "units": "string", "timeZone": "string" }
}
```

#### **Vehicle**

- **Fields**
  - `vehicleId` (uuid) **required**
  - `userId` (uuid) **required**
  - `make` (string)
  - `model` (string)
  - `year` (integer)
  - `vin` (string, optional)
  - `nickname` (string)
  - `baselineCondition` (object) — see below
  - `createdAt`, `updatedAt` (timestamps)
- **BaselineCondition**
  - `paintGloss` (number, GU)
  - `paintDefects` (array of defect objects)
  - `interiorCondition` (string)
  - `notes` (string)

#### **Schedule**

- `scheduleId` (uuid)
- `vehicleId` (uuid)
- `userId` (uuid)
- `type` (enum: maintenance, full_detail, correction)
- `scheduledAt` (timestamp)
- `status` (enum: scheduled, cancelled, completed)
- `createdAt`, `updatedAt`

#### **DetailLog**

- `logId` (uuid)
- `vehicleId`, `userId`
- `startTime`, `endTime`
- `tasks` (array of task objects: name, duration, notes)
- `productsUsed` (array: productId, quantity, unit)
- `photos` (array of photoIds)
- `notes`, `rating`
- `createdAt`

#### **InventoryItem**

- `itemId` (uuid)
- `userId`
- `name`
- `brand`
- `sku` (optional)
- `quantityOnHand` (number)
- `unit` (enum: ml, oz, count)
- `purchaseDate` (timestamp)
- `expirationDate` (timestamp, optional)
- `cost` (decimal)
- `location` (string)
- `createdAt`, `updatedAt`

#### **Photo**

- `photoId` (uuid)
- `userId`, `vehicleId`, `logId` (optional)
- `blobUrl` (string)
- `uploadedAt` (timestamp)
- `analysisId` (uuid, optional)

#### **AI Plan / Recommendation**

- `planId` (uuid)
- `userId`, `vehicleId`
- `generatedAt` (timestamp)
- `plan` (structured checklist)
- `confidence` (0-1)
- `source` (string: openai/prompt-template)
- `expiresAt` (timestamp, optional)

## 9 Event Families and JSON Schema References

**Event design principles**

- All events include: `eventType`, `schemaVersion`, `timestamp` (ISO 8601 UTC), `userId`, `correlationId`, `eventId` (uuid).
- Use Event Grid for broadcast events and Service Bus for ordered/durable workflows.
- Maintain JSON Schema files in `events/schemas/`.

### Core Event Families (representative)

- **vehicle.created**
  - Payload: `{ eventType, schemaVersion, timestamp, userId, correlationId, vehicleId, vehicleSnapshot }`
- **detail.scheduled**
  - Payload: `{ eventType, schemaVersion, timestamp, userId, correlationId, scheduleId, vehicleId, scheduledAt, type }`
- **detail.started**
- **detail.completed**
  - Payload includes `logId`, `tasks`, `productsUsed`, `duration`
- **photo.uploaded**
  - Payload: `{ photoId, userId, vehicleId, blobUrl, uploadedAt }`
- **photo.analyzed**
  - Payload: `{ photoId, analysisId, defects: [{type, severity, bbox}], summary }`
- **inventory.item.added**
- **inventory.item.used**
- **inventory.low_alert**
- **ai.recommendation.generated**
- **ai.plan.generated**
- **weather.updated**
- **analytics.report.ready**

> **Schema files**: Each event has a JSON Schema file with `required` fields and example payloads. Keep `schemaVersion` incremented on breaking changes.

## 10 Service Boundaries and Responsibilities

### Public API Service

- **Responsibilities**: Authentication, request validation, CRUD for vehicles, schedules, logs, inventory, photo upload endpoints.
- **Tech**: .NET 10 minimal API (Container App), API Management.

### Workflow Service

- **Responsibilities**: Scheduling logic, plan generation orchestration, checklist execution.
- **Tech**: Container App + Functions.

### Visual Analysis Service

- **Responsibilities**: Photo processing, defect detection, mapping, storing analysis artifacts.
- **Tech**: Azure Functions or Container App; Azure AI Vision.

### Inventory Service

- **Responsibilities**: Inventory CRUD, transaction logging, resupply list generation.
- **Tech**: .NET 10 microservice; Cosmos DB.

### AI Orchestration Service

- **Responsibilities**: Calls to Azure OpenAI, Azure ML (optional), decision logic for recommendations.
- **Tech**: .NET 10 Functions; Key Vault for secrets.

### Analytics Service

- **Responsibilities**: Aggregate events, compute metrics, generate insights, feed dashboards.
- **Tech**: Worker Container App; Service Bus; Cosmos DB.

### Integration Services

- **Weather Service**: Polls weather APIs and publishes `weather.updated`.
- **Notification Service**: Push/email notifications.
- **Auth Service**: Azure AD B2C integration.

## 11 Infrastructure and Provisioning (Terraform)

**Principles**

- All Azure resources are provisioned via **Terraform** modules for reproducibility and auditability.
- Terraform state stored in a secure backend (e.g., Azure Storage with locking).
- Terraform code includes placeholders and variables for subscription ID, tenant ID, AD B2C configuration, and Key Vault secrets.

**Core Terraform Modules**

- **networking** (if needed for VNet integration)
- **resource_group**
- **cosmosdb** (Cosmos DB account, database, containers)
- **blob_storage** (Storage account, containers)
- **eventgrid** (topics, subscriptions)
- **servicebus** (namespace, queues, topics)
- **containerapps** (environment, apps)
- **functionapp** (Function App with managed identity)
- **keyvault** (Key Vault and access policies)
- **apimanagement** (API Management instance)
- **ad_b2c** (placeholders and guidance; AD B2C often requires manual steps)
- **monitoring** (Application Insights, Log Analytics workspace)

**Terraform Files**

- `main.tf` — module composition and resource references.
- `variables.tf` — all configurable values with descriptions.
- `outputs.tf` — useful outputs (resource IDs, endpoints).
- `providers.tf` — AzureRM provider configuration.
- `backend.tf` — remote state backend configuration (commented with TODOs).
- `README.tf.md` — instructions for running `terraform init`, `plan`, and `apply`, and for setting required environment variables and service principal credentials.

**Security**

- Do **not** store secrets in Terraform files. Use Key Vault references and GitHub Actions secrets.
- Use managed identities for services where possible.

**CI/CD Integration**

- GitHub Actions workflows to run `terraform plan` on PRs and `terraform apply` on protected branches with approvals.

## 12 Security, Privacy, and Compliance

**Authentication & Authorization**

- **Azure AD B2C** for user authentication (OIDC).
- OAuth2 scopes for API access: `read:vehicles`, `write:vehicles`, `read:inventory`, `write:inventory`, `write:logs`.
- Role‑based access control (RBAC) for internal services and Terraform deployments.

**Secrets Management**

- **Azure Key Vault** for AI keys (OpenAI), storage connection strings, and other secrets.
- GitHub Actions use secrets to access Key Vault or service principal credentials.

**Data Isolation & PII**

- Single‑user data isolation enforced by `userId` partitioning in Cosmos DB.
- Minimize PII storage; store only necessary profile info (email, displayName).
- Provide user data export and delete endpoints.

**Photo Retention Policy**

- Default retention: **2 years** for photos and analysis artifacts.
- User can configure shorter retention or request deletion.
- Blob Storage lifecycle rules to archive/delete after retention period.

**Encryption**

- TLS for all in‑transit traffic.
- At‑rest encryption via Azure managed keys for Blob Storage and Cosmos DB.
- Key Vault for customer‑managed keys (optional).

**Audit & Logging**

- Audit logs for all write operations (userId, timestamp, operation).
- Retain audit logs per policy (configurable).

**Compliance**

- Design to support common privacy requirements (GDPR/CCPA) for data export and deletion.

## 13 Observability, SLOs, and Operational Plan

**Monitoring**

- **Application Insights** for telemetry, traces, and exceptions.
- **Log Analytics** for aggregated logs and queries.
- **Metrics**: API latency, error rate, event processing lag, AI call counts.

**SLOs**

- **API availability**: 99.9% (monthly).
- **Photo analysis latency**: 95th percentile < 10s for MVP (subject to AI service latency).
- **Event processing success**: > 99.5%.

**Alerting**

- Alerts for failed event processing, high error rates, AI quota exhaustion, and cost thresholds.

**Backups & Recovery**

- Cosmos DB backup policy enabled.
- Blob Storage lifecycle and soft delete enabled.
- Runbooks for common recovery tasks.

**Cost Controls**

- Monitor Azure OpenAI and Vision usage; set budget alerts.
- Use consumption plans for Functions to control baseline costs.

## 14 Acceptance Criteria and KPIs

### MVP Acceptance Criteria

- **Auth**: Users can sign up and sign in via Azure AD B2C.
- **Vehicle CRUD**: Create, read, update, delete vehicles.
- **Schedule**: Create and list schedules; scheduling triggers `detail.scheduled` event.
- **Logs**: Create detail logs with products and time.
- **Photo Upload**: Upload photo to Blob Storage; `photo.uploaded` event published.
- **Photo Analysis**: Visual Analysis Function consumes `photo.uploaded` and writes `photo.analyzed` (mock analysis acceptable for MVP).
- **Inventory CRUD**: Add and list inventory items.
- **AI Recommendation**: Basic recommendation generated via Azure OpenAI prompts.
- **Local Dev**: `aspire up` boots local services; API responds to `/health`.
- **Terraform**: `terraform plan` runs successfully with placeholders for secrets.

### KPIs (Initial)

- **Time to first log**: median < 10 minutes from signup.
- **Photo analysis latency**: 95th percentile < 10s.
- **Recommendation acceptance**: > 60% (qualitative feedback).
- **Inventory prediction accuracy**: predicted depletion within ±7 days for 70% of items (post‑training).

## 15 Roadmap and Milestones

**Phase 0 — MVP**

- Repo scaffolding, PRD, OpenAPI, event schemas, Aspire composition, Terraform skeleton, CI pipeline.
- Implement Public API skeleton (auth + vehicle CRUD).
- Photo upload pipeline and mock visual analysis.
- Inventory CRUD and basic AI recommendations.

**Phase 1 — Core AI & UX**

- Adaptive plans and dynamic checklists.
- Inventory prediction and resupply lists.
- Analytics dashboards and insight summaries.
- Voice logging and improved LLM prompts.

**Phase 2 — Advanced Models & Integrations**

- Custom visual models via Azure ML.
- Sensor integrations for garage environment.
- Exportable logs and SDKs.
- Cost optimization and multi‑region support.

## 16 Appendix: Developer Notes, Local Dev, and Scripts

### Local Development

- Use **Aspire 13.2** composition to run local services and emulators.
- Mock AI endpoints locally; provide environment variables to switch to real Azure services.
- Use local Cosmos DB emulator or a dev Cosmos DB instance.
- Use Azurite or local Blob emulator for photo uploads.

### Scripts (examples)

- `start-local.sh` — runs `aspire up` and health checks.
- `seed-sample-data.sh` — seeds a sample user, vehicles, inventory into dev Cosmos DB.
- `upload-sample-photo.sh` — uploads a placeholder photo and publishes `photo.uploaded` event.

### OpenAPI and Event Schema Guidance

- Maintain `openapi/shineledger-v1.yaml` as the source of truth.
- Keep event JSON Schemas in `events/schemas/` with `schemaVersion` and examples.
- Use contract tests in CI to validate OpenAPI and event schema compatibility.

### Terraform Notes

- Provide `variables.tf` with clear descriptions and no secrets.
- Use `backend.tf` to configure remote state (Azure Storage) — include instructions to set up storage and locking.
- Include `README.tf.md` with step‑by‑step instructions for service principal creation and required permissions.

## Final Notes

- **Terraform** is now an explicit, required part of the infrastructure plan and PRD. All Azure resources must be provisionable via Terraform modules with clear variables and TODOs for tenant‑specific values.
- The PRD is intentionally scoped to a single‑user model for v1 to reduce complexity and accelerate delivery.
- The architecture is designed to be extensible: vendor integrations, and custom ML training can be added in later phases without major rewrites.