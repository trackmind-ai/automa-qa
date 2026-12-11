# Demo script: AutomaQA (target 2:45, MP4, 1080p)

The video has NOT been recorded. This is the storyboard only. Real task: turn `examples/01-input.csv` (3 synthetic login cases) into specs, with a bad file refused.

| Time | Show | Say or type |
|---|---|---|
| 0:00-0:20 | Slide or a tester's desktop with an Excel/CSV file open. | "Testers get test cases as spreadsheets and retype each one into specs and test code. It is slow and cases get lost. AutomaQA does the intake and writes the specs for review." (Do not quote a time-saved number; none is measured yet.) |
| 0:20-0:40 | One terminal screen in Claude Code. | Type `/plugin marketplace add trackmind-ai/marketplace`, then `/plugin install automaqa@trackmind`. Show `/plugin` listing automaqa 0.1.5. Then type `/automaqa:setup web` and show the status table. (Record the setup run beforehand if it is slow.) |
| 0:40-2:00 | Live task. Open `examples/01-input.csv` for 5 seconds. | Type: `Import the test cases from examples/01-input.csv into specs for my review.` Show Claude running `extract_cases.js` and then the three cases (LOGIN_001 to LOGIN_003) in the `spec.md`. Then type `Import the test cases from examples/04-input-empty.csv` and show the refusal ("is empty", exit 1). Optional, if time: `Smoke-test the API in examples/06-input.postman_collection.json` and show POST and DELETE blocked. |
| 2:00-2:30 | The checks. | Show that every spec line matches the CSV row. Say: "Nothing runs until I approve the specs. Writes and deletes to an API are blocked by default. Tokens go only to hosts I confirm." Show the permission prompt for a command. |
| 2:30-3:00 | Slide with numbers from `POC.md`. | "10 of 10 example cases kept correct, 2 of 2 bad files refused, 2 of 2 writes blocked, 28 intake tests pass. Time saved is not measured yet. It does not replace a tester's judgement, and real-file results are not tested. See README.md." |

## Rules for recording
- Use only the synthetic files in `examples/`. Use a demo project folder, not a real one.
- Hide the terminal prompt path, user name, e-mail, browser bookmarks and notifications.
- If a token is needed, do not show the `.automaqa/api/inputs.json` file.
- Update the numbers on the last slide if `POC.md` changes.

## Frame-by-frame check (before publishing)
Step through the whole video, frame by frame, and confirm none of these appear:
- keys, tokens, passwords or auth headers
- e-mail addresses (other than oss@trackmind.com and security@trackmind.com)
- patient or customer data
- internal URLs, user-name folders, drive paths with a person's name
Then note the date and the reviewer on the Trackmind Submission Standard checklist. The file must be under 50 MB, or upload it and link it in the plugin `README.md`.
