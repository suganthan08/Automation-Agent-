# AI Web Automation Agent - Complete Design and Requirements

## 1. Purpose

This project defines a general-purpose AI web automation agent that uses Playwright MCP to execute natural-language test cases against authorized web applications.

This document defines the intended behavior; it is not itself a runnable implementation. Automatic locator healing requires runtime code that follows the Healer guide.

The agent must:

- accept a runtime HTTP or HTTPS URL as the only required initial input;
- inspect the application using Playwright MCP;
- discover functional coverage and write 15 distinct manual test cases from the live UI;
- save those manual cases and generate matching Playwright TypeScript tests;
- detect authentication and OTP requirements;
- execute the business test described in Markdown;
- self-heal broken or changed locators;
- validate the result;
- generate maintainable Playwright TypeScript automation after success;
- report a clear PASS or FAIL result.

The agent is a reusable automation engine. It must not contain application-specific URLs, login fields, button names, dashboard selectors, or test steps.

## 1.1 Automation Testing Challenge Rules

The implementation is subject to the following live challenge requirements:

- Build and run the agent directly inside VS Code. GitHub Copilot, Claude Code, and other AI coding assistants are permitted.
- The underlying LLM may be shared, but the agent logic, prompts, planning behavior, and implementation must be unique.
- The agent must dynamically prompt for the login URL when execution starts; do not hardcode a URL or require it to be selected only in `.env`.
- Auto-launch Chromium, inspect the live application, write 15 manual test cases, and automate those same cases as maintainable functional tests.
- Generate organized Playwright Page Object Model files and test specs. Keep OTP and non-OTP flows separate.
- Produce a clear Playwright execution report after the live run.
- During the 10-15 minute live evaluation window, run URL-injection and self-healing demonstrations.
- After the initial test run, self-heal when UI changes are injected and run the changed application again.
- Zero manual code edits are allowed during live execution.
- Judging will consider execution speed, test coverage, code structure, and self-healing reliability.

The live agent may use AI assistance for planning, interpretation, locator discovery, and healing, but browser lifecycle, URL validation, credentials, OTP retrieval, retries, uniqueness checks, redaction, evidence storage, and report generation must remain deterministic.

### Branch and merge request workflow

Before starting a test case or ticket, create a dedicated feature branch from the latest `main` branch. Name the branch with the test case or ticket number, for example `TEST-01`. Handle each task in its own branch.

Complete the automation for all 15 functionalities assigned to the branch before preparing it for review.

When all 15 functionalities are complete:

1. Commit all changes to the current branch.
2. Fetch the latest remote changes and update `main`.
3. Merge the latest `main` changes into the current working branch.
4. Resolve merge conflicts locally when possible. If a conflict cannot be resolved safely, stop and wait for the user to resolve it manually.
5. Push the updated branch to the remote repository.
6. Raise a merge request from the current branch to `main`.

A merge request must be raised only after all 15 functionalities are complete and the latest `main` changes have been merged into the working branch. Do not create or submit a merge request from an incomplete branch.

### Auto-healing on test failure

After generating the automation, execute each test case in Chromium headless mode. When a test fails, the Healer must first determine whether the failure is locator-related:

- For a missing, ambiguous, changed, disabled, or unusable locator, inspect the current DOM and find a reliable semantic alternative.
- Prefer stable accessibility attributes and test IDs over positional, brittle, or generated selectors.
- Update only the affected locator and rerun the failed test case once.
- Keep the healed locator only when it is unique, visible, enabled, stable in the fresh DOM evidence, and successfully completes the expected action.
- Do not modify application behavior or automation for functional, assertion, application, authentication, or test-data failures.
- If healing cannot be completed safely, leave the test failed and include the failure details in the Playwright report.
- Log every healing action with the original locator, replacement locator, failure type, DOM evidence, retry result, and final outcome.

### Component guides

The `agent/` folder contains only the three role guides:

```text
agent/
├── planner.md
├── generator.md
└── healer.md
```

The Planner, Generator, and Healer guides contain the full offline and live requirements. They define responsibilities and handoffs; neither the guides nor this README replace a runnable implementation or provide browser access by themselves.

