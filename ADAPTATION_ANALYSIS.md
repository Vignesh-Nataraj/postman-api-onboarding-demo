# Second-spec adaptation: loan origination (ECS / ALB)

## What stays the same

The onboarding sequence remains spec intake → workspace/Spec Hub → generated baseline, smoke, and contract collections → environment setup → repo export and CI integration. The service name, team ownership, version, operation inventory, and governance labels remain per-service metadata. Collection review and promotion remain human-owned steps.

## What changes for lending

The spec describes an ECS service behind an ALB, with dev/staging/production hostnames, JWT gateway auth plus service-to-service mTLS, asynchronous underwriting, multipart document upload, and sensitive applicant data. Replace the payment spec URL/path, project and domain metadata, server variables, and environment policy. Keep production values inaccessible to PRs and use a dedicated sandbox/staging environment for tests.

Before enabling execution, the lending team must clarify which CI runner can reach the ALB, whether private DNS/VPC connectivity is required, how CI obtains short-lived JWTs, how client certificates are issued and rotated, and how test applicant records and uploaded documents are seeded and cleaned up. If the endpoint is private, a hosted runner cannot reach it; use a customer-managed runner in an approved network or an equivalent private agent. Avoid persisting certificates or tokens in exported Postman environment JSON.

The baseline generated from the spec can test required fields, parameter serialization, response structure, and documented status codes. It cannot infer credit decision rules, idempotency, duplicate active-application behavior, underwriting completion timing, acceptable PII handling, or valid document payloads. Start with read-only health/list/get operations for smoke checks; gate create, underwriting, and upload paths behind sandbox-only data fixtures and cleanup.

## Platform-team inputs

- Confirm service owner, supported API version, source of truth for the OpenAPI spec, and drift review owner.
- Supply reachable non-production base URLs, DNS/network path, TLS trust roots, and auth bootstrap mechanism.
- Define a least-privilege CI identity and secret rotation path; no personal token in a shared workflow.
- Provide disposable test applicants/documents and cleanup policy; approve which operations may run on every commit versus scheduled/manual runs.
- Select the existing GitHub Actions runner or customer-managed runner pattern and grant repo/workflow permissions.
- Confirm monitors are allowed to call only safe read-only endpoints and define alert ownership.

## Differences from payments

| Area | Payments pilot | Lending adaptation |
|---|---|---|
| Runtime shape | Lambda / API Gateway | ECS / ALB |
| Network | Gateway URL and likely public test path | May require private VPC runner and DNS |
| Auth | Bearer OAuth/JWT per payment spec | JWT plus mTLS certificate path |
| Test safety | Refund creation is financially sensitive | PII, credit workflow, document upload |
| Async behavior | Refund status progression | Underwriting queue and eventual result |
| Smoke default | Health and safe lookup only | Health and safe list/get only |

