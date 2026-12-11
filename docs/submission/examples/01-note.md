# 01: CSV to canonical cases (known-good)
Input: `01-input.csv` (3 login cases, synthetic, one cell has quotes and line breaks).
Command: `node scripts/pipeline/extract_cases.js 01-input.csv 01-output.json`
Output: `01-output.json`. Real captured output. 3 cases in 1 feature. IDs, steps and expected results match the input. This must pass. The model step that turns this JSON into `spec.md` is not shown here.
