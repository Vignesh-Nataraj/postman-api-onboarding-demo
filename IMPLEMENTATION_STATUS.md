# Implementation status

## What is configured

`.github/workflows/onboard-payment-service.yml` is a manual GitHub Actions entry point for the payment refund OpenAPI spec. It calls the public Postman onboarding composite action, supplies the raw spec URL and the checked-in spec path separately, and grants the workflow the repository permissions needed for generated commits and workflow writes. The local starter composite action also had a wiring defect: it passed `spec-path` as `spec-url`; this is corrected.

The intended chain is onboarding orchestrator → bootstrap (workspace, Spec Hub, generated collections and environments) → repo sync (collection/environment exports and repository integrations such as generated CI, mock servers and monitors). The action documents those responsibilities. The generated smoke and contract collections are starting coverage derived from the contract; they do not prove authorization, business outcomes, data quality, or safe behavior of state-changing calls.

## Dry-run evidence in personal Postman

Using the logged-in Postman app, I created a separate workspace named **CSE Demo Dry Run — Payment Refund API**. Its People in this workspace view showed only the account owner. I imported the checked-in payment OpenAPI spec using Postman's built-in importer, disabled the optional Agent Mode setup that would send requests to the spec's example hosts, and confirmed that both the specification and a collection imported. The generated collection includes refund routes and a health-check route. I added a manual environment named **Dry Run — Placeholder UAT** with `baseUrl=NOT_CONFIGURED_NO_LIVE_ENDPOINT`. No API request was sent to the sample API hosts.

This confirms that the supplied spec is accepted by Postman's importer and illustrates the catalog + collection shape. It is **not** the exercise's required automated run: this manual path did not generate separate baseline/smoke/contract collections, create the action-managed environment set, export JSON to GitHub, generate CI, or create/verify monitors and mocks. No real Postman API key was created or used, and no GitHub Actions workflow was run.

## Remaining requirements for the automated run

This environment has no `gh` executable (`gh auth status` could not run), and I cannot inspect repository secrets or initiate GitHub Actions here. The current upstream v3 workflow resolves a service token from `POSTMAN_API_KEY`; the exercise's legacy instructions ask for both `POSTMAN_API_KEY` and a session-scoped `POSTMAN_ACCESS_TOKEN`. The Enterprise trial and appropriate account permissions may be required for all action features. The workflow must be pushed to a repository the user owns or controls (the local checkout's origin is the exercise's upstream repository). After credentials are configured in that destination GitHub repository and a run is inspected, validate workspace, Spec Hub, generated collections and environments, exports, generated CI, monitor/mock resources, test results, and rerun behavior.

The workflow points at the public exercise repository's raw spec. For a fork or customer repo, change that URL to the raw URL in the repo where the workflow runs. It uses the current upstream v3 interface and service-token resolver; pin both actions to audited commit SHAs before production use.

## Preflight and validation after credentials are available

1. Confirm the Postman Enterprise trial is active.
2. Add `POSTMAN_API_KEY` and a current `POSTMAN_ACCESS_TOKEN` as Actions secrets.
3. Ensure the workflow token can write repository contents and workflows, and review organization policy for actions permissions.
4. Run **Onboard payment refund API** from Actions.
5. Validate artifacts directly: workspace name and ownership; spec version and endpoints in Spec Hub; baseline, smoke, and contract collections; environment variables without committed secrets; exported JSON under the repository; generated CI workflow; monitor target and schedule; and run links/results.
6. Rerun and verify that the action updates/reuses the expected resources rather than creating accidental duplicate workspaces, monitors, or generated files. Record observed behavior; do not infer idempotence from a green job.

## First-spec review notes

The payment spec is a suitable first workflow target because it represents Lambda/API Gateway and includes auth and refund business rules. It also has important edges for the pilot: null amount and partial refund examples, idempotency requirements, 180-day eligibility, five-refund maximum, and asynchronous status links. Generated contract checks can validate documented shape and response codes; the payment team must supply safe sandbox identities, valid seeded transactions, idempotency behavior, and non-production endpoints before meaningful writes or monitors can run.
