# User Manual

Use this guide to run the implemented automation agent. Project setup and developer commands are documented in [`agent/planner.md`](./agent/planner.md).

## Before you start

- The agent implementation and its dependencies must already be installed.
- The target application must be one you are authorized to test.
- Any required login credentials or OTP provider must be configured securely; do not paste secrets into chat or put them in test source.

## Branch and merge request workflow

Before starting a test case or ticket:

1. Create a new branch from the latest `main` branch using the test case or ticket number, for example `TEST-01`.
2. Keep each task in its own branch.
3. Complete automation for all 15 functionalities assigned to that branch.
4. Commit all changes to the current branch.
5. Fetch the latest remote changes and update `main`.
6. Merge the latest `main` changes into the working branch.
7. Resolve merge conflicts if possible. If a conflict occurs that requires manual judgment, stop and wait for the user to resolve it.
8. Push the updated branch to the remote repository.
9. Raise the merge request from the current branch to `main`.

Do not raise a merge request until all 15 functionalities are complete and the latest `main` changes have been merged.

If `npm start` or the generated-test command is unavailable, setup is not complete. Follow the setup guide in [`agent/planner.md`](./agent/planner.md).

## Run the agent

Open PowerShell in the project root and start the agent:

```powershell
npm start
```

When prompted, enter the authorized application URL. The URL is the only required initial input. Do not select or write test cases; the agent discovers supported scenarios from the live application.

Alternatively, pass the URL directly:

```powershell
npm start -- --url "https://qa.example.com/dashboard"
```

Or set it in the current PowerShell session:

```powershell
$env:APPLICATION_URL="https://qa.example.com/dashboard"
npm start
```

## What the agent does

1. Opens the authorized URL and inspects the live UI.
2. Detects whether login or OTP is required from the page itself.
3. Discovers safe scenarios and writes up to 15 manual test cases.
4. Uses Planner to create a test plan for each case.
5. Uses Generator to create matching Playwright TypeScript automation.
6. Runs the generated suite once in headless Chromium with Playwright retries disabled.
7. If execution finds a locator failure, uses Healer to validate a safe replacement, retry the failed action once, and verify the expected result.
8. Reports the actual results and writes the HTML report.

If fewer than 15 safe, distinct scenarios are available, the agent reports the supported count instead of inventing tests. Healer does not handle assertion, application, authentication, or test-data failures; if it cannot safely repair a locator, that step is reported as failed.

### Auto-healing requirements

- Execute the generated test cases in Chromium headless mode.
- For locator-related failures, inspect the current DOM and select a stable alternative locator.
- Update the affected locator and rerun only the failed test case.
- Use a healed locator only if it is reliable, semantically valid, unique, visible, and enabled.
- Do not change the test for functional, application, assertion, authentication, or test-data failures.
- If auto-healing fails, keep the test failed and report the failure details in the Playwright report.
- Log the failed locator, replacement locator, evidence inspected, retry result, and whether the healed retry passed or failed.

## View outputs

- Manual test cases: `artifacts/generated-test-cases/<run-id>/`
- Playwright report: `artifacts/playwright-report/`
- Locator memory: `artifacts/storage/`
- Generated specs and Page Objects: the target project's existing test and source directories

To open the HTML report after a run:

```powershell
npx playwright show-report artifacts/playwright-report
```

## Run generated tests again

Set the authorized application URL and run the project's generated-test script:

```powershell
$env:APPLICATION_URL="https://qa.example.com/dashboard"
npm run test:generated
```
