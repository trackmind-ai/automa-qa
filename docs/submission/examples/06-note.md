# 06: Postman collection, read-only API check (known-good, includes blocked calls)
Input: `06-input.postman_collection.json` (3 requests to `api.example.invalid`: GET, POST, DELETE; synthetic).
Commands (run in a scratch folder):
1. `node scripts/api/analyze.js 06-input.postman_collection.json --out out` -> `06-output-analyze.txt`, `06-output-plan.json`
2. `node scripts/api/run.js --out out --dry-run` -> `06-output-run-dry.txt`
What it shows: analyze finds 1 read, 1 write, 1 destructive request. The dry run says the GET "would send" and blocks the POST and DELETE because read-only mode is the default. `--dry-run` sends nothing; no network was used. A real run against a real test host was NOT done.
The folder path was replaced with `<workdir>` in the saved files so no personal path is kept. Nothing else was edited.