## 2. Framework Model and Project Structure

The user supplies an authorized application URL. The agent uses Playwright MCP to explore the live UI, records up to 15 evidence-based scenarios in `src/ManualFlow.md`, and uses those scenarios as the basis for matching Playwright tests. The user does not need to prepare or select test cases. The `agent/` folder contains role guidance only; `src/` contains only Playwright automation and its scenario source.

```text
project/
├── agent/                     # Planner, Generator, and Healer guidance only
├── .github/
├── node_modules/
├── playwright-report/
├── screenshots/
├── setup/
│   └── auth/
├── src/
│   ├── ManualFlow.md          # MCP-observed scenarios used to generate tests
│   ├── fixtures/
│   ├── helpers/               # Automation helpers and test data helpers
│   ├── hooks/
│   ├── pages/
│   ├── testdata/
│   ├── tests/
│   └── utils/
└── test-results/
```

The separation is:

```text
agent/                 = agent role guidance; not automation source
src/ManualFlow.md      = WHAT the agent discovers and tests
src/{pages,fixtures,helpers,hooks,testdata,tests,utils} = HOW tests are automated
playwright-report/     = HTML test report
test-results/          = Playwright run output and failure evidence
```  

The test-case-to-automation flow is:

```text
User supplies authorized URL
      ▼
Inspect live application with Playwright MCP
      ▼
src/ManualFlow.md
      │ Planner records up to 15 supported manual scenarios
      ▼
src/
├── Page Object classes: locators and reusable UI actions
├── fixtures and testdata: shared setup and data
└── tests: business steps and assertions
      │
      ▼
Generated suite runs once in headless Chromium (up to 15 supported cases, retries disabled)
      │
      ▼
playwright-report/ (HTML report)
```

Keep all automation code and `ManualFlow.md` within the listed `src/` automation directories. Do not put Planner, Generator, Healer, or other agent implementation files under `src/`. Store the generated HTML report in root `playwright-report/` and Playwright run output in root `test-results/`.

The framework must route generated tests to the correct flow after inspecting the runtime page:

- the relevant `src/pages/`, `src/fixtures/`, and `src/tests/` files for public, already-authenticated, or non-OTP flows;
- OTP-specific automation in the same listed directories, keeping its implementation separate from non-OTP flows.

Do not choose the OTP flow from URL patterns alone. Detect OTP from the live UI. Keep OTP and non-OTP implementations logically separate without adding directories outside the specified structure.

### Page Object Model and fixtures

- Follow the target project's existing Page Object Model structure. Keep locators and reusable UI actions in Page Object classes; keep generated tests focused on business steps and assertions.
- Match the demonstrated class-based pattern: Page Object classes initialize their locators from the Playwright `Page` and expose reusable async methods; specs create/use those objects to perform the scenario in business order.
- Keep locators out of specs and avoid embedding test data there. Use existing fixtures, configuration, or test-data modules, and keep scenario assertions in the spec according to project conventions.
- Reuse existing test data, fixtures, and configuration instead of hardcoding selectors or test values in specs.
- Never create framework, Page Object, or test source under `agent/`. Keep Playwright automation files within the listed `src/` directories.
- Use typed Playwright fixtures to create and provide the page objects to tests.
- Keep OTP and non-OTP Page Objects, fixtures, and tests logically separate within the listed `src/pages/`, `src/fixtures/`, and `src/tests/` directories; do not add directories outside the specified structure.
- Share genuinely common pages and fixture setup under the project's established shared directories; do not duplicate common behavior between flows.
- Do not add frame or iframe helpers unless inspection confirms the target application actually uses frames.

### Browser and execution standards

