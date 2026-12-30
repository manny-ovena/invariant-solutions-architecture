# Architecture Decisions

These are concise records of the design rationale. They are **not claims that all alternatives were formally evaluated or all features deployed**.

## ADR-001: React and TypeScript frontend

**Status:** Accepted

**Context:** A client-facing consultancy site needs maintainable, responsive UI composition.

**Decision:** Use React with TypeScript for the frontend.

**Tradeoff:** A component-based SPA-style approach adds build tooling and client-side complexity compared with a static site, but supports richer interactions and typed UI code.

## ADR-002: Python / FastAPI API boundary

**Status:** Accepted

**Context:** Inquiry handling and external integrations require trusted server-side logic.

**Decision:** Use Python and FastAPI for the backend API.

**Tradeoff:** Separate frontend/backend deployment boundaries increase integration and operational work, but improve responsibility separation and allow server-side provider access.

## ADR-003: AWS Lambda hosting

**Status:** Accepted

**Context:** The API needs a managed hosting model with minimal server administration.

**Decision:** Use AWS Lambda for serverless API execution. Infrastructure-as-code tooling is covered in ADR-005.

**Tradeoff:** Managed compute reduces host administration but introduces cold-start and execution-duration considerations.

## ADR-004: AI assistance remains optional

**Status:** Accepted (live)

**Context:** Prospective clients may benefit from guided problem discovery, but a chat assistant should not be a prerequisite for contacting the company.

**Decision:** Keep a conventional inquiry path available and treat AI assistance as an optional capability with explicit privacy, security, and cost boundaries.

**Tradeoff:** Two interaction paths require consistent handling, but avoid coupling lead intake to model availability.

## ADR-005: Terraform for infrastructure as code

**Status:** Accepted

**Context:** The API and its supporting AWS resources need to be reproducible, version-controlled, and changed through reviewable plans rather than manual console edits.

**Decision:** Manage infrastructure with Terraform.

**Consequences:** Terraform requires deliberate state and locking management, plan review, provider and version pinning, environment separation, and CI/CD integration.
