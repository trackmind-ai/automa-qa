# 03: JSON with nested steps, grouped by suite (known-good)
Input: `03-input.json` (3 cases with a `suite` field and steps as objects).
Command: `node scripts/pipeline/extract_cases.js 03-input.json 03-output.json`
Output: `03-output.json`. Real captured output. 2 features (Search: 2, Profile: 1). Nested steps become a numbered list in `steps`; each step's expected result goes to `expected`. This must pass.
