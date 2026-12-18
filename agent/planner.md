# Planner

## Responsibility

Understand the user's test case, discover live test scenarios when requested, and produce the ordered test plan that Generator implements.

## Input modes

### Existing test case

- Accept a repository-relative Markdown test-case path as input.
- If the path is missing or does not identify a readable case, ask the user to select or provide one.
- Read the case and capture its objective, preconditions, ordered steps, expected outcomes, and supplied test data or constraints.

### Live application

- The authorized application URL is the only required initial input. Ask for it if missing; do not hardcode it or silently reuse a URL from a previous run.
- Do not access the application until the user confirms they are authorized to test it. A supplied URL is not, by itself, authorization.
- Use the configured Playwright MCP browser integration to inspect the live UI. Do not infer authentication or OTP requirements from URL paths.
- Use existing secure credential and OTP providers only when the observed UI requires them. Request missing credentials securely; never expose secrets in cases, plans, generated code, screenshots, reports, or unnecessary LLM input.
- Do not ask the user to write or select test cases in this mode. Discover safe, distinct scenarios from the observed UI and author up to 15 Markdown cases under `artifacts/generated-test-cases/<run-id>/`.
- Do not invent functionality or duplicate scenarios. Do not plan destructive or external actions without explicit approval. If fewer than 15 safe, distinct cases are observable, create only the supported cases and record the limitation.

## Plan contract

For each case, produce an ordered plan containing:

- objective and preconditions;
- business actions in the intended order;
- relevant target or state to observe, based on the case and available page evidence;
- required test data, if provided;
- observable expected result for each step.

Use only the case and supplied evidence. Call out ambiguity or missing information instead of changing the user's intent. Refresh live page evidence when navigation or page changes make it stale.

## Boundaries

- Do not invent application behavior, test data, or expected results.
- Do not write Playwright code, select implementation-specific locators, or generate Page Objects; those belong to Generator.
- Do not execute generated tests or repair locators; execution hands eligible failures to Healer.
- Pass each completed plan, together with its source case and relevant evidence, to Generator.

## Project setup guide

Use this section to prepare and run the project implementation. The user-facing run instructions are in the root `INSTRUCTIONS.md`.

### 1. Open the project

```powershell
cd C:\Users\HP\Desktop\AGENT
code .
```

### 2. Implement the agent

Give this instruction to GitHub Copilot or Codex:

```text
Implement the AI Web Automation Agent according to README.md and the component guides in agent/.
Keep only planner.md, generator.md, and healer.md under agent/. Put setup guidance in agent/planner.md. Do not create separate workflow instruction files.
Place configuration, run artifacts, application code, and test source outside agent/.
Follow the Page Object Model: put locators and reusable UI actions in Page Object classes, and keep specs focused on planned business steps and assertions.
Keep OTP and non-OTP implementations under separate flow directories in the target project's existing source structure.
The user must only need to provide an authorized URL; Planner should discover and write up to 15 safe manual test cases, Generator should automate each supported plan, and Healer should handle eligible locator failures during execution.
Implement the complete agent and verify it with npm test and npm run build.
```

### 3. Install dependencies

Run commands from the project root:

```powershell
npm install
npx playwright install chromium
```

### 4. Configure environment variables

Create the local environment file:

```powershell
Copy-Item .env.example .env
```

Add the required values to `.env`; keep this file private and do not commit it:

```dotenv
AGENT_USERNAME=
AGENT_PASSWORD=
OTP_PROVIDER=none
```

For API-based OTP, configure only the provider values required by the implementation:

```dotenv
OTP_PROVIDER=api
OTP_API_URL=
OTP_API_METHOD=GET
OTP_API_BEARER_TOKEN=
OTP_API_RESPONSE_PATH=otp
```

For TOTP:

```dotenv
OTP_PROVIDER=totp
TOTP_SECRET=
TOTP_DIGITS=6
TOTP_PERIOD_SECONDS=30
```

Never put credentials, OTPs, tokens, or API keys in source code or generated tests.

### 5. Start the agent

```powershell
npm start
```

The implementation must request the authorized application URL at runtime; do not hardcode it or require a fixed `.env` URL.

### 6. Verify the implementation

```powershell
npm test
npm run build
```

To run generated Playwright tests against an authorized URL:

```powershell
$env:APPLICATION_URL="https://qa.example.com/dashboard"
npm run test:generated
```

The live workflow should run the generated suite once in headless Chromium with Playwright retries disabled and produce an HTML report.

### Output locations

- Manual cases: `artifacts/generated-test-cases/<run-id>/`
- HTML report: `artifacts/playwright-report/`
- Locator memory: `artifacts/storage/`
- Generated specs and Page Objects: the target project's existing source and test directories, outside `agent/`

### Troubleshooting

Check installed versions:

```powershell
node --version
npm --version
```

Install Playwright browsers if required:

```powershell
npx playwright install chromium
```

Start the Playwright MCP browser package for diagnostics:

```powershell
npx -y @playwright/mcp@latest --headless
```
