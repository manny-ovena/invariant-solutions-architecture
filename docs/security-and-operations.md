# Security and Operational Considerations

This document describes **design expectations and review points**, not an independently verified security assessment of the live site.

## Trust boundaries

1. **Browser to API:** All browser inputs are untrusted, regardless of client-side validation.
2. **API to third-party services:** External integrations require bounded privileges, timeouts, and controlled error handling.
3. **Infrastructure deployment:** Deployment identities and application runtime identities should have separate, least-privilege permissions.
4. **AI-assisted inquiry (if enabled):** Visitor content is untrusted input, not an instruction source for privileged tools.

## Security review points

- Confirm TLS and canonical-domain behavior for apex and `www` domains.
- Verify restrictive CORS configuration against actual allowed origins.
- Enforce server-side validation and request size limits.
- Verify abuse protection server-side; do not rely on browser-only Turnstile checks.
- Apply least-privilege IAM to runtime and deployment roles.
- Keep API keys and secrets outside source control and browser bundles.
- Review logging for accidental exposure of inquiry content or credentials.
- Document data retention, deletion, and consent for inquiries and AI conversations.
- Review dependency and infrastructure changes before deployment.

## Reliability and observability

Suggested operational signals include API error rate, request latency, Lambda failures and throttles, inquiry completion failures, and provider errors. Service-level objectives and performance figures are not published here.

Operational readiness should include:
- Structured request logs with correlation identifiers.
- Alerting tied to user-impacting failures.
- Controlled deployment and rollback procedures.
- Tests for health endpoints, validation, and provider failure behavior.
- Budget and usage safeguards for any model-provider integration.

## Failure scenarios

| Failure | Desired behavior |
| --- | --- |
| API unavailable | Inform the visitor without leaking sensitive information into client logs |
| Third-party verification unavailable | Fail according to an explicit anti-abuse policy |
| LLM provider timeout | Offer a non-AI inquiry path |
| Deployment regression | Roll back or restore the prior working configuration |
| Unexpected input | Reject safely and log diagnostic metadata, not sensitive payloads |

## Public disclosure boundary

This case study does not publish secrets, account IDs, IAM policies tied to live principals, private environment variables, production API payloads, client data, internal endpoints, or detailed security controls that would expose unnecessary attack surface. Its diagrams explain principles without disclosing sensitive topology.
