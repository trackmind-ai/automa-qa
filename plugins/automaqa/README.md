# AutomaQA — Playwright + Maestro E2E

AutomaQA is a Claude Code plugin (version 0.1.5) for QA engineers and developers. It turns test cases from Excel, CSV, JSON or Markdown files into reviewable specs, then writes, runs and reports end-to-end tests for web (Playwright) and mobile (Maestro).

Demo video: [AutomaQA: Turn Excel Test Cases Into Playwright Tests (about 8 minutes, YouTube)](https://youtu.be/S6P5KgN95RQ). A storyboard for a shorter cut is in [`DEMO-SCRIPT.md`](../../docs/submission/DEMO-SCRIPT.md).

## What it does

- Installs and verifies the toolchain (Playwright for web, Maestro for mobile). It installs only what is missing and ends with a status table.
- Reads test cases from Excel, CSV, JSON, Markdown, Gherkin, YAML, XML or plain text and writes `spec.md` files for your review. Automation never starts until you approve the specs.
- Writes and runs Playwright and Maestro tests, verifies them live against the real app, and builds a versioned HTML report with step-by-step screenshots.
- Scans a live web or mobile app (read-only) and runs Postman collections (read-only by default).
- Tracks flaky tests across runs and quarantines them instead of deleting them.

## Benefits

Figures come from [`POC.md`](../../docs/submission/POC.md). The measured ones are small, from synthetic files. They are not field results.

- **Cases are not lost or changed on intake.** Measured: 10 of 10 cases in 3 example files (CSV, Markdown, JSON) kept their ID, steps and expected result. 28 of 28 intake unit tests pass.
- **Bad input is refused, not guessed.** Measured: 2 of 2 bad files (empty file, text with no test cases) were refused with exit code 1.
- **API tests are safe by default.** Measured: in the example, 2 of 2 write calls (POST, DELETE) were blocked in read-only mode.
- **Time saved is not measured yet.** Estimated only. The pilot will time testers on the same 20 cases, by hand and with the plugin.

## Install

You need Claude Code and Node.js (tested with Node v24.14.0). Web scope needs only Node.js. Mobile scope also needs Java 17+ and the Maestro CLI.

```bash
/plugin marketplace add trackmind-ai/marketplace
/plugin install automaqa@trackmind
```

Check that `/plugin` lists `automaqa` at version 0.1.5. Then run `/automaqa:setup` (or `/automaqa:setup web`, `/automaqa:setup mobile`).

**Pinned tool versions.** The plugin was tested against these exact versions: `@playwright/test` 1.64.1, `typescript` 5.9.3, `ts-node` 10.9.2, `@types/node` 22.20.5, `xlsx` 0.18.5. The setup skill installs these packages without exact versions today. To pin them, run this in your project before `/automaqa:setup`:

```bash
npm init -y
npm install --save-dev --save-exact @playwright/test@1.64.1 typescript@5.9.3 ts-node@10.9.2 @types/node@22.20.5
npm install --save-exact xlsx@0.18.5
```

Maestro (Homebrew or scoop) and `exceljs` (used by `scan-to-cases`) are not pinned yet. See Limits.

## Use

Three things to try, with the exact words:

1. `/automaqa:setup web` — installs and checks Playwright and ends with a status table.
2. "Import the test cases from `login-cases.xlsx` into specs for my review." — reads the file and writes one `spec.md` per feature for you to approve. You can try it first with `examples/01-input.csv`.
3. "I approve the login spec. Write the Playwright tests, run them, and show me the report." — writes and runs the tests, then produces a versioned HTML report.

More prompts:

4. "Scan the web app at `http://localhost:3000` and write a reference document." Reads the app without changing anything and writes the PDF, Word and TOON files to `specs/_scan/`.
5. "Smoke-test the API in `orders.postman_collection.json`." Asks only for the inputs it is missing, runs read-only, and writes an HTML report to `.automaqa/api/reports/`.

Worked examples with real inputs and outputs are in [`examples/`](../../docs/submission/examples/).

## What you get

| Skill | What it does |
|---|---|
| `setup` | Detects your OS, installs only what is missing, ends with a status table |
| `import-cases` | Reads test cases from Excel, CSV, JSON, Markdown, Gherkin, YAML, XML or plain text into `spec.md` files for your review |
| `playwright-e2e`, `playwright-skill` | Writes and runs Playwright web tests |
| `maestro-e2e`, `maestro-skill` | Writes and runs Maestro mobile flows |
| `page-objects` | Keeps selectors in page objects, not in tests |
| `self-healing` | Falls back to alternative locators and reports every heal; refuses ambiguous matches |
| `flake-guard` | Classifies flaky tests from run history and quarantines them |
| `scan` | Reads a live web app or Android/iOS app, read-only, and writes a reference document (PDF, Word, TOON) that test cases can be written from |
| `scan-to-cases` | Turns a scan into test cases in an Excel review workbook, then hands the approved workbook to `import-cases` |
| `test-report` | Builds one self-contained HTML test report with step-by-step screenshots and the relevant elements highlighted |
| `language-check` | Reads the text of a live app, read-only, and reports spelling, grammar and wording problems with a highlighted screenshot for each |
| `api-collection-test` | Runs the requests in a Postman collection, checks status codes and response bodies, and writes a pass/fail HTML report |

An agent, `test-orchestrator`, coordinates the pipeline. Automation never starts until you
approve the generated specs.

## What this plugin runs, installs, sends and fetches

Nothing here is hidden. This is the complete list.

| What | Detail |
|---|---|
| Hooks | None. The plugin ships no hooks. |
| Commands run by `/automaqa:setup` | `npm install`, `npx playwright install chromium`, `claude mcp add --scope user maestro maestro mcp`, `claude plugin install chrome-devtools-mcp`, `brew install mobile-dev-inc/tap/maestro` (macOS/Linux) or `scoop install maestro` (Windows). Each goes through Claude's permission prompt. |
| Commands run by the plugin's scripts | `node scripts/pipeline/extract_cases.js`, `write_cases_xlsx.js`, `scripts/api/*.js`, `scripts/scan/*.js`, `scripts/report/*.js`, `scripts/language/*.js` (all local Node scripts). |
| Outside services called | Package registries and Chromium download (setup only). The app or API you name. `http://localhost:9222` (Chrome remote debugging check). No telemetry, no Trackmind service, no grammar or spelling service. |
| Settings changed | User-scope MCP registration for Maestro; Chrome DevTools MCP plugin; `.automaqa/` added to your project `.gitignore`. |
| Files written | In your project only; see "Files it writes" below. Never inside the plugin folder. |

The details follow.

**Hooks.** None. This plugin ships no hooks, so nothing runs automatically on your tool calls.

**What `/automaqa:setup` installs on your machine** (it asks Claude to run these commands,
which you approve through Claude's normal permission prompts):

- `npm install` of `@playwright/test`, `typescript`, `ts-node`, `@types/node` and `xlsx` in *your*
  project, and `npx playwright install chromium` (downloads a Chromium build).
- Web scope only needs Node.js. Mobile scope also needs Java 17+ and the Maestro CLI.
  On macOS and Linux it is installed with Homebrew (`brew install mobile-dev-inc/tap/maestro`);
  without Homebrew the setup skill asks you to follow Maestro's official install guide and
  tell it when you are done. On Windows it uses `scoop install maestro`. The plugin never
  downloads or runs an installer itself.
- Registers MCP servers with Claude Code: `claude mcp add --scope user maestro maestro mcp`
  (user scope, so it applies to all your projects), and installs the Chrome DevTools MCP
  plugin (`claude plugin install chrome-devtools-mcp`). Both load after you restart Claude Code. Skip mobile or web scope to skip the
  matching registration.
- Copies template files from this plugin into your project: `playwright.config.ts`,
  `tests/versioned-reporter.ts`, `pages/support/healing-locator.ts`,
  `tests/support/flake-store.ts` and `quarantine.ts`.
- `scan-to-cases` also needs the `exceljs` package to write its workbook. If it is missing, the
  skill runs `npm install exceljs` in your project.

**Scanning and language checks (`scan`, `language-check`).** These browse a live app you name,
using Playwright or, if you choose, your own already-signed-in browser through Chrome remote
debugging on `http://localhost:9222`. They are read-only: they open pages and forms and read
the text, and they refuse to submit, save, delete or send anything. Everything is written
locally: `scan` writes PDF, Word and TOON files to `specs/_scan/`, and `language-check` writes
its report and screenshots to `specs/_language/`. Screenshots can show whatever the app shows,
including personal data in a test account, so review them before sharing. Nothing is sent to an
external grammar or spelling service.

**API testing (`api-collection-test`).** This sends HTTP requests, including auth headers and
tokens, to the hosts named in the Postman collection you give it. Those requests are the only
network traffic it generates.

- It is read-only by default: only GET-style requests run. Create, update and delete calls are
  skipped.
- `--mode full` allows POST, PUT and PATCH requests. It also needs `--confirm-host <hostname>`
  for each host that will be written to, and it refuses hosts that look like production unless
  you add `--allow-production-writes`. DELETE calls also need `--allow-destructive`, and calls
  that look like they send e-mail, SMS or one-time codes need `--allow-sensitive`.
- Tokens and auth headers are only sent to hosts you confirmed: the host you supply as the base
  URL (in `inputs.json`, an environment file or an `AUTOMAQA_API_*` variable) or a
  `--confirm-host` value. A base URL that appears only inside the collection file is not trusted.
  A request to any other host is skipped with "would send credentials to <host>" and is not sent.
- `scripts/api/store-secret.js` saves an access token you captured from your signed-in browser
  into `.automaqa/api/inputs.json`, **in plain text**. That file is git-ignored in this
  repository, and `/automaqa:setup` adds `.automaqa/` to your project's `.gitignore`. Never
  commit it. Check with `git check-ignore .automaqa/api/inputs.json`. Tokens are masked in
  the report and in `results.json`.

Nothing is sent to Trackmind or to any telemetry service by any of these skills.

**Network access.** Setup downloads the packages and installers above. Setup also checks
`http://localhost:9222` to see whether Chrome remote debugging is enabled. During test runs
the only traffic is your own application under test. The plugin does not send telemetry,
and sends none of your files, test cases or results to any service.

**Files it writes.** In your project only: `specs/` (specs, reports, and `specs/_scan/` and
`specs/_language/` output), `tests/e2e/`, `maestro/flows/`, `.automaqa/history.json` (flake
history, capped in size), `.automaqa/api/` (API test plan, inputs including saved tokens,
results and reports), `.automaqa/scan-tmp/` (scratch files for a scan) and
`.automaqa/chrome-debug-profile` (a local Chrome profile, only if you choose to scan with your
signed-in browser; it can grow to tens of MB and holds browser state). It never
writes inside the plugin folder.

**Data.** Test cases you import are read locally and become Markdown specs on disk. They
are seen by Claude as part of your conversation, like any file you ask it to read.

## Data handling

- **What it touches:** your test-case files, the pages of the app you point it at, Postman collections, and any token you save for API tests.
- **Where it goes:** to the app or API you name, and to Claude as part of your conversation. Nothing goes to Trackmind or a telemetry service.
- **What is stored:** specs, tests, reports and screenshots in your project; tokens in plain text in the git-ignored `.automaqa/api/inputs.json`.
- **No personal or patient data unless approved.** Use synthetic or approved test data. Screenshots can show personal data from a test account, so review reports before sharing.

Full detail: [`DATA-HANDLING.md`](../../docs/submission/DATA-HANDLING.md).

## Limits

- Not tested yet against real teams' files. The checks so far use small synthetic files ([`POC.md`](../../docs/submission/POC.md), section G). No comparison with a person has been done.
- The `.xlsx` intake path and the model-written specs and tests are not covered by the examples here.
- `/automaqa:setup` installs packages without exact versions. Maestro, `exceljs` and the Chrome DevTools MCP plugin are not pinned.
- `scan-to-cases` needs `exceljs`, which setup does not install; the skill installs it when needed.
- Saved API tokens are stored in plain text. Use short-lived test tokens.
- Do not point it at a production system with real customer data. Do not use `--mode full` on a production host.
- It does not replace a tester's judgement about what to test. A person must approve the specs.

## Troubleshooting

- **Setup says a tool is missing that you know is installed.** It is not on `PATH` for the
  shell Claude Code started. Check `node -v` in a fresh terminal and restart Claude Code.
- **Maestro MCP is unavailable right after setup.** MCP servers load at startup, so restart
  Claude Code, then check `claude mcp list`.
- **No report after a run.** Check that `playwright.config.ts` lists
  `./tests/versioned-reporter.ts` as a reporter, or re-run `/automaqa:setup`.

More answers are in the full
[troubleshooting guide](https://github.com/trackmind-ai/automa-qa/blob/main/docs/troubleshooting.md).

## Requirements

Node.js LTS (the API test scripts use the built-in `fetch`, so use a current LTS). `scan`,
`language-check` and `test-report` use the Playwright and Chromium that `/automaqa:setup web`
installs; scanning your signed-in browser also needs Chrome started with remote debugging, which
setup prepares. `scan-to-cases` writes its Excel workbook with the `exceljs` package, which it installs on first use.
`api-collection-test` needs no extra packages. For mobile: Java 17+, Maestro, and a booted emulator, simulator or device.
Python is not required.

## Support and licence

- **Owner:** Trackmind (owner name to be filled in at review).
- **Report a problem:** <https://github.com/trackmind-ai/automa-qa/issues>. For security issues write to security@trackmind.com (see `SECURITY.md`). Other questions: oss@trackmind.com.
- **Licence:** MIT (see `LICENSE`). Legal has not yet confirmed this choice.
- Full guides (setup, workflow, authoring, intake, test health, troubleshooting) are in the
  [`docs/`](https://github.com/trackmind-ai/automa-qa/tree/main/docs) folder of the repository.
