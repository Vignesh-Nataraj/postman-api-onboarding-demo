# Postman API onboarding pilot

This private dry-run repository is [postman-api-onboarding-demo](https://github.com/Vignesh-Nataraj/postman-api-onboarding-demo). It contains a manual GitHub Actions entry point for the payment refund OpenAPI spec, a documented lending-service adaptation, and a [10-slide presentation deck](presentation/cse-api-onboarding-demo-final.pptx) for a 30-minute customer discussion.

> **Run status:** run #5 completed onboarding and repo sync with the Enterprise-trial service account. The action-created workspace, Spec Hub entry, three collections, and `prod` environment are visible in Postman; the collection exports and environment were committed to this repo. The workflow disables optional generated CI creation because GitHub rejected a `GITHUB_TOKEN` push to `.github/workflows/ci.yml`. Smoke/contract execution reported failures because the generated environment has no `baseUrl`; no request reached an API host. This proves the Postman asset workflow, not live API behavior. See [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md) for evidence and remaining validation.

## How the workflow is designed

Start it from **Actions → Onboard payment refund API → Run workflow**. It checks out the repository, resolves a short-lived Postman service token from `POSTMAN_API_KEY`, then calls the upstream `postman-cs/postman-api-onboarding-action`. That orchestrator chains workspace/spec/collection/environment bootstrap and repository sync. The checked-in spec is provided both as a raw HTTPS `spec-url` (the action runner must fetch it) and a local `spec-path` (for repository export/layout). The workflow grants content and Actions write permissions. It disables optional generated CI workflow creation because GitHub rejected a `GITHUB_TOKEN` push to `.github/workflows/ci.yml`; generated asset exports were committed successfully. The generated `prod` environment still needs a valid, non-production `baseUrl` before the collections can run against a backend. See [IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md) for the observed result and remaining validation.

The local composite starter had passed its local `spec-path` as `spec-url`; this is corrected. The example uses the orchestrator rather than duplicating its bootstrap and sync steps. It uses the current upstream v3 interface and service-token resolver documented in the upstream README; pin audited commit SHAs for production and check the exact release inputs before use.

## What is universal and what varies

Universal per service: ownership metadata, reviewed OpenAPI input, workspace/catalog entry, generated collections, environment variable naming, repository exports, CI invocation, and an explicit review gate before generated checks are trusted. Service-specific inputs include API name/version, server URLs, auth, safe test data, allowed operations, network reachability, and assertions for business semantics.

The starter pattern expects a raw public URL. In a customer repo, use the customer repo's raw URL or an approved internal artifact source accessible to the runner. For private API execution, choose a runner with approved network reachability. Do not put production credentials in exported Postman environment files.

## What the spec can and cannot establish

OpenAPI can give generated checks paths, methods, parameters, request/response schemas, examples, and documented response codes. It can support shape checks and basic contract assertions. It cannot establish that the server matches the spec, tokens/certificates can be acquired, test records exist, async operations finish, business decisions are correct, writes are safe, or PII handling complies with policy. Those require service owner knowledge and a reachable, provisioned non-production environment.

For payment refunds, use seeded sandbox transactions and validate idempotency, refund limits, eligible source transaction states, and status progression with the payments owner. Keep mutating tests off production and out of broad pull-request triggers until their side effects and cleanup are proven.

## Second service: lending

See [ADAPTATION_ANALYSIS.md](ADAPTATION_ANALYSIS.md). The onboarding structure stays the same; ECS/ALB reachability, private runner placement, JWT plus mTLS, PII-safe test data, multipart document fixtures, and async underwriting behavior need different platform and service-team coordination.

## Mixed CI and services without specs

For GitLab, retain the same committed collection JSON and test conventions, then invoke Postman CLI from the customer's existing GitLab runner/job. Do not require a migration to GitHub Actions. Confirm runner network access, secret injection, report retention, and failure ownership with the GitLab team. For APIs without a spec, first identify an owner and source of truth; capture representative safe requests and observed responses, draft an OpenAPI contract with the service owner, validate it against the implementation, then onboard after review. For drifted specs, treat drift as a triage result, not an automatic spec rewrite.

## Scaling proposal

The 60-day pilot should target the ~50 services through waves, not 50 bespoke engagements: days 1–10 inventory/owners/runner and security decisions; days 11–20 validate the payment reference path and template; days 21–40 onboard service cohorts in parallel with owner review and environment setup; days 41–50 cover GitLab and no-spec/drift exceptions; days 51–60 close gaps, measure discovery time and CI adoption, and present a supportable catalog/ownership view to the CIO. The four-person platform team owns the shared template, runner/network/secret patterns, permissions and lifecycle; service teams own spec accuracy, test data and business assertions. CSE facilitates the first patterns and exception design.

## Run instructions and validation

1. Activate the Enterprise trial, create a service-account API key, and store it as the `POSTMAN_API_KEY` Actions secret. If using the legacy documented workflow instead of the current service-token resolver, add a current `POSTMAN_ACCESS_TOKEN` too.
2. Verify the workflow is allowed to use the public action and that its token can write repository contents. If generated CI is enabled, arrange a GitHub credential with workflow-file write permission.
3. Run the workflow manually and inspect the Postman workspace and repository artifacts directly. The current dry run verified the workspace, Spec Hub spec, baseline/smoke/contract collections, `prod` environment, and exported JSON files. Generated CI file creation is disabled due to the repository token limitation described above.
4. Configure `baseUrl` to a safe, real non-production endpoint and provide valid test credentials/data before enabling meaningful smoke/contract execution. The sample spec's `example.com` hosts are fixtures, not service endpoints; generated tests currently fail on an empty base URL.
5. Inspect monitor/mock resources and rerun behavior in the Postman UI before presenting them as verified. The workflow's bootstrap/export path is successful; live backend checks are not.

The hosted service URLs in sample specs use `example.com`; they are documentation fixtures, not working customer endpoints. A successful bootstrap is distinct from a successful live API smoke test.

## AI use

AI assisted with inspection, workflow correction, adaptation analysis, runbook, scaling plan, and presentation drafting. The repository contents and exercise specs were inspected directly. The workflow ran against the user's Postman Enterprise trial; initial credential and GitHub workflow-file permission failures were observed and corrected. The successful run created and exported Postman assets, while generated collection executions failed because no service base URL was configured. No API key or access token was read or exposed here.
