# Implementation status

## Automated dry run

The private repository's manual workflow uses the payment refund OpenAPI spec. The workflow is based on the current `postman-api-onboarding-action@v3` and `postman-resolve-service-token-action@v2` path. `POSTMAN_API_KEY` is a GitHub Actions secret and its value has not been read or exposed here.

Run #4 authenticated successfully with the `cse-demo-onboarding-ci` service account. Postman bootstrap completed and created a workspace plus baseline, smoke, and contract collections from the spec. The log also reported contract-analysis warnings: the `full_refund` example does not match its schema; OAuth/JWT behavior is not proven by generated checks; some declared 401 responses omit `WWW-Authenticate`; and the generated contract script exceeded its soft size advisory. These are review findings, not proof of live API behavior. No request was sent to the sample `example.com` API hosts.

Repo sync then failed while pushing the generated `.github/workflows/ci.yml`: GitHub rejected the default `GITHUB_TOKEN` because it does not have workflow-file write permission. The caller workflow already has `actions: write` and `contents: write`, but GitHub still requires a credential with workflow-file write access to create that file. The demo workflow now sets `generate-ci-workflow: 'false'` to avoid that optional file write while retaining asset exports and commits. Rerun and inspect actual outputs before claiming success.

The Postman workspace and collections may already exist from run #4. Before a rerun, inspect the Postman workspace list and run log for the workspace name/ID to ensure the action reuses the existing resources and does not create duplicates. If it created a workspace but lost the identifier when repo sync failed, pass the existing workspace ID to the action if supported by its documented inputs.

## Earlier failures and corrections

- Runs #1 and #2 failed before job execution because `contents: write` was misindented in the workflow YAML. The indentation was corrected and pushed in commit `8c5d403`.
- Run #3 reached the service-token resolver but failed because `POSTMAN_API_KEY` was a personal-user key. The secret was replaced with a service-account key after activating the Enterprise trial.
- Run #4 resolved the service-account token and created the Postman assets, then encountered the GitHub workflow-file write restriction described above.

## Manual Postman importer dry run

In the logged-in Postman app, a separate workspace named **CSE Demo Dry Run — Payment Refund API** was created. The payment OpenAPI spec and one collection were imported; optional Agent Mode setup was disabled to avoid sending requests to example hosts. A manual environment named **Dry Run — Placeholder UAT** uses `baseUrl=NOT_CONFIGURED_NO_LIVE_ENDPOINT`. No sample API request was sent.

This manual import is separate from the action-managed workspace and does not count as the required automated run.

## Remaining validation

1. Commit and push the workflow change that disables generated CI-file creation, then rerun **Onboard payment refund API**.
2. Verify the workspace, Spec Hub API, baseline/smoke/contract collections, and environments in Postman.
3. Verify exported collection/environment JSON and any generated run artifacts in the GitHub repo.
4. Inspect mock servers, monitors, workspace links, CI outputs, and test-result artifacts individually. The generated checks are derived from the spec and are not live endpoint tests.
5. Check the new workspace/monitor count and rerun behavior to ensure resources are reused rather than duplicated.

## Production considerations

The action workflow uses public action tags; pin audited commit SHAs for production. Generated CI is disabled in this demo due to the GitHub token limitation; to enable it, supply a GitHub credential with workflow-file write permission through a supported secret input or create the CI workflow separately. The workflow uses the public exercise raw-spec URL; a fork/customer implementation should use the matching raw URL from the repo that owns the spec.
