# Demo runbook: API onboarding pilot

## The exercise in one minute

The customer has roughly 50 APIs, inconsistent ownership and workspaces, slow discovery, and little reusable test coverage. A four-person platform team needs a pattern it can own across Lambda/API Gateway, ECS/ALB, Kubernetes, GitHub Actions, and one GitLab group.

The assignment has two proofs:

1. **Build proof:** onboard one provided OpenAPI spec into a real Postman workspace with a workflow, Spec Hub, generated baseline/smoke/contract collections, environments, and repository exports.
2. **Consulting proof:** show how the pattern adapts to a second, meaningfully different service; separate repeatable steps from service/platform dependencies; and leave a credible 60–90 day scale and handoff plan.

The exercise is assessing engineering judgment, operational value, adaptation, scaling, co-execution and honest validation—not just a green workflow.

## What this dry run proves

- The GitHub Actions workflow authenticated with the Enterprise-trial service account `cse-demo-onboarding-ci`.
- The workflow created the `payment-refund-api` Postman workspace, added its spec to Spec Hub, and generated baseline, smoke and contract collections plus the `payment-refund-api - prod` environment.
- Repository sync exported collection/environment assets to the private demo repo in commit `aa3a1db`.
- Run #5 completed the onboarding and export path: [GitHub Actions run #5](https://github.com/Vignesh-Nataraj/postman-api-onboarding-demo/actions/runs/49704831031).

It does **not** prove live API behavior: the environment has no real `baseUrl`, so the smoke/contract executions logged invalid URLs and no request reached an API. The sample spec points to documentation hosts. The workflow also disables generated CI-file creation because GitHub rejected the default token's attempt to create `.github/workflows/ci.yml`. Monitors, mocks, and rerun/idempotency behavior are not verified. State these limits plainly.

## 30-minute presentation plan

### 0:00–3:00 — Frame the problem

Say: “I treated this as an API onboarding and operating-model problem. The customer has a lot of Postman activity, but consumers still spend time finding the owner, contract, credentials, and a usable example. The pilot goal is to make a service discoverable and give engineers a safe starting point for checks, while leaving business validation with the service team.”

Connect the friction to delivery: a consumer may be blocked while they find the current spec, learn auth, request access, and locate safe test data. Call these integration/release blockers or operational incidents only when they actually interrupt delivery; do not imply every problem is a production outage.

Value framing: “The exercise says discovery can take hours, but I did not measure a before/after in this dry run, so I won’t claim a specific time saving. In the pilot I would baseline time from service selection to first successful non-production request, then compare it after onboarding. I’d also track owner/spec/environment completeness, reuse, and who can rerun the workflow without CSE help.”

### 3:00–7:00 — Explain the pattern

Walk through: reviewed OpenAPI input → service-specific workflow inputs → workspace/Spec Hub and generated collections/environment → repository exports and CI integration → service-owner review of generated checks.

Explain the action choice: the workflow calls the existing onboarding orchestrator, which chains bootstrap and repo sync. The workflow supplies both a fetchable raw spec URL and a repository spec path. The starter composite action had a wiring defect (`spec-path` passed as `spec-url`); it was corrected. The generated CI file is disabled for this trial run because of GitHub's workflow-file permission limit, while collection/environment export remains enabled.

### 7:00–15:00 — Live demo (8 minutes)

Have these ready in separate tabs/windows: successful run #5, the `payment-refund-api` Postman workspace, and the private GitHub repo at commit `aa3a1db`.

1. **Actions run (1 min):** point to run #5 and the successful onboarding/export stages. Say the green status means the automation completed, not that API calls passed.
2. **Postman workspace (3 min):** show workspace name/owner, Spec Hub spec, three collections, and the environment. Show the environment name but explain that a real safe `baseUrl` is not configured.
3. **Collections (2 min):** briefly show baseline requests and smoke/contract structure. Explain that generated checks derive from the contract; they are a starting point for service-owner review, not business correctness.
4. **Repo exports (1 min):** show the exported collection/environment files and commit `aa3a1db`.
5. **Results/limits (1 min):** show the test-results artifact or summarize the invalid `http:///...` URLs. Say no request reached an API host. Do not present monitors or mocks as created/verified; the Mocks panel had no items and these resources still need inspection.

If the app is slow, use the pre-opened workspace and run links; do not rerun the workflow live. A rerun is specifically something to validate for duplicates/idempotency before making a claim.

### 15:00–22:00 — Adapt to a second service and scale

Use the loan-origination spec as the second service. The reusable parts stay the same: ownership metadata, reviewed spec, workspace/catalog entry, generated collections, environment naming, exports, and a CI invocation. Inputs and coordination change: ECS/ALB routing and runner reachability, JWT plus mTLS, PII-safe seeded data, multipart document fixtures, and asynchronous underwriting behavior. The service team must validate those details; the platform team supplies approved runner/network and secret patterns.

Scale through waves, not 50 one-off builds:

