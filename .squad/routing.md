# Work Routing

How to decide who handles what.

## Routing Table

| Work Type | Route To | Examples |
|-----------|----------|----------|
| System design, architecture, service boundaries | Holden | Design event schemas, define service interactions, decide between sync/async communication |
| .NET service implementation, API endpoints, business logic | Naomi | Implement API services, business logic, data access layer, workers |
| Infrastructure, Terraform, CI/CD, Azure provisioning | Bobbie | Create Terraform modules, CI/CD workflows, deploy to Azure, manage Key Vault |
| OpenAPI design, API contracts, auth, APIM | Avasarala | Design API endpoints, auth flows, rate limiting policies, versioning strategy |
| AI orchestration, Azure OpenAI, Vision, prompts | Amos | Build AI service, design prompts, integrate Vision API, handle resilience |
| Event schemas, analytics pipelines, Cosmos DB, telemetry | Drummer | Design event families, build analytics workers, set up time-series aggregation |
| Testing, contract validation, integration tests | Murtry | Write contract tests, integration test suites, performance baselines, failure injection |
| UX design, wireframes, user flows, interaction patterns | Clarissa | Design user flows, create wireframes, design photo workflows, define design tokens |
| Documentation, PRD, onboarding, runbooks, API guides | Anna | Write PRD, API docs, onboarding guides, deployment runbooks, troubleshooting guides |
| Requirements, user stories, acceptance criteria, grooming | Cotyar | Elicit requirements, map user stories, define acceptance criteria, groom backlog |
| Work queue monitoring, backlog triage, assignment | Ralph | Scan GitHub for untriaged issues, route assigned issues, monitor work progress |
| Code review | Holden (architecture), Murtry (quality) | Architecture review: Holden. QA sign-off: Murtry. |
| Scope & decisions | Holden | Technical trade-offs, architecture decisions, escalations |
| Session logging | Scribe | Automatic — never needs routing |

## Issue Routing

| Label | Action | Who |
|-------|--------|-----|
| `squad` | Triage: analyze issue, assign `squad:{member}` label | Lead |
| `squad:{name}` | Pick up issue and complete the work | Named member |

### How Issue Assignment Works

1. When a GitHub issue gets the `squad` label, the **Lead** triages it — analyzing content, assigning the right `squad:{member}` label, and commenting with triage notes.
2. When a `squad:{member}` label is applied, that member picks up the issue in their next session.
3. Members can reassign by removing their label and adding another member's label.
4. The `squad` label is the "inbox" — untriaged issues waiting for Lead review.

## Rules

1. **Eager by default** — spawn all agents who could usefully start work, including anticipatory downstream work.
2. **Scribe always runs** after substantial work, always as `mode: "background"`. Never blocks.
3. **Quick facts → coordinator answers directly.** Don't spawn an agent for factual questions coordinator already knows.
4. **When two agents could handle it**, pick the one whose domain is the primary concern.
5. **"Team, ..." → fan-out.** Spawn all relevant agents in parallel as `mode: "background"`.
6. **Anticipate downstream work.** If a feature is being built, spawn Murtry to write test cases from requirements simultaneously. Spawn Drummer if events are involved.
7. **Architecture questions** — always route to Holden. Other agents escalate architectural concerns to him.
8. **Issue-labeled work** — when a `squad:{member}` label is applied to an issue, route to that member. The Lead (Holden) handles all `squad` (base label) triage.
9. **Multi-domain work** — Holden coordinates. He spawns primary + anticipatory agents in parallel, owns cross-team alignment.
