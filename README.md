# Invariant Solutions: Architecture Case Study

**A public engineering case study for a privately maintained consulting website.**

[Live website](https://invariantsolutions.ai) · [Invariant Solutions GitHub](https://github.com/invariant-solutions-ai) · [Manny Ovena](https://github.com/manny-ovena)

## Overview

Invariant Solutions is a software engineering consultancy. Its website is also an engineering project: a client-facing React and TypeScript application backed by a Python API and AWS infrastructure managed through Terraform. The site is live, including its Claude-powered inquiry assistant.

This repository documents architectural decisions and design considerations. **It does not contain the private application source, infrastructure definitions, credentials, or deployment configuration.**

## Architecture at a glance

```mermaid
flowchart TD
  Visitor[Website visitor] --> Web[React + TypeScript frontend]
  Web --> API[Python / FastAPI API]
  API -. runs on .-> Lambda[AWS Lambda]
  Web -. optional inquiry flow .-> Inquiry[Optional AI-assisted inquiry]
  Inquiry -. server-side integration .-> API
  Terraform[Terraform infrastructure configuration] -. provisions .-> Lambda
```

This is a **logical component diagram**, not a network or AWS resource topology. It intentionally omits DNS, CDN, API gateway, storage, and third-party service wiring whose deployed configuration is not documented here.

## Technology choices

| Area | Technology | Rationale |
| --- | --- | --- |
| Frontend | React, TypeScript | Component-oriented UI with typed application contracts |
| Backend | Python, FastAPI | Explicit API endpoints, validation, and Python ecosystem integration |
| Compute | AWS Lambda | Managed, event-driven API hosting with limited server operations |
| Infrastructure | Terraform | Repeatable, version-controlled infrastructure changes |
| AI assistant (live) | Claude | Helps visitors describe their technical problem; model output is validated before storage, and failures go to a human |
| Abuse protection explored | Cloudflare Turnstile | Reduce automated inquiry abuse without relying solely on client-side checks |

Everything in this table is live except Cloudflare Turnstile, which was explored. See [Implementation status](docs/implementation-status.md).

## Read the case study

1. [System architecture](docs/architecture.md) — components, responsibilities, request flow, and deployment boundaries.
2. [Security and operations](docs/security-and-operations.md) — trust boundaries, risks, observability, and operational considerations.
3. [Architecture decisions](docs/decisions/README.md) — context, decisions, and tradeoffs.
4. [Implementation status](docs/implementation-status.md) — what is live, what was explored, and what this case study deliberately leaves out.

## Design principles

- Separate the browser-facing experience from trusted server-side operations.
- Treat all user-supplied inquiry content as untrusted.
- Keep secrets and provider credentials on the server side.
- Use infrastructure as code for repeatability and reviewability.
- Keep AI assistance optional and constrained by a clear business purpose.
- Document tradeoffs rather than presenting technology choices as universally optimal.

## Scope and limitations

This is a **design and architecture narrative**, not a tutorial, deployment template, or security certification. Diagrams are deliberately abstract. Performance, availability, cost, and conversion outcomes are not asserted without measurements.

## Contact

[Invariant Solutions](https://invariantsolutions.ai) · [LinkedIn](https://www.linkedin.com/in/manny-ovena/)
