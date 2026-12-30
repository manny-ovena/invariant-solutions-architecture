# Implementation Status

This page separates what is live from what was only explored, so the case study does not present design work as deployed features.

| Topic | Status | Notes |
| --- | --- | --- |
| React and TypeScript frontend | Live | Client-facing application |
| Python / FastAPI backend | Live | Server-side API boundary |
| AWS Lambda | Live | Serverless API execution; resource topology is not published |
| Terraform | In use | Infrastructure as code for AWS resources ([ADR-005](decisions/README.md#adr-005-terraform-for-infrastructure-as-code)) |
| [invariantsolutions.ai](https://invariantsolutions.ai) | Live | Public company website |
| Cloudflare Turnstile | Explored | Considered for inquiry abuse protection |
| AI-assisted inquiry/chat | Live | Claude-powered assistant; output is validated before storage and failures go to a human. See [System architecture](architecture.md#inquiry-and-ai-assisted-conversation) |
| Database and data retention | Not described | No persistence architecture is presented in this case study |
| CDN, DNS, routing, TLS configuration | Not published | Deliberately omitted from public diagrams |
| Performance, uptime, conversion | Not published | No numerical outcomes are claimed |

## How an item becomes "in place"

An explored or proposed item is described as implemented only after its code, configuration, and live behavior have been confirmed to agree. Only non-sensitive architecture facts are published here; detailed implementation documentation remains in the private project.
