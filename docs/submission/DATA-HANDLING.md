# Data handling: AutomaQA 0.1.5

This note matches the disclosure in `README.md`. If the two ever differ, fix both.

## What data it reads
| Data | Why | Owner |
|---|---|---|
| Test-case files (Excel, CSV, JSON, Markdown, Gherkin, YAML, XML, text) | Turned into `spec.md` files | The user's team |
| Pages and forms of the app under test (web or mobile) | Scanning, language check, running tests, screenshots | Owner of the app under test |
| Postman collections and environment files | API tests | The user's team |
| Tokens, auth headers and credentials the user supplies | Logging in to the app or API under test | The user |
| Run history (`.automaqa/history.json`) | Flake detection | The user's project |

## Where it goes
- **To the app or API the user names.** Tests, scans and API calls go only to that app. API tokens are sent only to hosts the user confirmed (base URL given outside the collection, or `--confirm-host`). Other hosts are skipped.
- **To Claude, as part of the conversation.** Anything the user asks Claude to read or run (test-case files, page text, command output, screenshots it opens) is seen by the AI service the user's Claude Code uses. Check that this is allowed for your data before use.
- **Nowhere else.** No Trackmind server, no telemetry, no external grammar or spelling service. Setup downloads packages and Chromium and checks `http://localhost:9222` locally.

## What is stored, and for how long
Everything is stored in the user's own project. The plugin sets no expiry and deletes nothing by itself. The user deletes the files when no longer needed.
- `specs/` (specs, reports, `_scan/`, `_language/`), `tests/e2e/`, `maestro/flows/`.
- `.automaqa/history.json` (flake history, capped in size).
- `.automaqa/api/` (plan, results, reports, and `inputs.json`).
- `.automaqa/scan-tmp/` (scratch files for a scan).
- `.automaqa/chrome-debug-profile` (local Chrome profile, only if the user scans with a signed-in browser).

**Tokens.** `scripts/api/store-secret.js` saves an access token **in plain text** in `.automaqa/api/inputs.json`. Setup adds `.automaqa/` to the project `.gitignore`. Check with `git check-ignore .automaqa/api/inputs.json`. Tokens are masked in reports and `results.json`. Use short-lived test tokens and delete the file after use.

## Personal and regulated data
- The plugin is designed for synthetic or approved test data. **No personal or patient data unless approved.**
- It does not look for or remove personal data. Screenshots, reports and scan output show whatever the app shows. A test account can hold personal data. Review before sharing.
- Excel workbooks often hold real data, so `*.xlsx` is git-ignored in the source repository. Your own project needs the same rule.
- The examples in this package are synthetic. The card number 4242 4242 4242 4242 is a public test number.

## AI-service question
Can the data go through an AI service? Only if the data owner agrees that the user's Claude Code account may see it. For regulated data (patient, customer, financial), do not use this plugin until that is approved.

## Not done yet
Legal and data-owner confirmation is still open.