- Use Playwright with TypeScript.
- Run Chromium only, in headless mode.
- Generate up to 15 distinct manual cases from observed, accessible functionality, then generate one matching automated test per supported case.
- Run the generated suite for all supported scenarios in one headless Chromium invocation with retries disabled; do not make redundant suite-wide reruns.
- Do not fabricate coverage: if the site exposes fewer than 15 safe, distinct functional scenarios, generate and report only the supported cases and explain the limitation.
- Generate the Playwright HTML report automatically after that run. Configure Playwright's HTML reporter with `open: 'never'`, and save the report under root `playwright-report/`.
- Run all generated specs for the current URL and detected flow; do not require a pre-existing test-case repository or user-selected case.
- Use semantic, unique, visible, enabled locators. Prefer test IDs when present, then role/name, labels, placeholders, and stable attributes. Avoid positional selectors and XPath unless evidence shows no reliable alternative.

### Documented component architecture

The role guides in `agent/planner.md`, `agent/healer.md`, and `agent/generator.md` are the source of truth for those responsibilities. These components may be modules/classes behind one orchestrator; the files separate their instructions, not necessarily their runtime processes.

```text
User
 │
 └── provides runtime URL only
          │
          ▼
   Agent Orchestrator
          │
          ├── Playwright MCP ── inspect page / perform browser actions
          ├── Discovery ──────── map safe functional coverage from live UI
          ├── Case Author ────── write 15 manual Markdown cases from observations
          ├── Planner ────────── understand each case and create an ordered test plan
          ├── Auth ──────────── detect login; handle OTP only if shown
          ├── Generator ────── convert the plan into flow-specific Playwright tests
          └── Execution ────── run generated tests
                    └── locator failure → Healer updates active locator, validates, retries once
                                     │
                                     ▼
                           Chromium, headless, once
                                     │
                                     ▼
                          Test results and HTML report
```

Responsibilities:

- **Playwright MCP:** provides live page snapshots and browser interactions; runtime refs are temporary.
- **Discovery and Case Author:** inspect the live UI and produce 15 distinct, evidence-based manual Markdown cases before automation.
- **Planner:** understands each case and creates an ordered test plan; see [`planner.md`](./agent/planner.md).
- **Auth:** detects the actual login/OTP UI and selects the corresponding flow; it does not guess from URL paths.
- **Generator:** converts the Planner's test plan into a TypeScript Playwright spec using POMs and the fixture for the detected flow; see [`generator.md`](./agent/generator.md).
- **Execution:** runs generated tests and validates planned outcomes. It invokes Healer only for locator-related failures.
- **Healer:** uses fresh evidence to validate and repair a locator, then retries only the failed action once; see [`healer.md`](./agent/healer.md).
- **Report:** Playwright's HTML reporter records the one headless Chromium suite run.

Generated tests should be placed in `src/tests/` and use the appropriate existing flow fixtures and Page Objects:

```text
src/tests/generated-homepage-smoke.spec.ts
```

### Install and run

From PowerShell:

```powershell
cd C:\Users\HP\Desktop\AGENT
npm install
npx playwright install chromium
Copy-Item .env.example .env
npm start
```

At the prompt, enter the authorized URL. The URL must come from the user at runtime; it must not be a source-code constant or a required fixed `.env` value. No test case needs to be supplied: the agent inspects the authenticated UI with Playwright MCP, records up to 15 supported scenarios in `src/ManualFlow.md`, creates matching specs under `src/tests/`, runs the generated suite once in headless Chromium, and writes the HTML report automatically.

Open the report after execution:

```powershell
npx playwright show-report playwright-report
```

The sample homepage smoke test checks a public homepage's main heading, service section, service names, contact section, and address. The URL is provided at runtime and must not be embedded in agent source or generated tests.

To pass the URL without an interactive prompt, collect it at runtime:

```powershell
$applicationUrl = Read-Host "Enter the authorized application URL"
cd C:\Users\HP\Desktop\AGENT
npm start -- --url $applicationUrl
```

For AI-based planning, add an authorized OpenAI API key to the local `.env`:

```dotenv
OPENAI_API_KEY=your-key
```

Without a key, the agent uses its limited deterministic planner for numbered/quoted test steps. Do not commit `.env`.

Each generated spec must use fixtures and Page Objects rather than duplicating raw browser setup. The execution command must run the generated suite once; Playwright retries must be zero. Keep the report in `playwright-report/` and run output in `test-results/`.

