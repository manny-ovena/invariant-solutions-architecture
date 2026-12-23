# System Architecture

## Context

The website has two jobs: communicate consulting capabilities clearly and provide a path for prospective clients to initiate a conversation. Its architecture also serves as an example of full-stack delivery and cloud infrastructure design.

## Logical component model

```mermaid
flowchart LR
  Browser[Browser] --> UI[React / TypeScript UI]
  UI -->|HTTPS API requests| API[FastAPI application]
  API --> Logic[Application services and validation]
  Logic -. optional .-> AI[LLM provider integration]
  API -. runs on .-> Host[AWS Lambda]
  IaC[Terraform] -. manages infrastructure .-> Host
```

**Interpretation:** This diagram shows software responsibilities, not physical placement or the exact network path. Hosting and routing components such as DNS, edge delivery, TLS termination, and an API front door are deliberately left out.

## Frontend boundary

React and TypeScript are used for the client-facing experience. The frontend owns navigation, presentation, form state, accessibility, and client-side validation for usability. It must not be the authoritative security boundary or contain provider credentials.

**Design considerations**
- Keep API base paths configurable across environments.
- Handle request failures and latency explicitly.
- Avoid exposing sensitive inquiry details in URLs or browser telemetry.
- Validate responsiveness and accessibility across devices.

## API boundary

Python/FastAPI provides the server-side API boundary. It is responsible for authoritative request validation, controlled access to external services, safe error responses, and request-level observability.

**Design considerations**
- Keep endpoint handlers thin and isolate business logic.
- Enforce payload size, rate limits, and input validation at appropriate boundaries.
- Return stable response contracts and avoid leaking internal exceptions.
- Keep external provider access and credentials server-side.

## AWS hosting and infrastructure

AWS Lambda is the chosen serverless API execution environment. Infrastructure is defined in Terraform (see [ADR-005](decisions/README.md#adr-005-terraform-for-infrastructure-as-code)). The state backend, provider configuration, modules, and deployment workflow are not published here.

**Tradeoffs**
- Managed compute reduces host maintenance but introduces cold-start and execution-duration considerations.
- Terraform supports reviewable infrastructure changes, but state management, plan review, environment configuration, IAM permissions, and safe resource replacement need explicit controls.
- Environment separation and safe rollout/rollback procedures matter even for a small consultancy website.

The exact deployment topology, resource names, regions, domain routing, and CI/CD wiring are intentionally not published in this case study.

## Inquiry and AI-assisted conversation

The website design has explored an inquiry API and an AI-assisted chat experience. The intended purpose is to help visitors articulate their engineering problem and identify whether an engagement is appropriate, rather than claim to autonomously solve client production incidents.

**Proposed flow (exploratory):**

1. Visitor initiates an inquiry or conversation.
2. The server validates the request and applies abuse controls.
3. An optional AI service helps structure requirements and clarify scope.
4. The system presents an appropriate next step for human follow-up.

**Key decisions to resolve:** conversation retention, consent, personally identifiable information, prompt-injection handling, model costs, and escalation to a human.

## Data flow and persistence

This case study does not describe a database or persistence topology. Public examples never include real inquiry records or production payloads.

## Evolution strategy

This case study is updated as the implementation evolves. Each significant addition is documented with its problem statement, constraints, chosen design, validation, and operational consequences.
