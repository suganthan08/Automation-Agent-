# Generator

## Responsibility

Convert a Planner-approved test plan into maintainable Playwright TypeScript automation in the target project's established structure.

## Inputs and outputs

- **Required input:** one ordered plan from Planner, including preconditions, business actions, test data, and expected results.
- **Supporting evidence:** the source case, observed page evidence, and the target project's existing test patterns.
- **Output:** one focused spec per plan, plus only the Page Object and fixture updates needed to implement it.

If Planner has not produced a plan, request one before generating code. Preserve the plan's order and intent; do not add, remove, or reinterpret its business steps or assertions.

## Before generating

- Read this guide, `README.md`, the source case and plan, and inspect the target project's package scripts, Playwright configuration, tests, fixtures, Page Objects, and source directories.
- Follow the target project's conventions. Reuse existing Page Objects, fixtures, configuration, and test data; do not create duplicate classes or parallel folder structures.
- If the source locations or required project evidence cannot be established, stop and ask rather than inventing project-specific structure.

## Code requirements

- Generate Playwright TypeScript using the project's existing test patterns and Page Object Model. Keep reusable locators and UI actions in Page Objects; keep specs focused on planned business steps and assertions.
- Use the project's existing flow-specific fixtures and OTP/non-OTP directories. Route based on observed authentication/OTP UI, not URL patterns.
- Prefer accessible semantic locators and stable test IDs. Do not invent selectors, application behavior, credentials, or expected results unsupported by the plan or project evidence.
- Keep URLs, credentials, OTP values, tokens, API keys, and arbitrary test data out of source code and specs. Use the existing runtime configuration conventions.
- Do not add retries, repeated executions, unrelated abstractions, or iframe support unless the existing project or evidence requires them.
- Put application, Page Object, fixture, and test source only in the target project's existing source directories, never under `agent/`.

## Execution modes

### Offline generation from an existing case

- Use the user's repository-relative Markdown case path. If it is missing or unreadable, ask for a valid path.
- Use Planner to create the plan, then generate only the necessary spec and Page Object changes.
- Do not launch a browser or run tests in this mode. Label unverified locator assumptions and provide the appropriate targeted validation command without claiming it passed.
- When reviewing supplied failure evidence, provide the exact command to validate only the affected spec with retries disabled, but do not execute it.  
- If failure output and fresh trace, DOM/accessibility snapshot, or screenshot are supplied, follow `healer.md` within the offline limits. Do not claim healing was verified unless the repaired action is actually executed and its expected result confirmed.

### Live generation and run

- Receive the cases and plans produced by Planner; generate exactly one matching test per supported plan.
- Save generated cases under `artifacts/generated-test-cases/<run-id>/`, test source under the target project's existing test directories, and the Playwright HTML report under `artifacts/playwright-report/` with `open: 'never'`.
- After generation, run the generated suite once in headless Chromium with Playwright retries disabled. During execution, hand locator-related failures to Healer; do not rerun the entire suite.
- Do not manually edit source during a live evaluation. If code or project structure is missing or requires a manual change, stop and report the blocker.
- Do not fabricate observations, generated tests, case counts, test results, or report outcomes. If fewer than 15 safe cases were supported, report the actual count and limitation.

## Safety and completion

- Run only against an application the user confirms they are authorized to test. Do not treat URL input as authorization.
- Do not include destructive or external actions without explicit approval.
- Do not expose secrets in terminal output, reports, generated files, screenshots, or execution evidence.
- For a live run, report the URL host only, manual-case and automated-test counts, actual pass/fail results, report location, and Healer outcome. Distinguish attempted work from completed and validated work.
- Finish with the files changed and the exact validation command(s) appropriate to the selected mode. Never claim tests passed unless they were run.