## 3. Automatically Generated Manual Test Cases

The user supplies only the authorized application URL. The agent explores the reachable application and authors 15 manual test cases based on observed functionality; the user does not need to provide or select test cases.

Record the current run's supported manual scenarios in `src/ManualFlow.md`. Planner must use Playwright MCP to observe the application and ground every scenario in that evidence. Generator must use this file as the source for its automated tests:

```text
src/
├── ManualFlow.md
├── fixtures/
├── helpers/
├── hooks/
├── pages/
├── testdata/
├── tests/
└── utils/
```

`ManualFlow.md` must contain one section per supported functionality, with a unique title, preconditions, ordered business steps, expected results, and enough MCP-observed evidence to ground the scenario. It must not contain selectors, locator code, or invented behavior. Keep agent instructions and implementation outside `src/`; `src/` contains only the scenario source and Playwright automation code.

Fifteen is the target and required minimum when the application exposes at least 15 distinct, safe, testable scenarios. If the reachable site does not provide enough functionality, authentication, or safe test data, do not pad with duplicates or risky actions; report how many valid cases were produced and why the target could not be met.

## 4. Test-Case Format

Markdown is the preferred test-case format.

Example:

```markdown
# Create Customer

## Test Case

Create a new customer and verify that the success message is displayed.

## Steps

1. Open the customer page.
2. Click Add Customer.
3. Enter customer name as "John".
4. Select Active status.
5. Click Save.
6. Verify the success message.
```

Test cases should describe business intent in natural language.

Test cases must not require:

- XPath;
- CSS selectors;
- `data-testid`;
- Playwright locators;
- MCP runtime references;
- DOM structure;
- internal application selectors;
- HTML snippets.

The agent discovers elements by inspecting the application at runtime.

## 5. Runtime URL

The URL must never be hardcoded in the agent.

The user supplies the URL for every session.

Examples:

```text
User-supplied login URL
User-supplied dashboard URL
User-supplied deep link
User-supplied reports URL
User-supplied staging URL
```

The URL may refer to:

- a login page;
- an already authenticated dashboard;
- a public page;
- a deep link;
- an application page that redirects to login;
- an application page that redirects to OTP;
- an arbitrary authorized test environment.

The agent must inspect the actual resulting page. It must not infer authentication solely from URL paths.

## 6. Agent Responsibilities

The agent should perform this workflow:

```text
Receive runtime URL
        ↓
Open browser through Playwright MCP
        ↓
Inspect application
        ↓
Detect authentication and handle login/OTP if required
        ↓
Discover functional areas
        ↓
Write 15 manual Markdown test cases
        ↓
Generate 15 matching Playwright specs and Page Objects
        ↓
Run generated functional suite once
        ↓
Self-heal failed locators
        ↓
Validate results
Return PASS or FAIL
```

## 7. Playwright MCP

Playwright MCP is the primary mechanism for:

- browser navigation;
- page inspection;
- accessibility snapshots;
- page snapshots;
- element discovery;
- clicking;
- filling;
- selecting;
- reading visible page information;
- validating page state;
- waiting for page changes;
- refreshing the page during self-healing.

The agent must inspect the current page before deciding what to interact with.

MCP runtime references, for example `e12`, `e15`, or `e21`, are temporary browser-session references.

Runtime MCP references must not be stored as permanent locators in generated Playwright tests or locator memory.

## 8. Authentication Detection

The agent must determine authentication by inspecting the current UI and resulting page state.

Possible states are:

- no authentication required;
- already authenticated;
- login required;
- redirected to login;
- OTP required;
- unknown state.

Do not determine authentication only from URL names.

For example:

- `/login` does not always mean login is required;
- `/dashboard` does not always mean the session is authenticated;
- a protected deep link may redirect to login;
- an expired session may redirect to authentication;
- a public application page may contain login-like links but not require login.

Useful UI evidence includes:

- username or email textbox;
- password textbox;
- sign-in or login button;
- authentication heading;
- authentication form;
- logout or sign-out action;
- dashboard navigation;
- account or profile controls;
- visible application data.