- **Days 1–10:** inventory service owners/specs, classify infrastructure and CI, agree on runner/network/security decisions, and select a representative pilot cohort.
- **Days 11–20:** validate the payment reference path, close the endpoint/test-data gap, and turn the workflow into a maintained template.
- **Days 21–40:** onboard cohorts in parallel; service teams review generated contracts and supply environments/assertions.
- **Days 41–50:** address GitLab and no-spec/drift exceptions using the same collection conventions and customer-owned CI.
- **Days 51–60:** close ownership gaps, measure discovery/first-request time and adoption, document support, and present the 60-day view to the VP/CIO.

For GitLab, keep the Postman artifacts and test conventions; invoke them from the existing GitLab runner instead of asking that group to migrate. For APIs without specs, co-author and validate a contract with the service owner before automation.

### 22:00–27:00 — Handoff and ownership

Leave behind the workflow, reviewed spec, exported collections/environments, adaptation analysis, runbook, permission/network/secret requirements, and a failure/retry guide. The platform team owns the template, runner, permissions, secret rotation and lifecycle; service owners own spec accuracy, test data, business assertions, and safe handling of writes. CSE facilitates the first pattern and exceptions, then shifts to office hours and escalation.

Before Day 90, have platform engineers onboard a service themselves, rotate credentials, diagnose a failed run, update a spec, and review a generated contract change. That is the handoff test. Do not promise independent operation until they complete it.

### 27:00–30:00 — Close

Say: “The pilot demonstrated that we can automate the catalog-and-assets path. It also exposed what the spec cannot supply by itself: a reachable non-production endpoint, valid credentials, safe test records, and business assertions. My next step is a co-execution session with platform and payments owners to configure those inputs, validate safe checks, and measure time to first successful request. Once that path is proven, we templatize and scale by service cohort.”

## 15-minute discussion: answer framework and likely questions

Use **signal → containment → owner → next check**. First state what the evidence shows; contain unsafe effects; identify who must act; then name the next verification.

- **“Why did the smoke/contract checks fail?”** The generated environment had no `baseUrl`; logs showed malformed `http:///...` URLs. No request reached an API. I need the service owner to provide an approved non-production endpoint, credentials, and seeded data, then I’ll rerun and inspect actual responses.
- **“Why is the workflow green if tests failed?”** The action completed its onboarding/export path and treats generated execution failures as warnings. Green means the workflow completed, not that the service contract passed. I’d improve the pipeline/reporting so bootstrap success and test pass/fail are explicit separate gates.
- **“Why didn’t you generate CI?”** GitHub rejected the default `GITHUB_TOKEN` when it tried to create a workflow file. I disabled that optional write to preserve asset export. I’d either obtain an approved token with workflow permission or have the platform team add the CI file through its normal review process.
- **“How do you know reruns won’t duplicate things?”** I don’t yet. The action uses repository state, but idempotency is unverified here. I would rerun in the isolated workspace, compare workspace/spec/collection/environment IDs and repo diffs, and record the result before production use.
- **“Where are monitors and mocks?”** They were not verified; the workspace Mocks panel showed no items. I would inspect the run output and Postman resources with the account owner, then decide whether a monitor is appropriate only after a safe reachable endpoint and schedule are agreed.
- **“How will you prove value?”** Baseline and compare median time from service selection to first successful non-production request; also track owner/spec/environment completeness, collection reuse, onboarding lead time, and platform-team self-service. I have no measured savings from this dry run.
- **“How do you handle a stale or missing spec?”** Treat drift as a finding, not an automatic rewrite. Identify owner/source of truth, compare contract to observed non-production behavior, agree the correction with the service team, then regenerate. For no spec, co-author and validate one before onboarding.
- **“What if a refund test mutates data?”** Keep writes in sandbox only, use seeded transactions and explicit idempotency/cleanup, and gate them behind owner approval. Begin with safe read-only checks until the write path is understood.
- **“Why not move the GitLab team to GitHub Actions?”** Their platform choice is a constraint. Reuse the same reviewed collections and tests from their existing GitLab runner; validate its network, secret injection, reporting, and ownership model.
- **“What did AI do?”** AI assisted with workflow/documentation drafting and analysis. I reviewed the spec/action inputs, observed authentication and permission failures, corrected the workflow, and verified the successful run and exported artifacts. The live backend test remains unverified, and I say so.

## Demo-day checklist

- Confirm the Enterprise trial is still active and the Postman workspace opens under the expected team.
- Open run #5, the Postman workspace, repository commit `aa3a1db`, and the result artifact before the meeting.
- Keep the Postman key out of slides, screenshots, terminals, and browser sharing.
- Use the action-created `payment-refund-api` workspace, not the separate manual importer workspace.
- Do not rerun live unless you have already checked rerun behavior and are prepared for duplicate resources.
- Do not say “API tests passed,” “monitor created,” “mock created,” or “reruns are idempotent.”
- State the limitation, the specific dependency needed from the service/platform team, and the next validation step.
