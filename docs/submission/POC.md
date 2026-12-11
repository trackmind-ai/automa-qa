# AutomaQA: POC (plugin 0.1.5, MIT)

Figures are marked **measured** (run on 2026-12-11, Node v24.14.0, Windows 11) or **estimated** (with the way the pilot will measure it).

## A. Problem
- **Who:** QA engineers and testers who get test cases as Excel, CSV, JSON or Markdown files and must turn them into automated Playwright (web) or Maestro (mobile) tests.
- **What they do today:** they read each case and write specs and test code by hand, one tool at a time. Setting up the toolchain is also manual.
- **Evidence:** no field evidence yet. The repo holds no ticket, quote or timing from a real team. The only evidence is the design: the intake script accepts 8 input formats because testers hand over different formats (stated in `docs/intake.md`; not a measured need).

## B. Benefits
| Benefit | Before | After | Status | Who |
|---|---|---|---|---|
| Time to turn a test-case file into specs for review | Unknown. A person reads and retypes each case | Intake script took about 0.2 s in total for the 3 good example files | After: measured (script only; the model step that writes `spec.md` is not timed). Before: estimated; pilot measures minutes per 10 cases for 3 testers | QA engineer |
| Errors from retyping cases (lost steps, wrong IDs) | Unknown | 10 of 10 cases kept their ID, steps and expected result in the examples | After: measured on 3 small synthetic files. Before: estimated; pilot counts retyping mistakes in a person-made set | QA lead |
| Risk of unsafe API tests | Manual runs can send writes to the wrong host | Read-only by default; writes need `--mode full` and a confirmed host | Measured: 2 of 2 write calls blocked in the dry run; 41 template tests and the host-pinning test pass | API tester |

## C. Idea and scope
- **Type:** plugin (skills, one agent, helper scripts, templates).
- **Will do:** set up Playwright and Maestro; read test cases into `spec.md` files for human review; write and run tests after approval; scan a live app read-only; build an HTML report; run a Postman collection; track flaky tests.
- **Will not do:** start automation before a person approves the specs; change the app under test; send data to Trackmind; replace a tester's judgement on what to test.

## D. Success criteria (written for this POC; tested now)
1. The intake parser turns **10 of 10** cases in 3 known-good synthetic files (CSV, Markdown, JSON) into correct output, with 0 invented cases.
2. The intake parser refuses **2 of 2** bad files (empty file, text with no test cases) with exit code 1 and no output file.
3. API testing blocks **every** write call in default read-only mode (target: 2 of 2 in the example; 0 requests sent for blocked calls).

Not tested yet (needs a pilot): quality of specs written by the model, quality of generated tests, flake detection accuracy, scan accuracy.

## E. Data and access
- **Reads:** test-case files; pages of the app the user names; Postman collections; tokens the user stores in `.automaqa/api/inputs.json` (plain text, git-ignored).
- **Owner:** the user's own team. The app under test is whatever the user points it at.
- **AI service:** yes. Files and page text the user asks Claude to read are part of the conversation and go to Claude. Nothing goes to Trackmind or telemetry. See `DATA-HANDLING.md`.
- **Personal or regulated data:** none by design. Screenshots can show personal data from a test account. Use synthetic or approved test data only.

## F. Risks
1. **A test writes or deletes real data.** Handled: API tests are read-only by default; writes need a confirmed host; production-looking hosts and deletes need extra flags. Browser scans refuse to submit anything.
2. **Tokens or screenshots leak.** Tokens are stored in plain text in a git-ignored file (setup adds it to `.gitignore`); reports mask tokens. Residual risk: a user commits the file or shares screenshots. Review before sharing.
3. **Setup installs unpinned tools.** `/automaqa:setup` runs `npm install` without exact versions. Open gap.

## G. Results (run 2026-12-11 on the source repo, commit not changed by us)
| Check | Result | Status |
|---|---|---|
| `node tests/extract_cases.test.js` | 28 passed, 0 failed | measured |
| `node tests/api-host-pinning.test.js` | "all checks passed" (the script does not print a count) | measured |
| Template tests (`playwright test --config tests/playwright.config.ts`) | 41 passed | measured |
| `bash scripts/validate.sh` | 43 [OK] lines, 0 failures, "All checks passed" | measured |
| `claude plugin validate .` on this folder | passed, nothing to report | measured |
| Criterion 1: 3 good files | 10 of 10 cases correct (3 CSV, 4 Markdown in 2 features, 3 JSON in 2 features); 0 invented | measured (checked by eye against inputs) |
| Criterion 2: 2 bad files | 2 of 2 refused, exit 1, no file written | measured |
| Criterion 3: API dry run | 2 of 2 writes blocked, 1 GET marked "would send"; no network used | measured |

- **Misses:** none in these checks. The checks are small and synthetic, so they say little about real files. The CSV output file name field (`name`) is taken from the file name, not from a feature title.
- **False alarms:** none seen.
- **Not run:** the model-driven steps (writing specs and tests, live scans, Maestro on a device, a real API call), the `.xlsx` path, and install on a clean machine.
- **Comparison with a person:** not done yet. Pilot plan: 3 testers each convert the same 20 real, non-sensitive cases by hand, and again with the plugin. Record minutes, cases lost or changed, and reviewer corrections to the specs. The plugin passes if it is faster and a reviewer finds no more errors than in the hand-made set.

## H. Decision
Go / change / stop: to be decided at review.

Owner: ____________________  Date: ____________________  Next step: ____________________