## 9. Login Handling

If login is required:

```text
Detect username or email field
        ↓
Detect password field
        ↓
Retrieve credentials securely
        ↓
Enter credentials
        ↓
Find login or sign-in action
        ↓
Submit login
        ↓
Wait for the next application state
        ↓
Check for OTP
        ↓
Continue test or stop safely
```

Credentials must:

- never be hardcoded;
- come from `AGENT_USERNAME` / `AGENT_PASSWORD` environment variables or a secret provider;
- never be printed in CLI output;
- never appear in execution reports;
- never appear in generated Playwright tests;
- never be sent to an LLM unnecessarily.

## 10. Already Authenticated Handling

If the application is already authenticated:

- skip login;
- skip OTP if no OTP page or OTP field is present;
- inspect the supplied page;
- discover functional coverage and author the manual cases;
- execute the test from the current application state.

The agent must not force login when authentication evidence is already present.

## 11. Redirect-to-Login Handling

If a supplied URL redirects to login:

```text
Open supplied URL
        ↓
Browser follows redirect
        ↓
Detect login page
        ↓
Authenticate
        ↓
Handle OTP if required
        ↓
Return to or reach the requested application page
        ↓
Execute test case
```

The agent must dynamically inspect the post-login state instead of assuming the original URL was not visited.

## 12. OTP Handling

OTP is optional.

The agent must first confirm that OTP is actually required.

If no OTP page or OTP field is present:

```text
Skip OTP
Continue test
```

If OTP is present:

```text
Detect OTP field or OTP state
        ↓
Select OTP provider
        ↓
Retrieve OTP securely
        ↓
Enter OTP
        ↓
Submit OTP
        ↓
Inspect next page state
        ↓
Continue test
```

OTP must not be retrieved or requested when the application does not require it.

## 13. OTPProvider Architecture

All OTP mechanisms must use a common conceptual provider interface:

```typescript
interface OTPProvider {
  readonly name: string;
  getOTP(context: OTPContext): Promise<string>;
}
```

The provider interface keeps retrieval separate from browser interaction.

Supported provider types:

- API OTP;
- TOTP;
- Email OTP;
- SMS OTP;
- Secret or static OTP;
- Auto OTP.

## 14. API OTP Provider

The API OTP provider should support a QA/test endpoint conceptually such as:

```text
GET <OTP_API_URL>
Authorization: Bearer <TOKEN>
```

Example response:

```json
{
  "otp": "123456"
}
```

Flow:

```text
OTP detected
        ↓
API OTP provider selected
        ↓
Call configured API
        ↓
Authenticate securely
        ↓
Extract configured response field
        ↓
Validate OTP format
        ↓
Enter OTP
        ↓
Continue
```

Bearer tokens must be external configuration and must never be:

- hardcoded;
- printed;
- included in reports;
- included in generated tests;
- sent to the LLM unnecessarily.

## 15. TOTP Provider

The TOTP provider should:

1. read a secure TOTP secret;
2. read the configured digit count and period;
3. generate the current OTP;
4. validate the generated value;
5. return it through the OTP provider interface.

Flow:

```text
OTP detected
        ↓
TOTP provider selected
        ↓
Read secure TOTP secret
        ↓
Generate current OTP
        ↓
Enter OTP
        ↓
Continue
```

TOTP secrets must never be hardcoded or written to generated test files.

## 16. Email OTP Provider

The Email OTP provider should:

- retrieve the latest relevant test email;
- filter for expected sender, subject, recipient, or application account;
- extract the OTP;
- validate the OTP format;
- return it without exposing credentials or the OTP value.

The implementation must be replaceable and must not require one email vendor.

## 17. SMS OTP Provider

The SMS OTP provider should:

- retrieve the latest relevant test SMS;
- filter for an expected sender or test account;
- extract the OTP;
- validate the OTP format;
- return it through the provider interface.

The implementation must not assume a specific vendor.

## 18. Secret or Static OTP Provider

The static OTP provider should read a configured OTP from an environment variable or secure secret provider.

It must be restricted to controlled test environments and must never hardcode a static OTP in source code or test files.

## 19. Auto OTP Mode

Auto mode should support a configurable provider priority.

Example:

```text
API
  ↓
TOTP
  ↓
Email
  ↓
SMS
  ↓
Secret
```

The provider manager must:

- try providers in configured order;
- stop if a valid OTP is retrieved;
- report provider attempts without values or secrets;
- stop safely if no provider succeeds;
- never silently continue without required OTP.

## 20. URL-Only Discovery and Case Generation

At `/start`, ask for the authorized application URL. After receiving it, the agent should:

- launch Chromium and inspect the live application;
- discover functional areas and safe user workflows;
- write 15 distinct manual Markdown cases grounded in observed behavior;
- use Playwright MCP evidence to save supported scenarios to `src/ManualFlow.md`;
- generate one corresponding Playwright spec for every written case;
- run the generated suite once and produce an HTML report.

Do not ask the user to select or write test cases in this workflow. If fewer than 15 safe, distinct scenarios can be established from the reachable UI, generate only the supported cases and explain the limitation without fabricating coverage.

## 21. User Workflow

The primary experience should use `/start` or an equivalent command.

Example:

```text
/start
```

Agent:

```text
🤖 AI Web Automation Agent

Enter URL:
>
```

User:

```text
<the authorized URL entered for this run>
```

Agent:

```text
✓ URL received
🔍 Inspecting application and discovering functional areas...
📝 Writing 15 manual test cases...
⚙ Generating and running matching Playwright tests...
```

The agent reports the case names, results, generated code locations, and HTML report path. Ask for credentials or approval only when needed; never ask the user to choose a test case.

## 22. Natural-Language Test Processing

For each agent-authored Markdown case, capture:

- title;
- business objective;
- ordered test steps;
- expected outcomes;
- optional test data;
- optional verification criteria.

Derive cases from live page evidence and avoid duplicate scenarios. For each written case, Planner creates the test plan; Generator converts that plan into automation without changing its intent.

The agent must not depend on application-specific selectors or hardcoded page structures.

Planner uses the case and available page evidence to create the plan described in [`planner.md`](./agent/planner.md). Refresh page evidence whenever the page changes, then pass the plan to Generator.

## 23. Locator Strategy

Generated Playwright automation should prefer:

1. `data-testid`;
2. role plus accessible name;
3. label;
4. placeholder;
5. stable attributes;
6. relative locator;
7. CSS;
8. XPath only when necessary.

Preferred examples:

```typescript
page.getByTestId('customer-status');
page.getByRole('button', { name: 'Save' });
page.getByLabel('Customer Name');
page.getByPlaceholder('Search customers');
page.locator('[name="status"]');
```

Avoid:

- absolute XPath;
- dynamic IDs;
- full DOM paths;
- unstable generated CSS;
- text-only selectors when a semantic locator exists;
- MCP runtime IDs.

## 24. Action Execution

Every test step may require one or more browser actions:

- navigate;
- snapshot;
- wait;
- fill;
- select;
- click;
- verify text;
- verify element state;
- verify navigation;
- verify count or value.

The executor should:

- use MCP for browser interaction;
- execute one planned action at a time;
- capture evidence;
- refresh the page after action completion;
- validate the expected result;
- invoke Healer for locator-related failures and otherwise stop safely on failure.

## 25. Self-Healing

Execution invokes [`healer.md`](./agent/healer.md) only for locator-related failures. Healer must use fresh evidence, validate a unique semantic candidate, retry only the failed action once, and confirm the planned result. If safe healing is not possible, report the failure without rerunning the full suite.

## 26. Self-Healing Example

The automatic recovery flow and reporting rules are maintained in [`healer.md`](./agent/healer.md).

## 27. Locator Memory

Persist a locator only after successful healing, and validate it against fresh page evidence before reuse. See [`healer.md`](./agent/healer.md).

## 28. AI and Deterministic Responsibilities

AI should handle:

- test-case meaning;
- page meaning;
- action intent;
- element selection;
- test planning;
- candidate locator decisions;
- healing decisions;
- expected result interpretation;
- generated test structure.

Deterministic code should handle:

- browser and MCP lifecycle;
- URL validation;
- credential retrieval;
- OTP provider communication;
- action retries;
- candidate uniqueness;
- visibility and enabled-state validation;
- locator memory;
- JSON storage;
- logging;
- redaction;
- report generation;
- generated test file creation.

Credentials and OTP values must not be unnecessary LLM prompt input.

## 29. Execution Evidence

The implementation should retain enough evidence to explain every run.

For each step, record:

- page or test state inspected;
- test-case step;
- planned action;
- action executed;
- original locator;
- healed locator;
- whether healing occurred;
- validation result;
- final outcome;
- timestamp.

Do not store secrets or OTP values in evidence.

## 30. Reports and Output

After every run, the user should receive a clear summary.

Example PASS:

```text
╔════════════════════════════════════╗
║         AUTOMATION RESULT          ║
╚════════════════════════════════════╝

URL:
<the authorized URL entered for this run>

Test Case:
customer/create-customer

Authentication:
Required

OTP:
Required

OTP Provider:
API

Steps:
6 / 6 passed

Self-Healing:
1 locator repaired

Result:
✓ PASS

Playwright Test:
✓ Generated
```

Example FAIL:

```text
╔════════════════════════════════════╗
║         AUTOMATION RESULT          ║
╚════════════════════════════════════╝

Test Case:
customer/create-customer

Result:
✗ FAILED

Failed Step:
Click Save

Reason:
Expected element could not be identified.

Self-Healing:
Attempted

Healing:
Failed

Execution:
Stopped safely
```

Sensitive values must never appear in CLI output or reports.

## 31. Already-Authenticated Example

```text
/start
```

Enter:

```text
URL:
<the authorized URL entered for this run>

Test Case:
reports/verify-report-count
```

Expected output:

```text
🔍 Opening application...

✓ Application loaded

🔐 Authentication:
Already authenticated

⏭ Login skipped

📄 Test Case:
reports/verify-report-count

🧠 Reading test case...

🔍 Inspecting application using Playwright MCP...

▶ Step 1
✓ PASS

▶ Step 2
✓ PASS

▶ Step 3
✓ PASS
```

Final result:

```text
Result:
✓ PASS

Self-Healing:
0 locators repaired

Playwright Test:
✓ Generated
```

## 32. Login and OTP Example

```text
/start

URL:
<the authorized login URL entered for this run>

Test Case:
login/valid-login
```

Expected flow:

```text
🔍 Opening application...

🔐 Login detected

✓ Credentials loaded securely

🔐 Logging in...

✓ Login successful

🔑 OTP detected

OTP Provider:
API

🔄 Retrieving OTP...

✓ OTP retrieved

🔑 Submitting OTP...

✓ OTP verified

✓ Authentication successful

🧠 Loading test case...

▶ Executing test...

✓ PASS
```

The actual OTP must never be displayed.

## 33. Generated Automation

After successful execution, generate a maintainable Playwright TypeScript test based on successful actions and validations.

Generated automation should include:

- test title;
- runtime URL reference through environment or test configuration;
- stable locators;
- browser actions;
- assertions;
- required test data references.

Generated automation must not contain:

- passwords;
- OTP values;
- bearer tokens;
- TOTP secrets;
- API keys;
- email credentials;
- SMS credentials;
- MCP runtime references.

Example structure:

```typescript
import { test, expect } from '@playwright/test';

test('create customer and verify success message', async ({ page }) => {
  await page.goto(process.env.APPLICATION_URL || '');
  await page.getByRole('button', { name: 'Add Customer' }).click();
  await page.getByLabel('Customer Name').fill('John');
  await page.getByRole('combobox', { name: 'Status' }).selectOption('Active');
  await page.getByRole('button', { name: 'Save' }).click();
  await expect(page.getByText('Customer created successfully')).toBeVisible();
});
```

## 34. Security

The future implementation must protect:

- passwords;
- OTP values;
- bearer tokens;
- API tokens;
- TOTP secrets;
- email credentials;
- SMS credentials;
- API keys;
- session data.

Sensitive values must never appear in:

- source code;
- `.env` committed to source control;
- generated tests;
- logs;
- CLI output;
- reports;
- execution history;
- unnecessary AI prompts;
- screenshots when avoidable.

The implementation should use environment variables or a secret provider and apply a reusable redaction utility at all output boundaries.

## 35. Complete Concept

```text
                 USER
                   │
                   ▼
                /start
                   │
                   ▼
              Enter URL
                   │
                   ▼
       Inspect live application
                   │
                   ▼
       Write 15 manual cases
                   │
                   ▼
             AI AGENT
                   │
          ┌────────┴────────┐
          ▼                 ▼
   Playwright MCP     Authentication
                            │
                         OTP if needed
                            │
          └────────┬────────┘
                   ▼
       Generate matching specs
                   │
                   ▼
             Run 15 tests
                   │
                   ▼
             Self-Healing
                   │
                   ▼
              Validation
                   │
          ┌────────┴────────┐
          ▼                 ▼
        PASS              FAIL
          │
          ▼
   Playwright Test
   Generation
```

## 36. Separation of Responsibilities

### Test Case

The test case defines:

```text
WHAT should be tested?
```

Examples:

- create a customer;
- enter customer details;
- save the customer;
- verify the success message;
- open reports;
- verify the report count.

### Agent

The agent defines:

```text
HOW should the test be automated?
```

The components work together as follows:

- **Planner** understands the user's test case and produces the ordered test plan.
- **Generator** turns that plan into Playwright TypeScript using the target project's existing structure.
- **Execution** runs the generated automation and validates the planned outcomes.
- **Healer** is invoked by Execution only for locator failures; it validates and repairs a candidate, retries the failed action once, and verifies the expected result.

## 37. Implementation Acceptance Criteria

The documentation is complete and future implementation is ready when the agent can:

- author and save manual Markdown cases automatically from live UI evidence;
- use the runtime URL as the only required initial input;
- generate matching automated tests for the authored manual cases;
- accept runtime URLs;
- use Playwright MCP as the primary browser mechanism;
- detect authentication from live UI evidence;
- skip login for already authenticated or public pages;
- handle redirect-to-login flows;
- detect OTP before invoking an OTP provider;
- support API, TOTP, Email, SMS, and Secret OTP providers;
- support provider priority in Auto mode;
- protect credentials and OTP values;
- execute natural-language test steps;
- have Planner create a test plan from each case;
- have Generator convert each plan into Playwright TypeScript automation;
- invoke Healer automatically for locator failures during execution;
- refresh MCP snapshots after page changes;
- self-heal only through validated candidates;
- remember successfully healed locators;
- generate maintainable Playwright TypeScript tests;
- report PASS or FAIL clearly;
- stop safely on required OTP or healing failure.
- place all implementation code under `src/`;
- produce 15 distinct manual cases and matching functional tests when the application exposes sufficient safe coverage, otherwise report the verified count and limitation;
- demonstrate post-change self-healing without manual source edits during the live window;
- route OTP and non-OTP tests into separate flow directories based on live page evidence;
- apply the same POM and typed Playwright fixture patterns to both flows;
- use Chromium only and headless mode;
- run the generated suite once per URL, with Playwright retries disabled;
- generate the Playwright HTML report automatically after execution;
- avoid iframe support unless the selected application requires it.
- keep the HTML report in root `playwright-report/` and run output in root `test-results/`;
- keep `src/` limited to `ManualFlow.md` and the listed Playwright automation directories;
- keep Planner, Generator, Healer, and all other agent-related files outside `src/`.

## 38. Final Workflow

The agent follows this user flow:

```text
User starts /start
        ↓
Provides authorized URL (only required input)
        ↓
Agent inspects application
        ↓
Agent writes 15 manual Markdown cases
        ↓
Agent generates 15 matching Playwright tests
        ↓
Agent runs the generated suite once
        ↓
Self-healing handles UI changes
        ↓
PASS or FAIL
        ↓
Playwright automation generated
```
